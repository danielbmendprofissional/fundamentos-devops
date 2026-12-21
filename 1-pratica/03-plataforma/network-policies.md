# 03 · Plataforma: NetworkPolicy

> Por padrão, no Kubernetes todo Pod fala com todo Pod. NetworkPolicy fecha isso. Teoria:
> [Segurança básica](../../0-conteudo/kubernetes/kubernetes-seguranca-basica.md).

## O que é

Toda comunicação depende de 4 coisas: **IP** (o endereço), **porta** (o "apartamento" dentro do IP), **DNS** (o nome que
aponta para o IP) e **regras de rede** (quem pode entrar e sair).

Uma `NetworkPolicy` escolhe Pods (`podSelector`) e diz o que **pode entrar** (`Ingress`) e o que **pode sair**
(`Egress`). Regra de ouro: assim que um Pod é selecionado por uma policy de um tipo, **tudo o que não estiver liberado
fica bloqueado** naquele sentido.

A NetworkPolicy é só um objeto de configuração: quem a **aplica** é o plugin de rede do cluster. A doc diz: "Network
policies are implemented by the network plugin"
([Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)). O k3s traz um
controller de NetworkPolicy padrão, que pode ser desligado com `--disable-network-policy`
([doc do `k3s server`](https://docs.k3s.io/cli/server)).

## As regras

Em [`platform/network-policies/`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/tree/main/platform/network-policies):

| Arquivo | O que faz |
|---|---|
| `default-deny-all.yaml` | Seleciona **todos** os Pods e lista `Ingress` e `Egress` sem liberar nada: nega tudo. |
| `allow-dns-egress.yaml` | Libera a **saída** de todos os Pods para o `kube-system` nas portas 53 (UDP e TCP), onde está o CoreDNS. Sem isso nenhum nome resolve. |
| `apps/esteira/qa/allow-api-to-pg-nao-prod.yaml` | Libera a **saída** do Pod `app: esteira-api` (em `app-esteira-qa`) para o Postgres na 5432. |
| `platform/data/postgres/networkpolicy.yaml` | Libera a **entrada** no Postgres (`app: pg-nao-prod`), só vinda da API, na 5432. |

O que vale lembrar: para a API falar com o banco, **as duas pontas precisam liberar**. O Postgres libera a entrada e a
API precisa liberar a saída. Se só um lado liberar, a conexão não passa.

Os dois arquivos "base" (`default-deny-all` e `allow-dns-egress`) **não têm namespace fixo** de propósito, para serem
reaproveitados.

## Quem aplica

Duas Applications do Argo ([App of Apps](../02-gitops-argocd/app-of-apps-and-appprojects.md)):

- `platform-network-policies` aplica `platform/network-policies/`.
- `platform` aplica `platform/data/postgres/`, que inclui a `networkpolicy.yaml` do banco.

O `global-apps` **proíbe** as aplicações de criarem `NetworkPolicy` (está na `namespaceResourceBlacklist`): rede é
responsabilidade da plataforma.

## No cluster

```text
NAMESPACE        NAME                        POD-SELECTOR
app-esteira-qa   allow-api-to-pg-nao-prod    app=esteira-api
data             allow-dns-egress            <none>
data             default-deny-all            <none>
data             pg-nao-prod-ingress         app=pg-nao-prod
esteira-qa       allow-api-to-pg-nao-prod    app=esteira-api      (nome antigo)
esteira-qa       allow-dns-egress            <none>               (nome antigo)
esteira-qa       default-deny-all            <none>               (nome antigo)
```

Os pontos que ainda preciso acertar nessas regras estão em
[07-decisoes](../07-decisoes/conventions-and-pendencies.md).

## Validar

```bash
kubectl get netpol -A
kubectl -n data describe netpol pg-nao-prod-ingress
```

O teste real, quando a API subir: abrir uma conexão do Pod da API para `pg-nao-prod.data.svc.cluster.local:5432` e ver
passar; depois tentar de outro namespace e ver **bloquear**.

## Desfazer

Apagar a policy no Git (não no cluster, senão o Argo recria) libera a comunicação de novo. Remover só o
`default-deny-all` abre o namespace inteiro.
