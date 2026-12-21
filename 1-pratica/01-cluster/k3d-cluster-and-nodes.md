# 01 · Cluster: k3d, nós, contexts e namespaces

> O cluster `esteira-nao-prod`: o que ele é de verdade, como estão os nós, como eu troco de cluster e como
> ele volta depois que o PC reinicia. Teoria de base em
> [Node e Cluster](../../0-conteudo/kubernetes/kubernetes-node-e-cluster.md) e
> [Namespaces e kubectl](../../0-conteudo/kubernetes/kubernetes-namespaces-e-kubectl.md).

## O que é

Um cluster Kubernetes de estudo que roda **dentro de containers Docker**, criado com o **k3d** (que usa o k3s,
uma distribuição leve do Kubernetes). Cada "servidor" do cluster é um container.

```text
Meu PC (Windows 11 + WSL2 + Docker Desktop)
└── Rede Docker k3d-esteira-nao-prod  (172.19.0.0/16)
    ├── k3d-esteira-nao-prod-server-0   control-plane   172.19.0.5
    ├── k3d-esteira-nao-prod-agent-0    worker          172.19.0.4
    ├── k3d-esteira-nao-prod-agent-1    worker          172.19.0.2
    └── k3d-esteira-nao-prod-serverlb   proxy (expõe só a API 6443 no meu PC)
```

Em produção de verdade cada nó seria uma VM ou servidor separado (AWS, por exemplo). Aqui o k3d **simula** isso
com containers. Para o Kubernetes, é igual; a diferença é que os "servidores" dividem o mesmo hardware.

## Como o cluster nasceu

Eu não lembrava o comando, então **reconstruí a partir do cluster rodando** (`docker inspect` e `k3d node list`).
O que está provado:

- k3d `v5.9.0` e k3s `v1.35.5+k3s1` (o k3d escolheu a versão sozinho, eu não passei `--image`).
- 1 server, 2 agents e 1 loadbalancer.
- O único mapeamento de porta no host é a **API (6443 → 45307, aleatória)**. Nada de 80/443.
- As flags do server são só `--tls-san 0.0.0.0` e `--tls-san k3d-esteira-nao-prod-serverlb`.

O comando equivalente, por dedução (não é a memória do que digitei):

```bash
k3d cluster create esteira-nao-prod --agents 2
```

> **Atenção:** se eu recriar o cluster, a porta da API muda (a 45307 é aleatória) e o `kubeconfig` é
> atualizado pelo k3d. Se um dia eu quiser expor 80/443 no meu PC, é preciso recriar com `-p`, como mostra a
> [doc do k3d sobre exposição de serviços](https://k3d.io/stable/usage/exposing_services/). Isso muda a
> arquitetura, então só faço se eu decidir. Detalhes em [Traefik e TLS](../03-plataforma/traefik-ingress-and-tls.md).

## Nós, como estão hoje

```bash
kubectl get nodes -o wide
```

| Nó | Papel | IP interno | Versão |
|---|---|---|---|
| `k3d-esteira-nao-prod-server-0` | control-plane | 172.19.0.5 | v1.35.5+k3s1 |
| `k3d-esteira-nao-prod-agent-0` | worker | 172.19.0.4 | v1.35.5+k3s1 |
| `k3d-esteira-nao-prod-agent-1` | worker | 172.19.0.2 | v1.35.5+k3s1 |

> **Correção:** no rascunho eu escrevi que o cluster tinha 2 nós (`server-0` e `agent-0`) e que "poderia ter
> sido 3". Hoje são **3 nós** (1 server + 2 agents). O diagrama de "3 VMs" do rascunho descreve bem o conceito,
> mas o que existe é isso aí de cima.

O control-plane roda `kube-apiserver`, `etcd`, scheduler e controllers; aqui, como o k3s empacota tudo num
binário só, eu não vejo esses componentes como Pods separados no `kubectl get pods -A`.
(Não conferi na doc do k3s como o `etcd` é guardado; o k3s usa SQLite por padrão em servidor único, mas isso é
de memória.)

## Contexts: em qual cluster estou?

O `kubectl` guarda no `~/.kube/config` uma lista de clusters; o **context** diz qual está ativo.

```bash
kubectl config current-context        # qual está ativo
kubectl config get-contexts           # todos que conheço
kubectl config use-context k3d-esteira-nao-prod   # trocar
```

Hoje só existe um: `k3d-esteira-nao-prod`. Nos comandos que alteram coisas eu passo `--context` explícito para
não errar de cluster.

## Namespaces

Os namespaces separam "ambientes" e assuntos dentro do cluster. Estado real hoje:

| Namespace | Para que serve | Quem criou |
|---|---|---|
| `argocd` | Argo CD | bootstrap |
| `cert-manager` | Emite certificados TLS | instalação manual |
| `kyverno` | Policies de admissão | instalação manual |
| `data` | Postgres | Argo CD (`platform/namespaces`) |
| `gitlab-runner` | O runner | Argo CD (`CreateNamespace=true`) |
| `app-esteira-qa` e `app-esteira-hml` | Apps do domínio esteira | Argo CD (`platform/namespaces`) |
| `esteira-qa` e `esteira-hml` | **Sobras** da fase manual (nome antigo) | eu, na mão |
| `kube-system`, `kube-public`, `kube-node-lease`, `default` | Padrão do Kubernetes e do k3s | k3s |

> **Pendência:** `esteira-qa` e `esteira-hml` não estão no Git e ficaram da época em que eu aplicava YAML na
> mão (ainda têm ServiceAccounts, RoleBindings e NetworkPolicies). Antes de apagar, eu tenho que checar se
> algo ainda aponta para elas. Uma já aponta: a NetworkPolicy do Postgres libera tráfego vindo de
> `esteira-qa`, não de `app-esteira-qa`. Está em [07-decisoes](../07-decisoes/conventions-and-pendencies.md).

## Quando o PC reinicia

Quando o Docker ou o WSL para, os containers do cluster param junto. Para voltar:

```bash
docker ps -a | grep k3d-esteira-nao-prod     # ver o estado dos containers
k3d cluster start esteira-nao-prod           # ligar o cluster inteiro
kubectl get pods -A                          # conferir se tudo voltou
```

Os `RESTARTS` altos que eu vejo nos Pods (dezenas, tudo reiniciado na mesma hora) são consistentes com isso: o
cluster foi desligado e religado junto com a máquina. Isso é uma observação minha, não uma doc.

### Erro de certificado x509 depois de religar

Já aconteceu: deu erro de certificado (`x509`) na comunicação com o kubelet. A causa que eu encontrei: o
certificado do kubelet no `server-0` era antigo e não batia com o IP atual do nó (`172.19.0.5`). Minha
inferência (não confirmei na doc) é que o IP dos containers pode mudar quando o Docker reinicia. O que eu fiz:

1. Removi o certificado de serviço do kubelet no `k3d-esteira-nao-prod-server-0` (`serving-kubelet.crt` e
   `serving-kubelet.key`).
2. Reiniciei o nó.
3. Conferi que o SAN do novo certificado já tinha o IP certo (`IP Address:172.19.0.5`).

Se acontecer no `agent-0` ou no `agent-1`, é o mesmo processo.

> **PENDENTE:** não tenho aqui o log do erro, o caminho exato dos arquivos nem os comandos que usei, só o
> resumo. Quando eu colar o log original, completo esta seção e confiro a explicação na doc do k3s. Até lá,
> trate este trecho como anotação minha, não como receita validada.

## Como validar

```bash
k3d cluster list                 # esteira-nao-prod   1/1   2/2   true
kubectl get nodes -o wide        # 3 nós Ready
kubectl get --raw /healthz       # ok
```

## Como desfazer

```bash
k3d cluster delete esteira-nao-prod
```

Cuidado: apaga **tudo**, incluindo os dados do Postgres (o volume vive dentro dos containers dos nós) e a chave
do Sealed Secrets. Sem o backup da chave (ver [04-dados-segredos](../04-dados-segredos/sealed-secrets-and-key-backup.md))
os segredos criptografados do Git ficam ilegíveis.

## Imagens locais no cluster

O Postgres usa uma imagem que eu construí na minha máquina (`infra-postgres:17.11`). Como o cluster não enxerga
as imagens do meu Docker, eu preciso empurrá-las para dentro:

```bash
docker build -t infra-postgres:17.11 .
k3d image import infra-postgres:17.11 -c esteira-nao-prod
```

O volume `k3d-esteira-nao-prod-images` que apareceu no `docker inspect` é por onde o k3d faz essa importação, e
o container `k3d-esteira-nao-prod-tools` (parado) é um auxiliar dele. Os dois são normais.
