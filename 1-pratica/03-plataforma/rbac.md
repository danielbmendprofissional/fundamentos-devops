# 03 · Plataforma: RBAC (quem pode fazer o quê)

> Controle de acesso à API do Kubernetes. Uso para a esteira de deploy ter só o poder de que precisa. Teoria:
> [Segurança básica](../../0-conteudo/kubernetes/kubernetes-seguranca-basica.md).

## O que é

No Kubernetes o RBAC (Role-Based Access Control) tem **3 peças**, e eu sempre esqueço qual é qual:

| Peça | O que é | No meu caso |
|---|---|---|
| **Identidade** | Quem faz a ação: o `ServiceAccount` (um "usuário robô") | `sa-esteira-deployer` |
| **Permissão** | Quais **verbos** em quais **recursos** | `ClusterRole platform-app-deployer` |
| **Vínculo** | Amarra identidade + permissão | `RoleBinding bind-esteira-deployer` |

Detalhes que valem lembrar:

- `Role` vale só **em um namespace**. `ClusterRole` é um conjunto de regras que pode valer em qualquer namespace.
- Um `RoleBinding` que aponta para um `ClusterRole` aplica aquelas regras **só no namespace do binding**. Um
  `ClusterRoleBinding` aplica no cluster inteiro.
- Cada binding aplica **todas** as regras da role no ServiceAccount.

Doc: [Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/).

## A permissão (está no Git)

[`platform/rbac/clusterrole-app-deployer.yaml`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/blob/main/platform/rbac/clusterrole-app-deployer.yaml)
define o `ClusterRole platform-app-deployer`:

| apiGroup | Recursos | Verbos |
|---|---|---|
| (core) | `configmaps`, `services`, `pods`, `pods/log` | get, list, watch, create, update, patch, delete |
| `apps` | `deployments`, `replicasets` | get, list, watch, create, update, patch, delete |
| `networking.k8s.io` | `ingresses` | get, list, watch, create, update, patch, delete |
| `autoscaling` | `horizontalpodautoscalers` | get, list, watch, create, update, patch, delete |

O que **ficou de fora** é bloqueado: não tem `secrets`, nem `namespaces`, nem `networkpolicies`.

## Como testei

O `kubectl auth can-i ... --as=` pergunta à API "este usuário poderia?" sem executar nada. Rodei contra o
`sa-esteira-deployer` (resultados reais):

| Pergunta | Resposta |
|---|---|
| criar `deployments` em `esteira-qa` | **yes** |
| ler `secrets` em `esteira-qa` | **no** |
| apagar `pods` em `data` | **no** |
| criar `deployments` em `app-esteira-qa` | **no** |

As três primeiras são o comportamento desejado. A última é a consequência de uma pendência, explicada abaixo.

```bash
kubectl auth can-i create deployments --namespace esteira-qa \
  --as=system:serviceaccount:esteira-qa:sa-esteira-deployer
```

## O estado real e a pendência

O `ClusterRole` está no Git e o Argo o aplica. Mas o **ServiceAccount** `sa-esteira-deployer` e o **RoleBinding**
`bind-esteira-deployer` que existem hoje estão nos namespaces **antigos** `esteira-qa` e `esteira-hml` (as
"sobras" da fase manual). Os arquivos que os criavam (`apps/esteira/_namespace-config/`, que o rascunho
citava) **não existem mais no repo**.

Consequência: em `app-esteira-qa` e `app-esteira-hml` **ninguém tem essa permissão**. Antes de a esteira de
deploy usar o cluster, preciso recriar a identidade e o vínculo nos namespaces novos (e depois apagar os
antigos). Registrado em [07-decisoes](../07-decisoes/conventions-and-pendencies.md); não mudei nada.

## Como validar

```bash
kubectl get clusterrole platform-app-deployer
kubectl get sa,rolebinding -A | grep -E 'esteira|deployer'
```

## Como desfazer

Apagar o `RoleBinding` tira a permissão do ServiceAccount na hora, sem apagar o ServiceAccount nem o
`ClusterRole`. O `ClusterRole` está no Git; para removê-lo de vez, tire o arquivo de lá (o Argo, com `prune`
desligado na Application `platform`, **não** o apaga sozinho do cluster).
