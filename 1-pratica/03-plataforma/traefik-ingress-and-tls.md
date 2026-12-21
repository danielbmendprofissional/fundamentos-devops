# 03 · Plataforma: Traefik, Ingress e TLS

> Como o tráfego de fora chega nas aplicações e de onde vem o HTTPS. Teoria: [Ingress](../../0-conteudo/kubernetes/kubernetes-ingress.md)
> e [Service](../../0-conteudo/kubernetes/kubernetes-service.md).

## O que é

- **Traefik**: o "porteiro" na entrada do cluster. Lê os objetos `Ingress` e manda cada pedido HTTP/HTTPS para o
  `Service` certo. Vem **instalado por padrão** no k3s ([doc do k3s](https://docs.k3s.io/networking/networking-services)).
- **Ingress**: a regra "pedido para o domínio X vai para o Service Y".
- **cert-manager**: cria e renova certificados TLS sozinho. Precisa de um **emissor** (`ClusterIssuer`).
- **`ClusterIssuer selfsigned-issuer`**: o emissor autoassinado, bom para estudo local (o navegador não confia nele; em
  produção seria algo como Let's Encrypt).

HTTPS criptografa o tráfego (tokens, cookies, headers) entre quem chama e o Traefik. O certificado fica num Secret
(`web-tls`, `api-tls`) que o Traefik lê para abrir a conexão segura.

## O caminho de um pedido

```text
https://esteira-qa.localhost
        │ (443)
        ▼
Traefik (kube-system)  ── lê os Ingress ── decifra o HTTPS com o Secret web-tls
        │
        ▼
Service web:80  ──►  Pod web :8080   (namespace app-esteira-qa)

cert-manager (em paralelo): ClusterIssuer selfsigned-issuer ──► gera e renova web-tls e api-tls
```

1. O Traefik recebe o tráfego e abre o HTTPS.
2. Descobre qual `Ingress` bate com o domínio.
3. Entrega ao `Service`, que repassa a um dos Pods.

## Como está montado

O emissor, em
[`platform/cert-manager/`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/blob/main/platform/cert-manager/clusterissuer-selfsigned.yaml):

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: selfsigned-issuer
spec:
  selfSigned: {}
```

Cada app pede o certificado com uma **anotação** no Ingress do overlay (exemplo do
[`web`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/blob/main/apps/esteira/web/overlays/qa/ingress.yaml)):

```yaml
metadata:
  annotations:
    cert-manager.io/cluster-issuer: selfsigned-issuer
spec:
  ingressClassName: traefik
  tls:
    - hosts: [esteira-qa.localhost]
      secretName: web-tls
```

O cert-manager vê a anotação, pede o certificado ao emissor e grava no Secret `web-tls`. Doc do emissor:
[SelfSigned](https://cert-manager.io/docs/configuration/selfsigned/).

O cert-manager em si foi instalado com `kubectl apply` do manifesto oficial (hoje `v1.21.3`):

```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/latest/download/cert-manager.yaml
```

O **emissor** está no Git (gerenciado pelo Argo, projeto `platform`); a **instalação** do cert-manager não.

## Estado

```text
certificate/api-tls   READY True   (app-esteira-qa)
certificate/web-tls   READY True   (app-esteira-qa)
clusterissuer/selfsigned-issuer   READY True

service/traefik  LoadBalancer  80:31492/TCP, 443:31855/TCP  (EXTERNAL-IP = IPs dos 3 nós)
```

O certificado servido para `esteira-qa.localhost` vale de 2026-12-19 a 2027-03-19.

## A entrada: nenhuma porta 80/443 chega no PC

O Traefik escuta nas portas 80 e 443 **dentro** da rede do Docker, mas o `k3d-esteira-nao-prod-serverlb` só publica a
API (6443). Por isso abrir `https://esteira-qa.localhost` direto no navegador não funciona.

Para testar o caminho, uso um `port-forward` ao Service do Traefik:

```bash
kubectl -n kube-system port-forward svc/traefik 8444:443
# em outro terminal:
curl -sk --resolve esteira-qa.localhost:8444:127.0.0.1 https://esteira-qa.localhost:8444/
```

| Pedido | Resposta |
|---|---|
| `esteira-qa.localhost` | HTTP **503** (o Ingress existe, mas o Service ainda não tem Pod pronto) |
| `api-esteira-qa.localhost` | HTTP **503** |
| `foo.localhost` (sem Ingress) | HTTP **404** |

Isso mostra que o roteamento por host funciona. Para abrir direto no navegador, seria preciso recriar o cluster
publicando as portas (`-p`), como na [doc do k3d](https://k3d.io/stable/usage/exposing_services/). É uma decisão em
aberto ([07-decisoes](../07-decisoes/conventions-and-pendencies.md)).

## Validar

```bash
kubectl -n cert-manager get pods
kubectl get clusterissuer
kubectl -n app-esteira-qa get certificate,ingress
kubectl -n kube-system get pods,svc | grep -i traefik
```

## Desfazer

Apagar o `ClusterIssuer` impede novas emissões. Para remover o cert-manager inteiro, segue a doc de desinstalação dele.
