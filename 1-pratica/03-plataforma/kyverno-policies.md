# 03 · Plataforma: Kyverno

> O Pod Security nativo cobre segurança do container, mas não sabe de regras do projeto (por exemplo, "proibido
> `:latest`"). Para isso uso o **Kyverno**. Teoria: [Segurança básica](../../0-conteudo/kubernetes/kubernetes-seguranca-basica.md).

## O que é

O Kyverno é um controle de admissão: quando alguém cria ou altera um recurso, o Kubernetes pergunta a ele "pode?", e ele
responde com base em políticas escritas em YAML. Uso o tipo **`ValidatingPolicy`** (grupo `policies.kyverno.io/v1`), que
escreve a regra como expressão CEL. Doc: [Validating Policy](https://kyverno.io/docs/policy-types/validating-policy/).

O `ClusterPolicy` (grupo `kyverno.io/v1`) é o formato antigo. O próprio Kyverno avisa no terminal que ele está
deprecado e que se deve migrar para `ValidatingPolicy` e semelhantes. Por isso o repo usa `ValidatingPolicy`.

## Instalação

O Kyverno foi instalado com **Helm**: release `kyverno` no namespace `kyverno`, chart `3.10.0`, app `v1.20.0`. As
**policies** estão no Git e o Argo as aplica; o Kyverno em si não.

## As 3 regras

Em [`platform/kyverno-policies/`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/tree/main/platform/kyverno-policies):

| Policy | O que exige | Por quê |
|---|---|---|
| `disallow-latest-tag` | A imagem precisa ter tag explícita e **não** pode ser `:latest`. | No GitOps preciso saber **qual** versão está rodando. |
| `require-requests-limits` | Todo container precisa de `requests` de CPU e memória e `limits` de memória. | Evita um Pod consumir o nó inteiro. O valor não importa, só precisa existir. |
| `require-app-label` | O Pod precisa da label `app` e ela não pode ser vazia. | As NetworkPolicies e a observabilidade dependem dessa label. |

Todas com `validationActions: [Deny]` (bloqueia de verdade) e `evaluation.background.enabled: true` (também audita o que
já existe, sem derrubar).

A estrutura de uma regra (da `disallow-latest-tag`):

```yaml
spec:
  validationActions: [Deny]
  matchConstraints:                 # QUANDO roda: criar ou atualizar Pod
    resourceRules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["pods"]
  matchConditions:                  # EM QUAIS namespaces
    - name: only-esteira-namespaces
      expression: "object.metadata.namespace.startsWith('esteira-')"
  validations:                      # O QUE precisa ser verdade
    - expression: "object.spec.containers.all(c, !c.image.endsWith(':latest'))"
      message: "O uso da tag ':latest' não é permitido nos ambientes gerenciados."
```

No cluster, as 3 `ValidatingPolicy` existem, todas `Deny`.

## Testes

Um Pod com `nginx:latest`, com `--dry-run=server` e uma spec que já passa no Pod Security `restricted`:

```bash
kubectl -n <namespace> run teste-latest --image=nginx:latest --restart=Never --dry-run=server \
  --overrides='{"spec":{"securityContext":{"runAsNonRoot":true,"runAsUser":101,"seccompProfile":{"type":"RuntimeDefault"}},"containers":[{"name":"teste-latest","image":"nginx:latest","securityContext":{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]}}}]}}'
```

| Namespace | Resultado |
|---|---|
| `esteira-qa` | **Negado**: `Policy require-app-label failed: A label 'metadata.labels.app' é obrigatória.` |
| `app-esteira-qa` | **Aceito**: `pod/teste-latest` |

As regras só valem para namespaces cujo nome **começa com `esteira-`**. O `esteira-qa` (nome antigo) casa; o
`app-esteira-qa` não. Isso está nas pendências de [07-decisoes](../07-decisoes/conventions-and-pendencies.md).

## Validar

```bash
kubectl -n kyverno get pods
kubectl get validatingpolicies          # as 3, com ACTIONS [Deny]
helm list -n kyverno                    # release kyverno, chart 3.10.0
```

## Desfazer

Apagar uma policy do Git faz o Argo removê-la e o bloqueio some. Trocar `Deny` por `Audit` em `validationActions` mantém
o relatório sem bloquear.
