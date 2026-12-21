# 02 · Argo CD: App of Apps, AppProjects e ApplicationSet

> Como organizei o Argo CD para dar conta de ~200 aplicações sem criar 200 arquivos na mão. Instalação e acesso em
> [argocd-install-and-access.md](argocd-install-and-access.md).

## O que é

Três tipos de objeto do Argo, cada um com a minha analogia:

| Objeto | Para que serve | Analogia |
|---|---|---|
| `Application` | "Pegue **esta pasta** do Git e aplique **neste** namespace do cluster." | O **operário** |
| `AppProject` | Define **o que** uma Application pode fazer: quais repos, quais namespaces, quais tipos de recurso. | O **porteiro** |
| `ApplicationSet` | Gera várias Applications a partir de um padrão (por exemplo, "uma por pasta"). | A **fábrica** de operários |

O padrão **App of Apps** é uma Application raiz (`root`) que lê uma pasta cheia de outras Applications e as cria sozinha.
Está na [doc de cluster bootstrapping](https://argo-cd.readthedocs.io/en/stable/operator-manual/cluster-bootstrapping/).

## Por que montei assim

- **Só 2 arquivos aplicados na mão, uma vez.** O resto o Argo cria lendo o Git.
- **Cada Application só enxerga o que precisa.** O `AppProject` limita repos, namespaces e tipos de recurso (menor
  privilégio).
- **Com 200 apps ninguém escreve 200 Applications.** Um `ApplicationSet` varre `apps/*/*/overlays/*` e gera uma por
  pasta.

## A estrutura do repo

Fonte: [`argocd/`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/tree/main/argocd). Os números no nome do
arquivo são a **ordem lógica** de execução; não são exigência do Argo.

| Faixa | Arquivo | O que faz |
|---|---|---|
| 00 | `argocd/projects/00-root.yaml` | `AppProject root`: só cria `Application`, `ApplicationSet` e `AppProject` no namespace `argocd`. **Aplicado na mão.** |
| 01 | `argocd/01-root.yaml` | `Application root`, o gatilho do App of Apps. **Aplicado na mão.** |
| 10 | `argocd/applications/10-projects.yaml` | Lê `argocd/projects/` (inclusive `domains/`) e cria todos os AppProjects. |
| 11 | `argocd/applications/platform/11-platform.yaml` | Lê `platform/` e aplica a infraestrutura do cluster. |
| 12 | `argocd/applications/platform/12-platform-network-policies.yaml` | Lê `platform/network-policies/` e aplica as regras de rede. |
| 13 | `argocd/applications/platform/13-gitlab-runner.yaml` | Instala o chart Helm do GitLab Runner. |
| 13 | `argocd/applicationsets/13-apps.yaml` | O gerador: uma Application por `apps/<domínio>/<app>/overlays/<ambiente>`. |
| 20 | `argocd/projects/20-global-apps.yaml` | `AppProject global-apps`: molde de segurança herdado pelos domínios. |
| 21 | `argocd/projects/21-platform.yaml` | `AppProject platform`: o que a plataforma pode gerenciar. |
| 22 | `argocd/projects/22-platform-network-policies.yaml` | `AppProject` que só pode aplicar `NetworkPolicy`. |
| 25 | `argocd/projects/domains/25-esteira.yaml` | `AppProject esteira`: o domínio esteira. |

### O fluxo no dia 1 (cluster zerado)

```text
kubectl apply -f argocd/projects/00-root.yaml     (1x, na mão)
kubectl apply -f argocd/01-root.yaml              (1x, na mão)
        │
        ▼  o root lê argocd/ (menos ele mesmo e projects/**) e cria:
├── 10-projects              ──► lê argocd/projects/** e cria 20, 21, 22 e 25
├── 11-platform              ──► aplica platform/
├── 12-platform-network-policies
├── 13-gitlab-runner
└── 13-apps (ApplicationSet) ──► gera uma Application por pasta de overlay
        │
        ▼
    esteira-api-qa, esteira-web-qa, ... (as futuras ~200 apps)
```

O `00-root.yaml` vem antes porque a Application `root` declara `project: root`. Se o `AppProject root` não existir, o
Argo recusa a Application. É o ovo e a galinha, e por isso os dois primeiros arquivos são aplicados à mão.

A árvore da `root` na tela do Argo, com as filhas saindo dela e o `apps` (ApplicationSet) gerando as duas apps:

![Árvore da Application root](../img/root-tree.png)

### Por que o `root` ignora `projects/**`

No `01-root.yaml`:

```yaml
directory:
  recurse: true
  exclude: '{01-root.yaml,projects/**}'
```

O `root` lê tudo dentro de `argocd/`, menos **ele mesmo** e a pasta `projects/`. Quem cuida de `projects/` é a
Application `10-projects`. Se o `root` lesse `projects/` também, dois donos brigariam pelos mesmos objetos. Se eu
renomear o arquivo, o `exclude` precisa acompanhar.

## AppProject = o porteiro

Os AppProjects que existem no cluster:

![AppProjects no Argo CD](../img/projects.png)

O mais fácil de ler é o `22-platform-network-policies.yaml`: só deixa a Application criar `NetworkPolicy`, e só em
`app-*` e `data`.

```yaml
destinations:
  - { server: https://kubernetes.default.svc, namespace: 'app-*' }
  - { server: https://kubernetes.default.svc, namespace: data }
clusterResourceWhitelist: []
namespaceResourceWhitelist:
  - group: networking.k8s.io
    kind: NetworkPolicy
```

Conceitos da [doc de Projects](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/):

- `sourceRepos`: de quais repositórios Git a Application pode ler.
- `destinations`: em quais clusters e namespaces pode aplicar.
- `...Whitelist` e `...Blacklist`: quais tipos de recurso pode ou não criar (de cluster ou de namespace).

Separei `platform` de `platform-network-policies` porque o ritmo de mudança é diferente e mexer em NetworkPolicy
atravessa vários namespaces. Com um projeto só de `NetworkPolicy`, um erro ali não toca em outra coisa.

O `platform` usa **lista explícita** de namespaces (`argocd`, `cert-manager`, `data`, `kyverno`, `gitlab-runner` e
`app-*`), mais um `clusterResourceBlacklist` para `kube-*`.

### global-apps e herança

O `20-global-apps.yaml` é o molde de segurança de **todos** os domínios de negócio:

- Bloqueia (`clusterResourceBlacklist`) mexer em namespaces `kube-*`.
- Bloqueia (`namespaceResourceBlacklist`) as aplicações de criarem `ResourceQuota`, `LimitRange` e `NetworkPolicy`. Isso
  é da plataforma, não do time da aplicação.
- `destinations: []`: cada domínio declara os próprios namespaces.

Para o `esteira` herdar isso sozinho, são duas peças:

1. A label no `AppProject` do domínio, `argocd.argoproj.io/global-project: apps` (em `domains/25-esteira.yaml`).
2. O patch no `argocd-cm` que liga a label ao projeto global
   ([`bootstrap/argocd-cm-patch.yaml`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/blob/main/bootstrap/argocd-cm-patch.yaml)):

```yaml
data:
  globalProjects: |
    - labelSelector:
        matchExpressions:
          - key: argocd.argoproj.io/global-project
            operator: In
            values: [apps]
      projectName: global-apps
```

Segundo a [doc](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/), o projeto filho herda:
`namespaceResourceBlacklist`, `namespaceResourceWhitelist`, `clusterResourceBlacklist`, `clusterResourceWhitelist`,
`syncWindows`, `sourceRepos`, `destinations` e `destinationServiceAccounts`.

Por isso o `25-esteira.yaml` é curto: só tem a label e os `destinations` (`app-esteira-*`). O `sourceRepos` e as
blacklists vêm do `global-apps`.

## ApplicationSet: a fábrica de Applications

O `argocd/applicationsets/13-apps.yaml` usa o **gerador Git por diretórios**
([doc](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Git/)):

```yaml
generators:
  - git:
      repoURL: https://gitlab.com/orchestration-ai/ai-pipeline/deploy.git
      revision: main
      directories:
        - path: 'apps/*/*/overlays/*'
template:
  metadata:
    name: '{{index .path.segments 1}}-{{index .path.segments 2}}-{{index .path.segments 4}}'
  spec:
    project: '{{index .path.segments 1}}'
    destination:
      namespace: 'app-{{index .path.segments 1}}-{{index .path.segments 4}}'
```

`path.segments` é o caminho quebrado em pedaços, com índice a partir de 0. Para `apps/esteira/api/overlays/qa`:

| Índice | Valor | Vira |
|---|---|---|
| 0 | `apps` | (não usado) |
| 1 | `esteira` | projeto `esteira` e parte do namespace |
| 2 | `api` | parte do nome da Application |
| 3 | `overlays` | (não usado) |
| 4 | `qa` | ambiente |

Resultado: Application **`esteira-api-qa`** no projeto `esteira`, indo para o namespace **`app-esteira-qa`**. Nova app
ou novo ambiente é uma nova pasta no Git; nenhum YAML do Argo precisa ser tocado.

`goTemplateOptions: [missingkey=error]` faz o ApplicationSet falhar se um campo do template não existir, em vez de
gerar uma Application com valor vazio sem avisar.

![ApplicationSet apps, com 2 Applications](../img/applicationSets.png)

## Estado

```text
NAME                        PROJECT                     SYNC     HEALTH     NS
esteira-api-qa              esteira                     Synced   Degraded   app-esteira-qa
esteira-web-qa              esteira                     Synced   Degraded   app-esteira-qa
gitlab-runner               platform                    Synced   Healthy    gitlab-runner
platform                    platform                    Synced   Healthy    argocd
platform-network-policies   platform-network-policies   Synced   Healthy    data
projects                    root                        Synced   Healthy    argocd
root                        root                        Synced   Healthy    argocd
```

As duas `Degraded` são por falta de imagem
([06-aplicacoes](../06-aplicacoes/esteira-apps-kustomize-overlays.md)), não por problema do Argo.

## `prune` e `selfHeal`

| Application | `prune` | `selfHeal` |
|---|---|---|
| `root` | `false` | `true` |
| `projects` | `false` | `true` |
| `platform` | `false` | `true` |
| `platform-network-policies` | `true` | `true` |
| `gitlab-runner` | `true` | `true` |
| apps (ApplicationSet) | `true` | `true` |

- `prune: false`: se alguém apagar um arquivo no Git, o Argo **não** apaga o recurso do cluster sozinho (por
  segurança).
- `selfHeal: true`: se alguém editar um recurso direto no cluster, o Argo desfaz.

## Validar

```bash
kubectl -n argocd get appproject
kubectl -n argocd get applications
kubectl -n argocd get applicationset
kubectl -n argocd get cm argocd-cm -o jsonpath='{.data.globalProjects}'
```

## Desfazer

Para recomeçar, o caminho seguro é recriar o cluster ([01-cluster](../01-cluster/k3d-cluster-and-nodes.md)) e
reaplicar os dois arquivos manuais.
