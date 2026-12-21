# 03 · Plataforma: Kyverno (regras minhas, além do Pod Security)

> O Pod Security nativo cobre segurança do container. Mas ele não sabe de **regras do meu projeto** (por exemplo,
> "proibido `:latest`"). Para isso uso o **Kyverno**. Teoria: [Segurança básica](../../0-conteudo/kubernetes/kubernetes-seguranca-basica.md).

## O que é

O Kyverno é um controle de admissão: quando alguém tenta criar ou alterar um recurso, o Kubernetes pergunta ao
Kyverno "pode?", e ele responde com base em políticas escritas em YAML. Eu uso o tipo **`ValidatingPolicy`**
(grupo `policies.kyverno.io/v1`), que escreve a regra como uma expressão CEL. Documentação:
[Validating Policy](https://kyverno.io/docs/policy-types/validating-policy/).

> **Correção:** o `ClusterPolicy` (grupo `kyverno.io/v1`) é o formato antigo. O próprio Kyverno avisa no
> terminal: "ClusterPolicy is deprecated and will be removed in a future release; migrate to ValidatingPolicy,
> MutatingPolicy, GeneratingPolicy or ImageValidatingPolicy". Por isso o repo usa `ValidatingPolicy`.

## As 3 regras que escrevi

Em [`platform/kyverno-policies/`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/tree/main/platform/kyverno-policies):

| Policy | O que exige | Por quê |
|---|---|---|
| `disallow-latest-tag` | A imagem precisa ter tag explícita e **não** pode ser `:latest`. | Imutabilidade e rastreio: no GitOps eu preciso saber **qual** versão está rodando. |
| `require-requests-limits` | Todo container precisa de `requests` de CPU e memória e `limits` de memória. | Evita um Pod comer o nó inteiro. O valor não importa, só precisa existir. |
| `require-app-label` | O Pod precisa da label `app` e ela não pode ser vazia. | As NetworkPolicies e a observabilidade dependem dessa label. |

Todas com `validationActions: [Deny]` (bloqueia de verdade, não só avisa) e `evaluation.background.enabled: true`
(também audita o que já existe, sem derrubar).

A estrutura de uma regra (da `disallow-latest-tag`):

```yaml
spec:
  validationActions: [Deny]
  matchConstraints:                 # QUANDO a regra roda: criar/atualizar Pod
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

Estado no cluster: as 3 `ValidatingPolicy` existem, todas `Deny`, e o Kyverno está na `v1.20.0`.

## O problema: as regras não pegam nenhum Pod hoje

Aqui é onde eu preciso ser honesto comigo mesmo daqui a 2 meses.

A condição de cada regra é `namespace.startsWith('esteira-')`. Mas os namespaces das apps, desde que reorganizei,
se chamam **`app-esteira-qa`** e **`app-esteira-hml`**. `'app-esteira-qa'.startsWith('esteira-')` é **falso**.

E eu tenho a prova no cluster. A `require-app-label` exige a label `app`, mas os Pods em `app-esteira-qa`
existem sem ela (`app.kubernetes.io/name=api`, nenhum `app=...`). Se a regra estivesse valendo, o Kyverno teria
**barrado** a criação deles.

Em resumo: as 3 policies estão `READY`, mas **estão inativas para as apps**. Não alterei o repo (não é a
tarefa de agora); está listado em [07-decisoes](../07-decisoes/conventions-and-pendencies.md). A correção
provável é ajustar o `matchConditions` para o prefixo certo, mas isso é decisão minha e ainda não tomada.

> **PENDENTE:** o comando que usei para **instalar o Kyverno** (namespace `kyverno`, versão `v1.20.0`) não está
> no rascunho nem no repo. Provavelmente foi Helm ou o manifesto oficial; não vou chutar. Quando eu colar o
> histórico, completo. As **policies** estão no Git (o Argo as aplica), mas o **Kyverno em si**, não.

## Como validar

```bash
kubectl -n kyverno get pods
kubectl get validatingpolicies          # READY true e ACTIONS [Deny]
```

Teste que eu quero fazer depois de corrigir o prefixo (num namespace de teste ou em `app-esteira-qa`):

```bash
kubectl -n app-esteira-qa run teste --image=nginx:latest --dry-run=server
# esperado: erro citando a regra disallow-latest-tag
```

[PENDENTE: rodar depois da correção e colar a saída].

## Como desfazer

Apagar uma policy do Git faz o Argo removê-la; sem ela, o bloqueio some. Mudar `Deny` para `Audit` em
`validationActions` mantém o relatório, sem bloquear. (A opção `Audit` existe nas ações de validação; conferi só
a presença do campo na doc, não o comportamento detalhado.)
