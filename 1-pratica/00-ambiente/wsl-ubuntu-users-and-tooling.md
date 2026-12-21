# 00 · Ambiente: WSL2, usuários Linux e ferramentas

> O chão onde o resto pisa: onde os arquivos moram, quem eu sou dentro do Linux e quais ferramentas uso para falar
> com o cluster. O cluster em si está em [01-cluster](../01-cluster/k3d-cluster-and-nodes.md). Teoria de base:
> [Linux: usuários e permissões](../../0-conteudo/servidores/linux-usuarios-e-permissoes.md) e
> [Linux: processos, serviços e rede](../../0-conteudo/servidores/linux-processos-servicos-e-rede.md).

## O que é

Windows 11 com **WSL2** rodando um **Ubuntu**. O código e os comandos de Kubernetes rodam dentro do Ubuntu. O
Docker Desktop fica ao lado, e é nele que o cluster roda.

```text
Windows 11
├── WSL2
│   ├── docker-desktop/   <-- caixa-preta do Docker Desktop (não mexo)
│   └── Ubuntu/
│       └── /home/daniel/
│           └── dev/
│               ├── platform-lab/   <-- o repo de deploy (GitOps)
│               └── backup/         <-- fora do Git de propósito
└── Docker Desktop        <-- onde rodam os containers do k3d (o cluster)
```

Do Windows eu enxergo a mesma pasta por `\\wsl.localhost\Ubuntu\home\daniel\dev`. É o mesmo lugar visto de fora, não
uma cópia.

## Por que montei assim

- **As ferramentas de cluster são Linux.** `kubectl`, `helm` e `k3d` rodam melhor no Ubuntu e os comandos dos
  tutoriais funcionam sem adaptar.
- **O código fica no filesystem do Linux** (`/home/daniel/dev`), não em `C:\`: mais rápido e sem problema de
  permissão de arquivo.
- **`backup/` fica ao lado do repo, não dentro.** Ali vai a chave do Sealed Secrets
  (ver [04-dados-segredos](../04-dados-segredos/sealed-secrets-and-key-backup.md)). Fora do repo, ela nunca entra num
  `git add`.

## Quem sou dentro do Linux

No Ubuntu eu não sou o `root`. Sou o usuário `daniel`, com poder de admin emprestado pelo `sudo`.

| Peça | O que é |
|---|---|
| `root` (UID 0) | O usuário que pode tudo. Já vem no sistema. |
| `daniel` | Meu usuário pessoal, criado na instalação do Ubuntu, que já me coloca no grupo `sudo`. |
| `sudo <comando>` | Roda só aquele comando como root. Sem `sudo`, valem as permissões do `daniel`. |

Usuários e grupos ficam em **arquivos**:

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
| 100 a 999 | Contas de serviço criadas dinamicamente pelos pacotes |
| 1000 em diante | Pessoas de verdade (hoje só o `daniel`) |

Fonte: [Debian Policy 9.2.2, UID and GID classes](https://www.debian.org/doc/debian-policy/ch-opersys.html#uid-and-gid-classes)
(o Ubuntu herda do Debian).

### O que limita o meu usuário

O `home` não é uma cerca. O que limita o `daniel` são as **permissões dos arquivos** (dono, grupo, leitura, escrita,
execução). Fora do `home` eu consigo ler bastante coisa do sistema, e só não consigo alterar o que é do root. O `sudo`
troca a minha identidade para a do root naquele comando, e aí as permissões deixam de me barrar. Referência:
[credentials(7)](https://man7.org/linux/man-pages/man7/credentials.7.html).

### Por que isso importa no Kubernetes

A mesma lógica vale para containers. Se a aplicação roda como `root` e alguém invade a API, o invasor herda tudo. Se
roda como um usuário comum (exemplo: `appuser`, UID 1001, que só lê `/opt/valuto`), o invasor fica preso nele.

É por isso que o StatefulSet do Postgres usa `runAsNonRoot: true` e `runAsUser: 999`
([statefulset.yaml](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/blob/main/platform/data/postgres/statefulset.yaml)).
Isso volta em [03-plataforma](../03-plataforma/namespaces-and-pod-security.md) e
[04-dados-segredos](../04-dados-segredos/sealed-secrets-and-key-backup.md).

## Ferramentas

| Ferramenta | Para que serve |
|---|---|
| `kubectl` | Falar com o cluster (ver, aplicar, apagar recursos). |
| `helm` | Gerenciador de pacotes do Kubernetes. Uso para o GitLab Runner. |
| `k3d` | Cria clusters k3s dentro de containers Docker. |

```bash
# kubectl: comando da documentação oficial
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl

# helm e k3d: scripts de instalação dos próprios projetos
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4 | bash
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
```

Fontes: [instalar kubectl no Linux](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/),
[instalar Helm](https://helm.sh/docs/intro/install/) e [k3d](https://k3d.io/stable/).

Instalei os binários como `root`, em `/usr/local/bin`, que já está no `PATH` de todo mundo. O `-m 0755` quer dizer: o
dono (root) lê, escreve e executa; o resto só lê e executa. Eu uso `kubectl` sem `sudo`, mas só o root consegue trocar o
binário.

O `curl ... | bash` executa na hora um script baixado da internet. Nesses dois casos o script vem do repositório
oficial do projeto, mas o certo é baixar, ler e só então executar.

### Validar

```bash
kubectl version --client
helm version
k3d version
```

```text
k3d version v5.9.0
k3s version v1.35.5-k3s1 (default)
```

O `(default)` quer dizer que o k3d escolheu a versão do k3s sozinho; eu não passei `--image`.

## Docker Desktop ao lado

Além do cluster, tenho uma stack local separada no Docker Desktop, via Docker Compose (`grafana`, `alloy`,
`prometheus`, `loki`, `rabbitmq`, `pgadmin`, `redis`, `postgres`, `keycloak`, entre outros). Tudo que está dentro do
projeto `infra` eu mantenho; fora dele só ficam os containers do k3d.

Ela não faz parte do cluster, mas ocupa portas do PC: o Postgres dela está na 5432 e o Keycloak na **8080**. Por isso
a tela do Argo CD usa a porta **8443**
(ver [Argo CD: instalação e acesso](../02-gitops-argocd/argocd-install-and-access.md)).

## Desfazer

As ferramentas são arquivos soltos: `sudo rm /usr/local/bin/{kubectl,helm,k3d}` remove as três. Nada aqui mexe no
cluster; ele é criado em [01-cluster](../01-cluster/k3d-cluster-and-nodes.md).

## Código

Todo o código vive em um repositório só:
[orchestration-ai/ai-pipeline/deploy](https://gitlab.com/orchestration-ai/ai-pipeline/deploy). Cada página desta trilha
linka os arquivos que importam em vez de copiar tudo.
