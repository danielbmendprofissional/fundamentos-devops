# 03 · Plataforma: Namespaces e Pod Security (nativo do Kubernetes)

> A primeira camada de segurança, que não precisa instalar nada: rótulos nos namespaces dizem **quão seguro um
> Pod precisa ser** para ser aceito. Teoria: [Segurança básica](../../0-conteudo/kubernetes/kubernetes-seguranca-basica.md).

## O que é

O **Pod Security Admission** é um controle que já vem no Kubernetes. Você coloca **labels** num namespace e o
cluster passa a avaliar todo Pod criado ali, contra um dos três perfis dos
[Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/):

| Perfil | O que exige |
|---|---|
| `privileged` | Nada. Tudo liberado. |
| `baseline` | O mínimo: proíbe escalada de privilégio, `hostNetwork`, `hostPID` etc. Ainda **permite** rodar como root. |
| `restricted` | Tudo do baseline **+** proíbe rodar como root, exige remover capabilities do Linux e ter perfil `seccomp`. |

E três **modos**, que dizem o que acontece quando o Pod viola o perfil:

| Modo | Efeito |
|---|---|
| `enforce` | **Bloqueia** a criação do Pod. |
| `warn` | Deixa criar, mas **avisa** no terminal de quem aplicou. |
| `audit` | Deixa criar e **registra** no log de auditoria. |

Cada modo também tem uma `-version`: `latest` (usa a regra da versão atual do Kubernetes) ou `v1.XX` (congela
numa versão). Fonte oficial:
[Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/).

## Como usei

Os namespaces são criados pelo Argo CD, a partir de
[`platform/namespaces/namespaces.yaml`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/blob/main/platform/namespaces/namespaces.yaml).
Dois níveis de rigor:

| Namespace | enforce | warn | audit | Por quê |
|---|---|---|---|---|
| `argocd`, `data` | `baseline` | `restricted` | (não definido) | São componentes de terceiros e o banco: bloqueio no mínimo e aviso do que ainda não é `restricted`. |
| `app-esteira-qa`, `app-esteira-hml` | `restricted` | `restricted` | `restricted` | Aplicações minhas: tudo no nível mais alto. |

Exemplo (de `app-esteira-qa`):

```yaml
labels:
  pod-security.kubernetes.io/enforce: restricted
  pod-security.kubernetes.io/enforce-version: latest
  pod-security.kubernetes.io/audit: restricted
  pod-security.kubernetes.io/warn: restricted
```

Conferi no cluster e as labels estão exatamente assim.

### O que os Pods precisam ter para passar no `restricted`

Os `Deployment`s de `api` e `web` já foram escritos pensando nisso (ver
[06-aplicacoes](../06-aplicacoes/esteira-apps-kustomize-overlays.md)):

- `runAsNonRoot: true`
- `allowPrivilegeEscalation: false`
- `capabilities.drop: ["ALL"]`
- `seccompProfile.type: RuntimeDefault`

O Postgres (`data`) também tem tudo isso, mesmo estando num namespace que só exige `baseline`.

## Por que `data` e `argocd` não são `restricted` no `enforce`

Eu não escrevi o Pod do Argo CD, e um perfil mais estrito poderia impedi-lo de subir. Por isso `enforce` em
`baseline` e `warn` em `restricted`: nada quebra, mas eu vejo o que ainda poderia melhorar. É decisão minha,
não regra da doc.

> **Atenção:** os namespaces `cert-manager`, `kyverno` e `gitlab-runner` **não têm** nenhuma label de Pod
> Security. Eles não estão no `namespaces.yaml`: foram criados pelas instalações (e o do runner pelo
> `CreateNamespace=true` do Argo). Ficam sem proteção nativa por enquanto. Anotado como pendência em
> [07-decisoes](../07-decisoes/conventions-and-pendencies.md).

## Como validar

```bash
kubectl get ns --show-labels
kubectl get ns app-esteira-qa -o jsonpath='{.metadata.labels}'
```

Para ver o `enforce` agindo, o teste é tentar criar um Pod como root num namespace `restricted` e ver o erro
`violates PodSecurity`. **Ainda não fiz esse teste**: [PENDENTE: rodar e colar a saída aqui].

## Como desfazer

Remover as labels do namespace (ou trocar `enforce` por `warn`) desliga o bloqueio sem apagar nada. Como o
namespace é gerenciado pelo Argo, a mudança precisa ser feita no Git, senão o `selfHeal` põe a label de volta.
