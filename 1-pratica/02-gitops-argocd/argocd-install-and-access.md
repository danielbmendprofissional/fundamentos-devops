# 02 · Argo CD: instalação, acesso e repositório

> Como o Argo CD entrou no cluster, como abro a tela dele e como ele ganhou acesso ao repositório privado do GitLab.
> A forma como ele organiza o que lê do Git está em [App of Apps e AppProjects](app-of-apps-and-appprojects.md).

## O que é e para que uso

O **Argo CD** é o "CD" da esteira. O CI (build, teste, imagem) é no GitLab; o Argo pega os manifestos que estão no Git e
**mantém o cluster igual a eles**. Na prática:

1. **Sincroniza** Git → cluster. Se alguém muda algo na mão no cluster, ele detecta e, com `selfHeal`, desfaz.
2. **Limpa**: se eu apago um YAML do repo, ele pode apagar o recurso do cluster (com `prune`).
3. **Mostra** se os recursos subiram e se estão saudáveis (`Synced` e `Healthy`), numa tela com a árvore de recursos.
4. **Dá rollback e auditoria**, porque tudo é commit.
5. **Escala**: um Argo só gerencia dezenas de aplicações, que é o que preciso para o alvo de ~200 apps.

Teoria de GitOps e CD: [CI/CD fundamentos](../../0-conteudo/devops-cicd/ci-cd-fundamentos.md).

## Instalação

Instalei com o manifesto oficial, com `--server-side --force-conflicts`. Essas flags vêm da
[doc de instalação](https://argo-cd.readthedocs.io/en/stable/getting_started/): alguns CRDs, como o do ApplicationSet,
estouram o limite de 262 KB de anotação do `apply` normal.

```bash
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

A versão rodando é a `v3.6.6` (`quay.io/argoproj/argocd:v3.6.6`). A pasta
[`bootstrap/`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/tree/main/bootstrap) do repo guarda a versão
fixada (`ref=v3.6.6`) e o patch do `argocd-cm` (o `globalProjects`, explicado em
[App of Apps](app-of-apps-and-appprojects.md#global-apps-e-herança)). O patch foi aplicado com `kubectl patch`.

O Argo roda **dentro do cluster**, no namespace `argocd`, não como container solto no Docker Desktop.

## Abrir a tela (UI)

A tela não fica exposta no PC; abro um túnel com `port-forward`:

```bash
kubectl port-forward svc/argocd-server -n argocd 8443:443
```

Depois, `https://localhost:8443` (aceito o aviso do certificado autoassinado) e usuário `admin`.

A porta é a 8443 e não a 8080 (a da doc) porque a 8080 do PC já é do Keycloak da minha stack local. Atalho:

```bash
echo "alias argocd-ui='kubectl port-forward svc/argocd-server -n argocd 8443:443'" >> ~/.bashrc
source ~/.bashrc
# depois é só: argocd-ui
```

### Senha inicial

O Argo cria a senha de admin no primeiro start, num Secret:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

A [doc](https://argo-cd.readthedocs.io/en/stable/getting_started/) recomenda apagar esse Secret depois de trocar a
senha do admin.

### A tela

Applications, com a saúde de cada uma (as duas `Degraded` são as apps, que ainda não têm imagem):

![Applications no Argo CD, parte 1](../img/applications-1.png)

![Applications no Argo CD, parte 2](../img/applications-2.png)

## Registrar o repositório privado

O `deploy.git` no GitLab é privado, então o Argo precisa de credencial para ler. Criei um Secret comum no namespace
`argocd`, com a URL e um token de **leitura**, e coloquei nele uma label que avisa o Argo de que é uma credencial de
repositório:

```bash
kubectl -n argocd create secret generic repo-deploy-gitlab \
  --from-literal=type=git \
  --from-literal=url=https://gitlab.com/orchestration-ai/ai-pipeline/deploy.git \
  --from-literal=username=oauth2 \
  --from-literal=password='<TOKEN-DE-LEITURA>'

kubectl -n argocd label secret repo-deploy-gitlab argocd.argoproj.io/secret-type=repository
```

- O primeiro comando cria o Secret com URL e token.
- O segundo põe a label `argocd.argoproj.io/secret-type=repository`, que é o que o Argo procura para saber que o
  Secret é um repositório Git. O formato está na doc de
  [declarative setup](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/).

Em **Settings → Repositories** o repositório aparece conectado:

![Repositório conectado no Argo CD](../img/repository.png)

## Validar

```bash
kubectl -n argocd get pods                      # todos Running
kubectl -n argocd get applications              # as Applications e a saúde delas
kubectl -n argocd get secret repo-deploy-gitlab # a credencial do repo existe
```

## Desfazer

Remover o Argo é remover o namespace dele (`kubectl delete ns argocd`), mas as Applications que ele criou deixam de ser
gerenciadas. Só faço isso para recriar tudo do zero (ver [01-cluster](../01-cluster/k3d-cluster-and-nodes.md)).
