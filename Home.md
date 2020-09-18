# Antlr Exemplo

## Extensões recomendadas

Visual Studio 2017:

- [ANTLRLanguageSupport](https://marketplace.visualstudio.com/items?itemName=SamHarwell.ANTLRLanguageSupport)

Visual Studio 2019:

- [AntlrVSIX](https://marketplace.visualstudio.com/items?itemName=KenDomino.AntlrVSIX) Não oficial

Visual Studio Code:

- [ANTLR4 grammar syntax support](https://marketplace.visualstudio.com/items?itemName=mike-lischke.vscode-antlr4)
- [EditorConfig](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig)

## Instalação

### Java

1. Baixar e instalar o [Java Development Kit](https://www.oracle.com/technetwork/pt/java/javase/downloads/jdk8-downloads-2133151.html).
1. Alterar a variável de ambiente do Java para a nova versão instalada.

   Exemplo: `[Environment]::SetEnvironmentVariable("JAVA_HOME", "C:\Program Files\Java\jdk1.8.0_231", 'Machine')`

1. Editar a variável de ambiente PATH para incluir o caminho da variável do Java.

   Exemplo: `[Environment]::SetEnvironmentVariable("PATH", $Env:Path + ";%JAVA_HOME%", 'Machine')`

### Antlr4

1. Baixar o arquivo do [Antlr4](https://www.antlr.org/download/) no diretório `C:\Java\libs` e o incluir na variável CLASSPATH.

```Powershell
[Environment]::SetEnvironmentVariable("CLASSPATH", $Env:CLASSPATH + ";C:\Java\libs\antlr-4.8-complete.jar", 'Machine')
```

#### Comandos de atalho (Opcional)

No diretório `C:\Java\libs\antlr4` criar os arquivos '.bat' descritos abaixo para facilitar o acesso ao Antlr4, e adicionar o diretório a variável de ambiente PATH.

```Powershell
[Environment]::SetEnvironmentVariable("PATH", $Env:Path + ";C:\Java\libs\antlr4", 'Machine')
```

- Arquivo `antlr4.bat`

    ```cmd
    java org.antlr.v4.Tool %*
    ```

- Arquivo `grun.bat`

    ```cmd
    @ECHO OFF
    SET TEST_CURRENT_DIR=%CLASSPATH:.;=%
    if "%TEST_CURRENT_DIR%" == "%CLASSPATH%" ( SET CLASSPATH=.;%CLASSPATH% )
    @ECHO ON
    java org.antlr.v4.gui.TestRig %*
    ```

## Execução

Com os comandos de atalho criados utilize o comando abaixo para gerar os arquivos do Antlr4 a partir do g4.

```Powershell
antlr4 -Dlanguage=<linguagem destino> <nome arquivo>.g4 <opções>
```

Exemplo: `antlr4 -Dlanguage=CSharp Language.g4 -visitor -no-listener`

Caso não possua os atalhos utilizar o comando completo, exibido abaixo.

```Powershell
java -jar antlr<versão-instalada>.jar -Dlanguage=<linguagem destino> <nome arquivo>.g4 <opções>
```

Exemplo: `java -jar antlr-4.8-complete.jar -Dlanguage=CSharp Language.g4 -visitor -no-listener`

## NET Core

Para projetos utilizando o ANTLR4 com .NET Core, é necessário o uso do pacote [Antlr4.Runtime.Standard](https://www.nuget.org/packages/Antlr4.Runtime.Standard/4.8.0), no projeto onde o ANTLR esteja configurado.

## Análise Léxica e Sintática

O analisador léxico reconhece caracteres individuais e os transforma em símbolos, que o analisador sintático usa para criar estruturas lógicas.

As regras são geralmente definidas sintáticas e então léxicas, mesmo que coerentemente sejam aplicadas na ordem inversa. É importante lembrar também que as regras léxicas são analisadas na ordem em que aparecem, podem ser ambíguas e devem começar com letro maiúscula, embora por conveção todo o nome seja definido em letras maiúsculas, enquanto as regras sintáticas devem começar com letras minúsculas, emboram também por conveção costumam ser definidas somente por letras minúsculas.

Como exemplo é possível citar o identificador, em diversas linguagens de programação esta pode ser qualquer combinação de caracteres, porém determinadas combinações, como "class" ou "function" não são permitidas, pois indicam uma estrutura de classe ou função. Assim a ordem das regras resolve a ambiguidade utilizando a primeira correspondência, e por tal motivo símbolos que identificam classes ou funções são definidos primeiro, enquanto o de identificadores é colocado por último.

É importante notar também que é possível indicar ao ANTLR para ignorar regras durante a análise, exemplos comuns são espaços em branco e comentários, que geralmente são dispensáveis para se realizar a análise sintática.

```g4
grammar SomaSimples;

/* Regras sintáticas */

operation: NUMBER '+' NUMBER; #somaFunction


/* Regras léxicas */

NUMBER: [0-9]+ ;

WHITESPACE: ' ' -> skip;
```

No exemplo acima foi definida uma gramática denominada 'SimaSimples', que possui como regra léxica a definição de um número, algo composto pelos caractéres de 0 a 9, caracterizado por '[0-9]', em qualquer quantidade partir de um, caracterizado por '+', e que espaços em branco devem ser ignorados.

Já a regra sintática definida, estabelece que uma operação é composta da definição de número, um símbolo de soma '+', e outro número, e essas são as informções do arquivo g4, sua responsabilidade é definir como interpretar uma entrada de texto, portanto não executa em si a operação de soma, esta função é repassada a implementação de 'operation' onde se deve definir como a operação deve ser realizada.

Após a definição da gramática, se deve gerar os arquivos conforme demostrado no item [execução](#Execução), os arquivos gerados realizam a análise de um texto de entrada e verificam se está de acordo com as regras definidas na gramática, e então conforme a ordem de execução chamam as funções definidas pelo desenvolvedor para realizar as funções definidas na lingaugem.

```text
10 + 19
```

No exemplo de entrada acima para a gramática 'SomaSimples', seria identificado que o texto é composto de algo de bate com a descrição de um 'número', um símbolo '+', e outros caractéres que também correspondem com a descrição de um 'número', o que caracteriza a regra sintática 'operation', portanto esta seria uma entrada válida para a gramática 'SomaSimples', e caso haja uma função definida para a regra sintática 'operation' esta sera chamada, para realizar as ações necessárias para concluir a operação.

Como o nome para a função de 'operation' foi definido como `#somaFunction`, é possível implementar a sobreescrita dessa função para atribuir as ações desejadas, o exemplo abaixo demonstra que como 'operation' é consituido por dois 'números', é necessário especificar a ordem de qual se deseja extrair o valor, então são convertidos para inteiro para se realizar a soma.

```csharp
public override int VisitSomaFunction([NotNull] LanguageParser.SomaFunctionContext context)
{
    int num1 = int.Parse(context.NUMBER(0).GetText());
    int num2 = int.Parse(context.NUMBER(1).GetText());
    return num1 + num2;
}
```

## Referências

- [Antlr4 Mega Tutorial](https://tomassetti.me/antlr-mega-tutorial/)
- [Getting started with ANTLR in C#](https://tomassetti.me/getting-started-with-antlr-in-csharp/)
- [The Definitive ANTLR4 Reference](https://books.google.com.br/books?id=gA9QDwAAQBAJ&printsec=frontcover&dq=The+Definitive+ANTLR+4+Reference&hl=pt-BR&sa=X&ved=2ahUKEwi19rL-mvPrAhU9JrkGHZqlC38Q6AEwAHoECAYQAg#v=onepage&q=The%20Definitive%20ANTLR%204%20Reference&f=false)
