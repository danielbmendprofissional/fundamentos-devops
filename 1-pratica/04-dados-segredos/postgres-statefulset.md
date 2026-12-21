# 04 · Dados: Postgres como StatefulSet

> O banco do ambiente não-prod: como roda, por que é `StatefulSet` e não `Deployment`, e o que tem dentro. Teoria:
> [Workloads](../../0-conteudo/kubernetes/kubernetes-workloads.md) e
> [Storage](../../0-conteudo/kubernetes/kubernetes-storage.md).

## O que é

Uma instância PostgreSQL no namespace `data`, com disco persistente de 2 GiB. Tudo em
[`platform/data/postgres/`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/tree/main/platform/data/postgres):

| Arquivo | Para que serve |
|---|---|
| `statefulset.yaml` | O Pod do Postgres e o pedido de disco. |
| `service.yaml` | O endereço fixo: `pg-nao-prod.data.svc.cluster.local:5432` (`ClusterIP`, só dentro do cluster). |
| `serviceaccount.yaml` | Identidade própria (`sa-pg-nao-prod`) com `automountServiceAccountToken: false`. |
| `sealedsecret.yaml` | A senha, criptografada ([Sealed Secrets](sealed-secrets-and-key-backup.md)). |
| `networkpolicy.yaml` | Só a API entra na 5432 ([NetworkPolicy](../03-plataforma/network-policies.md)). |
| `kustomization.yaml` | O índice dos arquivos acima. |

## Por que `StatefulSet` e não `Deployment`

No `Deployment` os Pods são intercambiáveis: um morre, outro qualquer entra. Para banco isso não serve: o Pod e o
**volume** precisam andar juntos, com identidade estável (`pg-nao-prod-0`). O `StatefulSet` garante isso e cria um
`PersistentVolumeClaim` exclusivo por réplica (`volumeClaimTemplates`). Doc:
[StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/).

É **1 réplica**. Para subir mais não basta mudar o número: precisa de replicação entre as instâncias (algo como
CloudNativePG). No manifesto isso é só um comentário.

## Segurança no Pod

```yaml
securityContext:               # do Pod
  fsGroup: 999
  seccompProfile: { type: RuntimeDefault }
containers:
  - securityContext:           # do container
      allowPrivilegeEscalation: false
      runAsNonRoot: true
      runAsUser: 999
      capabilities: { drop: [ALL] }
```

- **`runAsUser: 999`**: o Postgres roda como usuário comum, não root (mesma lógica de
  [00-ambiente](../00-ambiente/wsl-ubuntu-users-and-tooling.md)).
- **`fsGroup: 999`**: o disco montado fica com permissão para esse usuário.
- A porta 5432 é maior que 1024, então o usuário comum consegue abrir.
- A senha vem do Secret via `envFrom`, nunca escrita no YAML.

Passa no perfil `restricted`, mesmo o namespace `data` exigindo só `baseline`
([Namespaces e Pod Security](../03-plataforma/namespaces-and-pod-security.md)).

## A imagem

O manifesto usa `image: infra-postgres:17.11`, imagem que eu construí na minha stack local (a mesma do
`docker compose`). O Dockerfile é `FROM postgres:17.11-bookworm` mais o pacote `postgresql-17-pgaudit`, com
`shared_preload_libraries=pgaudit`, `pgaudit.log=ddl,role,write` e senhas `scram-sha-256`. O Dockerfile fica em
`ai-infra/container/postgres`, no repositório da stack, não neste.

O cluster não enxerga o meu Docker, então eu importo a imagem para dentro dele:

```bash
docker build -t infra-postgres:17.11 .
k3d image import infra-postgres:17.11 -c esteira-nao-prod
```

`imagePullPolicy: IfNotPresent` faz o Kubernetes **usar a imagem importada** em vez de tentar baixar.

A tag diz `17.11`, mas o servidor responde `17.12 (Debian 17.12-1.pgdg12+1)`: o `apt` do build atualiza o pacote
`postgresql-17` para a versão mais nova do repositório.

## O disco

`volumeClaimTemplates` pede 2 GiB. A StorageClass é a padrão do k3s, `local-path`:

```text
pvc/pg-data-pg-nao-prod-0   Bound   2Gi   RWO   local-path
RECLAIM POLICY do PV: Delete
```

Com a política **`Delete`**, apagar o PVC apaga o disco **e os dados**. Recriar o cluster também. Para estudo serve,
mas não é backup.

## O que tem dentro do banco

| Item | Hoje |
|---|---|
| Bancos | `esteira_db` e `postgres` |
| Roles com login | só `postgres` |
| Schemas em `esteira_db` | só `public` |
| Extensões em `esteira_db` | só `plpgsql` |

O banco foi recriado pelo Argo com `POSTGRES_DB=esteira_db` e o usuário `postgres`. O desenho que eu quero (um banco
por ambiente, schema `esteira` e duas roles: `owner` para migrations e `app` para o runtime, com
`REVOKE ALL ... FROM PUBLIC`) ainda não existe; está em [07-decisoes](../07-decisoes/conventions-and-pendencies.md).

A API espera o Secret `esteira-db` (chave `connection`) em `app-esteira-qa`. Hoje ele só existe no namespace antigo
`esteira-qa`, criado à mão, fora do Git ([06-aplicacoes](../06-aplicacoes/esteira-apps-kustomize-overlays.md)).

## Validar

```bash
kubectl -n data get pods,svc,pvc
kubectl -n data exec pg-nao-prod-0 -- psql -U postgres -c '\l'
```

## Desfazer

Tirar o StatefulSet do Git remove o Pod. O PVC fica (os `volumeClaimTemplates` não são apagados junto com o
StatefulSet por padrão). Para apagar os dados de verdade é preciso apagar o PVC, e com `Delete` isso é
**irreversível**.
