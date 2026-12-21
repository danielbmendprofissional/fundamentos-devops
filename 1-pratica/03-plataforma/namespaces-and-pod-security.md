# 03 · Plataforma: Namespaces e Pod Security

> A primeira camada de segurança, que não precisa instalar nada: labels nos namespaces dizem **quão seguro um Pod
> precisa ser** para ser aceito. Teoria: [Segurança básica](../../0-conteudo/kubernetes/kubernetes-seguranca-basica.md).

## O que é

O **Pod Security Admission** já vem no Kubernetes. Coloco **labels** num namespace e o cluster avalia todo Pod criado
ali contra um dos três perfis dos
[Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/):

| Perfil | O que exige |
|---|---|
| `privileged` | Nada. Tudo liberado. |
| `baseline` | O mínimo: proíbe escalada de privilégio, `hostNetwork`, `hostPID` etc. Ainda **permite** rodar como root. |
| `restricted` | Tudo do baseline **mais** proibir rodar como root, exigir remover capabilities do Linux e ter perfil `seccomp`. |

E três **modos**, que dizem o que acontece quando o Pod viola o perfil:

| Modo | Efeito |
|---|---|
| `enforce` | **Bloqueia** a criação do Pod. |
| `warn` | Deixa criar e **avisa** no terminal de quem aplicou. |
| `audit` | Deixa criar e **registra** no log de auditoria. |

Cada modo tem também uma `-version`: `latest` (regra da versão atual do Kubernetes) ou `v1.XX` (congela numa versão).
Fonte: [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/).

## Como uso

Os namespaces são criados pelo Argo CD a partir de
[`platform/namespaces/namespaces.yaml`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/blob/main/platform/namespaces/namespaces.yaml),
com dois níveis de rigor:

| Namespace | enforce | warn | audit | Por quê |
|---|---|---|---|---|
| `argocd`, `data` | `baseline` | `restricted` | (não definido) | Componentes de terceiros e o banco: bloqueio no mínimo e aviso do que ainda não é `restricted`. |
| `app-esteira-qa`, `app-esteira-hml` | `restricted` | `restricted` | `restricted` | Aplicações minhas: tudo no nível mais alto. |

Exemplo, de `app-esteira-qa`:

```yaml
labels:
  pod-security.kubernetes.io/enforce: restricted
  pod-security.kubernetes.io/enforce-version: latest
  pod-security.kubernetes.io/audit: restricted
  pod-security.kubernetes.io/warn: restricted
```

### O que o Pod precisa ter para passar no `restricted`

Os `Deployment`s de `api` e `web` já foram escritos para isso
([06-aplicacoes](../06-aplicacoes/esteira-apps-kustomize-overlays.md)):

- `runAsNonRoot: true`
- `allowPrivilegeEscalation: false`
- `capabilities.drop: ["ALL"]`
- `seccompProfile.type: RuntimeDefault`

O Postgres também tem tudo isso, mesmo num namespace que só exige `baseline`.

`argocd` e `data` ficam em `baseline` no `enforce` porque o Pod do Argo CD não é meu e um perfil mais estrito poderia
impedir que ele suba. Com `warn: restricted` eu ainda vejo o que poderia melhorar.

## Teste

Um Pod que roda como root, criado em `app-esteira-qa` com `--dry-run=server` (o servidor avalia a admissão, sem criar
nada):

```bash
kubectl -n app-esteira-qa run teste-root --image=busybox:1.36 --restart=Never --dry-run=server
```

```text
Error from server (Forbidden): pods "teste-root" is forbidden: violates PodSecurity "restricted:latest":
allowPrivilegeEscalation != false, unrestricted capabilities, runAsNonRoot != true, seccompProfile
```

## Validar

```bash
kubectl get ns --show-labels
kubectl get ns app-esteira-qa -o jsonpath='{.metadata.labels}'
```

## Desfazer

Remover as labels do namespace, ou trocar `enforce` por `warn`, desliga o bloqueio sem apagar nada. Como o namespace é
gerenciado pelo Argo, a mudança tem que ser feita no Git; senão o `selfHeal` põe a label de volta.
