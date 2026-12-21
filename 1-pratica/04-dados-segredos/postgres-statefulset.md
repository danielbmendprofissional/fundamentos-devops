# 04 · Dados: Postgres como StatefulSet

> O banco do ambiente não-prod. Como ele roda, por que é `StatefulSet` e não `Deployment`, e o que está (e não
> está) dentro dele hoje. Teoria: [Workloads](../../0-conteudo/kubernetes/kubernetes-workloads.md) e
> [Storage](../../0-conteudo/kubernetes/kubernetes-storage.md).

## O que é

Uma instância PostgreSQL rodando no namespace `data`, com um disco persistente de 2 GiB. Tudo em
[`platform/data/postgres/`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/tree/main/platform/data/postgres):

| Arquivo | Para que serve |
|---|---|
| `statefulset.yaml` | O Pod do Postgres e o pedido de disco. |
| `service.yaml` | O endereço fixo: `pg-nao-prod.data.svc.cluster.local:5432` (tipo `ClusterIP`, só dentro do cluster). |
| `serviceaccount.yaml` | Identidade própria (`sa-pg-nao-prod`) com `automountServiceAccountToken: false`. |
| `sealedsecret.yaml` | A senha, criptografada (ver [Sealed Secrets](sealed-secrets-and-key-backup.md)). |
| `networkpolicy.yaml` | Só a API entra na 5432 (ver [NetworkPolicy](../03-plataforma/network-policies.md)). |
| `kustomization.yaml` | O índice dos arquivos acima. |

## Por que `StatefulSet` e não `Deployment`

No `Deployment`, os Pods são intercambiáveis: um morre, outro qualquer entra. Para um banco isso não serve: o
Pod e o **volume** precisam andar juntos, com identidade estável (`pg-nao-prod-0`). O `StatefulSet` garante isso
e cria um `PersistentVolumeClaim` exclusivo por réplica (`volumeClaimTemplates`). Doc:
[StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/).

Hoje é **1 réplica**. Se eu fosse subir mais, não bastaria mudar o número: seria preciso replicação entre as
instâncias (uma ferramenta tipo CloudNativePG). Isso está só como comentário no manifesto, não implementado.

## Segurança no Pod

Tudo isso já está no `statefulset.yaml`:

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

- **`runAsUser: 999`**: o Postgres roda como um usuário comum, não como root. Mesma lógica de
  [00-ambiente](../00-ambiente/wsl-ubuntu-users-and-tooling.md).
- **`fsGroup: 999`**: o disco montado fica com permissão para esse usuário.
- A porta 5432 é maior que 1024, então o usuário comum consegue abri-la.
- Senha vem do Secret via `envFrom`, nunca escrita no YAML.

Resultado: passa no perfil `restricted` do Pod Security, mesmo o namespace só exigindo `baseline` (ver
[Namespaces e Pod Security](../03-plataforma/namespaces-and-pod-security.md)).

## A imagem é minha

O manifesto usa `image: infra-postgres:17.11`, uma imagem que **eu construí** na minha stack local (é a mesma do
`docker compose`), com a extensão de auditoria `pgaudit` carregada (`shared_preload_libraries=pgaudit` e
`pgaudit.log=ddl,role,write`) e senhas com `scram-sha-256`. Como o cluster não enxerga o meu Docker, eu importo a
imagem para dentro dele:

```bash
docker build -t infra-postgres:17.11 .
k3d image import infra-postgres:17.11 -c esteira-nao-prod
```

`imagePullPolicy: IfNotPresent` é o que faz o Kubernetes **usar a imagem importada** em vez de tentar baixar.

> **PENDENTE:** o `Dockerfile` dessa imagem não está neste repositório (vive na minha stack local). Quando eu
> colocar aqui, linko.

> **Observação:** a tag da imagem é `17.11`, mas o servidor que responde é o `17.12 (Debian 17.12-1.pgdg12+1)`
> (conferi com `show server_version`). Não sei explicar a diferença; pode ser a imagem-base que mudou na hora do
> build. Não investiguei.

## O disco

O `volumeClaimTemplates` pede 2 GiB. O cluster usa a StorageClass padrão do k3s, a `local-path`, e o volume
ficou:

```text
pvc/pg-data-pg-nao-prod-0   Bound   2Gi   RWO   local-path
RECLAIM POLICY do PV: Delete
```

> **Atenção:** a política é **`Delete`**: se eu apagar o PVC, o disco **e os dados vão embora**. Isso também
> acontece se eu recriar o cluster. Para estudo é aceitável, mas não é backup.

## O que existe dentro do banco hoje

O que eu conferi (consultas de leitura):

| Item | Resultado |
|---|---|
| Bancos | `esteira_db` e `postgres` |
| Roles com login | só `postgres` |
| Schemas em `esteira_db` | só `public` |
| Extensões em `esteira_db` | só `plpgsql` |

> **Correção:** o rascunho descrevia um desenho mais elaborado: bancos por ambiente (`esteira_qa`), schema
> `esteira`, e **duas roles** por banco (`esteira_qa_owner` para migrations e `esteira_qa_app` para o runtime,
> com `REVOKE ALL ... FROM PUBLIC`). Isso foi o plano da fase manual e **hoje não existe**: o banco foi refeito
> pelo Argo com `POSTGRES_DB=esteira_db` e só o usuário `postgres`. A API, quando subir, precisaria se conectar
> como `postgres`, o que é o oposto do menor privilégio.
>
> O desenho com owner e app **ainda é o objetivo**, mas é uma decisão a retomar, não algo pronto. Registrado em
> [07-decisoes](../07-decisoes/conventions-and-pendencies.md).

Também tem o Secret `esteira-db`, que a API espera em `app-esteira-qa` (chave `connection`). Hoje ele existe só
no namespace **antigo** `esteira-qa` (criado na mão, 2 chaves), não no `app-esteira-qa`, e não está no Git. Ver
[06-aplicacoes](../06-aplicacoes/esteira-apps-kustomize-overlays.md).

## Como validar

```bash
kubectl -n data get pods,svc,pvc
kubectl -n data exec pg-nao-prod-0 -- psql -U postgres -c '\l'
```

## Como desfazer

Apagar o StatefulSet (no Git) **não** apaga o PVC (o k8s mantém o disco dos StatefulSets por padrão; não conferi
isso na doc para esta versão). Para apagar os dados de verdade é preciso apagar o PVC, e com a política `Delete`
isso é **irreversível**.
