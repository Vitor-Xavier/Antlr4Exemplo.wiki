# Monaco Editor

### Instalação Monaco

Os pacotes necessários para a utilização do Moanco Editor em sua versão ESM são `monaco-editor` e `monaco-editor-webpack-plugin`, este último somente no projeto que contém o arquivo de configuração `webpack`.

Monaco Editor

```Powershell
yarn add monaco-editor
```

Monaco Editor Webpack Plugin

```Powershell
yarn add monaco-editor-webpack-plugin
```

### Configuração Monaco

No arquivo webpack do projeto requerer o pacote referente a configuração de webpack do Monaco Editor, na configuração de módulos pode ser necessário indicar que o uso de _loaders_ específicos para os estilos e fontes do Monaco Editor, e assim pode ser necessário excluir o caminho do Monaco Editor de demais _loaders_ instalados, e por fim a definição do plugin webpack do Monaco, podendo definir apenas um conjunto de linguagens a ser importado.

```javascript
const MonacoWebpackPlugin = require('monaco-editor-webpack-plugin');
(...)
module.exports = {
    (...)
    module = {
        rules: {
            // Demais loaders do projeto, excluíndo o caminho do Monaco Editor.
            {
                test: /\.(scss|css)$/,
                exclude: ['node_modules/monaco-editor'],
                use: [
                    {
                        loader: 'css-loader?-url',
                    },
                ],
            },
            // Loaders de estilo específicos para o Monaco Editor.
            {
                test: /\.css$/,
                include: ['node_modules/monaco-editor')],
                use: ['style-loader', 'css-loader'],
            },
            // Loaders de fonte específicos para o Monaco Editor.
            {
                test: /\.ttf$/,
                include: ['node_modules/monaco-editor')],
                use: ['file-loader'],
            },
        }
    },
    (...)
    // Definindo plugin do Monaco Editor para somente um conjunto de linguagens.
    plugins: [
        new MonacoWebpackPlugin({
          languages: ['language'],
        }),
    ],
};
```

### Utilização

```javascript
import * as monaco from 'monaco-editor';

componentDidMount() {
    this._editor = monaco.editor.create(this._node, {
      theme: 'vs-dark',
      language: 'csharp',
      readOnly: false,
      value: "int a = 0;",
      contextmenu: true,
    });
}

render() {
    return (
        <div ref={c => (this._node = c)} style={{ height: '600px', width: '100%', border: '1px solid #ccc' }} />
    );
}
```

### Extendendo um Tema

O Monaco Editor permite que novos temas também possam ser definidos, e então utilizados pelo Editor.

```javascript
const customTheme = {
  base: 'vs',
  inherit: true,
  rules: [
    { token: 'keyword', foreground: '03fc1c' },
    { token: 'support.constant', foreground: 'fc0303' },
    { token: 'support.function', foreground: '4876d6' },
    { token: 'number', foreground: '34ebde' },
    { token: 'comment', foreground: '34eb93' },
    { token: 'string', foreground: '34eb93' },
  ],
};

monaco.editor.defineTheme('customTheme', customTheme);
```

### Definindo Linguagem Customizada

Na definição de uma linguagem são definidos os delimitadores, tipos de dados, palavras-chave, operadores, símbolos, funções, comentários, espaços em branco etc, que são identificados através da lista de textos fornecida, ou de expressões regulares.

```javascript
const languageDef = {
  wordPattern: /(-?\d*\.\d\w*)|([^\`\~\!\#\$\%\^\&\*\(\)\-\=\+\[\{\]\}\\\|\;\:\'\"\,\.\<\>\/\?\s]+)/g,
  defaultToken: '',
  brackets: [
    { open: '{', close: '}', token: 'delimiter.curly' },
    { open: '[', close: ']', token: 'delimiter.square' },
    { open: '(', close: ')', token: 'delimiter.parenthesis' },
  ],
  parenFollows: ['se', 'enquanto', 'parametro'],
  number: /\d+(\.\d+)?/,
  globalEntity: /\@[a-zA-Z0-9_.]+(\[[a-zA-Z0-9]+\])?[.]?[a-zA-Z0-9]+/,
  keywords: [
    'var',
    'enquanto',
    'senao',
    'se',
    'parar',
    'parametro',
    'caso',
    'padrao',
    'retorno',
    'verdadeiro',
    'falso',
  ],
  typeKeywords: ['lista', 'nulo'],
  operators: [
    '<',
    '>',
    '<=',
    '>=',
    '==',
    '!=',
    '+',
    '-',
    '*',
    '/',
    '^',
    '&&',
    '||',
    '!',
    '=',
    '+=',
    '-=',
    '*=',
    '/=',
    '^=',
  ],
  symbols: /[=><!~?:&|+\-*\/\^%]+/,
  function: /_[A-Za-z0-9]+(?=\((.*?)\))/,
  tokenizer: {
    root: [
      [
        /[a-z$][\w$]*/,
        {
          cases: {
            '@typeKeywords': 'keyword',
            '@keywords': 'keyword',
            '@default': 'identifier',
          },
        },
      ],
      { include: '@comment' },
      { include: '@whitespace' },
      { include: '@numbers' },
      { include: '@functions' },
      { include: '@globalEntities' },
      [/[;,.]/, 'delimiter'],
      [/[{}()\[\]]/, '@brackets'],
      [/"/, { token: 'string.quote', next: '@string' }],
    ],
    globalEntities: [[/@globalEntity/, 'support.constant']],
    whitespace: [[/[\n\t\r\n]+/, 'white']],
    numbers: [[/@number/, 'number']],
    functions: [[/@function/, 'support.function']],
    comment: [[/[\/][\/]+[\w\s]+/, 'comment']],
    string: [
      [/[^\\"]+/, 'string'],
      [/\\./, 'string.escape.invalid'],
      [/"/, { token: 'string.quote', next: '@pop' }],
    ],
  },
};

monaco.languages.setMonarchTokensProvider('language', languageDef);
```
