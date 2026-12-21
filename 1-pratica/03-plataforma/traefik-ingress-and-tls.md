# 03 · Plataforma: Traefik, Ingress e TLS (cert-manager)

> Como o tráfego de fora chega nas aplicações e de onde vem o HTTPS. É aqui que fica o "try-fake" que eu tinha
> esquecido: o nome certo é **Traefik**. Teoria em [Ingress](../../0-conteudo/kubernetes/kubernetes-ingress.md) e
> [Service](../../0-conteudo/kubernetes/kubernetes-service.md).

## O que é

- **Traefik**: o "porteiro" na entrada do cluster. Ele lê os objetos `Ingress` e manda cada pedido HTTP/HTTPS
  para o `Service` certo. Vem **instalado por padrão** no k3s
  ([doc do k3s](https://docs.k3s.io/networking/networking-services)); eu não instalei nada.
- **Ingress**: a regra "pedido para o domínio X vai para o Service Y".
- **cert-manager**: cria e renova certificados TLS sozinho. Ele precisa de um **emissor** (`ClusterIssuer`).
- **`ClusterIssuer selfsigned-issuer`**: o meu emissor autoassinado, bom para estudo local (o navegador não
  confia nele; para produção seria algo como Let's Encrypt).

## Por que o TLS

HTTPS criptografa o tráfego (tokens, cookies, headers) entre quem chama e o Traefik. O certificado fica num
Secret do Kubernetes (`web-tls`, `api-tls`) e o Traefik lê esse Secret para abrir a conexão segura.

## O caminho de um pedido

```text
https://esteira-qa.localhost
        │ (443)
        ▼
Traefik (kube-system)  ── lê os Ingress ── decifra o HTTPS com o Secret web-tls
        │
        ▼
Service web:80  ──►  Pod web :8080   (namespace app-esteira-qa)

cert-manager (em paralelo): ClusterIssuer selfsigned-issuer ──► gera/renova web-tls e api-tls
```

1. O Traefik recebe o tráfego e abre o HTTPS.
2. Descobre qual `Ingress` bate com o domínio.
3. Entrega ao `Service`, que repassa a um dos Pods.

## Como está montado no repo

O emissor (um arquivo, em
[`platform/cert-manager/`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/blob/main/platform/cert-manager/clusterissuer-selfsigned.yaml)):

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

O cert-manager vê a anotação, pede o certificado ao emissor e grava no Secret `web-tls`. Documentação do
emissor: [SelfSigned](https://cert-manager.io/docs/configuration/selfsigned/).

## Como está agora (cluster real)

```text
certificate/api-tls   READY True   (app-esteira-qa)
certificate/web-tls   READY True   (app-esteira-qa)
clusterissuer/selfsigned-issuer   READY True

service/traefik  LoadBalancer  80:31492/TCP, 443:31855/TCP  (EXTERNAL-IP = IPs dos 3 nós)
```

Ou seja: o certificado **é emitido**, o Traefik está rodando e o Ingress existe. O cert-manager que está
rodando é a `v1.21.3`.

O certificado servido para `esteira-qa.localhost` é válido de 2026-12-19 a 2027-03-19.

## O "buraco" na entrada: nenhuma porta 80/443 chega no meu PC

O Traefik escuta nas portas 80 e 443 **dentro** da rede do Docker. Mas o `k3d-esteira-nao-prod-serverlb` só
publica a API (6443). Por isso abrir `https://esteira-qa.localhost` no navegador **nunca funcionou**, e não é
por causa do código das apps.

Para testar o caminho mesmo assim, uso um `port-forward` direto ao Service do Traefik. Eu testei de verdade:

```bash
kubectl -n kube-system port-forward svc/traefik 8444:443
# em outro terminal:
curl -sk --resolve esteira-qa.localhost:8444:127.0.0.1 https://esteira-qa.localhost:8444/
```

Resultado do teste (as apps ainda não têm imagem):

| Pedido | Resposta | O que significa |
|---|---|---|
| `esteira-qa.localhost` | HTTP **503** | O Traefik conhece o Ingress, mas o Service não tem Pod pronto. |
| `api-esteira-qa.localhost` | HTTP **503** | Idem. |
| `foo.localhost` (não existe) | HTTP **404** | Sem Ingress para esse host. |

Essa leitura (503 contra 404) é interpretação minha do comportamento do Traefik; não conferi na doc dele. Mas
mostra que o roteamento por host está funcionando.

A alternativa definitiva seria recriar o cluster publicando as portas (`-p`), conforme a
[doc do k3d](https://k3d.io/stable/usage/exposing_services/). **Isso mudaria a arquitetura do cluster** e eu
não fiz. Fica como decisão aberta em [07-decisoes](../07-decisoes/conventions-and-pendencies.md).

## Como instalei o cert-manager (e o que eu não sei)

No rascunho eu apliquei a URL `.../releases/latest/download/cert-manager.yaml`, ou seja, **a versão mais nova do
dia**. A que está rodando hoje é a `v1.21.3`.

> **Correção:** usar `latest` não deixa a instalação reproduzível. Para um repo de estudo versionado o melhor
> é fixar a versão na URL. Eu não refiz isso.

> **Atenção:** o cert-manager e o `ClusterIssuer` têm origens diferentes. O **emissor** está no Git (gerenciado
> pelo Argo, projeto `platform`). A **instalação do cert-manager em si** foi manual e **não está no Git**.

## Como validar

```bash
kubectl -n cert-manager get pods
kubectl get clusterissuer
kubectl -n app-esteira-qa get certificate,ingress
kubectl -n kube-system get pods,svc | grep -i traefik
```

## Como desfazer

Não testei desfazer. Minha expectativa (não verificada na doc) é que apagar o `ClusterIssuer` impeça novas
emissões e renovações, sem apagar os Secrets já emitidos. Para remover o cert-manager inteiro, o caminho é a
doc de desinstalação dele.
