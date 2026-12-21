# 02 · Argo CD: App of Apps, AppProjects e ApplicationSet

> Como eu organizei o Argo CD para dar conta de ~200 aplicações sem criar 200 arquivos na mão. É a parte mais
> "arquitetura" de toda a trilha. Instalação e acesso em [argocd-install-and-access.md](argocd-install-and-access.md).

## O que é

Três tipos de objeto do Argo, e a ideia de cada um com a minha analogia:

| Objeto | Para que serve | Analogia |
|---|---|---|
| `Application` | Diz "pegue **esta pasta** do Git e aplique **neste** namespace do cluster". | O **operário** |
| `AppProject` | Diz **o que** uma Application pode fazer: quais repos, quais namespaces, quais tipos de recurso. | O **porteiro** |
| `ApplicationSet` | Gera várias Applications a partir de um padrão (por exemplo, "uma por pasta"). | A **fábrica** de operários |

O padrão **App of Apps** é: uma Application raiz (`root`) que lê uma pasta cheia de outras Applications e
as cria sozinha. Descrito na
[doc de cluster bootstrapping](https://argo-cd.readthedocs.io/en/stable/operator-manual/cluster-bootstrapping/).

## Por que montei assim

- **Eu só aplico 2 arquivos na mão, uma vez.** O resto o próprio Argo cria lendo o Git.
- **Cada Application só enxerga o que precisa.** O `AppProject` limita repos, namespaces e tipos de recurso
  (princípio do menor privilégio).
- **Com 200 apps, ninguém escreve 200 Applications.** Um `ApplicationSet` varre `apps/*/*/overlays/*` e gera uma
  Application por pasta encontrada.

## A estrutura real do repo

Fonte: [`argocd/`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/tree/main/argocd)

Os números no nome do arquivo são a **ordem lógica** de execução (não são exigência do Argo):

| Faixa | Arquivo | O que faz |
|---|---|---|
| 00 | `argocd/projects/00-root.yaml` | `AppProject root`: só pode criar `Application`, `ApplicationSet` e `AppProject` no namespace `argocd`. **Aplicado na mão.** |
| 01 | `argocd/01-root.yaml` | `Application root`: o gatilho do App of Apps. **Aplicado na mão.** |
| 10 | `argocd/applications/10-projects.yaml` | Lê `argocd/projects/` (inclusive `domains/`) e cria todos os AppProjects. |
| 11 | `argocd/applications/platform/11-platform.yaml` | Lê `platform/` e aplica a infraestrutura do cluster. |
| 12 | `argocd/applications/platform/12-platform-network-policies.yaml` | Lê `platform/network-policies/` e aplica as regras de rede. |
| 13 | `argocd/applications/platform/13-gitlab-runner.yaml` | Instala o chart Helm do GitLab Runner. |
| 13 | `argocd/applicationsets/13-apps.yaml` | O gerador: uma Application por `apps/<domínio>/<app>/overlays/<ambiente>`. |
| 20 | `argocd/projects/20-global-apps.yaml` | `AppProject global-apps`: molde de segurança herdado pelos domínios. |
| 21 | `argocd/projects/21-platform.yaml` | `AppProject platform`: o que a plataforma pode gerenciar. |
| 22 | `argocd/projects/22-platform-network-policies.yaml` | `AppProject` que só pode aplicar `NetworkPolicy`. |
| 25 | `argocd/projects/domains/25-esteira.yaml` | `AppProject esteira`: o domínio esteira. |

(Existem dois "13": o do Runner e o do ApplicationSet. Não atrapalha em nada, é só nome. Está listado como
pendência de organização em [07-decisoes](../07-decisoes/conventions-and-pendencies.md).)

### O fluxo no dia 1 (cluster zerado)

```text
kubectl apply -f argocd/projects/00-root.yaml     (1x, na mão)
kubectl apply -f argocd/01-root.yaml              (1x, na mão)
        │
        ▼  o root lê argocd/ (menos ele mesmo e projects/**) e cria:
├── 10-projects            ──► lê argocd/projects/** e cria 20, 21, 22 e 25
├── 11-platform            ──► aplica platform/
├── 12-platform-network-policies
├── 13-gitlab-runner
└── 13-apps (ApplicationSet) ──► gera uma Application por pasta de overlay
        │
        ▼
    esteira-api-qa, esteira-web-qa, ... (as futuras ~200 apps)
```

Por que o `00-root.yaml` vem antes: o `root` (a Application) declara `project: root`. Se o `AppProject root`
não existir, o Argo recusa a Application. É o clássico ovo e galinha, e por isso os dois primeiros arquivos
são aplicados à mão.

### Por que o `root` ignora `projects/**`

No `01-root.yaml`:

```yaml
directory:
  recurse: true
  exclude: '{01-root.yaml,projects/**}'
```

O `root` lê tudo dentro de `argocd/`, mas ignora **ele mesmo** e a pasta `projects/`. Quem cuida da pasta
`projects/` é a Application `10-projects`. Se o `root` lesse `projects/` também, dois donos brigariam pelos
mesmos objetos. Se um dia eu renomear o arquivo, o `exclude` precisa acompanhar.

## AppProject = o porteiro

Exemplo do `22-platform-network-policies.yaml`, o mais fácil de ler: só deixa a Application criar
`NetworkPolicy`, e só em `app-*` e `data`.

```yaml
destinations:
  - { server: https://kubernetes.default.svc, namespace: 'app-*' }
  - { server: https://kubernetes.default.svc, namespace: data }
clusterResourceWhitelist: []
namespaceResourceWhitelist:
  - group: networking.k8s.io
    kind: NetworkPolicy
```

Conceitos (da [doc de Projects](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/)):

- `sourceRepos`: de quais repositórios Git a Application pode ler.
- `destinations`: em quais clusters e namespaces pode aplicar.
- `...Whitelist` e `...Blacklist`: quais tipos de recurso pode ou não criar (de cluster ou de namespace).

Por que separei `platform` de `platform-network-policies`: o ritmo de mudança é diferente, e mexer em
NetworkPolicy atravessa vários namespaces. Dando a ele um projeto só com `NetworkPolicy`, o risco de um erro
ali tocar em outra coisa é menor.

### `global-apps` e herança

O `20-global-apps.yaml` é o molde de segurança de **todos** os domínios de negócio:

- Bloqueia (`clusterResourceBlacklist`) mexer em namespaces `kube-*`.
- Bloqueia (`namespaceResourceBlacklist`) as aplicações de criarem `ResourceQuota`, `LimitRange` e
  `NetworkPolicy`. Quem gerencia isso é a plataforma, não o time da aplicação.
- `destinations: []`: cada domínio declara os próprios namespaces.

Para o `esteira` herdar isso sozinho, entram duas peças:

1. A label no `AppProject` do domínio: `argocd.argoproj.io/global-project: apps`
   (em `domains/25-esteira.yaml`).
2. O patch no `argocd-cm` que liga a label ao projeto global (arquivo
   [`bootstrap/argocd-cm-patch.yaml`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/blob/main/bootstrap/argocd-cm-patch.yaml)):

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

Conferi no cluster: o `argocd-cm` tem exatamente isso. A
[doc](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/) lista o que o projeto filho herda:
`namespaceResourceBlacklist`, `namespaceResourceWhitelist`, `clusterResourceBlacklist`,
`clusterResourceWhitelist`, `syncWindows`, `sourceRepos`, `destinations` e `destinationServiceAccounts`.

É por isso que o `25-esteira.yaml` é curto: só tem a label e os `destinations` (`app-esteira-*`). O `sourceRepos`
e as blacklists vêm do `global-apps`.

## ApplicationSet: a fábrica de Applications

`argocd/applicationsets/13-apps.yaml` usa o **gerador Git por diretórios**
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

`path.segments` é o caminho quebrado em pedaços (índice a partir de 0). Para `apps/esteira/api/overlays/qa`:

| Índice | Valor | Vira |
|---|---|---|
| 0 | `apps` | (não usado) |
| 1 | `esteira` | projeto `esteira` e parte do namespace |
| 2 | `api` | parte do nome da Application |
| 3 | `overlays` | (não usado) |
| 4 | `qa` | ambiente |

Resultado: Application **`esteira-api-qa`** no projeto `esteira`, indo para o namespace **`app-esteira-qa`**.
Nova app ou novo ambiente = nova pasta no Git. Nenhum YAML do Argo precisa ser tocado.

`goTemplateOptions: [missingkey=error]` faz o ApplicationSet falhar se um campo do template não existir, em
vez de gerar uma Application com valor vazio sem avisar.

## Como está agora (cluster real)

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

Os AppProjects existentes: `default`, `root`, `global-apps`, `platform`, `platform-network-policies` e
`esteira`. As duas apps `Degraded` estão assim porque a imagem delas ainda não existe, e não por erro de Argo
(detalhes em [06-aplicacoes](../06-aplicacoes/esteira-apps-kustomize-overlays.md)).

> **PENDENTE (prints):** salvar em `img/`: (1) a árvore da Application `root`, (2) a tela de AppProjects,
> (3) a Application `esteira-api-qa` mostrando `Degraded`.

## Correções do que eu tinha anotado

> **Correção:** o rascunho e o meu backlog falavam em `argocd/applicationsets/platform.yaml` e `apps-qa.yaml`,
> em `argocd/root-app.yaml` e em `argocd/projects/{platform,apps,esteira}.yaml`. **Nada disso existe mais.** O
> repo atual tem um único ApplicationSet (`13-apps.yaml`, que varre **todos os ambientes**, não só QA), o
> `01-root.yaml` no lugar do `root-app.yaml`, e projetos numerados. Vale o que está no repo.

> **Correção:** o backlog também listava "fechar o `destinations` do `platform`: wildcard com negação `!kube-*`
> versus lista explícita". O repo já escolheu a **lista explícita** (`argocd`, `cert-manager`, `data`, `kyverno`,
> `gitlab-runner` e `app-*`), com um `clusterResourceBlacklist` extra para `kube-*`.

## Decisões de `prune` e `selfHeal`

| Application | `prune` | `selfHeal` | Por quê |
|---|---|---|---|
| `root` | `false` | `true` | Apagar um arquivo do Git não deve derrubar sozinho a estrutura do Argo. |
| `projects` | `false` | `true` | Mesma ideia, por segurança. |
| `platform` | `false` | `true` | Infra compartilhada: eu quero decidir a remoção. |
| `platform-network-policies` | **`true`** | `true` | Regra de rede removida do Git deve sumir do cluster. |
| `gitlab-runner` | `true` | `true` | O chart é todo gerenciado pelo Argo. |
| apps (ApplicationSet) | `true` | `true` | App sai do Git, sai do cluster. |

(Os motivos acima são interpretação minha dos comentários e das escolhas do repo, não vêm da doc.)

## Como validar

```bash
kubectl -n argocd get appproject
kubectl -n argocd get applications
kubectl -n argocd get applicationset
kubectl -n argocd get cm argocd-cm -o jsonpath='{.data.globalProjects}'
```

## Como desfazer

Eu **não testei** desfazer a estrutura toda. Como o efeito de apagar uma Application depende de finalizers e
da política de sync, e eu não conferi isso na doc, o caminho seguro para recomeçar é recriar o cluster (ver
[01-cluster](../01-cluster/k3d-cluster-and-nodes.md)) e reaplicar os dois arquivos manuais.
