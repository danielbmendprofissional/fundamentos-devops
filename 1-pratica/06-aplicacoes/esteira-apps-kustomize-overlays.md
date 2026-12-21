# 06 · Aplicações: esteira-api e esteira-web (Kustomize, base e overlays)

> Como as duas apps de negócio estão descritas no Git, como o Kustomize monta o YAML final por ambiente e por que as
> duas estão `Degraded` por enquanto. Teoria: [Workloads](../../0-conteudo/kubernetes/kubernetes-workloads.md),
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
- Ambiente novo (hml, prd): copio `overlays/qa/` e ajusto. O ApplicationSet acha sozinho
  ([App of Apps](../02-gitops-argocd/app-of-apps-and-appprojects.md)).

## Kustomize: `kustomization.yaml` e overlay

Toda pasta que o Kustomize lê tem um `kustomization.yaml` que lista os recursos dela. Um **overlay** não é outra
coisa: é uma pasta com o **seu próprio** `kustomization.yaml`, que aponta para a base (`resources: - ../../base`) e
**muda partes dela** (patches, namespace, configMapGenerator). Base e overlay usam o mesmo mecanismo. Doc:
[Declarative Management with Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/).

O overlay de QA da API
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

Renderiza `Service`, `Deployment` (`replicas: 2`) e `Ingress`, todos em `app-esteira-qa`.

O overlay do `web` usa também um `configMapGenerator`: gera o ConfigMap `web-config` com `APP_RUNTIME_CONFIG` (a URL da
API) e `CSP_EXTRA_CONNECT_SRC`. O Kustomize põe um **sufixo de hash** no nome (no cluster: `web-config-847gd4f779`) e
atualiza as referências; mudar a config cria um ConfigMap novo e dispara redeploy do Pod.

## O `Deployment`, peça por peça

| Item | Valor (api / web) | Por quê |
|---|---|---|
| `replicas` | 3 na base, **2 em QA** | Se um Pod cai, outro assume. Se cair o **nó**, caem os dois (trade-off de custo). |
| `image` | `api` / `web` (placeholder) | O CI troca pelo **digest** da imagem real (`kustomize edit set image`). |
| `automountServiceAccountToken` | `false` | Se invadirem o Pod, ele não tem token para falar com a API do Kubernetes. |
| `securityContext` do Pod | `runAsNonRoot`, `seccompProfile: RuntimeDefault` | Passa no `restricted`. O web fixa `runAsUser: 101` (nginx). |
| `securityContext` do container | `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `drop: [ALL]` | Container fechado. |
| `volumes` com `emptyDir` | `/tmp` (api); `/tmp`, nginx conf e cache (web) | Sistema de arquivos só leitura: o app precisa de pastas graváveis. |
| `readinessProbe` | `/health` (api), `/healthz` (web) | Se falhar, o Pod **sai do Service**, mas **não reinicia**. |
| `livenessProbe` | mesmos caminhos | Se travar, o Pod **reinicia**. |
| `resources` | api: 100m/128Mi, limite 512Mi · web: 20m/32Mi, limite 128Mi | Valores de partida; ajusto com medição. |
| `imagePullSecrets` | `gitlab-registry` | A imagem fica no registry **privado** do GitLab. |

O `runAsNonRoot` da API não define o usuário, então a imagem precisa declarar um `USER` **numérico**; senão o
Kubernetes recusa subir o Pod.

O `Service` expõe a porta **80** e manda para a **8080** do Pod: o container roda sem root, e só root abre portas abaixo
de 1024.

O Ingress de QA (`esteira-qa.localhost` e `api-esteira-qa.localhost`) está em
[Traefik, Ingress e TLS](../03-plataforma/traefik-ingress-and-tls.md).

## Como o Argo enxerga

O ApplicationSet gera uma Application para cada pasta `apps/*/*/overlays/*`:

| Pasta | Application | Namespace |
|---|---|---|
| `apps/esteira/api/overlays/qa` | `esteira-api-qa` | `app-esteira-qa` |
| `apps/esteira/web/overlays/qa` | `esteira-web-qa` | `app-esteira-qa` |

![Árvore da Application esteira-api-qa](../img/esteira-api-qa-tree.png)

![Recursos da aplicação, com o Deployment api Degraded](../img/resourcers.png)

## Por que estão `Degraded`

```text
esteira-api-qa   Synced   Degraded
esteira-web-qa   Synced   Degraded

pod/api-...   0/1   ImagePullBackOff   (2 réplicas)
pod/web-...   0/1   ImagePullBackOff   (2 réplicas)
```

```text
Warning  FailedToRetrieveImagePullSecret  Unable to retrieve some image pull secrets (gitlab-registry); ...
Normal   BackOff                          Back-off pulling image "api"
Normal   BackOff                          Back-off pulling image "web"
```

1. `Synced` quer dizer que o Git e o cluster estão iguais: o Argo fez o trabalho dele.
2. O `Degraded` vem do Pod: as imagens se chamam literalmente **`api`** e **`web`** (o placeholder), e não existe
   imagem com esse nome.
3. O Secret `gitlab-registry` (credencial do registry privado) não existe em `app-esteira-qa`; lá só estão os Secrets de
   TLS (`api-tls`, `web-tls`).

É o esperado até o CI construir a imagem real e trocar o placeholder pelo digest. É o próximo passo: subir a versão
mínima funcional e plugar o template de CI/CD com a tag `k8s-linux`.

Quando a imagem existir, ainda vão aparecer: o Secret `esteira-db` (só existe no namespace antigo), a NetworkPolicy do
Postgres apontando para o namespace antigo e para a label `app: esteira-api`, que os Pods não têm, e o `require-app-label`
do Kyverno, que exige a label `app`. Tudo isso está em [07-decisoes](../07-decisoes/conventions-and-pendencies.md).

## Validar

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

As 9 pastas renderizam OK. A pasta `bootstrap` é a exceção
([instalação do Argo](../02-gitops-argocd/argocd-install-and-access.md)).

## Desfazer

Apagar a pasta do overlay no Git faz o ApplicationSet deixar de gerar aquela Application e, como as geradas usam
`prune: true`, o Argo remove os recursos dela.
