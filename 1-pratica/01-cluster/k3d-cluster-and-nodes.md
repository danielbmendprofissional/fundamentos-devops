# 01 · Cluster: k3d, nós, contexts e namespaces

> O cluster `esteira-nao-prod`: como ele é, como estão os nós, como troco de cluster e como ele volta depois que o PC
> reinicia. Teoria de base em [Node e Cluster](../../0-conteudo/kubernetes/kubernetes-node-e-cluster.md) e
> [Namespaces e kubectl](../../0-conteudo/kubernetes/kubernetes-namespaces-e-kubectl.md).

## O que é

Um cluster Kubernetes de estudo que roda **dentro de containers Docker**, criado com o **k3d** (que usa o k3s, uma
distribuição leve do Kubernetes). Cada "servidor" do cluster é um container.

```text
Meu PC (Windows 11 + WSL2 + Docker Desktop)
└── Rede Docker k3d-esteira-nao-prod  (172.19.0.0/16)
    ├── k3d-esteira-nao-prod-server-0   control-plane   172.19.0.5
    ├── k3d-esteira-nao-prod-agent-0    worker          172.19.0.4
    ├── k3d-esteira-nao-prod-agent-1    worker          172.19.0.2
    └── k3d-esteira-nao-prod-serverlb   proxy (expõe só a API 6443 no PC)
```

Em produção de verdade cada nó seria uma VM ou servidor separado (AWS, por exemplo). Aqui o k3d simula isso com
containers que dividem o mesmo hardware. Para o Kubernetes é igual.

## Como o cluster foi criado

O comando equivalente ao que existe hoje:

```bash
k3d cluster create esteira-nao-prod --agents 2
```

- k3d `v5.9.0` e k3s `v1.35.5+k3s1` (a versão padrão do k3d).
- 1 server, 2 agents e 1 loadbalancer.
- O único mapeamento de porta no PC é a **API (6443 → 45307, porta aleatória)**. Não há 80 nem 443.
- As flags do server são só `--tls-san 0.0.0.0` e `--tls-san k3d-esteira-nao-prod-serverlb`.

Se eu recriar o cluster, a porta da API muda e o k3d atualiza o `kubeconfig`. Para abrir 80/443 no PC seria preciso
recriar com `-p`, como mostra a [doc do k3d](https://k3d.io/stable/usage/exposing_services/). Os detalhes disso estão
em [Traefik, Ingress e TLS](../03-plataforma/traefik-ingress-and-tls.md).

## Nós

```bash
kubectl get nodes -o wide
```

| Nó | Papel | IP interno | Versão |
|---|---|---|---|
| `k3d-esteira-nao-prod-server-0` | control-plane | 172.19.0.5 | v1.35.5+k3s1 |
| `k3d-esteira-nao-prod-agent-0` | worker | 172.19.0.4 | v1.35.5+k3s1 |
| `k3d-esteira-nao-prod-agent-1` | worker | 172.19.0.2 | v1.35.5+k3s1 |

O control-plane cuida do estado do cluster (API, banco de estado, scheduler e controllers); os workers rodam os Pods.

## Contexts: em qual cluster estou?

O `kubectl` guarda no `~/.kube/config` a lista de clusters; o **context** diz qual está ativo.

```bash
kubectl config current-context                    # qual está ativo
kubectl config get-contexts                       # todos que conheço
kubectl config use-context k3d-esteira-nao-prod   # trocar
```

Hoje só existe um, `k3d-esteira-nao-prod`. Nos comandos que alteram algo eu passo `--context` explícito para não errar
de cluster.

## Namespaces

Separam "ambientes" e assuntos dentro do cluster.

| Namespace | Para que serve | Criado por |
|---|---|---|
| `argocd` | Argo CD | instalação do Argo |
| `cert-manager` | Emite certificados TLS | instalação do cert-manager |
| `kyverno` | Policies de admissão | instalação do Kyverno (Helm) |
| `data` | Postgres | Argo CD (`platform/namespaces`) |
| `gitlab-runner` | O runner | Argo CD (`CreateNamespace=true`) |
| `app-esteira-qa` e `app-esteira-hml` | Apps do domínio esteira | Argo CD (`platform/namespaces`) |
| `esteira-qa` e `esteira-hml` | Nome antigo, da fase manual | eu, na mão |
| `kube-system`, `kube-public`, `kube-node-lease`, `default` | Padrão do Kubernetes e do k3s | k3s |

## Quando o PC reinicia

Quando o Docker ou o WSL para, os containers do cluster param junto. Para voltar:

```bash
docker ps -a | grep k3d-esteira-nao-prod     # estado dos containers
k3d cluster start esteira-nao-prod           # liga o cluster inteiro
kubectl get nodes                            # 3 nós em Ready
kubectl get pods -A                          # tudo voltou?
```

É normal ver `RESTARTS` altos nos Pods depois de religar: o cluster foi desligado e ligado junto com a máquina.

### Erro de certificado x509

Depois de uma reinicialização o certificado de serviço do kubelet do `server-0` não batia mais com o IP atual do nó
(`172.19.0.5`) e dava erro `x509`. O que resolveu:

1. Apagar `serving-kubelet.crt` e `serving-kubelet.key` no `k3d-esteira-nao-prod-server-0`.
2. Reiniciar o nó.
3. Conferir que o novo certificado tem o IP certo no SAN (`IP Address:172.19.0.5`).

Se acontecer no `agent-0` ou no `agent-1`, é o mesmo processo.

## Validar

```bash
k3d cluster list                 # esteira-nao-prod   1/1   2/2   true
kubectl get nodes -o wide        # 3 nós Ready
kubectl get --raw /healthz       # ok
```

## Desfazer

```bash
k3d cluster delete esteira-nao-prod
```

Apaga **tudo**, incluindo os dados do Postgres (o volume vive dentro dos containers dos nós) e a chave do Sealed
Secrets. Sem o backup da chave
([04-dados-segredos](../04-dados-segredos/sealed-secrets-and-key-backup.md)), os segredos criptografados do Git ficam
ilegíveis.

## Imagens locais no cluster

O cluster não enxerga as imagens do meu Docker, então a imagem do Postgres (`infra-postgres:17.11`) é importada para
dentro dele:

```bash
docker build -t infra-postgres:17.11 .
k3d image import infra-postgres:17.11 -c esteira-nao-prod
```

O volume `k3d-esteira-nao-prod-images` e o container `k3d-esteira-nao-prod-tools` (parado) são do próprio k3d, para
essa importação.
