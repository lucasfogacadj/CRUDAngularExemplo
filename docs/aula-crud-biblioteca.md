# Aula: CRUD de Livros com Angular

## Tema

Desenvolvimento de uma aplicacao web para gerenciar livros de uma biblioteca usando Angular, rotas, componentes standalone, formulario reativo, service, HttpClient e uma API fake com json-server.

## Objetivos da aula

Ao final da aula, o estudante devera ser capaz de:

- Explicar o que significa CRUD.
- Identificar as responsabilidades de component, service, model e routes em uma aplicacao Angular.
- Executar uma aplicacao Angular integrada a uma API fake.
- Listar, cadastrar, editar e excluir livros.
- Relacionar as acoes da tela com os metodos HTTP GET, POST, PUT e DELETE.
- Entender por que chamadas HTTP no Angular usam Observable e `.subscribe()`.

## Pre-requisitos

- Nocoes basicas de HTML, CSS e TypeScript.
- Node.js instalado.
- Angular CLI instalado ou disponivel pelo projeto.
- Dependencias instaladas com `npm install`.

## Contexto do projeto

O projeto `crud-biblioteca` simula um sistema simples de biblioteca. A aplicacao permite manter um cadastro de livros com os seguintes campos:

- `id`: identificador do livro.
- `titulo`: titulo da obra.
- `autor`: autor da obra.
- `ano`: ano de publicacao.
- `preco`: preco do livro.

Os dados ficam em uma API fake criada com `json-server`, usando o arquivo `db.json`.

## Como executar

Instale as dependencias:

```bash
npm install
```

Execute a aplicacao Angular e a API fake ao mesmo tempo:

```bash
npm run start:all
```

A aplicacao estara disponivel em:

```text
http://localhost:4200
```

A API fake estara disponivel em:

```text
http://localhost:3000/livros
```

## Estrutura principal

```text
src/app/
  models/
    livro.model.ts
  services/
    livro.service.ts
  components/
    livro-list/
      livro-list.ts
      livro-list.html
      livro-list.css
    livro-form/
      livro-form.ts
      livro-form.html
      livro-form.css
  app.routes.ts
  app.config.ts
  app.html
```

## Conceito 1: O que e CRUD

CRUD e um conjunto de quatro operacoes basicas usadas em sistemas que manipulam dados:

- Create: criar um novo registro.
- Read: ler ou listar registros.
- Update: atualizar um registro existente.
- Delete: excluir um registro.

No projeto da biblioteca, essas operacoes aparecem assim:

| Operacao | Acao na tela | Metodo HTTP | Metodo no service |
| --- | --- | --- | --- |
| Create | Cadastrar livro | POST | `criar()` |
| Read | Listar livros | GET | `listar()` |
| Read | Buscar livro por id | GET | `buscarPorId()` |
| Update | Editar livro | PUT | `atualizar()` |
| Delete | Excluir livro | DELETE | `excluir()` |

## Conceito 2: Model

O model define o formato dos dados usados pela aplicacao.

Arquivo:

```text
src/app/models/livro.model.ts
```

Conteudo:

```ts
export interface Livro {
  id?: number;
  titulo: string;
  autor: string;
  ano: number;
  preco: number;
}
```

O campo `id` e opcional porque, ao cadastrar um livro novo, a API fake gera esse identificador automaticamente.

## Conceito 3: Service

O service centraliza a comunicacao com a API.

Arquivo:

```text
src/app/services/livro.service.ts
```

Responsabilidades do service:

- Guardar a URL da API.
- Fazer requisicoes HTTP.
- Retornar os dados para os componentes.
- Evitar que a logica de acesso a API fique espalhada pela aplicacao.

Exemplo:

```ts
listar(): Observable<Livro[]> {
  return this.http.get<Livro[]>(this.apiUrl);
}
```

Esse metodo usa `GET` para buscar todos os livros cadastrados na API.

## Conceito 4: Rotas

As rotas definem qual componente sera exibido para cada caminho da aplicacao.

Arquivo:

```text
src/app/app.routes.ts
```

Rotas do projeto:

```ts
export const routes: Routes = [
  { path: '', component: LivroListComponent },
  { path: 'novo', component: LivroFormComponent },
  { path: 'editar/:id', component: LivroFormComponent },
  { path: '**', redirectTo: '' }
];
```

Interpretacao:

- `/`: mostra a lista de livros.
- `/novo`: mostra o formulario para cadastrar um livro.
- `/editar/:id`: mostra o formulario para editar um livro existente.
- `**`: redireciona qualquer rota invalida para a lista.

O componente ativo e renderizado dentro do `router-outlet`.

Arquivo:

```text
src/app/app.html
```

```html
<app-navbar />

<main>
  <router-outlet />
</main>
```

## Conceito 5: Listagem de livros

O componente `LivroListComponent` exibe os livros cadastrados e permite excluir ou acessar a tela de edicao.

Arquivo:

```text
src/app/components/livro-list/livro-list.ts
```

Fluxo da listagem:

1. O componente inicia.
2. O metodo `ngOnInit()` chama `carregarLivros()`.
3. `carregarLivros()` chama `livroService.listar()`.
4. O service faz uma requisicao `GET`.
5. A resposta atualiza o array `livros`.
6. O HTML exibe os dados em uma tabela.

Trecho importante:

```ts
this.livroService.listar().subscribe({
  next: (dados) => {
    this.livros = dados;
    this.carregando = false;
  },
  error: (erro) => {
    this.erro = 'Erro ao carregar livros.';
    this.carregando = false;
    console.error(erro);
  }
});
```

O `.subscribe()` e necessario porque o `HttpClient` retorna um Observable. A requisicao HTTP e executada quando o Observable e assinado.

## Conceito 6: Formulario reativo

O componente `LivroFormComponent` e usado tanto para cadastrar quanto para editar livros.

Arquivo:

```text
src/app/components/livro-form/livro-form.ts
```

O formulario e criado com `FormBuilder`:

```ts
this.form = this.fb.group({
  titulo: ['', [Validators.required, Validators.minLength(3)]],
  autor: ['', [Validators.required, Validators.minLength(3)]],
  ano: [new Date().getFullYear(), [Validators.required, Validators.min(1)]],
  preco: [0, [Validators.required, Validators.min(0.01)]]
});
```

Cada campo possui validacoes:

- `titulo`: obrigatorio e minimo de 3 caracteres.
- `autor`: obrigatorio e minimo de 3 caracteres.
- `ano`: obrigatorio e maior que zero.
- `preco`: obrigatorio e maior que zero.

## Conceito 7: Cadastro e edicao

O metodo `salvar()` decide se deve criar ou atualizar um livro.

```ts
const requisicao = this.editando
  ? this.livroService.atualizar(this.livroId!, livro)
  : this.livroService.criar(livro);
```

Se `editando` for `true`, o sistema chama `atualizar()`.

Se `editando` for `false`, o sistema chama `criar()`.

Depois que a requisicao termina com sucesso, o usuario volta para a lista:

```ts
this.router.navigate(['/']);
```

## Conceito 8: Exclusao

Na listagem, o usuario pode excluir um livro.

Antes de excluir, o sistema pede confirmacao:

```ts
const confirmou = confirm('Deseja realmente excluir este livro?');
```

Se o usuario confirmar, o componente chama:

```ts
this.livroService.excluir(id).subscribe({
  next: () => {
    this.carregarLivros();
  },
  error: (erro) => {
    this.erro = 'Erro ao excluir livro.';
    console.error(erro);
  }
});
```

Apos excluir, a lista e carregada novamente.

## Atividade pratica

Execute o projeto e realize as seguintes tarefas:

1. Abra a lista de livros.
2. Cadastre um novo livro.
3. Edite o preco de um livro existente.
4. Exclua um livro.
5. Abra `db.json` e verifique se os dados foram alterados.

## Desafio

Implemente uma melhoria no projeto:

- Adicionar um campo `categoria` ao livro.
- Atualizar o model.
- Atualizar o formulario.
- Atualizar a tabela da listagem.
- Atualizar os dados iniciais em `db.json`.

## Perguntas para fixacao

1. Qual e a responsabilidade de um componente?
2. Por que criamos um service?
3. Para que serve o model?
4. Por que o `id` do livro e opcional?
5. Qual metodo HTTP e usado para listar dados?
6. Qual metodo HTTP e usado para cadastrar dados?
7. Qual metodo HTTP e usado para atualizar dados?
8. Qual metodo HTTP e usado para excluir dados?
9. Para que serve o `router-outlet`?
10. Por que usamos `.subscribe()` nas chamadas HTTP?

## Fechamento

Nesta aula, o estudante viu como uma aplicacao Angular pode consumir uma API, organizar responsabilidades entre model, service, componentes e rotas, alem de aplicar as quatro operacoes fundamentais de um CRUD.
