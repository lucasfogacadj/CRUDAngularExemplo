# Detalhes: Filtro por titulo

## Objetivo

Adicionar na tela de listagem de livros um campo de busca que permite filtrar os registros pelo titulo.

Essa melhoria ajuda o usuario a encontrar um livro sem precisar percorrer toda a tabela manualmente.

## Onde foi implementado

A funcionalidade foi implementada no componente de listagem:

```text
src/app/components/livro-list/
  livro-list.ts
  livro-list.html
  livro-list.css
```

## Arquivo TypeScript

Arquivo:

```text
src/app/components/livro-list/livro-list.ts
```

Foi adicionada uma propriedade para guardar o texto digitado pelo usuario:

```ts
filtroTitulo = '';
```

Tambem foi criado um getter chamado `livrosFiltrados`:

```ts
get livrosFiltrados(): Livro[] {
  const filtro = this.filtroTitulo.trim().toLowerCase();

  if (!filtro) {
    return this.livros;
  }

  return this.livros.filter((livro) =>
    livro.titulo.toLowerCase().includes(filtro)
  );
}
```

Esse getter:

1. Remove espacos extras do inicio e do fim com `trim()`.
2. Converte o texto para minusculo com `toLowerCase()`.
3. Se o filtro estiver vazio, retorna todos os livros.
4. Se houver texto digitado, retorna apenas os livros cujo titulo contem o filtro.

Tambem foram adicionados dois metodos:

```ts
atualizarFiltroTitulo(event: Event): void {
  const input = event.target as HTMLInputElement;
  this.filtroTitulo = input.value;
}

limparFiltro(): void {
  this.filtroTitulo = '';
}
```

O metodo `atualizarFiltroTitulo()` atualiza o valor do filtro conforme o usuario digita.

O metodo `limparFiltro()` apaga o filtro e mostra todos os livros novamente.

## Arquivo HTML

Arquivo:

```text
src/app/components/livro-list/livro-list.html
```

Foi adicionado um campo de busca acima da tabela:

```html
<input
  id="filtroTitulo"
  type="search"
  [value]="filtroTitulo"
  (input)="atualizarFiltroTitulo($event)"
  placeholder="Digite parte do titulo"
/>
```

Pontos importantes:

- `type="search"` indica que o campo e usado para busca.
- `[value]="filtroTitulo"` mantem o valor do campo sincronizado com a propriedade do componente.
- `(input)="atualizarFiltroTitulo($event)"` executa o metodo sempre que o usuario digita.
- `placeholder` mostra uma dica dentro do campo.

Tambem foi adicionado um botao para limpar o filtro:

```html
@if (filtroTitulo) {
  <button type="button" class="btn btn-sm" (click)="limparFiltro()">
    Limpar
  </button>
}
```

Esse botao aparece somente quando existe algum texto digitado.

## Alteracao na tabela

Antes, a tabela percorria a lista completa:

```html
@for (livro of livros; track livro.id) {
```

Depois, passou a percorrer a lista filtrada:

```html
@for (livro of livrosFiltrados; track livro.id) {
```

Assim, a tela continua usando os dados carregados da API, mas exibe apenas os itens que combinam com o filtro.

## Mensagem sem resultados

Foi adicionada uma mensagem para quando existem livros cadastrados, mas nenhum corresponde ao filtro:

```html
@if (!carregando && livros.length > 0 && livrosFiltrados.length === 0 && !erro) {
  <div class="empty-state">
    Nenhum livro encontrado para esse filtro.
  </div>
}
```

Essa verificacao diferencia dois casos:

- Nenhum livro cadastrado.
- Existem livros, mas nenhum bate com o filtro digitado.

## Arquivo CSS

Arquivo:

```text
src/app/components/livro-list/livro-list.css
```

Foram adicionados estilos para organizar o campo de filtro:

```css
.filtro {
  margin-bottom: 16px;
}

.filtro label {
  display: block;
  margin-bottom: 6px;
  font-weight: 700;
}

.filtro-controle {
  display: flex;
  gap: 8px;
}

.filtro input {
  flex: 1;
  min-width: 0;
  padding: 10px 12px;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  font: inherit;
}
```

O campo ocupa o espaco disponivel e o botao "Limpar" fica ao lado.

## Fluxo de funcionamento

1. A tela carrega os livros da API.
2. O array `livros` guarda todos os registros retornados.
3. O usuario digita no campo "Filtrar por titulo".
4. O metodo `atualizarFiltroTitulo()` atualiza `filtroTitulo`.
5. O getter `livrosFiltrados` recalcula a lista exibida.
6. A tabela renderiza apenas os livros filtrados.
7. Ao clicar em "Limpar", o filtro volta a ficar vazio.
8. Com o filtro vazio, todos os livros aparecem novamente.

## Observacao didatica

Esse filtro acontece no frontend. Isso significa que:

- A aplicacao busca todos os livros primeiro.
- O Angular filtra os dados que ja estao na memoria.
- Nenhuma nova requisicao HTTP e feita quando o usuario digita.

Essa abordagem e simples e adequada para listas pequenas.

Em listas grandes, o ideal seria enviar o filtro para a API e deixar o backend retornar somente os resultados necessarios.

## Perguntas para os alunos

1. Qual variavel guarda o texto digitado no filtro?
2. Por que usamos `toLowerCase()` antes de comparar os textos?
3. O filtro altera os dados no `db.json`?
4. O filtro faz uma nova requisicao para a API?
5. Qual lista a tabela usa depois da alteracao: `livros` ou `livrosFiltrados`?

## Respostas esperadas

1. `filtroTitulo`.
2. Para a busca nao depender de letras maiusculas ou minusculas.
3. Nao. Ele apenas altera o que aparece na tela.
4. Nao. Ele filtra os dados ja carregados.
5. `livrosFiltrados`.

## Possivel evolucao

Como desafio, os estudantes podem implementar:

- Filtro por autor.
- Filtro por ano.
- Ordenacao por titulo.
- Botao para limpar todos os filtros.
- Busca feita pela API usando query string.
