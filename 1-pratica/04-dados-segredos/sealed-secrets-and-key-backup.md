# 04 · Segredos: Sealed Secrets e o backup da chave

> Como guardo senhas e tokens **dentro do Git** sem ninguém conseguir ler. E o cuidado mais importante da trilha: a
> chave que abre tudo isso. Teoria: [ConfigMap e Secret](../../0-conteudo/kubernetes/kubernetes-configmap-e-secret.md).

## O problema

Um `Secret` do Kubernetes guarda a senha em **base64**, que **não é criptografia**: qualquer um decodifica. Então não
posso commitar um `Secret`. Mas no GitOps tudo precisa estar no Git. O **Sealed Secrets** resolve:

```text
  Secret (texto)  ──kubeseal──►  SealedSecret (criptografado)  ──► Git (pode ser público)
                                         │
                       só o controller dentro do cluster tem a chave para abrir
                                         ▼
                                  Secret normal no cluster
```

- A criptografia usa um **par de chaves**. A pública é usada pela CLI `kubeseal`; a **privada** só existe no
  cluster, com o controller.
- O `SealedSecret` é amarrado ao **nome e namespace** do Secret: copiar para outro lugar não funciona.

Projeto: [bitnami-labs/sealed-secrets](https://github.com/bitnami-labs/sealed-secrets).

## Instalação

| Peça | Estado |
|---|---|
| Controller | `sealed-secrets-controller` em `kube-system`, imagem `bitnami/sealed-secrets-controller:0.27.3` |
| CLI `kubeseal` | `0.27.3` no Ubuntu |
| Instalação | manifesto `controller.yaml` da release `v0.27.3`, aplicado à mão (não está no Git) |

```bash
kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.27.3/controller.yaml
kubectl -n kube-system rollout status deployment/sealed-secrets-controller
```

## Como criptografo uma senha

Gero o Secret **sem aplicar** (`--dry-run=client`), passo pelo `kubeseal` e guardo só o resultado:

```bash
kubectl create secret generic pg-nao-prod-secret \
  --namespace data \
  --from-literal=POSTGRES_USER=postgres \
  --from-literal=POSTGRES_PASSWORD='<SENHA>' \
  --from-literal=POSTGRES_DB=esteira_db \
  --dry-run=client -o yaml \
  | kubeseal --context k3d-esteira-nao-prod --format yaml \
  > platform/data/postgres/sealedsecret.yaml
```

A senha nunca vai para arquivo: só passa pelo pipe.

Existem dois `SealedSecret` no cluster, ambos já viraram `Secret`:

| Namespace | SealedSecret | Para quê |
|---|---|---|
| `data` | `pg-nao-prod-secret` | Usuário, senha e banco do Postgres |
| `gitlab-runner` | `gitlab-runner-secret` | Token do runner ([05-ci-cd](../05-ci-cd/gitlab-runner-on-kubernetes.md)) |

Por que é seguro commitar: o `.gitignore` do repo ignora `*secret*.yaml`, mas re-inclui `!*sealedsecret*.yaml`.

## A chave privada

O cluster tem uma chave de selagem: um `Secret` em `kube-system` com a label
`sealedsecrets.bitnami.com/sealed-secrets-key` (hoje `sealed-secrets-keyq9fwk`, criada em 2026-12-15).

**Se o cluster for apagado, a chave some**, e os `SealedSecret` do Git viram lixo ilegível, porque um cluster novo
cria outra chave. Por isso faço **backup**. Pelo FAQ do projeto ("How can I do a backup of my SealedSecrets?"):

```bash
kubectl get secret -n kube-system -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml > main.key
```

Esse arquivo **não é criptografado**: é a **chave privada em texto** (num Secret, com o valor só em base64). Quem
tiver o arquivo abre **todos** os meus `SealedSecret`. Por isso:

- nunca entra em Git: fica fora do repositório, em `/home/daniel/dev/backup/`;
- tem permissão `600` (só eu leio);
- se eu copiar para fora da máquina, **preciso criptografar por cima**.

### Script e agendamento

O backup roda uma vez por dia (`backup-sealed-secrets.sh`):

```bash
#!/usr/bin/env bash
set -euo pipefail

export PATH="/usr/local/bin:/usr/bin:/bin"
export KUBECONFIG="/home/daniel/.kube/config"

DEST="/home/daniel/dev/backup/sealed-secrets-master.key"
TMP="$(mktemp)"

kubectl get secret -n kube-system \
  -l sealedsecrets.bitnami.com/sealed-secrets-key \
  -o yaml > "$TMP"

if grep -q "kind: Secret" "$TMP"; then
  mv "$TMP" "$DEST"
  chmod 600 "$DEST"
else
  rm -f "$TMP"
  exit 1
fi
```

- **Arquivo temporário + `mv`**: se o `kubectl` falhar no meio, o backup bom do dia anterior não é sobrescrito por um
  arquivo vazio.
- **`grep -q "kind: Secret"`**: só troca o backup se a saída tiver mesmo um Secret.
- **`PATH` e `KUBECONFIG` explícitos**: o `cron` roda com ambiente mínimo e não conhece o `kubectl`.

Agendamento, todos os dias às 12:00:

```bash
(crontab -l 2>/dev/null | grep -v "backup-sealed-secrets.sh"; echo "0 12 * * * /home/daniel/dev/backup/backup-sealed-secrets.sh >/dev/null 2>&1") | crontab -
```

## Restaurar (se recriar o cluster)

Pelo mesmo FAQ: aplico os Secrets da chave e reinicio o controller:

```bash
kubectl apply -f main.key
kubectl delete pod -n kube-system -l name=sealed-secrets-controller
```

O FAQ mostra duas labels (`app.kubernetes.io/name=sealed-secrets` e `name=sealed-secrets-controller`). Na minha
instalação só a segunda seleciona o Pod do controller.

## Validar

```bash
kubectl get sealedsecret -A
kubectl -n data get secret pg-nao-prod-secret               # o controller abriu o selado
ls -la /home/daniel/dev/backup/sealed-secrets-master.key    # -rw------- e atualizado hoje
crontab -l
grep -c "kind: Secret" /home/daniel/dev/backup/sealed-secrets-master.key   # >= 1, sem mostrar o conteúdo
```

## Desfazer

Apagar um `SealedSecret` do Git faz o controller remover o `Secret` gerado. A chave só deve ser apagada junto com o
cluster, depois de eu ter certeza de que os `SealedSecret` do Git não servem mais.
