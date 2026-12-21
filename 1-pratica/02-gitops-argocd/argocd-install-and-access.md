# 02 · Argo CD: instalação, acesso e repositório

> Como o Argo CD entrou no cluster, como eu abro a tela dele e como ele ganhou acesso ao repositório privado
> do GitLab. Como ele organiza o que lê do Git está em
> [App of Apps e AppProjects](app-of-apps-and-appprojects.md).

## O que é e para que eu uso

O **Argo CD** é o "CD" da esteira. O CI (build, teste, imagem) é no GitLab; o Argo pega os manifestos que estão
no Git e **mantém o cluster igual a eles**. Na prática, para mim, ele faz:

1. **Sincroniza** Git → cluster. Se alguém muda algo na mão no cluster, ele detecta e (com `selfHeal`) desfaz.
2. **Limpa**: se eu apago um YAML do repo, ele pode apagar o recurso do cluster (com `prune`).
3. **Mostra** se os recursos subiram e se estão saudáveis (`Synced` e `Healthy`), numa tela com a árvore de
   recursos.
4. **Dá rollback e auditoria** de graça, porque tudo é commit.
5. **Escala**: um Argo só gerencia dezenas de aplicações. É o que eu preciso para o alvo de ~200 apps.

Teoria geral de GitOps e CD: [CI/CD fundamentos](../../0-conteudo/devops-cicd/ci-cd-fundamentos.md).

## Como foi instalado

O repo tem uma pasta [`bootstrap/`](https://gitlab.com/orchestration-ai/ai-pipeline/deploy/-/tree/main/bootstrap)
com um `kustomization.yaml` que:

1. baixa a instalação oficial do Argo CD **fixada na versão `v3.6.6`**
   (`github.com/argoproj/argo-cd//manifests/cluster-install?ref=v3.6.6`), e
2. aplica por cima um remendo (patch) no `ConfigMap argocd-cm` (explicado em
   [App of Apps e AppProjects](app-of-apps-and-appprojects.md#global-apps-e-herança)).

A versão rodando bate com o repo:

```text
quay.io/argoproj/argocd:v3.6.6
```

> **Correção:** no começo, no rascunho, eu instalei apontando para a URL `stable` do Argo
> (`.../argo-cd/stable/manifests/install.yaml`). Isso instala "a versão mais nova no dia", e uma reinstalação
> daqui a 3 meses pode trazer outra versão sem eu perceber. O repo atual usa a versão **fixada** (`v3.6.6`), que
> é o certo para algo versionado em Git. A flag `--server-side --force-conflicts` que usei vem da própria
> [doc de instalação](https://argo-cd.readthedocs.io/en/stable/getting_started/): alguns CRDs (como o do
> ApplicationSet) estouram o limite de 262 KB de anotação do `apply` normal.

> **PENDENTE:** o comando exato que usei para aplicar a pasta `bootstrap/` (provavelmente
> `kubectl apply --server-side --force-conflicts -k bootstrap/`) eu não tenho registrado. Quando eu confirmar,
> coloco aqui.

> **Atenção, achado de hoje:** rodei `kubectl kustomize bootstrap` (kubectl `v1.37.4`, Kustomize `v5.8.1`) e
> **deu erro**:
>
> ```text
> error: no resource matches strategic merge patch "ConfigMap.v1.[noGrp]/argocd-cm.argocd":
> no matches for Id ConfigMap.v1.[noGrp]/argocd-cm.argocd; failed to find unique target for patch
> ```
>
> A base remota (`ref=v3.6.6`) renderiza sozinha e o `argocd-cm` está nela **sem namespace**; o meu patch
> declara `namespace: argocd`. Minha **hipótese** (não confirmada na doc do Kustomize) é que o Kustomize procura o
> alvo do patch antes de aplicar o `namespace:` da raiz, e por isso não acha. Ou seja, o `bootstrap/` como está
> no Git provavelmente **não aplica** sozinho o patch do `globalProjects`. O `argocd-cm` do cluster **tem** o
> patch (conferi), então ele entrou por outro caminho (manual). Não alterei o repo; está em
> [07-decisoes](../07-decisoes/conventions-and-pendencies.md).

O Argo roda **dentro do cluster**, no namespace `argocd`, não como container solto no Docker Desktop.

## Acessar a tela (UI)

A tela não fica exposta no meu PC; eu abro um túnel com `port-forward`:

```bash
kubectl port-forward svc/argocd-server -n argocd 8443:443
```

Depois abro `https://localhost:8443` (aceito o aviso do certificado autoassinado). Usuário: `admin`.

**Por que 8443 e não 8080 (a porta que a doc mostra):** a 8080 do meu PC já está ocupada pelo container do
Keycloak da minha stack local do Docker (conferi no `docker ps`). Para não digitar isso toda vez, tenho um alias:

```bash
echo "alias argocd-ui='kubectl port-forward svc/argocd-server -n argocd 8443:443'" >> ~/.bashrc
source ~/.bashrc
# depois é só: argocd-ui
```

### Senha inicial

O Argo cria uma senha de admin no primeiro start, dentro de um Secret:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

Segundo a [doc](https://argo-cd.readthedocs.io/en/stable/getting_started/), esse Secret deve ser apagado depois
que a senha de admin for trocada. Eu **ainda não conferi** se já troquei a senha e apaguei o Secret.

> **PENDENTE (print):** a tela inicial do Argo com todas as Applications. Salvar em `img/argocd-applications.png`
> e referenciar aqui.

## Registrar o repositório privado

O repo `deploy.git` no GitLab é privado, então o Argo precisa de credencial para ler. Eu criei um Secret comum
no namespace `argocd`, com a URL e um token de **leitura**, e colei nele uma label que avisa o Argo de que ele é
uma credencial de repositório:

```bash
kubectl -n argocd create secret generic repo-deploy-gitlab \
  --from-literal=type=git \
  --from-literal=url=https://gitlab.com/orchestration-ai/ai-pipeline/deploy.git \
  --from-literal=username=oauth2 \
  --from-literal=password='<TOKEN-DE-LEITURA>'

kubectl -n argocd label secret repo-deploy-gitlab argocd.argoproj.io/secret-type=repository
```

O que cada comando faz:

- O primeiro cria o Secret com URL e token.
- O segundo põe a label `argocd.argoproj.io/secret-type=repository`. É ela que o Argo procura para saber que
  aquele Secret é um repositório Git. Formato descrito em
  [declarative setup](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/).

Conferi no cluster: o Secret `repo-deploy-gitlab` existe com esse tipo.

> **Atenção:** esse Secret foi criado **na mão**, não está no Git. Se eu recriar o cluster, preciso refazer.
> Uma melhoria futura é guardá-lo como `SealedSecret`, igual aos outros (ver
> [04-dados-segredos](../04-dados-segredos/sealed-secrets-and-key-backup.md)). Não mudei isso, só registrei.

## Como validar

```bash
kubectl -n argocd get pods                      # todos Running
kubectl -n argocd get applications              # lista das Applications e a saúde
kubectl -n argocd get secret repo-deploy-gitlab # a credencial do repo existe
```

## Como desfazer

Remover o Argo é remover o namespace dele (`kubectl delete ns argocd`), mas as Applications que ele criou deixam
de ser gerenciadas. Só faço isso se eu for recriar tudo do zero (ver
[01-cluster](../01-cluster/k3d-cluster-and-nodes.md)).
