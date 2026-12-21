# 03 · Plataforma: RBAC

> Controle de acesso à API do Kubernetes. Uso para a esteira de deploy ter só o poder de que precisa. Teoria:
> [Segurança básica](../../0-conteudo/kubernetes/kubernetes-seguranca-basica.md).

## O que é

O RBAC (Role-Based Access Control) tem **3 peças**, e eu sempre esqueço qual é qual:

| Peça | O que é | No meu caso |
|---|---|---|
| **Identidade** | Quem faz a ação: o `ServiceAccount` (um "usuário robô") | `sa-esteira-deployer` |
| **Permissão** | Quais **verbos** em quais **recursos** | `ClusterRole platform-app-deployer` |
| **Vínculo** | Amarra identidade e permissão | `RoleBinding bind-esteira-deployer` |

- `Role` vale só **em um namespace**. `ClusterRole` é um conjunto de regras que pode valer em qualquer namespace.
- Um `RoleBinding` que aponta para um `ClusterRole` aplica aquelas regras **só no namespace do binding**. Um
  `ClusterRoleBinding` aplica no cluster inteiro.
- Cada binding aplica **todas** as regras da role ao ServiceAccount.

Doc: [Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/).

## A permissão

[`platform/rbac/clusterrole-app-deployer.yaml`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/blob/main/platform/rbac/clusterrole-app-deployer.yaml)
define o `ClusterRole platform-app-deployer`:

| apiGroup | Recursos | Verbos |
|---|---|---|
| (core) | `configmaps`, `services`, `pods`, `pods/log` | get, list, watch, create, update, patch, delete |
| `apps` | `deployments`, `replicasets` | get, list, watch, create, update, patch, delete |
| `networking.k8s.io` | `ingresses` | get, list, watch, create, update, patch, delete |
| `autoscaling` | `horizontalpodautoscalers` | get, list, watch, create, update, patch, delete |

O que ficou de fora é bloqueado: não tem `secrets`, nem `namespaces`, nem `networkpolicies`.

## Teste

O `kubectl auth can-i ... --as=` pergunta à API "este usuário poderia?" sem executar nada:

```bash
kubectl auth can-i create deployments --namespace esteira-qa \
  --as=system:serviceaccount:esteira-qa:sa-esteira-deployer
```

| Pergunta (como `sa-esteira-deployer`) | Resposta |
|---|---|
| criar `deployments` em `esteira-qa` | **yes** |
| ler `secrets` em `esteira-qa` | **no** |
| apagar `pods` em `data` | **no** |
| criar `deployments` em `app-esteira-qa` | **no** |

## Estado

O `ClusterRole` está no Git e o Argo o aplica. O `ServiceAccount` `sa-esteira-deployer` e o `RoleBinding`
`bind-esteira-deployer` que existem hoje estão nos namespaces **antigos** `esteira-qa` e `esteira-hml`. Nos namespaces
novos (`app-esteira-*`) ainda não existe identidade nem vínculo. Isso está nas pendências de
[07-decisoes](../07-decisoes/conventions-and-pendencies.md).

## Validar

```bash
kubectl get clusterrole platform-app-deployer
kubectl get sa,rolebinding -A | grep -E 'esteira|deployer'
```

## Desfazer

Apagar o `RoleBinding` tira a permissão do ServiceAccount na hora, sem apagar o ServiceAccount nem o `ClusterRole`. O
`ClusterRole` está no Git; para removê-lo de vez, tiro o arquivo de lá (a Application `platform` tem `prune` desligado,
então o Argo não o apaga do cluster sozinho).
