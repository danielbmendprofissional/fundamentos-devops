# Fundamentos DevOps

Laboratório de estudos de **DevOps**: CI/CD, Docker, Kubernetes, servidores Linux e Windows, pipelines no GitLab e workflows no GitHub, com material teórico em português ancorado na documentação oficial.

> Este repositório existe em dois lugares: o **GitLab** é a fonte (aqui entram commits e issues) e o **GitHub** é um
> espelho somente leitura, atualizado sozinho a cada push. Visão geral do conjunto na
> [vitrine fundamentos](https://github.com/danielbmendprofissional/fundamentos).

## Sobre

- **Um repositório só.** O conteúdo vive junto, e os links entre os arquivos são relativos.
- **Fonte oficial primeiro.** Os conceitos vêm da documentação oficial, com link; o que é de memória está dito como tal.
- **Exemplos reais.** Os exemplos usam uma API .NET (imagem, Compose, pipeline, manifests) para o conceito não ficar abstrato.

## Conteúdo

A teoria fica em [0-conteudo](0-conteudo/README.md), organizada por tema:

| Tema | O que cobre | Arquivos |
|---|---|---|
| [DevOps e CI/CD](0-conteudo/README.md#devops-e-cicd) | Entrega contínua, estratégias de deploy, métricas DORA, segurança no pipeline | 4 |
| [Docker](0-conteudo/README.md#docker) | Arquitetura, Dockerfile, camadas e cache, volumes e redes, Compose, limites, segurança | 8 |
| [Kubernetes](0-conteudo/README.md#kubernetes) | Pod ao cluster, workloads, Service, Ingress, storage, probes, RBAC, arquitetura por ambiente | 14 |
| [Servidores](0-conteudo/README.md#servidores) | Linux (usuários, permissões, rede, SSH) e Windows Server por alto | 3 |
| [GitLab CI/CD](0-conteudo/README.md#gitlab-cicd) | Palavras-chave, artifacts, reaproveitamento, arquiteturas, rules, ambientes | 6 |
| [GitHub Actions](0-conteudo/README.md#github-actions) | Workflows, gatilhos, jobs, secrets, artifacts e a equivalência com o GitLab | 6 |

### Ordem sugerida de estudo

1. [DevOps e CI/CD](0-conteudo/README.md#devops-e-cicd): o que se quer entregar e como medir.
2. [Docker](0-conteudo/README.md#docker): empacotar a aplicação.
3. [Kubernetes](0-conteudo/README.md#kubernetes): rodar os containers em escala. Comece pela
   [visão geral](0-conteudo/kubernetes/kubernetes-visao-geral.md).
4. [Servidores](0-conteudo/README.md#servidores): o sistema por baixo dos containers.
5. [GitLab CI/CD](0-conteudo/README.md#gitlab-cicd): automatizar o caminho do código até o ambiente.
6. [GitHub Actions](0-conteudo/README.md#github-actions): o mesmo caminho na outra plataforma.

## Prática

Depois da teoria, o que eu realmente montei: [1-pratica](1-pratica/README.md), um caderno de bordo do zero ao
GitOps, na ordem em que construí. Um cluster Kubernetes local (k3d) com Argo CD, segredos criptografados no Git
e um runner de CI dentro do próprio cluster, tudo descrito em um repositório de deploy.

| Etapa | O que cobre |
|---|---|
| [00 · Ambiente](1-pratica/00-ambiente/wsl-ubuntu-users-and-tooling.md) | WSL, usuários Linux e as ferramentas (`kubectl`, `helm`, `k3d`) |
| [01 · Cluster](1-pratica/01-cluster/k3d-cluster-and-nodes.md) | k3d, nós, contexts e namespaces |
| [02 · GitOps](1-pratica/02-gitops-argocd/app-of-apps-and-appprojects.md) | Argo CD: App of Apps, AppProjects e ApplicationSet |
| [03 · Plataforma](1-pratica/03-plataforma/namespaces-and-pod-security.md) | Pod Security, NetworkPolicy, Kyverno, RBAC, Traefik e TLS |
| [04 · Dados e segredos](1-pratica/04-dados-segredos/sealed-secrets-and-key-backup.md) | Postgres e Sealed Secrets |
| [05 · CI/CD](1-pratica/05-ci-cd/gitlab-runner-on-kubernetes.md) | GitLab Runner no Kubernetes |
| [06 · Aplicações](1-pratica/06-aplicacoes/esteira-apps-kustomize-overlays.md) | Kustomize: base e overlays |
| [07 · Decisões](1-pratica/07-decisoes/conventions-and-pendencies.md) | Decisões, convenções e pendências |

O índice completo, com o que cada página ajuda a lembrar, está no [README da prática](1-pratica/README.md).

## Estrutura

```text
0-conteudo/
├── devops-cicd/         # CI/CD, estratégias de deploy, DORA, segurança no pipeline
├── docker/
├── kubernetes/
├── servidores/          # Linux e Windows Server
├── gitlab-pipelines/
└── github-workflows/

1-pratica/               # O que eu montei: cluster, Argo CD, segredos, runner
├── 00-ambiente/
├── 01-cluster/
├── 02-gitops-argocd/
├── 03-plataforma/
├── 04-dados-segredos/
├── 05-ci-cd/
├── 06-aplicacoes/
└── 07-decisoes/
```
