# 05 · CI/CD: GitLab Runner dentro do cluster

> O CI roda no GitLab, mas quem **executa** os jobs é um runner que eu mantenho dentro do cluster, instalado pelo Argo
> CD. Teoria: [GitLab CI fundamentos](../../0-conteudo/gitlab-pipelines/gitlab-ci-fundamentos.md) e
> [HPA e Helm](../../0-conteudo/kubernetes/kubernetes-hpa-e-helm.md).

## O que é

Um **runner** é um programa leve (em Go) que pergunta ao GitLab "tem job novo para mim?". No **executor Kubernetes** ele
**não** roda o build: é o gerente. Recebe o job, chama a API do Kubernetes e cria um **Pod descartável** só para
aquele job. O job termina, o Pod morre.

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

Não existe uma pasta cheia de runners: é 1 Pod sempre ligado e N Pods temporários. Referência:
[GitLab Runner no Kubernetes](https://docs.gitlab.com/runner/install/kubernetes/) e
[executor Kubernetes](https://docs.gitlab.com/runner/executors/kubernetes/).

![Application gitlab-runner no Argo CD](../img/gitlab-runner.png)

## Por que montei assim

- **Mesmo cluster, mesmo Argo.** O runner é infra de plataforma: vive no projeto `platform` e é instalado por GitOps.
- **Um runner por perfil, não por app.** Um runner Linux com a tag `k8s-linux` atende todas as apps (alvo: ~200).
  `concurrent` define quantos jobs rodam ao mesmo tempo; o job extra **espera na fila** do GitLab, não quebra. Só vale
  mais de um runner para separar sistema operacional, permissão/rede (um só para prod) ou alta disponibilidade.
- **Isolamento por job.** Cada job é um Pod novo, sem privilégios (`privileged = false`).

## Helm, chart e `values.yaml`

- **Helm**: gerenciador de pacotes do Kubernetes.
- **Chart**: o pacote, com os templates de YAML da ferramenta (aqui, o runner).
- **`values.yaml`**: os valores meus que sobrescrevem os padrões do chart.

O Argo instala o chart oficial do GitLab com **Multiple Sources** (dois `sources` na Application),
[doc](https://argo-cd.readthedocs.io/en/stable/user-guide/multiple_sources/):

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

`ref: values` dá um **apelido** ao segundo source, e `$values/...` usa o apelido para achar o arquivo. Arquivo:
[`13-gitlab-runner.yaml`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/blob/main/argocd/applications/platform/13-gitlab-runner.yaml).

| Onde | O que fica |
|---|---|
| `argocd/projects/21-platform.yaml` | Libera o repositório Helm (`https://charts.gitlab.io`) e o namespace `gitlab-runner`. |
| `argocd/applications/platform/13-gitlab-runner.yaml` | **O quê** instalar (chart e versão). |
| `platform/gitlab-runner/values.yaml` | **Como** o runner funciona. |
| `platform/gitlab-runner/sealedsecret.yaml` | O token do runner, criptografado. |

## O `values.yaml`, em resumo

[`values.yaml`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/blob/main/platform/gitlab-runner/values.yaml)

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
- O token **não** fica no `values.yaml`: vem do Secret `gitlab-runner-secret`, que sai de um `SealedSecret`
  ([Sealed Secrets](../04-dados-segredos/sealed-secrets-and-key-backup.md)).
- `host_users = false` faz os Pods de job rodarem em um **user namespace** (usuário do container diferente do host).
- O aviso `request_concurrency=1` nos logs é só um aviso: o padrão do `request_concurrency` é 1, e não bloqueia nada.

Plano para o build de imagens: **BuildKit rootless** (`moby/buildkit:rootless`), com `hostUsers: false` e
`procMount: Unmasked`.

## Registrar o runner no GitLab

No grupo `orchestration-ai`: **Build > Runners** → criar um runner de grupo, com a tag **`k8s-linux`**. O GitLab
devolve um token; transformei em `SealedSecret` e subi no Git (o Secret resultante é o `gitlab-runner-secret`).

## Estado

```text
application/gitlab-runner   Synced   Healthy      (chart gitlab-runner 0.96.0, projeto platform)
deployment/gitlab-runner    1/1                   imagem registry.gitlab.com/gitlab-org/gitlab-runner:alpine-v19.7.0
role + rolebinding          criados pelo chart    (rbac.create: true)
sealedsecret/gitlab-runner-secret   existe        namespace gitlab-runner
```

O runner aparece **Online** no GitLab, com `concurrent: 2`:

![Runner online no GitLab](../img/gitlab-runner-online.png)

## Teste de fumaça (smoke test)

Para provar de ponta a ponta, usei uma branch temporária no repo `deploy` (já apagada), com um `.gitlab-ci.yml`
mínimo e a tag `k8s-linux`. O job `smoke_test_runner` passou, em 8 segundos, imprimindo `Runner OK!`, o `uname -a` e o
`whoami` (`root`, dentro do Pod do job, que rodou no namespace `gitlab-runner`):

![Job smoke_test_runner verde](../img/gitlab-runner-smoke.png)

## Validar

```bash
kubectl -n argocd get application gitlab-runner
kubectl -n gitlab-runner get pods,sealedsecret,secret
```

Sucesso: Application `Synced` e `Healthy`, Secret `gitlab-runner-secret` criado pelo controller, Pod do runner
`1/1 Running` e **Online** em Build > Runners.

## Desfazer

Apagar a Application `gitlab-runner` (ou tirar o arquivo do Git) remove o runner do cluster. Ele continua
**registrado** no GitLab até eu removê-lo em Build > Runners.
