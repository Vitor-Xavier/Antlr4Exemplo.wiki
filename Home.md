# Antlr4 - Exemplo

## Instalação

### Java

1. Baixar e instalar o [Java Development Kit](https://www.oracle.com/technetwork/pt/java/javase/downloads/jdk8-downloads-2133151.html).
1. Alterar a variável de ambiente do Java para a nova versão instalada.

   Exemplo: `[Environment]::SetEnvironmentVariable("JAVA_HOME", "C:\Program Files\Java\jdk1.8.0_231", 'Machine')`

1. Editar a variável de ambiente PATH para incluir o caminho da variável do Java.

   Exemplo: `[Environment]::SetEnvironmentVariable("PATH", $Env:Path + ";%JAVA_HOME%", 'Machine')`

### Antlr

1. Baixar o arquivo do [Antlr4](https://www.antlr.org/download/) e adicionar no diretório `C:\Java\libs` e o incluir na variável CLASSPATH.

   Exemplo: `[Environment]::SetEnvironmentVariable("CLASSPATH", $Env:CLASSPATH + ";C:\Java\libs\antlr-4.8-complete.jar", 'Machine')`

### Comandos de atalho (Opcional)

No diretório `C:\Java\libs\antlr4` criar os arquivos '.bat' descritos abaixo para facilitar o acesso ao Antlr4, e adicionar o diretório a variável de ambiente PATH.

Exemplo: `[Environment]::SetEnvironmentVariable("PATH", $Env:Path + ";C:\Java\libs\antlr4", 'Machine')`

antlr4.bat

```cmd
java org.antlr.v4.Tool %*
```

grun.bat

```cmd
@ECHO OFF
SET TEST_CURRENT_DIR=%CLASSPATH:.;=%
if "%TEST_CURRENT_DIR%" == "%CLASSPATH%" ( SET CLASSPATH=.;%CLASSPATH% )
@ECHO ON
java org.antlr.v4.gui.TestRig %*
```

## Execução

Com os comandos de atalho criados utilize o comando abaixo para gerar os arquivos do Antlr4 a apartir do g4.

```Powershell
antlr4 -Dlanguage=<linguagem destino> <nome arquivo>.g4 <opções>
```

Exemplo: `antlr4 -Dlanguage=CSharp Language.g4 -visitor -no-listener`

Caso não possua os atalhos utilizar o comando completo, exibido abaixo.

```Powershell
java -jar antlr<versão-instalada>.jar -Dlanguage=<linguagem destino> <nome arquivo>.g4 <opções>
```

Exemplo: `java -jar antlr-4.8-complete.jar -Dlanguage=CSharp Language.g4 -visitor -no-listener`

## Antlr4

### Análise Léxica e Sintática

O analisador léxico reconhece caracteres individuais e os transforma em símbolos, nas partes que o analisador sintático usa para criar estruturas lógicas.

As regras são geralmente definidas sintáticas e então léxicas, mesmo que coerentemente sejam aplicadas na ordem inversa. É importante lembrar também que as regras léxicas são analisadas na ordem em que aparecem, e podem ser ambíguas.

Como exemplo é possível citar o identificador, em diversas linguagens de programação esta pode ser qualquer combinação de caracteres, porém determinadas combinações, como "class" ou "function" não são permitidas, pois indicam uma estrutura de classe ou função. Assim a ordem das regras resolve a ambiguidade utilizando a primeira correspondência, e por tal motivo símbolos que identificam classes ou funções são definidos primeiro, enquanto o de identificadores é colocado por último.

É importante notar também que é possível indicar ao ANTLR para ignorar regras durante a análise, exemplos comuns são espaços em branco e comentários, que geralmente são dispensáveis para se realizar a análise sintática.

### Gramática

O nome da gramática, definido no inicio do arquivo, e o nome do arquivo devem ser os mesmos, e o arquivo deve possuir a extensão `.g4`.

## Referências

- [Antlr4 Mega Tutorial](https://tomassetti.me/antlr-mega-tutorial/)
