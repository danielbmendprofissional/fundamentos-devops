# 05 · CI/CD: GitLab Runner dentro do cluster

> O CI roda no GitLab, mas quem **executa** os jobs é um runner que eu mantenho dentro do próprio cluster, e quem
> **instala** esse runner é o Argo CD. Teoria: [GitLab CI fundamentos](../../0-conteudo/gitlab-pipelines/gitlab-ci-fundamentos.md)
> e [HPA e Helm](../../0-conteudo/kubernetes/kubernetes-hpa-e-helm.md).

## O que é

Um **runner** é um programa leve (escrito em Go) que fica perguntando ao GitLab "tem job novo para mim?". No
**executor Kubernetes** ele **não** roda o build: funciona como gerente. Recebe o job, chama a API do Kubernetes e
cria um **Pod descartável** só para aquele job. O job termina, o Pod morre.

```text
[ GitLab.com ] ◄── "tem job?" (HTTPS de saída, o runner que pergunta)
       ▲
       │
┌──────┴──────── namespace gitlab-runner ────────────┐
│ Pod runner-manager (1 só, fica sempre ligado)      │
│    ├─► Pod job-1 (descartável, roda o job)         │
│    └─► Pod job-2 (descartável, roda o job)         │
└────────────────────────────────────────────────────┘
```

Isso significa que **não existe uma pasta cheia de runners**: é 1 Pod sempre ligado e N Pods temporários.
Referência: [GitLab Runner no Kubernetes](https://docs.gitlab.com/runner/install/kubernetes/) e
[executor Kubernetes](https://docs.gitlab.com/runner/executors/kubernetes/).

## Por que montei assim

- **Mesmo cluster, mesmo Argo.** O runner é "infra de plataforma": vive no projeto `platform` e é instalado por
  GitOps como o resto.
- **Um runner por perfil, não por app.** Um runner Linux com a tag `k8s-linux` atende todas as apps. O limite
  `concurrent` define quantos jobs rodam ao mesmo tempo; o job extra **espera na fila** do GitLab, não quebra.
  Só vale ter mais de um runner para separar sistema operacional, permissão/rede (ex.: um só para prod) ou
  alta disponibilidade.
- **Isolamento por job.** Cada job é um Pod novo, sem privilégios (`privileged = false`).

> **Correção:** o rascunho falava em "50 apps" ao explicar o runner. O alvo atual é ~200. A lógica é a mesma
> (1 gerente, N Pods de job, fila); só muda quanto `concurrent` eu precisaria no futuro.

## Helm, chart e `values.yaml`

- **Helm** é o gerenciador de pacotes do Kubernetes.
- **Chart** é o pacote: os templates de YAML para instalar uma ferramenta (aqui, o runner).
- **`values.yaml`** são os valores meus que sobrescrevem os padrões do chart.

O Argo CD instala o chart oficial do GitLab usando **Multiple Sources** (a Application tem dois `sources`),
descrito na [doc](https://argo-cd.readthedocs.io/en/stable/user-guide/multiple_sources/):

```yaml
sources:
  - repoURL: https://charts.gitlab.io          # 1) o chart (repositório Helm)
    chart: gitlab-runner
    targetRevision: 0.96.0
    helm:
      valueFiles:
        - $values/platform/gitlab-runner/values.yaml   # lê o values do outro source
  - repoURL: https://gitlab.com/orchestration-ai/ai-pipeline/deploy.git
    targetRevision: main
    ref: values                                # 2) o meu Git, apelidado de "values"
```

O `ref: values` dá um **apelido** ao segundo source, e o `$values/...` usa esse apelido para achar o arquivo.
Arquivo no repo: [`13-gitlab-runner.yaml`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/blob/main/argocd/applications/platform/13-gitlab-runner.yaml).

A separação de responsabilidades ficou assim:

| Onde | O que fica |
|---|---|
| `argocd/projects/21-platform.yaml` | Libera o repositório Helm (`https://charts.gitlab.io`) e o namespace `gitlab-runner`. |
| `argocd/applications/platform/13-gitlab-runner.yaml` | Diz **o quê** instalar (chart e versão). |
| `platform/gitlab-runner/values.yaml` | Diz **como** o runner funciona. |
| `platform/gitlab-runner/sealedsecret.yaml` | O token do runner, criptografado. |

## O `values.yaml`, em resumo

Arquivo: [`values.yaml`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/blob/main/platform/gitlab-runner/values.yaml)

```yaml
gitlabUrl: https://gitlab.com/
concurrent: 2                      # no máximo 2 jobs ao mesmo tempo
rbac:
  create: true                     # o chart cria ServiceAccount, Role e RoleBinding
runners:
  secret: gitlab-runner-secret     # o Secret (criado pelo SealedSecret) com o token
  config: |
    [[runners]]
      [runners.kubernetes]
        namespace = "gitlab-runner"
        privileged = false
        host_users = false
        host_users_overwrite_allowed = false
        poll_timeout = 300
```

- `concurrent` é o teto global de jobs simultâneos
  ([doc](https://docs.gitlab.com/runner/configuration/advanced-configuration/)).
- O token **não** fica no `values.yaml`, nem no Git em texto: vem do Secret `gitlab-runner-secret`, que sai de
  um `SealedSecret` ([Sealed Secrets](../04-dados-segredos/sealed-secrets-and-key-backup.md)).
- `host_users = false` pede que os Pods de job rodem em um **user namespace** (usuário do container diferente do
  do host). A doc do executor Kubernetes cita `hostUsers`, mas **não li a seção a fundo**.

> **Atenção:** existe um aviso conhecido de `request_concurrency=1` nos logs. A própria doc trata isso como aviso
> (e explica que `request_concurrency` tem padrão 1), e não bloqueia nada. Eu não alterei.

> **Plano, não verificado por mim:** o plano é fazer o build de imagens com **BuildKit rootless**
> (`moby/buildkit:rootless`), com `hostUsers: false` e `procMount: Unmasked`. Isso foi **validado no meu k3d**
> segundo as minhas anotações, mas eu não refiz o teste nesta revisão.

## Registrar o runner no GitLab

No grupo `orchestration-ai`: **Build > Runners** → criar um runner de grupo, com a tag **`k8s-linux`**. O
GitLab devolve um token; eu o transformei em `SealedSecret` e subi no Git (o Secret resultante é o
`gitlab-runner-secret`).

> **PENDENTE:** não tenho aqui o print da tela de criação do runner nem o passo a passo exato dessa tela
> (o GitLab muda a interface). Salvar em `img/gitlab-runner-criar.png`.

## Estado real

```text
application/gitlab-runner   Synced   Healthy      (chart gitlab-runner 0.96.0, projeto platform)
deployment/gitlab-runner    1/1                   imagem registry.gitlab.com/gitlab-org/gitlab-runner:alpine-v19.7.0
role + rolebinding          criados pelo chart    (rbac.create: true)
sealedsecret/gitlab-runner-secret   existe        namespace gitlab-runner
```

O runner está **Online** no GitLab, com `concurrent: 2` (confirmado nas minhas anotações; eu não abri o GitLab
agora).

## Teste de fumaça (smoke test)

Para provar de ponta a ponta, usei uma branch temporária `test/runner-smoke` no repo `deploy`, com um
`.gitlab-ci.yml` mínimo e a tag `k8s-linux`. Resultado: **`Job succeeded`** com a saída `Runner OK!`.

O conteúdo exato do arquivo eu não tenho aqui. Um equivalente mínimo seria (reconstrução, não o original):

```yaml
runner-smoke:
  image: alpine:3.20
  tags: [k8s-linux]
  script:
    - echo "Runner OK!"
```

> **PENDENTE:** (1) apagar a branch `test/runner-smoke` no GitLab; (2) salvar o print do job verde em
> `img/gitlab-runner-smoke.png`.

## Como validar

```bash
kubectl -n argocd get application gitlab-runner
kubectl -n gitlab-runner get pods,sealedsecret,secret
```

Critério de sucesso: Application `Synced` e `Healthy`, Secret `gitlab-runner-secret` criado pelo controller, Pod
do runner `1/1 Running` e aparecendo **Online** em Build > Runners.

## Como desfazer

Apagar a Application `gitlab-runner` (ou tirar o arquivo do Git) remove o runner do cluster. Ele continuaria
**registrado** no GitLab até eu removê-lo lá, em Build > Runners.
