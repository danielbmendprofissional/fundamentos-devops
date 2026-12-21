# 06 · Aplicações: esteira-api e esteira-web (Kustomize, base e overlays)

> Como as duas apps de negócio estão descritas no Git, como o Kustomize monta o YAML final por ambiente e **por
> que as duas estão `Degraded`** (e por que isso, por enquanto, é esperado). Teoria:
> [Workloads](../../0-conteudo/kubernetes/kubernetes-workloads.md),
> [Probes e resources](../../0-conteudo/kubernetes/kubernetes-probes-e-resources.md) e
> [Service](../../0-conteudo/kubernetes/kubernetes-service.md).

## A estrutura

[`apps/esteira/`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/tree/main/apps/esteira)

```text
apps/esteira/
├── api/
│   ├── base/                 deployment.yaml, service.yaml, kustomization.yaml
│   └── overlays/qa/          ingress.yaml, kustomization.yaml
└── web/
    ├── base/                 deployment.yaml, service.yaml, kustomization.yaml
    └── overlays/qa/          ingress.yaml, kustomization.yaml
```

- **`base/`**: o que é igual em **todos** os ambientes (Deployment e Service).
- **`overlays/<ambiente>/`**: só o que muda naquele ambiente (namespace, réplicas, domínio, variáveis).
- Para um novo ambiente (hml, prd): copiar a pasta `overlays/qa/` e ajustar. O ApplicationSet encontra sozinho
  (ver [App of Apps](../02-gitops-argocd/app-of-apps-and-appprojects.md)).

## Kustomize: o que é o `kustomization.yaml` e o que é um overlay

Eu já me confundi com isso duas vezes, então de uma vez:

> **Correção:** no rascunho eu anotei "o `kustomization.yaml` é só um índice, e o overlay não tem nada a ver".
> Isso está **pela metade**. Toda pasta que o Kustomize lê tem um `kustomization.yaml`, e ele lista os recursos
> daquela pasta. Mas um **overlay não é outra coisa**: é uma pasta com o **seu próprio** `kustomization.yaml` que
> aponta para a base (`resources: - ../../base`) e **muda partes dela** (patches, namespace, configMapGenerator).
> Base e overlay usam o mesmo mecanismo. Doc:
> [Declarative Management with Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/).

Exemplo real, o overlay de QA da API
([`kustomization.yaml`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/blob/main/apps/esteira/api/overlays/qa/kustomization.yaml)):

```yaml
namespace: app-esteira-qa          # joga tudo no namespace do ambiente
resources:
  - ../../base                     # traz Deployment e Service
  - ingress.yaml                   # e acrescenta o Ingress de QA
patches:
  - target: { kind: Deployment, name: api }
    patch: |-
      - op: replace
        path: /spec/replicas
        value: 2                   # base tem 3, QA usa 2
      - op: add
        path: /spec/template/spec/containers/0/env/-
        value: { name: ASPNETCORE_ENVIRONMENT, value: Qa }
```

Para ver o YAML final **sem aplicar**:

```bash
kubectl kustomize apps/esteira/api/overlays/qa
```

Conferi que ele renderiza: `Service`, `Deployment` (`replicas: 2`) e `Ingress`, todos em `app-esteira-qa`.

O overlay do `web` usa também um `configMapGenerator`: gera o ConfigMap `web-config` com `APP_RUNTIME_CONFIG` (a URL
da API) e `CSP_EXTRA_CONNECT_SRC`. O Kustomize põe um **sufixo de hash** no nome (no cluster:
`web-config-847gd4f779`) e atualiza as referências; assim, mudar a config cria um ConfigMap novo e dispara um
redeploy do Pod.

## O `Deployment`, peça por peça

(Comentários completos no arquivo. Aqui o que eu preciso lembrar.)

| Item | Valor (api / web) | Por quê |
|---|---|---|
| `replicas` | 3 na base, **2 em QA** | Se um Pod cai, outro assume. Se cair o **nó**, caem os dois (trade-off de custo). |
| `image` | `api` / `web` (placeholder) | O CI troca pelo **digest** da imagem real (`kustomize edit set image`). Ver abaixo. |
| `automountServiceAccountToken` | `false` | Se invadirem o Pod, ele não tem token para falar com a API do Kubernetes. |
| `securityContext` do Pod | `runAsNonRoot`, `seccompProfile: RuntimeDefault` | Passa no Pod Security `restricted`. O web ainda fixa `runAsUser: 101` (nginx). |
| `securityContext` do container | `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `drop: [ALL]` | Container fechado. |
| `volumes` com `emptyDir` | `/tmp` (api); `/tmp`, nginx conf e cache (web) | O sistema de arquivos é só leitura, então o app precisa de pastas graváveis. |
| `readinessProbe` | `/health` (api), `/healthz` (web) | Se falhar, o Pod **sai do Service** (para de receber tráfego), mas **não reinicia**. |
| `livenessProbe` | mesmos caminhos | Se travar, o Pod **reinicia**. |
| `resources` | api: 100m/128Mi, limite 512Mi · web: 20m/32Mi, limite 128Mi | Valores de partida; ajusto com a medição. |
| `imagePullSecrets` | `gitlab-registry` | A imagem fica no registry **privado** do GitLab. |

Detalhe do `runAsNonRoot` na API: ele **não define o usuário**. Então a imagem precisa declarar um `USER`
**numérico**. Se não declarar, o Kubernetes recusa subir o Pod.

O `Service` expõe a porta **80** e manda para a **8080** do Pod. O motivo da 8080: o container roda sem root, e
só root abre portas abaixo de 1024.

O Ingress de QA (host `esteira-qa.localhost` e `api-esteira-qa.localhost`) está explicado em
[Traefik, Ingress e TLS](../03-plataforma/traefik-ingress-and-tls.md).

## Como o Argo enxerga isso

O ApplicationSet gera, para cada pasta `apps/*/*/overlays/*`:

| Pasta | Application | Namespace |
|---|---|---|
| `apps/esteira/api/overlays/qa` | `esteira-api-qa` | `app-esteira-qa` |
| `apps/esteira/web/overlays/qa` | `esteira-web-qa` | `app-esteira-qa` |

## Por que estão `Degraded`

Fatos do cluster hoje:

```text
esteira-api-qa   Synced   Degraded
esteira-web-qa   Synced   Degraded

pod/api-...   0/1   ImagePullBackOff   (2 réplicas)
pod/web-...   0/1   ImagePullBackOff   (2 réplicas)
```

Eventos reais:

```text
Warning  FailedToRetrieveImagePullSecret  Unable to retrieve some image pull secrets (gitlab-registry); ...
Normal   BackOff                          Back-off pulling image "api"
Normal   BackOff                          Back-off pulling image "web"
```

Leitura (a primeira linha é fato; o resto é minha dedução):

1. **O `Synced` significa que o Git e o cluster estão iguais.** O Argo fez o trabalho dele.
2. O `Degraded` vem do Pod: a imagem se chama literalmente **`api`** e **`web`** (o placeholder). Não existe
   imagem com esse nome para baixar.
3. Além disso, o Secret `gitlab-registry` (credencial do registry privado) **não existe** em `app-esteira-qa`.
   Hoje o namespace só tem os Secrets de TLS (`api-tls`, `web-tls`).

Isso é **esperado** enquanto o pipeline de CI não construir a imagem real e substituir o placeholder pelo digest.
É exatamente o "próximo passo" do roteiro: subir a versão mínima funcional e plugar o template de CI/CD com a
tag `k8s-linux`.

### O que mais vai aparecer quando a imagem existir

Pelo que li nos manifestos (não vi acontecer ainda):

- A API espera o Secret **`esteira-db`** em `app-esteira-qa`. Hoje ele só existe no namespace antigo `esteira-qa`.
- A NetworkPolicy do Postgres libera o namespace antigo e o label `app: esteira-api`, que os Pods **não têm**
  (ver [NetworkPolicy](../03-plataforma/network-policies.md)).
- O Kyverno `require-app-label` exigiria a label `app`, mas as regras hoje estão inativas por um prefixo de
  namespace errado (ver [Kyverno](../03-plataforma/kyverno-policies.md)). Se eu **corrigir** o prefixo sem
  adicionar `app` nos Pods, a criação deles seria **barrada**.

Tudo isso está reunido em [07-decisoes](../07-decisoes/conventions-and-pendencies.md).

## Como validar

```bash
# renderiza todas as pastas sem aplicar
for dir in platform platform/namespaces platform/rbac platform/cert-manager platform/kyverno-policies \
           platform/network-policies platform/data/postgres \
           apps/esteira/api/overlays/qa apps/esteira/web/overlays/qa; do
  kubectl kustomize "$dir" > /dev/null && echo "OK    $dir" || echo "ERRO  $dir"
done

kubectl -n argocd get applications
kubectl -n app-esteira-qa get pods,svc,ingress
kubectl -n app-esteira-qa get events --sort-by=.lastTimestamp | tail
```

Rodei esse laço hoje: **as 9 pastas renderizam OK**. (A pasta `bootstrap` falha: ver
[instalação do Argo](../02-gitops-argocd/argocd-install-and-access.md).)

> **PENDENTE (print):** a Application `esteira-api-qa` com a árvore de recursos e o `Degraded`. Salvar em
> `img/argocd-esteira-api-degraded.png`.

## Como desfazer

A expectativa é que apagar a pasta do overlay no Git faça o ApplicationSet deixar de gerar aquela Application e,
como as geradas usam `prune: true`, o Argo remova os recursos dela. **Não testei isso** e não conferi na doc do
ApplicationSet o que acontece com a Application órfã; só faça com cuidado.
