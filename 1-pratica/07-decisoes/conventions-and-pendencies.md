# 07 · Decisões fechadas, convenções e pendências

> A página que eu abro quando esqueço **"por que fiz assim"** ou **"o que ainda falta"**. Tudo aqui aponta para os
> outros `.md`. Estado conferido no cluster e no repo em 2026-12-20.

## Decisões fechadas

| Decisão | Resumo | Onde está explicado |
|---|---|---|
| **Escala alvo** | ~200 aplicações. Isso guia todo o desenho abaixo. | [App of Apps](../02-gitops-argocd/app-of-apps-and-appprojects.md) |
| **Modelo do Argo CD** | `AppProject` + `ApplicationSet`. 1 `AppProject` para `platform`; 1 por domínio/time (ex.: `esteira`), todos herdando do `global-apps`. | idem |
| **NetworkPolicy** | Fica na `namespaceResourceBlacklist` do `global-apps`: as apps **não** criam regra de rede; quem gerencia é a plataforma. | [NetworkPolicy](../03-plataforma/network-policies.md) |
| **Um `ApplicationSet` só para as apps** | Varre `apps/*/*/overlays/*`; nova app ou ambiente = nova pasta. | [App of Apps](../02-gitops-argocd/app-of-apps-and-appprojects.md) |
| **`destinations` do `platform`** | **Lista explícita** de namespaces (mais `app-*`), com blacklist de `kube-*`. Não usei wildcard com negação. | idem |
| **Namespaces de app** | `app-<domínio>-<ambiente>` (ex.: `app-esteira-qa`). O ApplicationSet monta o nome a partir da pasta. | [Namespaces](../03-plataforma/namespaces-and-pod-security.md) |
| **Segredos** | Nunca em texto no Git. `SealedSecret` e backup diário da chave fora do repo. | [Sealed Secrets](../04-dados-segredos/sealed-secrets-and-key-backup.md) |
| **Versões fixas** | Argo CD `v3.6.6`, Sealed Secrets `v0.27.3`, chart do runner `0.96.0`. | cada `.md` |

## Convenções de nome

- **Idioma:** inglês e `kebab-case` para termos técnicos; português só para nomes de domínio (`esteira`).
- **Arquivos de manifesto:** 1 recurso no arquivo = `<kind>.yaml` (ex.: `deployment.yaml`, `service.yaml`). Vários
  recursos = `<kind>-<propósito>.yaml` (ex.: `clusterissuer-selfsigned.yaml`). Policies do Kyverno = verbo-alvo
  (ex.: `disallow-latest-tag.yaml`).
- **Arquivos do Argo:** numerados pela ordem lógica (00, 01, 10, 11, 20, 21...). O número não é exigência do Argo.

## Pendências conhecidas

Tudo abaixo eu **vi** (no repo ou no cluster) hoje e **não alterei**. Ordenei pelo que mais atrapalha o próximo
passo (subir `esteira-api` e `esteira-web`). "Fonte" diz como eu sei.

### Bloqueiam o deploy das apps

| # | O que está errado | Fonte | Detalhe |
|---|---|---|---|
| 1 | Imagens são placeholders (`api`, `web`): o CI ainda não as constrói. | Eventos `BackOff` | [06](../06-aplicacoes/esteira-apps-kustomize-overlays.md) |
| 2 | Falta o Secret `gitlab-registry` em `app-esteira-qa`. | `get secret` | idem |
| 3 | Falta o Secret `esteira-db` em `app-esteira-qa` (existe só em `esteira-qa`, o antigo). | `get secret` | [04](../04-dados-segredos/postgres-statefulset.md) |
| 4 | A policy do Postgres libera o namespace `esteira-qa`, e a API roda em `app-esteira-qa`. | manifesto | [03](../03-plataforma/network-policies.md) |
| 5 | Os Pods têm `app.kubernetes.io/name`, mas as NetworkPolicies e o Kyverno exigem `app`. | `--show-labels` | [03](../03-plataforma/network-policies.md) |

### Regras que não estão valendo

| # | O que está errado | Fonte | Detalhe |
|---|---|---|---|
| 6 | As 3 `ValidatingPolicy` testam `startsWith('esteira-')`, mas os namespaces são `app-esteira-*`: **inativas** para as apps. Prova: Pods sem a label `app` foram aceitos. | manifesto + cluster | [03](../03-plataforma/kyverno-policies.md) |
| 7 | `default-deny-all` e `allow-dns-egress` só existem em `data`. `app-esteira-qa` está **sem default deny**. | `get netpol -A` | [03](../03-plataforma/network-policies.md) |
| 8 | `cert-manager`, `kyverno` e `gitlab-runner` sem labels de Pod Security. | `get ns --show-labels` | [03](../03-plataforma/namespaces-and-pod-security.md) |

> Atenção na ordem: o item **6** e o item **5** andam juntos. Se eu corrigir o prefixo do Kyverno antes de
> colocar a label `app` nos Pods, a `require-app-label` **bloqueia** o deploy.

### Sobras e lacunas de GitOps

| # | O que está errado | Fonte | Detalhe |
|---|---|---|---|
| 9 | Namespaces antigos `esteira-qa` e `esteira-hml` ainda existem, com ServiceAccounts, RoleBindings, NetworkPolicies e o Secret `esteira-db`. | `get ns` | [01](../01-cluster/k3d-cluster-and-nodes.md) |
| 10 | O RBAC (`sa-esteira-deployer` e o RoleBinding) está só nos namespaces antigos; nos novos ninguém tem a permissão. | `auth can-i` | [03](../03-plataforma/rbac.md) |
| 11 | `kubectl kustomize bootstrap` **dá erro** (patch do `argocd-cm` não acha o alvo). Hipótese: o `namespace: argocd` no patch. | execução | [02](../02-gitops-argocd/argocd-install-and-access.md) |
| 12 | O Secret de acesso ao repo (`repo-deploy-gitlab`) foi criado na mão, fora do Git. | `get secret` | idem |
| 13 | cert-manager, Kyverno e o Sealed Secrets controller foram instalados na mão e **não estão no Git**; cert-manager usou `latest`. | cluster | [03](../03-plataforma/traefik-ingress-and-tls.md) |
| 14 | O banco só tem `postgres` e `esteira_db`/`public`. O desenho com roles `owner`/`app` e schema próprio **não existe**; a API usaria o superusuário. | `psql` | [04](../04-dados-segredos/postgres-statefulset.md) |
| 15 | Dois arquivos com número `13` (`13-gitlab-runner.yaml` e `13-apps.yaml`). | repo | [02](../02-gitops-argocd/app-of-apps-and-appprojects.md) |
| 16 | Fim de linha: o repo no WSL aparece com 2 arquivos "modificados" (`13-gitlab-runner.yaml`, `values.yaml`) que só diferem em CRLF/LF. | `git diff` | (arquivos salvos com fim de linha do Windows) |

### Operacional e estudo

| # | O que falta | Detalhe |
|---|---|---|
| 17 | Apagar a branch `test/runner-smoke` no GitLab. | [05](../05-ci-cd/gitlab-runner-on-kubernetes.md) |
| 18 | Remover os containers parados de testes antigos no Docker Desktop (`bold_sutherland` e `elastic_cohen`). | [00](../00-ambiente/wsl-ubuntu-users-and-tooling.md) |
| 19 | **Testar a restauração** do backup do Sealed Secrets (nunca foi feito). | [04](../04-dados-segredos/sealed-secrets-and-key-backup.md) |
| 20 | Trocar a senha inicial do Argo e apagar o `argocd-initial-admin-secret` (não conferi se já foi). | [02](../02-gitops-argocd/argocd-install-and-access.md) |
| 21 | Prints: Argo (apps, projetos, `Degraded`), runner e job verde. Log do erro x509 do kubelet. | cada `.md` |
| 22 | O `platform/data/postgres/sealedsecret.yaml` aparecia esmaecido no VS Code. Conferi: ele está **rastreado** pelo Git e **não** é ignorado (`git check-ignore` não retornou nada), então a causa **não é** o `.gitignore`. Não achei a causa. Um ponto relacionado: o `.vscode/settings.json` do repo ainda aponta para caminhos antigos (`infra/...`). | [04](../04-dados-segredos/sealed-secrets-and-key-backup.md) |

## Decisões em aberto

1. **Expor 80/443 do PC no cluster?** Hoje o Traefik só é alcançável por `port-forward`. Para abrir
   `https://esteira-qa.localhost` direto no navegador seria preciso recriar o cluster com `-p`
   ([doc do k3d](https://k3d.io/stable/usage/exposing_services/)). Muda a arquitetura; só faço se eu decidir.
2. **Roles `owner` e `app` no Postgres.** Retomar o desenho do menor privilégio no banco.
3. **Qual será o caminho oficial de instalação das ferramentas** (cert-manager, Kyverno, Sealed Secrets):
   continuar manual ou virar `Application` no Argo (com versão fixa).
4. **Observabilidade** (depois que tudo estiver de pé): Prometheus e Grafana primeiro, puxando métricas do cluster
   e do Argo CD; depois Loki e OpenTelemetry na aplicação. Hoje a stack local de observabilidade roda **fora**
   do cluster, no Docker Compose.

## Próximos passos (na ordem)

1. Versão mínima funcional de `esteira-api` e `esteira-web` na `main`, com o template de CI/CD e a tag
   `k8s-linux`, e acompanhar o deploy no Argo até saírem de `Degraded`. Antes, resolver os itens **1 a 5**.
2. Validar cada etapa na prática (testes por camada) e fechar as pendências **6 a 8**.
3. Observabilidade.
