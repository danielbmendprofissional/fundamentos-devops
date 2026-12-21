# 04 · Segredos: Sealed Secrets e o backup da chave

> Como eu guardo senhas e tokens **dentro do Git** sem que ninguém consiga ler. E o cuidado mais importante da
> trilha toda: a chave que abre tudo isso. Teoria: [ConfigMap e Secret](../../0-conteudo/kubernetes/kubernetes-configmap-e-secret.md).

## O problema

Um `Secret` do Kubernetes guarda a senha em **base64**, que **não é criptografia**: qualquer um decodifica. Então
eu não posso commitar um `Secret` no Git. Mas no GitOps tudo precisa estar no Git. O **Sealed Secrets** resolve:

```text
  Secret (texto)  ──kubeseal──►  SealedSecret (criptografado)  ──► Git (pode ser público)
                                         │
                       só o controller dentro do cluster tem a chave para abrir
                                         ▼
                                  Secret normal no cluster
```

- A criptografia usa um **par de chaves**. A pública é usada pela CLI `kubeseal`; a **privada** só existe no
  cluster, guardada pelo controller.
- O `SealedSecret` é amarrado ao **nome e namespace** do Secret: não adianta copiá-lo para outro lugar.

Projeto: [bitnami-labs/sealed-secrets](https://github.com/bitnami-labs/sealed-secrets).

## Como está instalado

| Peça | Estado real |
|---|---|
| Controller | `sealed-secrets-controller` no namespace `kube-system`, imagem `bitnami/sealed-secrets-controller:0.27.3` |
| CLI `kubeseal` | `0.27.3` no meu Ubuntu |
| Instalação | manifesto `controller.yaml` da release `v0.27.3` (aplicado na mão, **não** está no Git) |

```bash
kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.27.3/controller.yaml
kubectl -n kube-system rollout status deployment/sealed-secrets-controller
```

Aqui a versão está **fixada** (`v0.27.3`), diferente de outras instalações do rascunho que usavam `latest`.

## Como eu criptografo uma senha

O fluxo é: gero o Secret **sem aplicá-lo** (`--dry-run=client`), passo pelo `kubeseal` e guardo só o resultado:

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

Na prática, a senha nunca é salva em arquivo: ela só passa pelo pipe. (Nos comandos acima eu troquei a senha
real por `<SENHA>`.)

Hoje existem dois `SealedSecret` no cluster, e os dois viraram `Secret` normais:

| Namespace | SealedSecret | Para quê |
|---|---|---|
| `data` | `pg-nao-prod-secret` | Usuário, senha e banco do Postgres |
| `gitlab-runner` | `gitlab-runner-secret` | Token do runner (ver [05-ci-cd](../05-ci-cd/gitlab-runner-on-kubernetes.md)) |

Por que é seguro commitar no Git (e deixar público): o `.gitignore` do repo **ignora** `*secret*.yaml`, mas
re-inclui `!*sealedsecret*.yaml`. Conferi que o `sealedsecret.yaml` do Postgres está **rastreado** pelo Git.

## O ponto crítico: a chave privada

O cluster tem uma chave de selagem (um `Secret` no `kube-system` com a label
`sealedsecrets.bitnami.com/sealed-secrets-key`). Conferi: existe uma, `sealed-secrets-keyq9fwk`, criada em
2026-12-15.

**Se o cluster for apagado, essa chave some.** Aí os `SealedSecret` que estão no Git viram lixo ilegível, porque
um cluster novo cria outra chave. Por isso eu faço **backup**.

Segundo o FAQ do projeto ("How can I do a backup of my SealedSecrets?"), o backup da chave é:

```bash
kubectl get secret -n kube-system -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml > main.key
```

> **Atenção, e uma correção que eu mesmo precisei fazer:** esse arquivo **não é criptografado**. É a **chave
> privada em texto** (dentro de um Secret, onde o valor está só em base64). Quem tiver esse arquivo abre **todos**
> os seus `SealedSecret`. Eu achei por um tempo que ele estava protegido; não está. Por isso:
>
> - ele **nunca** entra em Git (fica fora do repositório, em `/home/daniel/dev/backup/`);
> - tem permissão `600` (só eu leio), conferido: `-rw-------`;
> - se um dia eu copiar para fora da minha máquina, **preciso criptografá-lo por cima**.

### O script e o agendamento

O backup é automático, uma vez por dia. O script (`backup-sealed-secrets.sh`):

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

Por que desse jeito:

- **Arquivo temporário + `mv`**: se o `kubectl` falhar no meio, o backup bom do dia anterior não é sobrescrito
  por um arquivo vazio.
- **`grep -q "kind: Secret"`**: só troca o backup se a saída realmente tiver um Secret.
- **`PATH` e `KUBECONFIG` explícitos**: o `cron` roda com um ambiente mínimo e não conheceria o `kubectl`.

Agendamento (todo dia às 12:00), conferido com `crontab -l`:

```bash
(crontab -l 2>/dev/null | grep -v "backup-sealed-secrets.sh"; echo "0 12 * * * /home/daniel/dev/backup/backup-sealed-secrets.sh >/dev/null 2>&1") | crontab -
```

Se o Sealed Secrets estiver em outro namespace que não `kube-system`, trocar o `-n` no script.

## Como restaurar (se recriar o cluster)

Segundo o mesmo FAQ do projeto: recoloque os Secrets da chave **antes** de o controller subir, ou, se ele já
subiu, substitua os recém-criados e reinicie o controller:

```bash
kubectl apply -f main.key
kubectl delete pod -n kube-system -l name=sealed-secrets-controller
```

(O FAQ mostra duas variantes da label: `app.kubernetes.io/name=sealed-secrets` e `name=sealed-secrets-controller`.
Na minha instalação conferi que **só a segunda** seleciona o Pod do controller, a primeira não acha nada.)

> **PENDENTE:** eu **nunca testei** a restauração de verdade. Antes de confiar neste backup, o ideal é fazer o
> teste completo: recriar o cluster e ver o `SealedSecret` do Postgres virar `Secret` de novo.

## Como validar

```bash
kubectl get sealedsecret -A
kubectl -n data get secret pg-nao-prod-secret          # existe? o controller abriu o selado
ls -la /home/daniel/dev/backup/sealed-secrets-master.key   # -rw------- e atualizado hoje
crontab -l
```

(Para conferir o conteúdo do backup **sem mostrá-lo**: `grep -c "kind: Secret" <arquivo>` e esperar `>= 1`.)

## Como desfazer

Apagar um `SealedSecret` do Git faz o controller remover o `Secret` que ele gerou (comportamento que não conferi
na doc nesta versão). A chave só deve ser apagada junto com o cluster, **depois** de eu ter certeza de que os
`SealedSecret` do Git não são mais necessários.
