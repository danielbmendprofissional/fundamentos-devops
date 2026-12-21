# 07 · Decisões, convenções e pendências

> A página que abro quando esqueço **"por que fiz assim"** ou **"o que ainda falta"**. Tudo aqui aponta para os outros
> `.md`.

## Decisões fechadas

| Decisão | Resumo | Onde |
|---|---|---|
| **Escala alvo** | ~200 aplicações. Guia todo o desenho abaixo. | [App of Apps](../02-gitops-argocd/app-of-apps-and-appprojects.md) |
| **Modelo do Argo CD** | `AppProject` + `ApplicationSet`. 1 `AppProject` para `platform`; 1 por domínio/time (ex.: `esteira`), todos herdando do `global-apps`. | idem |
| **NetworkPolicy** | Fica na `namespaceResourceBlacklist` do `global-apps`: as apps não criam regra de rede; a plataforma gerencia. | [NetworkPolicy](../03-plataforma/network-policies.md) |
| **Um `ApplicationSet` para as apps** | Varre `apps/*/*/overlays/*`; app ou ambiente novo = pasta nova. | [App of Apps](../02-gitops-argocd/app-of-apps-and-appprojects.md) |
| **`destinations` do `platform`** | Lista explícita de namespaces (mais `app-*`), com blacklist de `kube-*`. Sem wildcard com negação. | idem |
| **Namespaces de app** | `app-<domínio>-<ambiente>` (ex.: `app-esteira-qa`). | [Namespaces](../03-plataforma/namespaces-and-pod-security.md) |
| **Segredos** | Nunca em texto no Git. `SealedSecret` e backup diário da chave fora do repo. | [Sealed Secrets](../04-dados-segredos/sealed-secrets-and-key-backup.md) |
| **Versões fixas** | Argo CD `v3.6.6`, Sealed Secrets `v0.27.3`, chart do runner `0.96.0`. | cada página |

## Convenções de nome

- **Idioma:** inglês e `kebab-case` para termos técnicos; português só para nomes de domínio (`esteira`).
- **Arquivos de manifesto:** 1 recurso = `<kind>.yaml` (ex.: `deployment.yaml`). Vários recursos =
  `<kind>-<propósito>.yaml` (ex.: `clusterissuer-selfsigned.yaml`). Policies do Kyverno = verbo-alvo
  (ex.: `disallow-latest-tag.yaml`).
- **Arquivos do Argo:** numerados pela ordem lógica (00, 01, 10, 11, 20, 21...). O número não é exigência do Argo.

## Pendências

### Para as apps subirem

1. Imagens são placeholders (`api`, `web`): o CI ainda não as constrói. ([06](../06-aplicacoes/esteira-apps-kustomize-overlays.md))
2. Criar o Secret `gitlab-registry` em `app-esteira-qa`.
3. Criar o Secret `esteira-db` em `app-esteira-qa` (hoje só existe em `esteira-qa`, o antigo). ([04](../04-dados-segredos/postgres-statefulset.md))
4. A NetworkPolicy do Postgres libera o namespace `esteira-qa`; a API roda em `app-esteira-qa`. ([03](../03-plataforma/network-policies.md))
5. Os Pods têm `app.kubernetes.io/name`, mas as NetworkPolicies e o Kyverno exigem `app`.

### Regras que ainda não valem

6. As 3 `ValidatingPolicy` do Kyverno testam `startsWith('esteira-')`, mas os namespaces são `app-esteira-*`: ficam
   inativas para as apps. **Ordem:** primeiro adiciono a label `app` nos Pods (item 5), depois corrijo o prefixo; senão
   a `require-app-label` bloqueia o deploy. ([03](../03-plataforma/kyverno-policies.md))
7. `default-deny-all` e `allow-dns-egress` só existem em `data`; `app-esteira-qa` está sem default deny.
8. `cert-manager`, `kyverno` e `gitlab-runner` estão sem labels de Pod Security. ([03](../03-plataforma/namespaces-and-pod-security.md))

### GitOps

9. Apagar os namespaces antigos `esteira-qa` e `esteira-hml` (com ServiceAccounts, RoleBindings, NetworkPolicies e o
   Secret `esteira-db`). ([01](../01-cluster/k3d-cluster-and-nodes.md))
10. Criar `sa-esteira-deployer` e o RoleBinding nos namespaces novos. ([03](../03-plataforma/rbac.md))
11. `kubectl kustomize bootstrap` dá erro: o patch do `argocd-cm` não acha o alvo (suspeita: o `namespace: argocd` no
    patch). ([02](../02-gitops-argocd/argocd-install-and-access.md))
12. O Secret `repo-deploy-gitlab` foi criado à mão, fora do Git.
13. cert-manager, Kyverno e Sealed Secrets controller foram instalados à mão e não estão no Git; o cert-manager usou
    `latest`. ([03](../03-plataforma/traefik-ingress-and-tls.md))
14. Implementar no Postgres o desenho com roles `owner`/`app` e schema `esteira`; hoje a API usaria o superusuário.
    ([04](../04-dados-segredos/postgres-statefulset.md))
15. Dois arquivos com o número `13` (`13-gitlab-runner.yaml` e `13-apps.yaml`).
16. Fim de linha: `13-gitlab-runner.yaml` e `values.yaml` aparecem "modificados" no WSL só por CRLF/LF.

### Operacional

17. **Testar a restauração** do backup do Sealed Secrets (nunca foi feito). ([04](../04-dados-segredos/sealed-secrets-and-key-backup.md))
18. Trocar a senha inicial do Argo e apagar o `argocd-initial-admin-secret`. ([02](../02-gitops-argocd/argocd-install-and-access.md))
19. Renomear `img/resourcers.png` para `img/resources.png`.
20. O `.vscode/settings.json` do repo ainda aponta para caminhos antigos (`infra/...`).

## Decisões em aberto

1. **Expor 80/443 do PC no cluster?** Hoje o Traefik só é alcançável por `port-forward`. Abrir
   `https://esteira-qa.localhost` direto no navegador exige recriar o cluster com `-p`
   ([doc do k3d](https://k3d.io/stable/usage/exposing_services/)).
2. **Roles `owner` e `app` no Postgres:** retomar o desenho de menor privilégio.
3. **Instalação das ferramentas** (cert-manager, Kyverno, Sealed Secrets): continuar manual ou virar `Application` no
   Argo, com versão fixa.
4. **Observabilidade:** Prometheus e Grafana primeiro (cluster e Argo CD); depois Loki e OpenTelemetry na aplicação.
   Hoje a stack local roda fora do cluster, no Docker Compose.

## Próximos passos

1. Versão mínima funcional de `esteira-api` e `esteira-web` na `main`, com o template de CI/CD e a tag `k8s-linux`,
   acompanhando no Argo até saírem de `Degraded`. Antes, resolver os itens 1 a 5.
2. Validar cada etapa na prática (testes por camada) e fechar os itens 6 a 8.
3. Observabilidade.
