# 03 · Plataforma: NetworkPolicy (quem pode falar com quem)

> Por padrão, no Kubernetes todo Pod fala com todo Pod. NetworkPolicy fecha isso. Aqui estão as regras que
> escrevi, o que realmente está aplicado no cluster e, com honestidade, onde elas ainda não batem.
> Teoria: [Segurança básica](../../0-conteudo/kubernetes/kubernetes-seguranca-basica.md).

## O que é (e uma correção)

Toda comunicação depende de 4 coisas: **IP** (o endereço), **porta** (o "apartamento" dentro do IP), **DNS** (o
nome que aponta para o IP) e **regras de rede** (quem pode entrar e sair).

Uma `NetworkPolicy` escolhe Pods (`podSelector`) e diz o que **pode entrar** (`Ingress`) e o que **pode sair**
(`Egress`). Regra de ouro: assim que um Pod é selecionado por uma policy de um tipo, **tudo o que não estiver
liberado fica bloqueado** naquele sentido.

> **Correção:** no rascunho eu escrevi que firewall são "regras no kernel do SO". Isso vale para um firewall
> comum, mas a NetworkPolicy do Kubernetes é só um **objeto de configuração**: quem a **impõe** é o plugin de rede
> do cluster. A doc diz: "Network policies are implemented by the network plugin"
> ([Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)). No k3s existe
> um controller de NetworkPolicy padrão, que pode ser desligado com `--disable-network-policy`
> ([doc do `k3s server`](https://docs.k3s.io/cli/server)). Eu **não** testei o bloqueio na prática (ver
> "Como validar").

## As regras que escrevi

Tudo em [`platform/network-policies/`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/tree/main/platform/network-policies):

| Arquivo | O que faz |
|---|---|
| `default-deny-all.yaml` | Seleciona **todos** os Pods e lista `Ingress` e `Egress` sem liberar nada: negar tudo. |
| `allow-dns-egress.yaml` | Libera a **saída** de todos os Pods para o `kube-system` nas portas 53 (UDP e TCP). É o CoreDNS. Sem isso nenhum nome (`pg-nao-prod.data.svc...`) resolve. |
| `apps/esteira/qa/allow-api-to-pg-nao-prod.yaml` | Libera a **saída** do Pod `app: esteira-api` (no `app-esteira-qa`) para o Postgres na 5432. |
| `data/postgres/networkpolicy.yaml` | Libera a **entrada** no Postgres (`app: pg-nao-prod`) só vinda da API, na 5432. |

O ponto que me confundiu e vale lembrar: para a API falar com o banco, **as duas pontas precisam liberar**. O
Postgres libera a entrada; a API precisa liberar a saída. Se só um lado liberar, a conexão não passa.

Os dois arquivos "base" (`default-deny-all` e `allow-dns-egress`) **não têm namespace fixo** de propósito, para
serem reaproveitados.

## Quem aplica

Duas Applications do Argo (ver [App of Apps](../02-gitops-argocd/app-of-apps-and-appprojects.md)):

- `platform-network-policies` aplica `platform/network-policies/` (as regras acima, menos a do Postgres).
- `platform` aplica `platform/data/postgres/` (inclui a `networkpolicy.yaml` do banco).

E o `global-apps` **proíbe** as aplicações de criarem `NetworkPolicy` (está na `namespaceResourceBlacklist`).
Rede é responsabilidade da plataforma.

## O que está de fato no cluster

```text
NAMESPACE        NAME                        POD-SELECTOR
app-esteira-qa   allow-api-to-pg-nao-prod    app=esteira-api
data             allow-dns-egress            <none>
data             default-deny-all            <none>
data             pg-nao-prod-ingress         app=pg-nao-prod
esteira-qa       allow-api-to-pg-nao-prod    app=esteira-api      (sobra antiga)
esteira-qa       allow-dns-egress            <none>               (sobra antiga)
esteira-qa       default-deny-all            <none>               (sobra antiga)
```

## Onde as regras ainda não batem (pendências)

Tudo abaixo eu concluí **lendo os manifestos e o `kubectl get`**, não vendo o bloqueio acontecer. A API ainda
não sobe, então não existe tráfego real para testar.

1. **`default-deny-all` e `allow-dns-egress` só existem em `data`.** Como os arquivos não têm namespace, eles
   caem no namespace de destino da Application (`data`). O namespace `app-esteira-qa` **não tem default deny**,
   então hoje ele está aberto. Minha inferência da causa; confirmar na doc do Argo antes de afirmar.
2. **A policy do Postgres libera a origem errada.** Ela aceita tráfego do namespace `esteira-qa` (nome antigo),
   mas a API roda em `app-esteira-qa`. Quando a API subir, a entrada no banco **seria bloqueada**.
3. **Os Pods não têm o label `app`.** As policies selecionam `app: esteira-api` e `app: pg-nao-prod`, mas os
   Pods da API e do web só têm `app.kubernetes.io/name: api` e `app.kubernetes.io/name: web`
   (conferi com `--show-labels`). Para a API, o `podSelector: app=esteira-api` **não casa com nenhum Pod**.

Decisões e ordem de correção estão em [07-decisoes](../07-decisoes/conventions-and-pendencies.md). Não alterei o
repo; só estou registrando.

## Como validar

```bash
kubectl get netpol -A
kubectl -n data describe netpol pg-nao-prod-ingress
```

Quando a API subir, o teste real é abrir uma conexão do Pod da API para `pg-nao-prod.data.svc.cluster.local:5432`
e ver se passa; e depois tentar de outro namespace e ver se **bloqueia**. [PENDENTE: rodar e colar a saída].

## Como desfazer

Apagar a policy (no Git, não no cluster, para o Argo não recriar) libera a comunicação de novo. Remover só o
`default-deny-all` abre o namespace inteiro.
