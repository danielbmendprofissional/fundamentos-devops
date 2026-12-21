# 00 · Ambiente: WSL2, usuários Linux e ferramentas

> Ponto de partida. Aqui fica o chão onde o resto pisa: onde os arquivos moram, quem eu sou dentro do Linux
> e quais ferramentas instalei para falar com o cluster. O cluster em si fica em [01-cluster](../01-cluster/k3d-cluster-and-nodes.md).
> Teoria de base: [Linux: usuários e permissões](../../0-conteudo/servidores/linux-usuarios-e-permissoes.md) e
> [Linux: processos, serviços e rede](../../0-conteudo/servidores/linux-processos-servicos-e-rede.md).

## O que é

Eu trabalho num Windows 11 com **WSL2** rodando um **Ubuntu**. Todo o código e os comandos de Kubernetes
rodam dentro desse Ubuntu. O Docker Desktop fica ao lado, e é nele que o cluster realmente roda.

```text
Windows 11
├── WSL2
│   ├── docker-desktop/   <-- caixa-preta do Docker Desktop (não mexo)
│   └── Ubuntu/
│       └── /home/daniel/
│           └── dev/
│               ├── platform-lab/   <-- o repo de deploy (GitOps)
│               └── backup/         <-- fora do Git de propósito
└── Docker Desktop        <-- aqui rodam os containers do k3d (o cluster)
```

Do Windows eu enxergo a mesma pasta por `\\wsl.localhost\Ubuntu\home\daniel\dev`. É o mesmo lugar visto de
fora, não uma cópia.

## Por que montei assim

- **Ferramentas de cluster são Linux.** `kubectl`, `helm` e `k3d` rodam melhor no Ubuntu do que no PowerShell,
  e os comandos dos tutoriais funcionam sem adaptar.
- **O código fica no filesystem do Linux** (`/home/daniel/dev`), não em `C:\`. Fica mais rápido e sem
  problema de permissão de arquivo.
- **`backup/` fica ao lado do repo, não dentro.** Ali vai a chave do Sealed Secrets
  (ver [04-dados-segredos](../04-dados-segredos/sealed-secrets-and-key-backup.md)). Fora do repo, ela nunca entra num `git add`.

## Quem sou dentro do Linux

No Ubuntu eu não sou o `root`. Sou o usuário `daniel`, com poder de admin **emprestado** pelo `sudo`.

| Peça | O que é |
|---|---|
| `root` (UID 0) | O usuário que pode tudo. Já vem no sistema. |
| `daniel` | Meu usuário pessoal. Criado na instalação do Ubuntu, que já me coloca no grupo `sudo`. |
| `sudo <comando>` | Roda só aquele comando como root. Sem `sudo`, valem as permissões do `daniel`. |

Onde olhar usuários e grupos (são **arquivos**, não pastas):

```bash
cat /etc/passwd   # usuários
cat /etc/group    # grupos
id                # meu UID, meu GID e os grupos em que estou
```

### Faixas de UID

| UID | Quem usa |
|---|---|
| 0 | `root` |
| 1 a 99 | Contas do sistema com número fixo, iguais em toda instalação |
| 100 a 999 | Contas de serviço criadas dinamicamente por pacotes |
| 1000 em diante | Pessoas de verdade (hoje só o `daniel`) |

> **Correção:** nas minhas anotações eu tinha "UID 1 a 99 = contas internas" e "UID >= 1000 = humanos", pulando
> a faixa **100 a 999**. A política do Debian (base do Ubuntu) divide em 0, 1-99, 100-999, 1000-59999 e mais
> faixas acima. Fonte: [Debian Policy 9.2.2, UID and GID classes](https://www.debian.org/doc/debian-policy/ch-opersys.html#uid-and-gid-classes).
> Eu usei a política do Debian porque não achei uma página equivalente do Ubuntu; é o que o Ubuntu herda, mas
> isso eu **não** verifiquei na documentação do Ubuntu.
>
> Também não afirmo que essas contas "não têm senha". Em geral elas têm um shell sem login (`nologin`), mas
> isso eu não conferi na doc. Dá para ver no seu: `grep nologin /etc/passwd | head`.

### O que o `sudo` realmente protege

Eu anotei: "todo comando que eu digitar afeta somente o meu `home`; se eu quiser algo perigoso, uso `sudo`".

> **Correção:** o `home` não é uma cerca. O que limita o `daniel` são as **permissões dos arquivos** (dono,
> grupo, leitura/escrita/execução). Fora do `home` eu consigo **ler** muita coisa do sistema, e só não consigo
> **alterar** o que pertence ao root. O `sudo` troca a minha identidade para a do root naquele comando, e aí
> as permissões deixam de me barrar. Referência: [credentials(7)](https://man7.org/linux/man-pages/man7/credentials.7.html)
> (IDs de usuário e grupo de um processo). Não li a página inteira para este texto; vale conferir se for citar.

### Por que isso importa para Kubernetes

O mesmo raciocínio vale para os containers. Se uma aplicação roda como `root` e alguém invade a API, o
invasor herda tudo. Se roda como um usuário comum (exemplo meu: `appuser`, UID 1001, que só lê a pasta
`/opt/valuto`), o invasor fica preso nele.

É por isso que o StatefulSet do Postgres usa `runAsNonRoot: true` e `runAsUser: 999`
([statefulset.yaml](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/blob/main/platform/data/postgres/statefulset.yaml)).
Isso volta em [03-plataforma](../03-plataforma/namespaces-and-pod-security.md) e [04-dados-segredos](../04-dados-segredos/sealed-secrets-and-key-backup.md).

## Ferramentas que instalei

Três ferramentas, todas no Ubuntu:

| Ferramenta | Para que serve |
|---|---|
| `kubectl` | Falar com o cluster (ver, aplicar, apagar recursos). |
| `helm` | Gerenciador de pacotes do Kubernetes. Uso para o GitLab Runner. |
| `k3d` | Cria clusters k3s dentro de containers Docker. |

```bash
# kubectl: o comando oficial da documentação
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl

# helm e k3d: scripts de instalação dos próprios projetos
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4 | bash
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
```

Fontes: [instalar kubectl no Linux](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/),
[instalar Helm](https://helm.sh/docs/intro/install/) e [k3d](https://k3d.io/stable/).

### Por que `/usr/local/bin` e `-m 0755`

Instalei os binários como `root`, em `/usr/local/bin`, que já está no `PATH` de todo mundo. O `-m 0755` quer
dizer: o dono (root) lê, escreve e executa; todo o resto só lê e executa. Resultado: eu uso `kubectl` sem
`sudo`, mas ninguém, além do root, consegue trocar o binário por outro.

> **Atenção:** `curl ... | bash` executa na hora um script baixado da internet, sem eu ler antes. Os dois scripts
> acima vêm dos repositórios oficiais do Helm e do k3d, e as URLs respondem (conferi), mas num ambiente que
> importa o certo é baixar, ler e só então executar.

### Como validar

```bash
kubectl version --client
helm version
k3d version
```

No meu ambiente, o `k3d version` respondeu:

```text
k3d version v5.9.0
k3s version v1.35.5-k3s1 (default)
```

O `(default)` significa que o k3d escolheu a versão do k3s sozinho. Eu não passei `--image`.

## Docker Desktop ao lado

Além do cluster, tenho uma stack local separada rodando no Docker Desktop via Docker Compose (entre outros:
`grafana`, `alloy`, `prometheus`, `loki`, `rabbitmq`, `pgadmin`, `redis`, `postgres` e `keycloak`). Ela não faz
parte do cluster, mas ocupa portas do meu PC (o Postgres dela está na 5432 e o Keycloak na **8080**). É por isso
que a UI do Argo CD usa a porta **8443** em vez da 8080
(ver [Argo CD: instalação e acesso](../02-gitops-argocd/argocd-install-and-access.md)).

> **Pendência:** `bold_sutherland` e `elastic_cohen` são containers parados de testes antigos, marcados para
> remoção (ver [07-decisoes](../07-decisoes/conventions-and-pendencies.md)).

## Como desfazer

- **Ferramentas:** são arquivos soltos. `sudo rm /usr/local/bin/{kubectl,helm,k3d}` remove os três.
- **Nada aqui mexe no cluster.** O cluster é criado depois, em [01-cluster](../01-cluster/k3d-cluster-and-nodes.md).

## Código

Todo o código vive em um repositório só:
[orchestration-ai/ai-pipeline/deploy](https://gitlab.com/orchestration-ai/ai-pipeline/deploy). Cada `.md` desta
trilha linka os arquivos que importam, em vez de copiar tudo.
