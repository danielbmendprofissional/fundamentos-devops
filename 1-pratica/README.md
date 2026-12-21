# 1 · Prática: do zero ao GitOps

Meu caderno de bordo de uma plataforma de estudo no Kubernetes, construída do zero e na ordem em que fui
montando: do Linux no WSL até um cluster com Argo CD, segredos criptografados no Git e um runner de CI dentro
do próprio cluster. A teoria fica em [0-conteudo](../0-conteudo/README.md); aqui está o que eu **fiz** e por quê.

> **Código:** todo o YAML vive em um repositório só,
> [orchestration-ai/ai-pipeline/deploy](https://gitlab.com/orchestration-ai/ai-pipeline/deploy). Cada página
> linka os arquivos que importam e mostra só os trechos que sustentam a explicação.

## O que foi montado

```text
Windows 11 + WSL2 (Ubuntu) + Docker Desktop
└── k3d: cluster esteira-nao-prod (1 server + 2 agents)
    ├── Argo CD ........ lê o Git e mantém o cluster igual (App of Apps + ApplicationSet)
    ├── Plataforma ..... namespaces, Pod Security, NetworkPolicy, Kyverno, RBAC, Traefik + cert-manager
    ├── Dados .......... Postgres (StatefulSet) + Sealed Secrets (segredos no Git, criptografados)
    ├── CI ............. GitLab Runner (Kubernetes executor), instalado pelo Argo
    └── Apps ........... esteira-api e esteira-web (Kustomize: base + overlays)
```

## Trilha (leia nesta ordem)

| Etapa | Página | O que eu vou lembrar ao ler |
|---|---|---|
| **00 · Ambiente** | [WSL, usuários Linux e ferramentas](00-ambiente/wsl-ubuntu-users-and-tooling.md) | Onde as coisas moram, root vs `sudo`, `kubectl` / `helm` / `k3d`. |
| **01 · Cluster** | [k3d, nós, contexts e namespaces](01-cluster/k3d-cluster-and-nodes.md) | Como o cluster nasceu, os 3 nós, voltar depois de reiniciar, erro x509. |
| **02 · GitOps** | [Instalação e acesso ao Argo CD](02-gitops-argocd/argocd-install-and-access.md) | Porta 8443, senha inicial, registrar o repo privado. |
| | [App of Apps, AppProjects e ApplicationSet](02-gitops-argocd/app-of-apps-and-appprojects.md) | A ordem 00-99, o "porteiro", herança do `global-apps`, como 200 apps nascem sozinhas. |
| **03 · Plataforma** | [Namespaces e Pod Security](03-plataforma/namespaces-and-pod-security.md) | `baseline` vs `restricted`, `enforce` / `warn` / `audit`. |
| | [NetworkPolicy](03-plataforma/network-policies.md) | Default deny, DNS, as duas pontas da conexão com o banco. |
| | [Kyverno](03-plataforma/kyverno-policies.md) | As 3 regras e por que hoje estão inativas. |
| | [RBAC](03-plataforma/rbac.md) | Identidade, permissão e vínculo. |
| | [Traefik, Ingress e TLS](03-plataforma/traefik-ingress-and-tls.md) | O "try-fake" (Traefik): como o HTTPS chega e por que o `.localhost` não abre. |
| **04 · Dados e segredos** | [Postgres como StatefulSet](04-dados-segredos/postgres-statefulset.md) | Por que não é `Deployment`, o disco `Delete`, o que há no banco. |
| | [Sealed Secrets e backup da chave](04-dados-segredos/sealed-secrets-and-key-backup.md) | A chave privada **não** é criptografada. Backup e restauração. |
| **05 · CI/CD** | [GitLab Runner no Kubernetes](05-ci-cd/gitlab-runner-on-kubernetes.md) | Gerente + Pods descartáveis, Helm, Multiple Sources, smoke test. |
| **06 · Aplicações** | [esteira-api e esteira-web (Kustomize)](06-aplicacoes/esteira-apps-kustomize-overlays.md) | Base vs overlay, por que estão `Degraded`. |
| **07 · Decisões** | [Decisões, convenções e pendências](07-decisoes/conventions-and-pendencies.md) | O que está fechado, o que está errado hoje e o que vem depois. |

## Como ler as páginas

Cada página segue o mesmo roteiro: **o que é**, **por que montei assim**, **como fiz** (poucos trechos e links para
o repo), **como validar** e **como desfazer**. Três marcações aparecem pelo caminho:

- **`> Correção:`** onde as minhas anotações originais estavam erradas ou imprecisas, com a fonte oficial.
- **`> PENDENTE:`** o que eu ainda não consegui registrar (log, print, comando exato) e não vou inventar.
- **`> Atenção:`** armadilhas e coisas que não são óbvias.

Onde eu não conferi algo na documentação oficial, a página diz isso. O estado do cluster foi conferido em
2026-12-20.

## Estado atual, em uma linha

Argo CD, plataforma, Postgres e runner estão `Synced` e `Healthy`. `esteira-api-qa` e `esteira-web-qa` estão
`Synced` mas `Degraded`, porque as imagens ainda não existem (esperado até o CI construí-las). A lista do que
precisa ser acertado antes está em [07-decisoes](07-decisoes/conventions-and-pendencies.md).
