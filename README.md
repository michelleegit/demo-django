# demo-django

Projeto desenvolvido seguindo o roteiro "Construindo um site com Django + Tailwind + Docker" — até a parte 6.

- Aluna: Michelle de Oliveira Pinheiro
- Disciplina: BCC481 – Programação Web
- Professora: Aline Brito

## Sobre o projeto

Site simples feito em Django 5.1, estilizado com Tailwind CSS (via CDN), com dados salvos em SQLite e executado dentro de um container Docker. A página inicial lista as mensagens cadastradas pelo painel administrativo ou pelo formulário disponível no próprio site, mostrando o autor, a categoria e as tags de cada uma.

O projeto também permite cadastrar, editar e remover mensagens diretamente pela interface pública.

## O que foi feito

### Parte 2

- Novo campo no modelo: o modelo `Mensagem` ganhou o campo `autor` (padrão "Anônimo"), com migração gerada e aplicada no banco (`0002_mensagem_autor`). O autor aparece na página inicial e pode ser preenchido pelo painel admin.
- Nova página: criada a página `/sobre/`, seguindo o fluxo rota → view → template (`home/urls.py`, `home/views.py` e `templates/home/sobre.html`), com link no menu da página inicial.
- Novo visual: o gradiente de fundo da página inicial foi trocado por tons de verde (`emerald` e `teal`).

### Parte 3 — relacionamento um-para-muitos (1:N)

- Novo modelo `Categoria`, com o campo `nome` (único) e ordenação alfabética.
- O modelo `Mensagem` ganhou o campo `categoria`, um `ForeignKey` para `Categoria` com `on_delete=SET_NULL`, `null=True`, `blank=True` e `related_name="mensagens"`. Assim, apagar uma categoria não apaga as mensagens, e `categoria.mensagens.all()` lista as mensagens de uma categoria.
- Migração gerada e aplicada (`0003_categoria_mensagem_categoria`).
- Painel admin: `Categoria` foi registrada, e a lista de mensagens passou a mostrar a coluna de categoria e um filtro por categoria.
- Página inicial: cada mensagem exibe um selo com o nome da categoria, protegido por `{% if m.categoria %}` para mensagens sem categoria.
- Testado o relacionamento inverso pelo shell do Django (`categoria.mensagens.all()` e `.count()`).

### Parte 4 — relacionamento muitos-para-muitos (N:N)

- Novo modelo `Tag`, com o campo `nome` do tipo `SlugField` (único).
- O modelo `Mensagem` ganhou um `ManyToManyField` para `Tag` com `blank=True` e `related_name="mensagens"`. O Django criou automaticamente a tabela intermediária `home_mensagem_tags`, que guarda os pares (mensagem, tag).
- Migração gerada e aplicada (`0004_tag_mensagem_tags`).
- Painel admin: `Tag` foi registrada, o filtro lateral da lista de mensagens ganhou "tags" e o campo de tags usa `filter_horizontal`, com dois painéis (disponíveis e escolhidas).
- Dados inseridos pelo shell do Django, usando a API do ORM: criação de tags com `create` e `get_or_create`, criação de mensagem com categoria e associação de tags com `tags.add()`.
- Página inicial: as tags de cada mensagem aparecem abaixo do conteúdo, no formato `#tag`, protegidas por `{% if m.tags.all %}`.

### Parte 5 — formulário e cadastro de mensagens

- Criado `MensagemForm` em `home/forms.py`, utilizando `ModelForm` para gerar o formulário a partir do modelo `Mensagem`.
- Adicionado o campo `tags` ao formulário para permitir informar tags como texto, separadas por vírgulas.
- Criada a view `nova_mensagem`, responsável por exibir o formulário e processar os dados enviados pelo método POST.
- Implementada a validação dos dados com `form.is_valid()` e o salvamento da mensagem no banco de dados com `form.save()`.
- Implementada a criação e associação das tags informadas, utilizando `slugify`, `get_or_create()` e `mensagem.tags.add()`, evitando a duplicação de tags já existentes.
- Criada a rota `/nova/` e o template `templates/home/nova.html`, com formulário HTML, proteção CSRF e exibição de erros de validação.
- Adicionado à página inicial um link para cadastrar novas mensagens.
- Implementada uma mensagem de confirmação usando o framework de mensagens do Django. A confirmação aparece após o cadastro e desaparece depois de atualizar a página.
- Testado o cadastro de mensagens, a validação dos campos e o reaproveitamento de tags existentes.

### Parte 6 — edição e remoção de mensagens (Update e Delete)

- Criada a função auxiliar `_aplicar_tags()` em `home/views.py`, responsável por substituir as tags associadas a uma mensagem. A função utiliza `mensagem.tags.clear()`, `slugify()`, `get_or_create()` e `mensagem.tags.add()`.
- Refatorada a view `nova_mensagem` para reutilizar `_aplicar_tags()`, evitando repetição de código no tratamento das tags.
- Criada a view `editar_mensagem`, que utiliza `get_object_or_404()` para localizar a mensagem e `MensagemForm(instance=mensagem)` para carregar os dados existentes no formulário.
- Implementado o preenchimento inicial do campo de tags com as tags já associadas à mensagem, permitindo editá-las junto com os demais campos.
- Após a validação do formulário, as alterações são salvas e as tags são atualizadas. Uma mensagem de confirmação é exibida ao usuário.
- Criada a rota `/mensagens/<id>/editar/` e o template `templates/home/editar.html`.
- Criada a view `remover_mensagem`, que localiza a mensagem com `get_object_or_404()` e realiza a exclusão somente quando recebe uma requisição POST.
- Criada uma página de confirmação antes da exclusão, com as opções de confirmar ou cancelar a operação.
- Criada a rota `/mensagens/<id>/remover/` e o template `templates/home/remover.html`.
- Adicionados os links de edição e remoção em cada mensagem exibida na página inicial.
- Utilizado o mecanismo de mensagens do Django para informar quando uma mensagem é atualizada ou removida.
- Testadas a edição de mensagens, a atualização das tags, o cancelamento da remoção, a confirmação da exclusão e a resposta 404 ao acessar uma mensagem inexistente.

## Como executar

```bash
docker compose up --build
```

O site fica em http://localhost:8000, o formulário de cadastro em http://localhost:8000/nova/ e o painel administrativo em http://localhost:8000/admin/.

Para parar o projeto, use `Ctrl+C` e depois:

```bash
docker compose down
```

## Sistema em execução

### Página inicial

![Página inicial do projeto](docs/images/pagina-inicial.png)

### Listagem de mensagens

![Listagem de mensagens com categorias e tags](docs/images/lista-de-mensagens.png)

### Formulário de cadastro

![Validação do formulário de cadastro](docs/images/validacao-do-formulario.png)

### Gerenciamento de tags

![Tags cadastradas no painel administrativo do Django](docs/images/tags-no-painel-admin.png)

### Edição de mensagem

![Formulário de edição de mensagem preenchido](docs/images/edicao-de-mensagem.png)

### Confirmação de remoção

![Tela de confirmação da remoção de mensagem](docs/images/confirmacao-de-remocao.png)