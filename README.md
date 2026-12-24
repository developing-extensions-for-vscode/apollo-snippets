<p align="center">
  <img src="images/logo.png" alt="Logo Apollo Snippets" width="128">
</p>

<h1 align="center">Apollo Snippets</h1>

<p align="center">Atalhos para Apollo Client e GraphQL em projetos React.</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.apollo-snippets"><img alt="Visual Studio Marketplace" src="https://img.shields.io/badge/Marketplace-0.0.3-0078D4"></a>
  <a href="https://github.com/estevam5s/apollo-snippets/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/estevam5s/apollo-snippets/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="VS Code" src="https://img.shields.io/badge/VS%20Code-1.22.0%2B-2C2C32">
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-2C2C32">
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.apollo-snippets">Marketplace</a> ·
  <a href="https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.apollo-snippets">Encaixe</a> ·
  <a href="CHANGELOG.md">Mudanças</a> ·
  <a href="https://github.com/estevam5s/apollo-snippets/issues">Problemas</a>
</p>

Digite um prefixo curto e ganhe a estrutura pronta de consultas, mutações, assinaturas e componentes do Apollo, em JavaScript React e TypeScript React.

## Índice

- [Em números](#em-números)
- [Instalação](#instalação)
- [Como usar](#como-usar)
- [Atalhos](#atalhos)
- [Como funciona](#como-funciona)
- [Exemplo](#exemplo)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Problemas comuns](#problemas-comuns)
- [Perguntas frequentes](#perguntas-frequentes)
- [Desenvolvimento](#desenvolvimento)
- [Publicação e CI](#publicação-e-ci)
- [Outras extensões do autor](#outras-extensões-do-autor)
- [Problemas e sugestões](#problemas-e-sugestões)
- [Licença](#licença)

## Em números

| | |
|---|---|
| Atalhos de código | 25 |
| Linguagens dos atalhos | JavaScript React, TypeScript React |
| Bibliotecas de terceiros | nenhuma |
| Roda código no editor | não, só arquivos de dados |
| VS Code mínimo | 1.22.0 |
| Versão | 0.0.3 |

## Instalação

No VS Code, abra o painel de extensões (`Ctrl+Shift+X`), procure por **Apollo Snippets** e clique em **Instalar**. Pelo terminal:

```bash
code --install-extension EstevamSouza.apollo-snippets
```

Também dá para baixar o `.vsix` nas [releases](https://github.com/estevam5s/apollo-snippets/releases) ou na [página da extensão na Encaixe](https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.apollo-snippets) e usar **Instalar do VSIX** no menu do painel de extensões.

## Como usar

1. Abra um arquivo em JavaScript React ou TypeScript React.
2. Digite um prefixo da lista, por exemplo `am`.
3. Aperte `Tab` ou `Enter` para inserir e `Tab` de novo para pular entre os campos.

## Atalhos

São **25 atalhos**.

### Principais

17 atalhos em JavaScript React, TypeScript React.

| Prefixo | O que insere |
|---|---|
| `am` | A simple react apollo mutation |
| `aq` | A simple react apollo query |
| `as` | A simple react apollo subscription |
| `amv` | A simple react apollo mutation with variables and form |
| `aq` | Apollo React Query Simple |
| `ap` | Apollo Provider |
| `aqf` | Apollo React Query Full |
| `amrf` | Apollo React Mutation Refetch |
| `amu` | Apollo React Mutation Update |
| `amuv` | Apollo React Mutation Update with variables |
| `amuvr` | Apollo React Mutation Update with variables and refetch |
| `amb` | Apollo React Mutation Button |
| `asm` | Apollo React State Mutation |
| `aqfm` | Apollo React Query Fetchmore |
| `aqfmb` | Apollo React Query Fetchmore Button |
| `aqfmbr` | Apollo React Query Fetchmore Button Refetch |
| `aqfmbrv` | Apollo React Query Fetchmore Button Refetch Variables |

### Js snippets

8 atalhos em JavaScript React, TypeScript React.

| Prefixo | O que insere |
|---|---|
| `iap` | Import Apollo Provider |
| `iaq` | Import Apollo Query |
| `iam` | Import Apollo Mutation |
| `iaqm` | Import Apollo Query & Mutation |
| `iac` | Import Apollo ApolloConsumer |
| `iap` | Import Apollo ApolloProvider |
| `iamq` | Import Apollo Mutation & Query |
| `iamqc` | Import Apollo Mutation & Query & ApolloConsumer |

### Exemplo

`amuvr` vira:

```jsx
<Mutation
  mutation={MUTATION_CONST}
  refetchQueries={[{ query: QUERY_CONST, variables: {  } }]}
  update={(cache, { data: { mutationName } }) => {
    const { queryName } = cache.readQuery({ query: QUERY_CONST, variables: {  } });
    cache.writeQuery({
      query: QUERY_CONST,
      variables: {  },
      data: { queryName: queryName.concat([mutationName]) }
    });
  }}
>
  {mutationName => (
   
  )}
</Mutation>
```

## Como funciona

Não há código rodando: o próprio VS Code lê os arquivos JSON e mostra os atalhos. Por isso a extensão não deixa o editor mais lento.

```mermaid
flowchart LR
  A[Você digita o prefixo] --> B[VS Code procura nos atalhos]
  B --> C[Lista de sugestões]
  C -->|Tab ou Enter| D[Código inserido]
  D -->|Tab| E[Próximo campo]
```

## Exemplo

Digite `as` e aperte `Tab`:

```jsx
<Subscription
  subscription={SUBSCRIPTION_CONST}
>
  {({ data, loading }) => {
    if (loading) return <p>Loading...</p>;
    return 
  }}
</Subscription>
```

## Estrutura do repositório

```text
apollo-snippets/
├── .github/               integração e publicação (1 arquivo)
├── images/                imagens (2 arquivos)
├── scripts/               conferência antes de publicar (1 arquivo)
├── snippets/              atalhos em JSON (2 arquivos)
├── CHANGELOG.md           o que mudou em cada versão
└── package.json           manifesto: nome, versão e o que a extensão oferece
```

## Problemas comuns

| O que acontece | O que fazer |
|---|---|
| O atalho não aparece | Confira a linguagem do arquivo no canto de baixo do editor. Os atalhos valem para JavaScript React, TypeScript React. Se a lista não abrir, aperte `Ctrl+Espaço`. |
| `Tab` não insere | Ative `"editor.tabCompletion": "on"` nas configurações. |
| Outro atalho aparece antes | Use `"editor.snippetSuggestions": "top"` para pôr os atalhos no alto da lista. |

## Perguntas frequentes

**Ela coleta algum dado?**

Não. A extensão não tem código, só arquivos que o VS Code lê.

**Posso mudar um atalho?**

Sim. Na paleta, **Snippets: Configurar Snippets** cria os seus. Se achar que a mudança serve para todos, abra uma issue.

**Funciona no Cursor, Windsurf ou VSCodium?**

Esses editores usam outra loja. Baixe o `.vsix` nas [releases](https://github.com/estevam5s/apollo-snippets/releases) e use **Instalar do VSIX**. Não é testada neles.

**Como atualizo?**

O VS Code atualiza sozinho. Para forçar, abra a extensão no painel e clique em **Atualizar**.

**Como removo?**

`code --uninstall-extension EstevamSouza.apollo-snippets`

## Desenvolvimento

```bash
git clone https://github.com/estevam5s/apollo-snippets.git
cd apollo-snippets
node scripts/verificar.mjs   # confere arquivos, JSON, comandos e chaves esquecidas
npm run empacotar             # gera o .vsix
```

Para testar no editor, abra a pasta no VS Code e aperte `F5`, ou instale o `.vsix` gerado com `code --install-extension apollo-snippets-0.0.3.vsix`.

## Publicação e CI

Cada envio para a `main` passa pelo [GitHub Actions](.github/workflows/ci.yml): confere a extensão e gera o pacote.

Uma tag de versão publica:

```bash
npm version patch            # sobe a versão e cria a tag
git push --follow-tags
```

Se a versão do `package.json` ainda não saiu, crie só a tag: `git tag v0.0.3 && git push origin v0.0.3`.

O fluxo envia o `.vsix` e o código para a [Encaixe](https://lojaextensoes.sysresearch.com.br), que publica no Visual Studio Marketplace, e cria a release aqui com o pacote anexado. O repositório não guarda senha: a loja confere a identidade que o próprio GitHub assina em cada execução e só aceita a extensão deste repositório. Antes de criar a tag, escreva a versão nova no [CHANGELOG.md](CHANGELOG.md).

## Outras extensões do autor

| Grupo | Extensões |
|---|---|
| Atalhos de código | [NestJS Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nestjs-snippets-for-vscode) · [Fastify Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.fastify-snippets-for-vscode) · [Ultimate Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.js-ultimate-snippets) · [CodeCraft C/C++ Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.codecraftcplusplussnippets) · [C and C++ Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.csnippetsforvscode) · [Emoji Programming Languages Badges](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.emoji-programming-languages-badges) |
| Temas e ícones | [The Best Themes for Programmers](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.the-best-themes-for-programmers) · [NestJS Full Color Theme](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nestjs-codes-vscode-theme) · [Slick Icon Theme](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.slick-icon-theme) · [PyTrack Themes](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack-themes) |
| Python | [Python Project API](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.generate-python-project) · [Python Project Creator API Master](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pp-ai-api) · [PyTrack para VS Code](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack) · [PyTrack Autocomplete](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack-autocomplete) |
| Pacotes | [Nest Essentials](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nest-essentials) · [Pack Essentials](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pack-extension-essentials) · [Node.js Full Pack](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nodejs-full-pack) |
| Ferramentas | [Algorithm Complexity Analyzer Pro](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.algorithm-complexity-analyzer-pro) · [Emoji Commits](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.the-best-commited-for-vscode) · [TypeScript Docstrings](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.snippets-ts-docstrings) · [JavaScript Docstrings](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.snippets-js-docstrings) · [Barreira ._](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.barreira-appledouble) · [DataForge para VS Code](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.dataforge-language) |

## Problemas e sugestões

Abra uma [issue](https://github.com/estevam5s/apollo-snippets/issues) com a versão do VS Code, o que você fez e o que esperava ver. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

MIT, como declarado no `package.json`.
