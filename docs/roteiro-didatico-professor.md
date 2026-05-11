# Roteiro didatico para o professor

## Aula

CRUD de Livros com Angular.

## Publico-alvo

Estudantes iniciando desenvolvimento web com Angular, TypeScript e consumo de APIs HTTP.

## Duracao sugerida

2 aulas de 50 minutos ou 1 aula estendida de 100 minutos.

## Objetivo pedagogico

Conduzir os estudantes na compreensao de uma aplicacao Angular organizada em componentes, rotas, model e service, relacionando a interface da aplicacao com as operacoes CRUD realizadas por uma API fake.

## Preparacao antes da aula

Antes de iniciar, confirme que:

- O projeto esta aberto no editor.
- As dependencias foram instaladas com `npm install`.
- O arquivo `db.json` existe na raiz do projeto.
- O script `npm run start:all` executa Angular e json-server juntos.
- A aplicacao abre em `http://localhost:4200`.
- A API abre em `http://localhost:3000/livros`.

## Materiais

- Projeto `crud-biblioteca`.
- Terminal.
- Navegador.
- Editor de codigo.
- Arquivo `docs/aula-crud-biblioteca.md` como material de apoio para os alunos.

## Sequencia da aula

### 1. Abertura e contextualizacao - 10 min

Comece perguntando:

- Onde encontramos sistemas de cadastro no cotidiano?
- Que informacoes um sistema de biblioteca precisa guardar?
- O que acontece quando cadastramos, editamos ou removemos dados em um sistema?

Explique que a aula vai usar um exemplo pequeno, mas completo: uma biblioteca com cadastro de livros.

Apresente a ideia de CRUD:

- Create: cadastrar.
- Read: listar ou consultar.
- Update: alterar.
- Delete: excluir.

Conecte cada operacao a uma acao da aplicacao:

- Cadastrar livro.
- Ver lista de livros.
- Editar livro.
- Excluir livro.

### 2. Execucao do projeto - 10 min

No terminal, execute:

```bash
npm run start:all
```

Mostre aos alunos:

- Aplicacao Angular em `http://localhost:4200`.
- API fake em `http://localhost:3000/livros`.

Explique que o Angular cuida da interface e o `json-server` simula o backend.

Pergunta de verificacao:

- Se a tela nao carregar dados, qual parte pode estar com problema: Angular, API ou os dois?

Resposta esperada:

- Pode ser a API, a URL do service, ou a aplicacao Angular. O primeiro teste deve ser abrir `http://localhost:3000/livros`.

### 3. Exploracao da estrutura - 15 min

Abra a pasta `src/app`.

Mostre os arquivos principais:

- `models/livro.model.ts`
- `services/livro.service.ts`
- `components/livro-list`
- `components/livro-form`
- `app.routes.ts`
- `app.config.ts`
- `app.html`

Explique a responsabilidade de cada parte:

| Parte | Responsabilidade |
| --- | --- |
| Model | Define o formato dos dados |
| Service | Centraliza a comunicacao HTTP |
| Component | Controla uma tela ou parte da tela |
| Template HTML | Exibe os dados e recebe acoes do usuario |
| Routes | Define a navegacao |
| App config | Registra providers como router e HttpClient |

Pergunta de verificacao:

- Por que nao colocamos todas as chamadas HTTP diretamente no componente?

Resposta esperada:

- Para manter o codigo organizado, reutilizavel e mais facil de manter.

### 4. Model e dados da API - 10 min

Abra:

```text
src/app/models/livro.model.ts
```

Explique a interface `Livro`:

```ts
export interface Livro {
  id?: number;
  titulo: string;
  autor: string;
  ano: number;
  preco: number;
}
```

Depois abra:

```text
db.json
```

Mostre que os dados da API seguem o mesmo formato do model.

Pergunta de verificacao:

- Por que `id` aparece como opcional no TypeScript?

Resposta esperada:

- Porque, ao cadastrar um livro novo, o `json-server` gera o `id` automaticamente.

### 5. Service e metodos HTTP - 15 min

Abra:

```text
src/app/services/livro.service.ts
```

Mostre a URL:

```ts
private readonly apiUrl = 'http://localhost:3000/livros';
```

Explique os metodos:

- `listar()`: busca todos os livros com GET.
- `buscarPorId(id)`: busca um livro especifico com GET.
- `criar(livro)`: cadastra com POST.
- `atualizar(id, livro)`: atualiza com PUT.
- `excluir(id)`: remove com DELETE.

Use a tabela:

| Metodo no service | Metodo HTTP | Quando e usado |
| --- | --- | --- |
| `listar()` | GET | Ao abrir a lista |
| `buscarPorId()` | GET | Ao abrir a edicao |
| `criar()` | POST | Ao cadastrar |
| `atualizar()` | PUT | Ao editar |
| `excluir()` | DELETE | Ao excluir |

Pergunta de verificacao:

- Se o botao "Excluir" chama o service, qual metodo HTTP deve chegar na API?

Resposta esperada:

- DELETE.

### 6. Listagem de livros - 15 min

Abra:

```text
src/app/components/livro-list/livro-list.ts
```

Mostre o fluxo:

1. `ngOnInit()` executa quando o componente inicia.
2. `carregarLivros()` chama o service.
3. O service busca dados na API.
4. O resultado preenche o array `livros`.
5. O template mostra os livros na tabela.

Abra:

```text
src/app/components/livro-list/livro-list.html
```

Destaque:

- `@if` para estados de erro, carregamento e lista vazia.
- `@for` para repetir as linhas da tabela.
- `routerLink` para navegar ate o formulario.
- `(click)="excluir(livro.id)"` para executar a exclusao.

Pergunta de verificacao:

- O que acontece depois que um livro e excluido com sucesso?

Resposta esperada:

- A lista e carregada novamente com `carregarLivros()`.

### 7. Formulario de cadastro e edicao - 20 min

Abra:

```text
src/app/components/livro-form/livro-form.ts
```

Explique que o mesmo componente faz duas tarefas:

- Cadastrar quando a rota e `/novo`.
- Editar quando a rota e `/editar/:id`.

Mostre:

```ts
const id = this.route.snapshot.paramMap.get('id');
```

Explique que a presenca do `id` muda o modo do formulario para edicao.

Destaque a criacao do formulario:

```ts
this.form = this.fb.group({
  titulo: ['', [Validators.required, Validators.minLength(3)]],
  autor: ['', [Validators.required, Validators.minLength(3)]],
  ano: [new Date().getFullYear(), [Validators.required, Validators.min(1)]],
  preco: [0, [Validators.required, Validators.min(0.01)]]
});
```

Abra:

```text
src/app/components/livro-form/livro-form.html
```

Mostre:

- `[formGroup]="form"`
- `formControlName`
- `(ngSubmit)="salvar()"`
- Mensagens de validacao.
- Botao que muda entre "Cadastrar" e "Atualizar".

Pergunta de verificacao:

- Como o metodo `salvar()` sabe se deve cadastrar ou atualizar?

Resposta esperada:

- Pela variavel `editando`. Se ela for verdadeira, chama `atualizar`; caso contrario, chama `criar`.

### 8. Pratica guiada - 20 min

Peca aos alunos que realizem:

1. Cadastrar um novo livro.
2. Confirmar que ele aparece na lista.
3. Abrir `db.json` e localizar o novo registro.
4. Editar o preco do livro.
5. Excluir o livro cadastrado.

Enquanto circula pela sala, observe:

- Se a API esta rodando.
- Se os estudantes entendem a diferenca entre tela e backend.
- Se conseguem relacionar botoes com metodos do service.
- Se percebem que o `db.json` muda apos as operacoes.

### 9. Desafio - 15 min

Proponha o desafio:

Adicionar o campo `categoria` ao cadastro de livros.

Oriente a turma a alterar:

- `src/app/models/livro.model.ts`
- `src/app/components/livro-form/livro-form.ts`
- `src/app/components/livro-form/livro-form.html`
- `src/app/components/livro-list/livro-list.html`
- `db.json`

Antes de programar, peca que os alunos respondam:

- Em quais partes da aplicacao esse campo precisa aparecer?
- O campo precisa de validacao?
- O campo deve aparecer na tabela?

### 10. Fechamento - 10 min

Retome os pontos principais:

- CRUD e a base de muitos sistemas.
- Componentes cuidam da tela.
- Services cuidam da comunicacao com APIs.
- Models ajudam a organizar o formato dos dados.
- Rotas permitem navegar entre telas.
- Formularios reativos permitem validar e controlar entrada de dados.
- Metodos HTTP representam operacoes diferentes.

Finalize com uma pergunta:

- Se trocarmos o `json-server` por uma API real, quais partes do Angular provavelmente precisariam mudar?

Resposta esperada:

- Principalmente a URL e talvez os formatos esperados pelo service. Os componentes podem continuar parecidos se o contrato da API for mantido.

## Avaliacao sugerida

Durante a aula, avalie se o estudante consegue:

- Executar a aplicacao.
- Explicar o papel do service.
- Identificar qual metodo HTTP corresponde a cada operacao.
- Cadastrar, editar e excluir um livro.
- Alterar o projeto para incluir um novo campo.

## Erros comuns e como conduzir

| Erro | Possivel causa | Intervencao |
| --- | --- | --- |
| Lista nao carrega | API fake nao esta rodando | Abrir `http://localhost:3000/livros` |
| Erro ao salvar | Campo invalido ou API parada | Verificar mensagens e terminal |
| Edicao nao carrega | ID invalido na rota | Conferir URL `/editar/:id` |
| Exclusao nao atualiza tela | Lista nao foi recarregada | Revisar `carregarLivros()` apos delete |
| Erro de importacao | Modulo ou classe nao importados | Conferir imports do componente |

## Tarefa para casa

Implementar pelo menos uma das melhorias abaixo:

- Campo `categoria`.
- Campo `disponivel` para indicar se o livro esta disponivel para emprestimo.
- Filtro por titulo.
- Ordenacao por ano.
- Mensagem de sucesso apos cadastro, edicao ou exclusao.

## Checklist do professor

- [ ] Projeto executado com Angular e json-server.
- [ ] Conceito de CRUD explicado.
- [ ] Estrutura do projeto apresentada.
- [ ] Model explicado.
- [ ] Service explicado.
- [ ] Rotas explicadas.
- [ ] Listagem demonstrada.
- [ ] Formulario demonstrado.
- [ ] Pratica guiada realizada.
- [ ] Desafio proposto.
- [ ] Fechamento feito com perguntas de revisao.
