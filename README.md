# CRUD de Livros com Angular

Projeto Angular para gerenciar livros de uma biblioteca usando rotas, componentes standalone, service, HttpClient, formulario reativo e API fake com json-server.

## Como executar

Instale as dependencias:

```bash
npm install
```

Execute Angular e API fake juntos:

```bash
npm run start:all
```

A aplicacao abre em:

```text
http://localhost:4200
```

A API fake abre em:

```text
http://localhost:3000/livros
```

## Questoes

Qual e a responsabilidade do componente?

O componente controla a tela, os dados exibidos nela e as acoes do usuario.

Qual e a responsabilidade do service?

O service centraliza a comunicacao com a API, fazendo as requisicoes HTTP.

Para que serve o model?

O model define o formato dos dados usados pela aplicacao.

Por que o campo id e opcional?

Porque ao cadastrar um livro novo a API fake gera o id automaticamente.

Qual metodo HTTP lista dados?

GET.

Qual metodo HTTP cadastra dados?

POST.

Qual metodo HTTP atualiza dados?

PUT.

Qual metodo HTTP exclui dados?

DELETE.

Para que serve o router-outlet?

Serve como o local em que o Angular renderiza o componente da rota ativa.

Por que precisamos usar .subscribe()?

Porque as chamadas do HttpClient retornam Observables, e a requisicao so e executada quando o Observable e assinado.
