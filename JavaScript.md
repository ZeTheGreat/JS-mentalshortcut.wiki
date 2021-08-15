# Organização

Antes de tudo vamos nos organizar, dentro desse texto irei abordar:

- 1. [Introdução e Foco](#1-Introdução-e-Foco)
  - 1.1 [Boas práticas](#11-Boas-práticas)
    - 1.1.1 [Nome de variável tem que ter significado!](#111-nome-de-variável-tem-que-ter-significado)
    - 1.1.2 [camelCase](#112-camelCase)
    - 1.1.3 [Classe com letra maiúscula](#113-Classe-com-letra-maiúscula)
    - 1.1.4 [Refatore e teste seu código](#114-Refatore-e-teste-seu-código)
  - 1.2 [Oque é JavaScript](#12-oque-é-javascript)
    - 1.2.1 [Funcionamento Básico](#121-funcionamento-básico)
    - 1.2.2 [Funcionamento Básico](#122-engine)
    - 1.2.3 [Ligações com o Java Script](#123-ligações-com-java-script)
  - 1.3 [Iniciando](#12-Iniciando)
- 2. [Variáveis](#2-variáveis)
  - 2.1 [Introdução as variáveis](#21-introdução-as-variáveis)
  - 2.2 [Primitivos](#22-primitivos)
  - 2.3 [Referência](#23-Referência)
  - 2.4 [Criando variáveis](#24-Criando-variáveis)
- 3. [Operadores Aritméticos](#3-operadores-aritméticos)
  - 3.1 \+ Soma
  - 3.2 \- Subtração
  - 3.3 \* Multiplicação
  - 3.4 / Divisão
  - 3.5 % Resto
  - 3.6 \*\* Potencialização
  - 3.7 ++ Contagem positiva
  - 3.8 -- Contagem negativa
- 4. [Operadores de Atribuição](#4-operadores-de-atribuição)
  - 4.1 = Atribuição
  - 4.2 += Atribuição de adição
  - 4.3 -= Atribuição de subtração
  - 4.4 \*= Atribuição de multiplicação
  - 4.5 /= Atribuição de divisão
  - 4.6 %= Atribuição de resto
  - 4.7 \*\*= Atribuição de exponencial
- 5. [Operadores Comparação](#5-operadores-de-comparação)
  - 5.1 == Igual
  - 5.2 != Não igual
  - 5.3 === Estritamente igual
  - 5.4 !== Estritamente Diferente
  - 5.5 > Maior
  - 5.6 < menor
  - 5.7 >= Maior ou igual
  - 5.8 <= Menor ou igual
- 6. [Operadores Lógicos](#6-operadores-lógicos)
  - 6.1 && AND
  - 6.2 || OR
  - 6.3 ! NOT
- 7. [Operadores Bits](#7-operadores-bits)
  - 7.1 & AND
  - 7.2 | OR
  - 7.3 ^ XOR
  - 7.4 ~ NOT
- 8. [Condições](#8-condições)
  - 8.1 [If e Else](#81-if-e-else)
  - 8.2 [Switch](#82-switch)
- 9. [Função](#9-funções)
  - 9.1 [Introdução as funções](#91-introdução-as-funções)
  - 9.2 [Funcionamento](#92-funcionamento)
  - 9.3 [Recursividade](#93-recursividade)
  - 9.4 [Função de callback](#94-Função-de-callback)
  - 9.5 [Funções geradoras](#95-funções-geradoras)
- 10. [Repetição](#10-repetição)
  - 10.1 [For](#101-for)
  - 10.2 [While](#102-while)
  - 10.4 [break, cotinue](#103-break-e-continue)
- 11. [Classes](#11-classes)
  - 11.1 [Introdução as classes](#111-introdução-as-classes)
  - 11.2 [Funções Construtoras](#112-funções-construtoras)
  - 11.3 [Funções Fábricas](#113-funções-fábricas)
  - 11.4 [Classe](#114-classe)
- 12. [Herança](#12-herança)
  - 12.1 [Herança classe objeto](#121-herança-classe-objeto)
  - 12.2 [Herança classe classe](#122-herança-classe-classe)
- 13. [Sync](#13-sync)
  - 13.1 [Promise](#131-promise)
  - 13.2 [Sync Await](#132-sync-await)
  - 13.3 [Funções úteis](#133-funções-úteis)
  - 13.4 [XMLHTTPREQUEST](#134-xmlhttprequest)
  - 13.5 [fetch](#135-fetch)
- 14. [Regex](#14-regex)
  - 14.1 [Base](#141-base)
  - 14.2 [Keywords](#142-keywords)
  - 14.3 [Quantificadores](#143-quantificadores)
  - 14.4 [Flags](#144-flags)
  - 14.5 [Retrovisor](#145-retrovisor)
  - 14.6 [Lookarround](#146-lookarround)
  - 14.7 [Exemplos](#147-exemplos)
- 15. [Dicas](#15-dicas)
  - 15.1 [String](#151-string)
  - 15.2 [Math & Number](#152-math--number)
  - 15.3 [Array](#153-array)
  - 15.4 [Object](#154-object)
  - 15.5 [Proxy](#155-proxy)
  - 15.6 [Desestruturação](#156-desestruturação)
  - 15.7 [Set](#157-set)
  - 15.8 [Map](#158-map)
  - 15.9 [Date](#159-date)
  - 15.10 [Funções](#1510-funções)
  - 15.11 [Intl](#1511-intl)
  - 15.12 [Web Hack](#1512-web-hack)
- 16. [Conclusão e referência](#16-conclusão-e-referência)

<br></br>
<br></br>
<br></br>

# 1. Introdução e Foco

Antes de irmos sair programando gostaria de passar sobre alguns conceitos e dicas para terem uma boa prática nos seus desenvolvimentos

## 1.1 Boas práticas

Existem diversas boas práticas e cada um acaba desenvolvendo as suas, porém, existe algumas que são muito básicas e eu vou citar e explicar elas para nós!

### 1.1.1 Nome de variável tem que ter significado!

Muitas vezes na programação nós criamos variáveis com nome curtinho só para usar rapidinho, isso pode acelerar alguns segundos na hora de desenvolvimento... PORÉM VAI POR MIM QUERIDÃO, na hora de você fazer manutenção ou outra pessoa fazer... cara que inferno que voce vai fazer.

### 1.1.2 camelCase

Padrão _camelCase_, no mundo da programação a maioria dos códigos que eu já vi, os programadores usam o mesmo. Que se resume a primeira letra da primeira palavra minuscula, o resto maiúscula. Esse _camelCase_ é utilizado para variáveis. Ex: camelCase kk.

### 1.1.3 Classe com letra maiúscula

Classes com primeira letra maiúscula, por padrão na programação nós colocamos a primeira letra de uma classe como maiúscula, para não confundir com as variáveis.

### 1.1.4 Refatore e teste seu código

Por ultimo refatore e teste seu código, muitas vezes até chegarmos a perfeição nossos primeiros códigos são feios, confusos e pouco performático, então sempre teste seus códigos e limpe muito bem eles através da refatoração.

## 1.2 Oque é JavaScript

Provavelmente você já escutou sobre linguagems de programação, muito é falado sobre, porém, oque é uma linguagem de programação?

### 1.2.1 Funcionamento básico

Linguagem de programação é uma sintax ou "forma de se escrever" que quando é compilada ou interpretada pelo computador, diz ao mesmo oque ele tem que fazer. Ou seja um meio de passar de código de alto nivél (intendivel) para linguagem de máquina (01010101010000110)

Como eu disse antes a lingaguem pode passar por dois processos para ser lida pelo computador, compilada aonde se roda a linguagem e no final se gera um arquivo escrito enteiro em liguagem de máquina (exemplo C), ou interpretada aonde linha por linha vai sendo traduzida em tempo de execução

Existe vantagens e desvantagens nesses dois tipos de traduções uma é rapida, porém, nada prática (compilada). Outra é lenta, porém, mais facil de desenvolver (interpretada)

Mas nesses dois modelos qual é o do nosso querido Java Script? Isso depende de qual versão você está perguntando...

Isso ocorre por uma peculiaridade do JavaScript, que é a existencias de muitas versões, por exemplo depois de 2015 decidiram lançar uma por ano!

Então nas mais antigas, Java Script era uma linguagem interpretada, porém, com o almento do uso e sua nescessidade de suprir a alta velocidade, Java Script agora é tanto interpretada quanto compilada!

Sempre que for tratar de Java Script lembre-se que tem muita diferença entre suas versões da mesma, esse "impecilho" foi contornado pela ferramenta chamada **Babel**. Essa ferramenta pode traduzir Java Script moderno em Java Script antigo, assim trazendo mais acessibilidade a todos navegadores, por mais que não tenham as novas _features_!! Super vale a pena você dar uma olhadinha [no site deles](https://babelJava Script.io/) depois que você aprender a codar :)

Agora vou explicar de forma resumida os importantes detalhes sobre como Java Script funciona por baixo dos panos, peça a peça

### 1.2.2 Engine

Bem para entender o fundamental sobre o Java Script temos que entender como a _engine_ compila e interpréta o código

Quando o código Java Script chega no seu local de processamento, seja no _browser_ ou navegador, Electron, Node ou qualquer outra forma de executar um código Java Script, ocorre uma compilação do código aonde ocorre o uma compilação chamada JIT ou _just in time_

Essa compilação acontece da seguinte forma, o código é passado para um formato AST ou Abstract Syntax Tree, que deixa o mais facíl para ser executado quando nescessário

um exemplo seria um código Java Script básico:

```javascript
let word = "Olá mundo";

console.log(word);
```

Seria em AST:

```javascript
{
  "type": "Program",
  "start": 0,
  "end": 42,
  "body": [
    {
      "type": "VariableDeclaration",
      "start": 0,
      "end": 23,
      "declarations": [
        {
          "type": "VariableDeclarator",
          "start": 4,
          "end": 22,
          "id": {
            "type": "Identifier",
            "start": 4,
            "end": 8,
            "name": "word"
          },
          "init": {
            "type": "Literal",
            "start": 11,
            "end": 22,
            "value": "Olá mundo",
            "raw": "\"Olá mundo\""
          }
        }
      ],
      "kind": "let"
    },
    {
      "type": "ExpressionStatement",
      "start": 25,
      "end": 42,
      "expression": {
        "type": "CallExpression",
        "start": 25,
        "end": 42,
        "callee": {
          "type": "MemberExpression",
          "start": 25,
          "end": 36,
          "object": {
            "type": "Identifier",
            "start": 25,
            "end": 32,
            "name": "console"
          },
          "property": {
            "type": "Identifier",
            "start": 33,
            "end": 36,
            "name": "log"
          },
          "computed": false,
          "optional": false
        },
        "arguments": [
          {
            "type": "Identifier",
            "start": 37,
            "end": 41,
            "name": "word"
          }
        ],
        "optional": false
      }
    }
  ],
  "sourceType": "module"
}

```

Caso queira no futuro pegar seus códigos e passar para AST [acesse este link](https://astexplorer.net/)!

Após seus código ser passado para AST pouco a pouco o Java Script vai compilando e executando pouco a pouco. Apenas complementando que a cada execução o Java Script vai procurar optimizar essa compilação de AST para linguagem de máquina

Existe duas divisões dentro do Java Script o _Call Stack_ e o _Heap_, o _Call Stack_ é aonde fica guardado os contextos e suas variáveis em ordem de execução e o _Heap_ que é aonde fica os objetos guardados na memória

Você entendera mais para frente oque são esses objetos mas por enquanto tenha em mente o valor da variável de referência

O código é executado e as informações no AST começão a ir para o _Call Stack_, nesse passo ocorre o _hoisting_ das variáveis e funções e caso nescessário objetos salvos no _Heap_. Você deve estar se perguntando oque é _hoisting_, de forma resumida é a pré criação de variáveis antes da execução do seu código, isso ocorre para que quando o contexto for criado dentro do _Call Stack_ as variáveis já estejam organizadas e atreladas cada uma a seu contexto

A execução dentro do _Call Stack_ é feita por uma **única _thread_**, a qual executa a linha e já parte para a próxima ou seja não esperando a finalização da execução da linha, isso que da ao Java Script a sua asincronidade

Um adendo, quando uma variável é utilizada dentro de um contexto, porém, ela não existe no mesmo ocorrerá um fenômeno chamado _look up_ que básiamente se consciste em um contexto filho olhar para o do pai. Isso pode ocorrer até o contexto globa, caso mesmo assim a variável não exista será levantado um erro de variável _undefined_

Então por exemplo imagina você executa um código básico como o sitado antes para o exemplo do AST executando em um _browser_.

Teriamos dentro do _Call Stack_ em primeiro o contexto global contendo a variável `word`, logo em seguida teria o contexto da função `log()` recebendo `word` como argumento. e no _Heap_ teria os objetos padrões de um _browser_ tal como `window`, `document`, `console` etc...

Também seguindo a lógica de linguagens de programações mais novas, o JavaScript tem um "_auto-cleaner_", que quando uma variável ou contexto não vai ser mais utilizado ele é apagado da memória

Uma curiosidade, o contexto global so para quando a página é fechada no _browser_ ou aplicação para por enteiro!

Agora que conhece um pouco sobre a _engine_ vou falar sobre suas "ligações"

### 1.2.3 Ligações com Java Script

Java Script é uma linguagem utilizada em mais de um lugar, por exemplo, podemos utilizar ela localmente com Electron, servidor com Node, web com _browser_ etc...

Então por exemplo dentro do navegador temos algumas API ou _application programming interface_ que nos ajudam como por exemplo:

- `DOM` ajudando na interação com HTML
- `Timer` colocando intervalos ou tempos de espera
- `CallBack` trazendo uma forma de observar a página
- `fetch` e `XMLRequest` formas de pegar informação fora do seu site
- etc...

Podemos ligar ela com Node trazendo as ferramentas que baixamos no gerenciador de pacote Node, ou utilizar o Electron e suas API, o importante é entender que podemos vincular nossa engine com outras extenções a tornando cada vez mais poderosa!

Aqui eu vou separar alguns nomes de APIs, _librarys_, compiladores, _package managers_, normas, etc...

Vou dar uma breve descrição, acho importante você pelo menos ter o (\*)conhecimento/(+)noção básico sobre tudo isso...

- Browser
  - (\+)Geo Location -> API para pegar informações da localização do usuário
  - (\*)DOM -> API para _linkar_ e controlar o JavaScript com HTML
  - (\*)Event Listener -> API para observar os arquivos HTML
  - (\*)Fetch -> API para fazer requisições HTTP
  - (\+)IntersectionObserver -> Uma API que auxilia a obsevação sobre o HTML, porém de forma mais performatica
- (\*)npm -> É um controlador de extenções para projetos JavaScript
- (\*)Babel -> Compilador JavaScript que tranforma modelos novos em antigos
- (\*)WebPack -> É um empacotador de códiogo de _"front"_ ele permite você importar exportar reduzir tamanho dos arquivos etc...
- (+)Parcel -> Igual ao WebPack, porém, mais limitado e mais facil de usar
- (+)Jquery -> Antiga biblioteca que está caindo em desuso, porém, já foi muito utilizado em criação de sistemas web
- (+)LowDash -> Biblioteca que traz um monte de funções para auxiliar a programação
- (+)Leaflet -> Biblioteca para facilitar o uso de mapas como StretMap ou GoogleMaps
- (\*)React -> Biblioteca criada pelo Facebook para facilitar a criação de grandes aplicações
- (\*)ReactNative -> Biblioteca criada pelo Facebook para criar apliações `mobile` em JavaScript
- (+)Vue -> Biblioteca hoje mantida pelo Google para facilitar desenvolvimento de aplicações em JavaScript
- (+)Angular -> Biblioteca antiga para facilitar desenvolvimento de aplicações grandes em JavaScript
- (\*)NextJs -> Estrutura de projeto web-React que permite a construção de páginas web no _back end_ e muito mais
- (\*)Node -> _Software_ que possibilita o desenvolvimento de JavaScript no _back end_
- (+)Adonis -> É um _framework_ monolito em Java Script, muito robusto
- (\*)Express -> É um _framework_ em Java Script, que ajuda na criação de um sevidor REST
- (+)Nodemon -> É apenas uma exteção que atualiza seu servidor assim que um arquivo e salvo
- (+)Core-js -> O Core-js é utilizado pelo Babel para garantir uma maior compatibilidade entre navegadores
- (+)Regenerator Runtime -> Básicamente a mesma coisa que o Core-js, porém, para a parte asincrona ou função geradora
- (+)Apolo -> Conjunto de ferramentas para facilitar o desenvolvimento com GraphQL
- (\*)GraphQL -> Novo protocolo de conversa por HTTP que da mais autonomia ao _front end_
- (\*)REST -> Padrão para receber e entregar requisições HTTP seguindo JSON
- (\*)JSON -> Um objeto que normalmente já está no Java Script que facilita a tradução de Objetos em JSON e vice-versa através do [stringfy](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify) e [parse](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse)
- (+)Axios -> Axios é um cliente HTTP baseado em Promises para fazer requisições

## 1.3 Iniciando

Imagine as necessidades para uma execução de alguma atividade, no mundo real:
Pessoas, ferramentas, processos, decisões, ambiente, nomes, etc...
Na programação é parecido, existe:
Thread, objetos, funções, condições, linguagens, variáveis, etc...

Essas necessidades vão subindo sua complexabilidade, até um nível ridiculamente alto, com isso vamos começar olhando de baixo. Esse inicio da programação pode ser feito em vários ambientes, porém, aqui nesta apostila de _shortcuts_ nós usaremos o ambiente do JavaScript.

Bom no nível mais básico da programação em minha opinião as variáveis vamos começar este aprendizado.

Só uma nota: Essa apostila é mais uma revisão para quem já sabe algo, do que para aprender, então se você aprender sozinho usando isso aqui tu é mt pika!

# 2. Variáveis

## 2.1 Introdução as variáveis

Estas variáveis são nomes para valores, parecido com oque acontece nas nossas cabeças, por exemplo, quando eu vejo um objeto com formato parecido com um cilindro de plástico que é oco e tem uma tampa, eu penso garrafa, ou seja para valor cilindro de plastico com tampa eu tenho nome garrafa e toda vez que eu quiser pensar no cilindro de plástico com tampa eu não tenho que chamar o cilindro de plástico com tampa eu tenho apenas que chamar garrafa.

Na programação nós criamos variáveis como numeroDaConta e colocamos o valor 10, pois, as vezes vai se mais fácil chamarmos as variáveis do que o valor delas. Outra forma de se ver é que, também nem sempre quando programamos já temos todos os valores que serão utilizados pelo código.

```javascript
numeroDaConta = 10;
```

E por padrão no Javascript existe dois tipos de variáveis, as que são diretamente ligadas ao seu valor ou primitivas, e as que são ligados a referência do valor ou referência.

O Javascript é uma linguagem de tipagem dinâmica, ou seja, ao criar uma variável ela já vai entender qual tipo, seja ela qual for. Agora iremos mergulhar sobre os subtipos desses dois tipos de variável!

Obs:**Não iremos nos aprofundar exatamente um por um, caso exista a importância de se saber mais sobre o tipo de variável iremos explicar depois!**

O primeiro são os primitivos:

## 2.2 Primitivos

Variáveis de tipo primitivo são divididas em 6, sendo elas:

- String Ex:"Palavras", "456", "b". Basicamente tudo em volta de "", '' e ``;
- Number Ex: 1000, 10.6. Números inteiros e não inteiros;
- BigInt Ex: 10n, 10000n Números inteiros mais preciso para contas acima de 2\*\*53;
- Boolean Ex: false, true. Se o estado é sim ou não verdadeiro ou falso;
- Null Ex: Null. Quando você diz algo é vazio;
- Undefined Ex: Quando algo é vazio;
- Symbol Ex: Symbol('meu simbolo'). Transformar qualquer valor em único, para facilitar referencia e poupar memória.

Os tipos primitivos quando são criados e referenciados por variáveis, são diretamente ligados sendo variável = valor.

Uma coisa também é, a diferençá entre _null_ e _undefined_ que básicamente é _null_ sera apenas vinculado a uma variável pelas linhas de código, enquanto _undefined_ pode ser vinculado pela própria _engine_ do Java Script quando fizer o _hoisting_

**OBS**:_Boolean_ não se resume apenas a true e false em Javascript, pois existe alguns valores que além de seu próprios significados ainda tem outro valor de "verdadeiro" ou "falso". O motivo disso é pelo fato de que obter esses valores na maioria das vezes quer dizer que algo deu "errado" kkkk. Bom vamos aos valores:

- NaN - False
- 0 - False
- "", '', `` - False
- null / undefined - False
- resto - True

Outra coisa é que no JavaScript existe também alguns limites para valores matemáticos, eles são:

- 1e308 quando se passa desse valor qualquer valor é infinity ou infinito
- 2\*\*53 ou -2\*\*53 maior valor que variáveis do tipo Number calculam com exatidão
- -1e308 quando se passa desse valor qualquer valor é -infinity ou -infinito
- 1e-323 quando se passa desse valor qualquer valor é 0
- -1e-323 quando se passa desse valor qualquer valor é -0

Os valores infinitos e zeros funcionam como na matemática.

Existe alguns que tem o desejo de se quebrar linhas em uma string dentro do Java Script e existe dois meios

- O primeiro é utilizar `"\n\"` dentro da sua String
- O segundo é utilizar oque chamamos de _template string_, tudo que for escrito dentro dela sera traduzido, então basta um enter dentro dela para quebrar a linha

Outra coisa dentro da _template string_ é que podemos utilizar variáveis dentro dela através da expreção `${}`, exemplo:

```javascript
const name = "pedro";
console.log(`Olá meu nome é ${name}`);
```

O legal de _template string_ é que ela nos permite executar diversas coisas, como uma criação facilitada de HTML, construção de frases, quebra linhas e nos permite uma interação animal com funções!

A interação básicamente é, você pode passar uma _template string_ como argumento e ela irá quebrar em duas listas uma contendo os valores inseridos dentro do template string, outra com a template string, porém, dividia entre as injeções de codigo, isso é chamado de _Tagged Template_

```javascript
const name = "bruno";
const lastName = "alves";

function build(template, ...values) {
  console.log(template, values);
  // template =  ["Olá meu nome é:", "", "e sobrenome é:", "" ]
  // values = [name, lastName]
}

const newString = build`Olá meu nome é: ${name} e sobrenome é: ${lastName}`;
```

Como você pode ver você pode colocar diversas funcionalidades para alterar da forma que você quiser, pois você tera todos os valores dentro de um array!

## 2.3 Referência

Variáveis de tipo de referência são as variáveis que não são ligadas diretamente ao valor.

- Objetos Ex: {nome:"Luiz", idade:19}. Formato de dado que contem valores próprios, funções e muito mais;
- Funções Ex: () =>{console.log(´Ola!´)}. Como se fosse um passo a passo para realizar alguma coisa;
- Arrays Ex: [1,2,3], [1,"a",2]. Listas de variáveis primitivas ou de referência com indexação;
- Set Ex: [1,2,3,4]. São como listas, porém, não contem nenhum valor repitido nem index;
- Map Ex: [[1,"a"], ["b",2]]. São listas, porém, seus você escolhe qualquer tipo de index para guardar o valor;
- Regex Ex: /Olá/. Serve para pesquisar de forma mais rápida dentro de strings será explicada depois, isso aqui é muito grande;
- etc.

Esse tipo tem por sua vez uma ligação por "caminho", ou seja eu posso criar várias variáveis para um único valor sendo variável = referência = valor. Isso implicaria que ao, por exemplo, tentar copiar uma variável do tipo referência, não se copiaria o valor e sim a referência.
Ex:

```javascript
var variavel1 = [1, 2, 3]; // variável aponta para o valor [1,2,3] na memória
var variavel2 = variavel1; // pego o apontamento da memória para o valor [1,2,3]
variavel1 = [1, 2]; // troco o valor para [1,2]
```

O resultado da variavel2 será [1,2], pois oque foi copiado não foi o valor [1,2,3] e sim a referência ao valor [1,2,3], no caso essa referencia é algum ID maluco para saber em que espaço da memória está a variável.

**OBS:** // é uma forma de acionarmos comentários ao javascript. Comentário é uma parte do código que o leitor do Javascript não vai ler.

Só reforçando a diferença, pois muitas pessoas se perdem nesse momento de diferenciar os tipos de variáveis, os tipos primitivos são valores diretamente atrelados as variáveis:
variavel = valor
idade = 21

Já os valores por referencia eles tem um vinculo pela alocação do valor na memória ex:
variavel = referência = valor
lista = 89438 = [1,2,3]

Agora fazendo a ligação com oque foi dito antes, as variáveis primitivas teram seu valor vinculadas diretas dentro do _Call Back_ da _engine_ do Java Script, já as variáveis referência terão dentro do _Call Back_ um _index_ que aponta para um lugar no _Heap_ ou memória que está salvo o verdadeiro valor da variável. Isso acontece porque muitas veze o valor da variável é maior doque o espaço utilizado no _Call Back_

Muitas pessoa tem dificuldade em entender a diferença entre `objeto`, `lista`, `set` e `map`, para não cair nesse erro preste atenção nesses detalhes!

- Set - Uma lista de valores não reptidos que não tem **index**
- WeakSet - Uma lista de objestos não repitios não tem **index**
- Map - Uma lista de valores aonde se pode escolher qualquer tipo de **index**
- WeakMap - Uma lista de objetos aonde se pode escolher qualquer tipo de **index**
- Array - Uma lista de valores aonde o **index** é dado automáticamente com valores de 0 a n
- Object - Uma "lista" de valores aonde o **index** pode ser qualquer valor de string

```javascript
//       0 1 2 3
lista = [1, 2, 3, 4];
lista[2]; // 3
objeto = { nome: "Jorge", idade: 12 };
objeto["nome"]; // Jorge
setObj = new Set(1, 2, 3, 4, 4); // [1,2,3,4]
setObj[2]; // undefined
mapObj = new Map([
  [1, 2],
  [2, 3],
]);
mapObj.get(1); // 2
```

Só lembrando que o `Set` e o `Map` são mais performáticos em questão de agilidade, porém, são menos comuns dentro do _browser_, então caso utilize eles recomendo fortemente utilizar junto um Babel

Outro ponto, você viu que eu coloquei `WeakSet` e `WeakMap`, então eles são formas de aclopar fracamente um valor. Como dito antes `Set` e `Map` são performáticos, o `Weak` _version_ dos dois também tem esse princípio, eles servem para ajudar o _cleaner_ do JS limpar mais rápido os dados da memória

## 2.4 Criando variáveis

Agora que entendemos os tipos de variáveis que podemos criar, vamos aprender como criá-las.
Parar criar as nossas variáveis é muito simples, temos quatro escolhas:

- var Ex: var num = 2. É antiga e hoje em dia não é recomendada, seu contexto é de função;
- let Ex: let num = 2. É a recomendada hoje em dia, seu contexto é de escopo;
- const Ex: const num = 2. É para quando você quer que um valor seja fixo, seu contexto é de escopo;
- global Ex: num = 2. É quando você quer que uma variável esteja disponível em todo o código.

Para entender melhor a diferença entre var, let, global temos que entender oque é espoco. Escopo é uma área {dentro de chaves} menos quando se trata da criação de um objeto. A diferença é que qualquer variável criada com **let** só vai ser acessível dentro deste escopo de chaves. Por outro lado o **var** terá sua área de atuação dentro de uma função, ou seja a variável fica acessível dentro de todos os escopos de uma função, já a global ficara acessível em toda a aplicação, porque ela fica dentro do escopo global. Outro ponto é sempre que você criar uma variável e ela não for variar, **CRIE COM CONST**. Ps: Questão de boas práticas.

```javascript
numero2 = 2;
function func() {
  while (flag) {
    var numero3 = 3;
    let numero4 = 4;
    flag = false;
  }
  console.log(numero2, numero3, numero4);
}
```

Não se preocupe de entender oque é função em si ou oque significa o _while_, apenas foque nas chaves {}, aquele comando chamado console.log() serve para escrever no console do javascript os seguintes valores "se quiser ai no seu computado, dar um _inspect_ ou ctrl+shft+I no Chrome, ir na aba de console e digitar `console.log("ola mundo")`. O resultado destas linhas será um erro, pois a variável numero4 não está criada no contexto da função _log_, pois seu contexto é de escopo, e seu escopo termina dentro do _while_. Só um adendo, o numero3 não dará erro, pois seu escopo é da função `func` toda

Uma diferença tosca dentre `var` e `let`? Calma temos como aprofundar ainda mais, mas para isso irei falar um pouco sobre quais eram as dificuldades de se utilizar `var`. A dificuldade era básicamente o _hoisting_, pois dentro do Java Script a `var` era criada antes da execução com o valor de `undefined` oque muitas vezes poderia gerar um erro muito difícil de ser encontrado. Isso ocorria muito pois dentro de um código gigante as vezes não temos o controle de oque executa oque antes, e pelo fato das variáveis sempre estarem instaciadas como `undefined` você não sabia se você a chamou antes de ela ser instancianda ou se algum momento seu valor foi alterado para `undefined`. Esse problema acabou com `let`, pois apesar de ocorrer o _hosting_ o Java Script não permite a execução antes da inicialização do primeiro valor da variável, mesmo sendo ela `undefined`

Um bonûs sobre a diferença entre as duas e que também pode acarretar em alguns problemas é que a `var` quando é instanciada ela é criada dentro do objeto `window` do navegador

Já um dica para já ir guardando na cabeça de todos, muitas vezes variáveis do tipo referência podem ser _consts_. Isso porque você normalmente não atribui um valor diferente a ela, apenas altera o seu valor.

```javascript
const listaDeChamada = ["joão", "luiz", "Marinele"]; // lista de chamada de uma classe
listaDeChamada.push("Daniel"); // o Daniel entra na classe
console.log(listaDeChamada);
```

Neste caso nós podemos alterar o valor da lista, pois a variável constante não é o valor da lista, e sim a referência da lista com seus valores. Agora apenas um caso com primitivo para vocês entenderem as paradas.

```javascript
const nota1 = 6;
nota1 = 10;
```

Esse código vai dar erro, pois o valor está diretamente atribuído a variável, então no caso dos primitivos é um pouco mais difícil de se usar const, porém, as vezes é muuuuuiito necessário, exemplo para proteger seu sistemas de fraudes kkk.

Você também pode criar mais de uma variável em seguida, apenas use a virgula para separar as variáveis

```javascript
let x = 1,
  y = 2;
const x1 = 10,
  x2 = 20;
```

# 3. Operadores Aritméticos

Agora que aprendemos sobre as variáveis seus tipos e como criá-las, vamos passar pelos operadores mais fáceis de se aprender, os aritméticos, eles são mais fáceis no meu ponto de vista, pois eles são matemática simples que nós aprendemos no nosso sistema de ensino.

Os aritméticos são operadores para executar contas matemáticas.

- \+ Adição. Ex: 2+4=6, "a" + "b". Serve para somar valores, números e strings, caso tente somar um inteiro com uma string, o resultado será string;
- \- Subtração. Ex: 2-4=-2. Serve para subtrair valores, apenas números;
- \* Multiplicação. Ex: 2\*4=8. Serve para multiplicar valores, apenas para números;
- / Divisão. Ex: 2/4=2. Serve para dividir valores, apenas para números;
- % Resto. Ex: 2%4=0. Serve para resto da divisão entre valores, apenas para números;
- ** Elevação. Ex: 2**4=16. Serve para potencializar valores, apenas para números;
- ++ Mais um. Ex: 1++ = 2. Serve para contar de um em um, apenas para números;
- -- Menos um. Ex: 1-- = 0. Serve para de menos um em menos, apenas para números.

Existe a possibilidade de "somar" string através da concatenação, caso tente usar os operadores aritméticos errado você terá como retorno NaN "aquele valor que é falso", ou seja _Not a Number_.
Também há a possibilidade de concatenar _arrays_ ou listas, porém, o resultado será em texto ou String.
Vou agora fazer alguns exemplos

```javascript
2 + "a"; //= "2a"
2 + 2; //= 4
"a" + "a"; //= "aa"
2 * "a", 2 - "a", "aa" / 2, "a" % 2, "a" ** 2; //= NaN
true + 2; //= 3 pois true é 1 e false é 0
"1" / 2; //= 0.5 isso porque o javascript entende sua intenção kk
[(1, 2, 3)] + [4]; //= "1,2,34"
```

Eu acho o mais engraçado somar dois objetos, o resultado será bem diferente doque normalmente acontece

Os contadores ++ e -- também tem 1 peculiaridade eles podem ser invocado antes ou depois do numero. A diferença e quando eles fazem o incremento, segue um exemplo.

```javascript
x = 0;
y = x++; // y será igual a zero e x igual a 1
x = 0;
y = ++x; // y será igual a 1 e x igual a 1
```

# 4. Operadores de atribuição

Agora vamos aos atribuidores, já vimos um básico dele que é o igual, estes operadores nos auxiliam na hora de trazer um valor a uma variável.

- = Igual. Ex: variavel1 = 10. Serve para transferir algum valor para alguma variável;
- += Mais igual. Ex: var1 += 5. Serve para somar algum valor já existente por outro valor;
- -= Menos igual. Ex: var1 -= 5. Serve para subtrair algum valor já existente por outro valor;
- _= Vezes igual. Ex: var _= 5. Serve para multiplicar algum valor já existente por outro valor;
- /= Dividido igual. Ex: var /= 5. Serve para dividir algum valor já existente por outro valor;
- %= Resto igual. Ex: var %= 5. Serve para pegar o resto da divisão de um valor já existente por outro valor;
- **= Elevado igual. Ex: var **= 5. Serve para elevar um valor já existente por outro valor.

Também existem os de atribuição bit-a-bit porém eles não serão abordados aqui, porque, eu não conheço eles! kkk

# 5. Operadores de comparação

Chegamos a uma parte muito importante da programação, estes operadores auxiliam nós a tomar decisões nos códigos, eles servem para comparar valores e variáveis afim de saber qual decisão tomar. O resultado dessas comparações é em _bollean_, ou true ou false.

- == Igual. Ex: var == 10. Esta verificando se var é igual a 10 ou "10";
- != Diferente. Ex: var1 != 10. Esta verificando se var1 é diferente de 10 ou "10";
- === Exatamente igual. Ex: var1 === 10. Esta verificando se var é igual a 10;
- !== Exatamente diferente. Ex: var !== 5. Esta verificando se var é diferente a 5;
- \> Maior. Ex: var > 5. Esta verificando se var é maior a 5;
- < Menor. Ex: var < 5. Esta verificando se var é menor a 5;
- \>= Maior igual. Ex: var >= 5. Esta verificando se var é maior ou igual a 5;
- <= Menos igual. Ex: var <= 5. Esta verificando se var é menor ou igual a 5;

Eles são utilizados muitas vezes como fator de decisão de um laço de repetição, ou para se tomar uma ação. Aprenderemos depois sobre isso nos laços de repetição e condições

Uma coisa importante o valor Maior igual ou >= tem que ser assim mesmo, pois o valor => é outra coisa em JavaScript que será abordado depois

Alguns exemplos para vocês

```javascript
2 == "2"; // true
2 === "2"; // false
2 != "2"; //  false
2 !== "2"; // true
2 > 2; // false
2 >= 1; // true
2 < 2; // false
2 <= 3; // true
```

# 6. Operadores Lógicos

Após ver os comparadores, pode ter nascido uma duvida em sua cabeçá, mas e se existir mais de uma condição, ou pior, e se precisarmos de algo apenas quando algo não acontecer! Ai existem os operadores lógicos para nos ajudar. Eles emparelham condições ou até mesmo as invertem.

- && AND. Ex: True && False = False. Este operador verifica se os dois valores são ¨verdadeiros¨ ;
- || OR. Ex: True || False = True. Este operador verificar se um dos dois valores são ¨verdadeiros¨ ;
- ! NOT. Ex: !True = False. Ele Inverte o valor.

Só uma palinha para vocês

```javascript
5 == 5 && 5 == 4; // false
5 == 5 || 5 == 4; // true
!(5 == 5 && 5 == 4); // false
```

Existe um operador condicional ternário ele serve como um auxiliador nas comparações e faz um _shortcut_ entre as linhas de código para atribuição de valor.

Este operador é o ? e ele é usado assim

```javascript
let fazSol = true;
let dinheiro = false;
let vouParaPraia = fazSol && dinheiro ? "VOU BORAAAA UHUL" : "Vai code mlk";
```

No exemplo primeiro vem a condição que no caso é fazer sol e ter dinheiro, depois vem dois valores separador por : . O primeiro valor é caso de verdadeiro a condição e outro caso de falso.

Outra alternativa para o operador condicional ternário é utiização de _short circuiting_, que basicamente é o ato do Javascript de fazer pequenas iterações uma por vez. Então imagina o seguinte:

Quando você digita no _console_ por exemplo `0`, o _console_ devolve para você `0`

Imagina agora você digitando no console `0 || true`, oque ele vai voltar? `true`, isso porque ele vai fazer _short circuting_ verificando os valores até encontrar um que ele possa devolver!!

No caso do _short circuting_ você pode utilizar os operadores `||` e `&&`, cada um respeita a sua natureza de operador lógico então o funcionamento seria:

- `||` O primeiro valor verdadeiro será retornado, caso não exista nenhum retornará o último
- `&&` O primeiro valor falso será retornado, caso todos sejam verdadeiros retornará o último

Vamos aos exemplos

```javascript
// OR
0 || "Valor"; // "valor"
true || "Valor"; // true
0 || null; // null
0 || undefined || null; // null
1 || 0 || 10; // 1
0 || 1 || 10; // 1
0 || 0 || 1 || true; // 1
//AND
0 && "Valor"; // 0
1 && "Valor"; // "Valor"
0 && null; // 0
0 && undefined && null; // 0
1 && 0 && 10; // 0
0 && 1 && 10; // 0
0 && 0 && 1; // 0
```

Por fim, uma nova ferramenta foi adicionada ao Javascript que é o _nullish coalescing Operator_, ele básicamente ve se uma variável é `null` ou `undefined`, caso ela seja, só será executado oque vem depois do operador, agora caso não a linha sera executada. Exemplos:

```javascript
0 ?? 10; // 0
null ?? 10; // 10
undefined ?? 10; // 10
"" ?? 10; // ""
```

# 7. Operadores Bits

Servem para comparar os bits. Bits para quem não sabe é o valor mais básico do computador 0 ou 1, muitas vezes nós no mundo da programação recebemos os bits de um medidor e temos que utilizar alguns operadores e conversões para podermos mexer com eles.

- & AND. Ex: 1001 & 1010 = 1000. Ele só aceitara o 1 quando for 1 nos dois valores
- | OR. Ex: 1001 & 1010 = 1011. Ele aceitara o 1 quando qualquer um dos valores tiver 1
- ^ XOR. Ex: 1001 & 1010 = 0011. Ele só aceitara o 1 estiver presente apenas 1 um dos valores.
- ~ NOT. Ex: ~1001 = 0110. Ele invertera o valor binário.

Estes operadores servem muitas vezes para comparar respostas binárias vindo de sensores, ele meche com a lógica de 0 ou 1.

# 8. Condições

Na programação como falado um pouco antes nos operadores de comparação as vezes nos deparamos com momentos aonde teremos dois ou mais tipos de soluções, no meio do caminho, e usamos dessas ferramentas de condições para poder executar de forma diferenciada cada uma dessas ocorrências.

Começando pelo básico de condições

## 8.1 If e Else

_If_ é uma palavra reserva para fazer condições no código, o _else_ é um complemento, ela serve para falar, caso não seja a ocorrência do seu _if_ então...
Também podemos fazer uma cascata de _if_, esta cascata pode ter relação ou não, depende de como utilizarmos a palavra _else_.

```javascript
let x = 2;
if (x == 2) {
  console.log("X é igual a 2");
  x = 3;
} else if (x == 3) {
  console.log("X é igual a 3");
} else {
  console.log("X não é igual a 2 ou 3");
}
if (x == 3) {
  console.log("X é equivale a 3");
}
```

Por exemplo as duas frases que irão aparecer no _log_ são a "X é igual a 2" e "X é equivalente a 3", porque, este _if_ está fora do encadeamento de _else_ e sera executado de qualquer jeito, diferente da frase "X é igual a 3" que está dentro do encadeamento de _else_.

**OBS:** LEMBREM DE COLOCAR PARENTESES NA UTILIZAÇÃO DOS _IF_!!

## 8.2 Switch

Esta forma de verificar valores não é muito utilizado, mas iremos abordá-lo, pois ele em alguns casos pode deixar o código mais bonito. :)

```javascript
let x = 2;
switch (x) {
  case 2:
    console.log(2);
  case 3:
    console.log(3);
}
```

O resultado disso vocês já podem imaginar no _log_, certo? 2???? Não a resposta vai ser 2 e 3, pois caso seja evocado a primeira condição todas as próximas serão evocadas juntos, caso você não queira que isso acontece basta você colocar na próxima linha uma condição break

```javascript
let x = 2;
switch (x) {
  case 2:
    console.log(2);
    break;
  case 3:
    console.log(3);
    break;
}
```

Dentro do `switch` também podemos utilizar um valor default

```javascript
switch (x) {
  case 2:
    console.log(2);
    break;
  default:
    console.log(3);
}
```
Normalmente deixamos o `default` por último com ou sem `break`, pois como ele é o último, não teria problema deixa-lo sem break!

# 9 Funções

Funções são escopos aonde se alojam linhas de códigos que podem ser chamadas pelo nome da função, assim facilitando e reduzindo a repetição de código.

No Javascript uma função é igual a um objeto, ele é salvo dentro de uma variável, existe várias formas de se instanciar essas funções e cada jeito tem sua implicação de como funcionará a criação da mesma!

## 9.1 Introdução as funções

A função é como uma chave para abrir uma determinada porta. Admito fica um pouco confuso, porém, imagina você esta em um quarto trancado e deseja sair. Você tem um problema, e a função é a chave para sair do quarto, ou seja, a função é um objeto contendo passo a passo de como executar uma ação para resolver um determinado problema.

Um exemplo de função seria:

```javascript
function func(variavel1, ...variavel2){
    Escopo com os passo a passo
}
```

**OBS: Lembrando sobre escopo dentro do {}**

## 9.2 Funcionamento

Uma função só funciona assim que ser criada/instanciada e chamada, este processo pode ser feito de diversas formas, e vamos abordá-las a seguir.

Para criarmos uma função devemos antes escrever a palavra reservada function. Está palavra irá alertar o javascript que vamos criar uma função. A partir disso nós podemos criar ela dentro de uma variável para caso seja do nosso interesse deixar ela exclusiva a um escopo, ou podemos apenas colocar o nome dela depois da palavra function para deixar ela global. Depois de escolhermos como criar e nomear devemos colocar os (). Essa dupla de parenteses será o local aonde iremos instanciar variáveis para a função, ou seja iremos dentro delas falar todas as variáveis que devemos receber de fora para executar a função. E depois disso devemos criar o par de chaves {} para explicitar o contexto.

```javascript
// Expression
function func(var1, var2) {}

// Statement
func = function (var1, var2) {};

// Criando a função de forma protegida por um escopo
x = 0;
if (x == 0) {
  let func = function (var1, var2) {
    // está função só poderá ser acessada dentro do if
  };
}
```

Exite um diferença entre as duas primeiras forma de se criar funções, porém, para você entender perfeitamente eu tenho que explicar oque é uma linha _expression_ e oque é uma linha _statement_. Bom uma linha _expression_ é uma linha que executa ou que joga uma variável, já _statement_ é uma linha que o resultado dela vai para dentro de uma variável

Quando criamos uma função como criamos a primeira nós estamos criando ela diretamente na compilação, porém, quando criamos como a segunda, nós estamos a jogando para dentro do _hosting_ ou seja, só poderemos utilizar ela depois que ela passar pela linha de sua instanciação!

Lembrando que as variáveis de fora, que são colocadas dentro dos () da função não precisão ser instanciadas dentro da função, pois elas vem de fora.

```javascript
function dizerAlgo(algo) {
  console.log(algo);
}
```

só para avisar também, para se chamar a função se deve colocar o nome dela abrir os parenteses e colocar os parâmetros da função. Caso não haja nenhum deixe vazio.

```javascript
dizerAlgo("JavaScript é muito bom quando ensinado por 1 completo aprendiz kkk");
```

Também existe uma forma abreviada para se criar e executar funções pequenas, as chamadas _arrow function_ e elas são usadas como funções de uma linha só. Quando há somente um _input_ na função não são necessários os parenteses e se pode escrever sem o _return_.

```javascript
let elevarA2 = (var1) => {
  return var1 ** 2;
};
// ou
let elevarA2 = (var1) => var1 ** 2;
elevarA2(5); // 25
```

Para explicar a próxima diferença eu tenho que falar sobre uma palavra chamada _this_, que básicamente fala quem é o dono do contexto que está executando as linhas de código. Lembra quando falamos do _Call Stack_, então o _this_ referência o dono do contexto que engloba a execução, sabendo disso a difernça é a referência do _this_ dentro do escopo. As funções normais tem seu _this_ baseado em quem a chama, já a _arrow_ tem baseado aonde elas foram criadas, segue o exemplo.

```javascript
// Arrowfunction
class x {
  constructor(a) {
    this.a = a;

    this.b = () => {
      console.log(this.a);
    };
  }
}
class y {
  constructor(a) {
    this.a = a;
  }
}
const obj1 = new x(5);
const obj2 = new y(10);
obj2.b = obj1.b;
obj2.b(); // 5

// Function
class x2 {
  constructor(a) {
    this.a = a;
  }
  b() {
    console.log(this.a);
  }
}
class y2 {
  constructor(a) {
    this.a = a;
  }
}

const obj3 = new x2(5);
const obj4 = new y2(10);
obj2.b = obj1.b;
obj2.b(); // 10
```

Fiquei atento também na hora de construir funções, sobre os parâmetros, as variáveis que entram dentro da função dentro do parênteses, neles você pode instanciar variáveis default e até mesmo usar um _Rest Patern_, que nada mais é que uma variável que receberá vários valores.

```javascript
// valor default
function func(a, b, c = 10, d = c + 2) {
  return a + b + c;
}
func(10, 10); // 30
// Rest Patern sempre o último
function func(a, b, ...c) {
  return c;
}
func(1, 2, 3, 4, 5, 6); // [3,4,5,6]
```

Por exemplo na primeira função nós definimos que, caso não haja valor para `c`, quando a função for chamada o valor sera igual a 10 e mostramos também a possibilidade de usar argumento logo após sua declaração ainda dentro dos parênteses da função.

Na segunda temos o `c` vindo logo após o _Rest Patern_ (...) isto implica que depois dos dois primeiros valores `a` e `b`, todos os outros serão jogados para dentro de `c` como uma lista.

Existe uma função chamada IIFE _Imediatly invoked function expression_, ela permite você a isolar um escopo através de uma função que se auto chama automaticamente. Caso queira exportar alguma variável apenas instancia-la de forma global. E se quiser incluir uma variável basta colocar nos parenteses de fora.

```javascript
(function () {
  console.log(jquery);
  vargolbal = 20;
})(jquery);
```

Essas funções por exemplo salvaram muito numa empresa aonde trabalhei, pois eles "neutralizavam", algumas instanciações de classes instanciadas duas vezes. Normalmente não da este erro, porém, era um site GIGANTE numa unica página que chamava diversas vezes várias extensões. E este escopo deu a liberdade de cada um instanciar da forma predileta cada extensão disponível

Podemos também utilizar ela para fazer um escopo async sem precisar criar uma "função", por exemplo:

```javascript
(async function () {
  const x = await new Promise((resolve, reject) =>
    setTimeout(reject, 100, "foo")
  );
})();
```

Dica: Você pode utilizar o Promise para lidar com várias requisições ao mesmo tempo, por exemplo

```javascript
(async function () {
  // Colocar o await aqui fária que você tenha requisições feitas 1 por vez
  const req1 = fetch("url...");
  const req2 = fetch("url...");

  // Botando aqui, ele fará as requisições juntas e esperará todas terminarem
  const promisses = await Promise.all([req1, req2]);
})();
```

## 9.3 Recursividade

Recursividade é quando uma função chama a si propiá para gera um _looping_, elas são perigosas, pois, você pode se botar em um _looping_ infinito.

```javascript
function contador(num) {
  if (num < 200) return contador(num + 10);
  return num;
}
```

## 9.4 Função de callback

Também podemos criar funções que se invocam quando uma acabar formando assim um ciclo de atividades um exemplo desse formato seria

```javascript
function func1(callback) {
  if (callback) callback();
  console.log("Resto da exec");
}

function func2() {
  console.log("escopo da função");
}

func1(function () {
  func2();
});
```

Isto é um exemplo de criar funções de _callback_ aonde se passa uma função dentro da outra, isto pode ser um ciclo de quantas funções você quiser!

Funções de _callback_ tem este nomes por serem muito utilizadas em _request_, aonde o código tem que ficar esperando a resolução de outro código, essa é uma ferramenta gigantesca dentro da programação do Javascript, pois a mesma é uma linguagem assíncrona, ou seja, a ordem de execução do java script não é linear, por exemplo rode ai:

```javascript
function func1() {
  setTimeout(function () {
    console.log("f1");
  }, 1200);
}

function func2() {
  setTimeout(function () {
    console.log("f2");
  }, 1500);
}

function func3() {
  setTimeout(function () {
    console.log("f3");
  }, 800);
}

func1();
func2();
func3();
```

Qual foi sua resposta? exato f3 f1 f2, porque isso? Pois o Javascript roda todas ao mesmo tempo. Agora imagina você faz um _request_ a um servidor, e a resposta varia nos dias bom 3 segs e nos dias ruins 20segs... Você perderia muito temo colocando para todos 20 segundos e tomaria erros nos dias ruins com 3 segundos. Qual a solução?

```javascript
function func1(callback) {
  setTimeout(function () {
    console.log("f1");
    if (callback) callback();
  }, 1200);
}

function func2(callback) {
  setTimeout(function () {
    console.log("f2");
    if (callback) callback();
  }, 1500);
}

function func3() {
  setTimeout(function () {
    console.log("f3");
  }, 800);
}

func1(function () {
  func2(function () {
    func3();
  });
});
```

deste jeito não importa quanto tempo demore seu _request_, sempre executara na ordem que você deseja no seu código. ISSO É UMA FUNÇÃO _CALLBACK_!

## 9.5 Funções geradoras

Existe também funções geradoras, nelas se pode fazer se fazer execuções em passos.

```javascript
function* idfunc(x) {
  var index = x;
  while (true) yield index++;
}

var gen = idfunc(2);

console.log(gen.next()); // {value:0, done:false}
console.log(gen.next().value); // 1
console.log(gen.next().value); // 2
console.log(gen.next().value); // 3
```

Como visto está função ela pelo fato de estar em um while(true) ela sempre que ser chamada ira continuar o ciclo, porém, estas funções normalmente são muito boas para se usar em _request_, pois, você separa a execução em etapas, como por exemplo, chamada do servidor, valor chegou, criação do _output_ do valor

É importante falar que toda vez que você da next() na sua função _yield_ você recebe um objeto contendo o _value_ e o _status_ como exemplificado no primeiro console

Quando os passos da função acabar o resultado do value será _undefined_ e a variável _done_ true

Uma utilização que existe para funções geradoras é quando quer percorrer um _iterable_ passo a passo.

Para utilizar basta chamar classe Symbol é utilizar a propriedade _iterator_ para percorrer um _iterable_.

```javascript
const txt = "Robs";
// Todo iterable tem uma propriedade erdada pelo pai, que tem a mesma referência que o Symbol.iterator, e eles apontam para uma função
// Que tranforma o objeto iterable em uma função geradora
const it = txt[Symbol.iterator]();

console.log(it.next()); // {value: "R", done: false }
console.log(it.next()); // {value: "o", done: false }
console.log(it.next()); // {value: "b", done: false }
console.log(it.next()); // {value: "s", done: false }
console.log(it.next()); // {value: undefined, done: true }
```

Se pode também criar uma cadeia de funções geradoras, apenas colocando a função dentro de um _yield_ com \* da outra função

```javascript
function* delegate() {
  yield 3;
  yield 4;
}

// Outer generator function
function* begin() {
  yield 1;
  yield 2;
  yield* delegate();
}
```

Vale a pena comentar que o valor de de _yield_ pode ser trocado pelo valor que é inserido na função quando chamada... exemplo:

```javascript
function* logGenerator() {
  console.log(0);
  console.log(1, yield);
  console.log(2, yield);
  console.log(3, yield);
}

var gen = logGenerator();

gen.next(); // 0
gen.next("valor1"); // 1 valor1
gen.next("valor2"); // 2 valor2
gen.next("valor3"); // 3 valor3
```

Existe mais dois tipos de funções as **construtoras** e as **fábricas**, porém iremos abordá-las na parte de Classe

# 10. Repetição

Na programação existe um meio de fazer _looping_ sem ser por funções recursivas e agora iremos abordá-las

## 10.1 For

Este laço de repetição que ocorrera até que a condição seja falsa e ele funciona por base a: Inicio, condição, e incremento

```
for(x=0; x<10; x++){
    console.log(x)
}
//resp = 0 1 2 3 4 5 6 7 8 9 10
```

Existe também outros dois tipos distintos de `for`, o `for... of` e o `for ...in`. a diferença entre os dois é que o "of" usa o valor e só funciona com iteráveis e o "in" usa a chave.

```
//           0  1   2  Chaves
let notas = [10,6,8] //  valores
let alunosNotas = {Tomas:10,    Bijega:8,   Lucas:6}
                 //chave:valor chave:valor chave:valor
```

**OBS:** Iteráveis são atos que se repetem, por exemplo, uma `Array` ou `string`

```javascript
for (x in [5, 6, 7]) {
  console.log(x);
}
// resp = 0 1 2 Pois ele passara pelas chaves do array
for (x of [5, 6, 7]) {
  console.log(x);
}
// resp = 5 6 7 Pois passará pelos valores do array
```

Existe também uma função dos _arrays_ e objetos chamado foreach(), ela é uma função que da a todo ciclo o valor, o seu índice e a lista completa. A forma de utilizar também é um pouco diferente.

```javascript
let x = [10, 20, 30];
x.forEach(function func(valor, indice, listacompleta) {
  console.log(valor, indice, listacompleta);
});
```

O resultado no log será 10 0 [10, 20, 30], 20 1 [10, 20, 30], 30 2 [10, 20, 30]. É uma forma de fazer a repetição e ter todos os valores possiveis da lista.

**OBS: Uma coisa importante é que no `forEach`, nós não podemos utilizar `break` ou `continue`, porque ele não é uma iteração e sim uma função**

## 10.2 while

Este laço de iteração é normalmente usado, quando não sabemos quantos passos precisaremos para chegar ao ponto de parar. Ele é muito utilizado por exemplo em funções que esperam outra, nós deixamos em um _while_ que espera por exemplo 5 em 5 segundos na função A que espera a função B terminar e tirar a função A do _while_ de espera.

É uma diferença pequena mas quando eu entendi fiquei UAAAAU.

```javascript
flag = true;
x = 1;
while (flag) {
  x++;
  flag = x == 3 ? false : true;
  console.log(x);
}
// resp = 2 3 pois parará de executar quando x for igual a 3
```

Existe também uma forma de executar antes da condição do _while_ usando o do _while_

```javascript
flag = true;
do {
  flag = false;
  console.log("oi");
} while (flag);
// resp = oi executará uma vez o do e depois só re-executara caso o while seja verdade
```

## 10.3 Break e Continue

Essas duas palavras reservadas tem um papel importante dentro das repetições.
Continue quando executada, para o circulo de iteração e vai para o próximo, já break para o ciclo como todo

```javascript
x = 0;
while (true) {
  x++;
  if (x == 2) continue;
  if (x == 4) break;
  console.log(x);
}
// resp = 1 3 Pois quando o x for igual a 2 ele não irá executar até o final e quando for 4 irá parar a iteração.
```

# 11. Classes

Classes são moldes para dados afim de facilitar a criação de objetos. Dentro do javascript **não existe classe**, essas classes são apenas abstrações.

Existem algumas coisas positivas em usar esse "modelo" de programação e em 2020 foi o modo mais famoso de se programar em Java Script. Básicamente os beneficios de seguir esse formato de forma resumida é:

- Abstração -> deixa o código mais facil de se utilizar
- Encapsulação -> permite o código ser privado com _closure_
- Herança -> permite que você reutilize código de outras áreas
- Polimorfismo -> permite que o código reutilizado possa ser subiscrito

## 11.1 Introdução as classes

Antes de irmos ao código temos que entender oque são objetos, objetos são como caixas, essas caixas são armazenamentos de propriedades, e objetos de uma mesma "classe" terão propriedades iguais, porém provavelmente valores diferentes. Uma observação, leia fluido essa parte de introdução iremos exemplificar melhora na hora de mostrar como se cria os objetos.

```
//   prop   valor    prop  valor
    {nome: 'Rubens', idade: 19}
    {nome: 'Giovana', idade: 21}
```

Por exemplo imagina uma caixa que tem dois atributos dentro dela: Nome e idade. Esta caixa é um objeto, podem existir muitas caixas, cada caixa tem um tipo de nome e idade ou não. Para que nós na programação não tenhamos que ficar criando na mão toda vez que queremos usar algo com atributos de nome e idade, criamos uma classe que funciona como um molde para criar caixas que suportem tais propriedades.

Essas propriedades na programação em javascript são chamadas de _property_ do objeto, também existe a possibilidade de herdar características de uma classe através da herança permitindo até ter polimorfismo.

Essas _properties_ podem ser qualquer um dos valores primitivos ou por referencias que nós vimos anteriormente.

Dentro dos objetos também existe duas formas para se mexer com as propriedades da mesma, a primeira é o _get_ o qual permite você a entregar a propriedade da forma que você quiser, e a outra é o set, que permite você fazer uma função antes de alterar o valor da propriedade.

Quando queremos definir melhor uma propriedade do objeto temos que usar uma função do Java Script, essa função está presente em uma classe de escopo global criada automaticamente pelo próprio Java Script. O nome dessa classe é Object e iremos utilizar um método dela chamada defineProperty ou quando é mais de um defineProperties. ela permite a nós configurarmos como a propriedade vai se comportar.

Mais um fator dentro do Java Script, é que dentro dos objetos nós podemos usar o componente _this_, _this_ é uma palavra reservada do Java Script para utilizar o dono do escopo dentro dele mesmo. Por exemplo, quando criamos uma classe nós estamos criando um padrão para objetos, quando estou dentro dessa classe, eu posso invocar o objeto dentro das funções com _this_.

```javascript
function Pessoa(nome, idade) {
  this.nome = nome;
  this.idade = idade;
}
```

Neste exemplo estamos criando um objeto pessoa utilizando através de uma função construtora, e nela eu pego o objeto através do _this_, pois _this_ se refere ao objeto sendo criado pelo molde.

Apenas um adendo a palavra _this_ vai sempre se referir ao local que for chamado e não vinculado ao valor da classe

Para finalizarmos essa parte introdutória vou falar sobre o _new_, que também é uma palavra reservada do Java Script para criar um objeto vazio, alguns métodos usam o _new_ para criar objetos pois eles apenas alteram o objeto não os cria.

Agora que expliquei o básico sobre objetos vamos entender como se criar classes. Como dito antes, classe em Java Script não existe, porém, existe algumas formas de trabalhar de forma semelhante a linguagem do formato POO (Programação orientada a Objetos). E esta forma de se trabalhar se divide em três.

## 11.2 Funções construtoras

Este tipo de função necessitas da palavra new antes, se não irá se referenciar a _window_, o objeto global do Java Script.

```javascript
function Pessoa(nome, peso, altura) {
  // Variáveis privadas
  const chamar_id = function () {
    return 1; // imagina isso aqui faz um request a um servidor
  };
  const ID = chamar_id();
  let alturaPrivada = altura;

  // Variáveis públicas
  this.peso = peso;
  this.falar = function () {
    return `${this.nome} está falando.`;
  };
  Object.defineProperties(this, {
    nome: {
      enumerable: true, // mostra a variável no laço de repetição for/in  default quando
      // criado pelo defineproperty = false, quando normal true
      value: nome, // seta o valor da propriedade default undefined
      writable: true, // permite ou não a alteração do valor da propriedade default true
      configurable: true, // permite ou não a alteração sobre a propriedade  default true
    },
    altura: {
      enumerable: true,
      set: function (altura) {
        if (typeof altura == "string") {
          throw new TypeError("BadValue");
        }
        alturaPrivada = altura;
      },
      get: function () {
        return alturaPrivada;
      },
      configurable: true,
    },
  });
  Object.defineProperty(this, "imc", {
    enumerable: true,
    configurable: true,
    get: function () {
      return this.peso / alturaPrivada;
    },
  });
}
// Criação através do new
const p1 = new Pessoa("Caio");
const p2 = new Pessoa("Pedro");
const pessoa = new Pessoa("cleber");
p1.imc; // não precisa do () pois é 1 get
p1.altura = 200; // não precisa do () pois é 1 set
p1.ID; // volta nada pois é uma variável protegida
```

A função construtora ela é forma mais performática de se criar um objeto, pois ela é exatamente oque o java script faria para criar uma "classe". Neste exemplo estamos criando uma função que retorna para nós um objeto do tipo Pessoa.

Agora vamos comentar sobre as peculiaridades, nas funções construtoras podemos criar variáveis e funções privadas, basta não colocar o this.propriedade. Podemos criar propriedades também mais definidas através da função defineProperties ou defineProperties da classe Object. Nela existe settings como _enumerable_, _value_, _writable_, _configurable_, _get_, _set_ e não sei se tem mais! Honestidade é uma virtude.

Quando se usa _set_ e _get_ não há necessidade de usar _value_ e _writable_.

Uma dica é não usar o set na mesma variável que se aplica. Isto não deve ser feito, pois você entrará num ciclo sem fim, pois, imagina você fará uma alteração em um valor do objeto e no final deste set você ira atribuir o valor no _this_, oque irá chamar o set novamente, então muito cuidado. Por exemplo eu altero a alturaPrivada não a this.altura e quando eu dou _get_ da altura eu pego o valor da alturaPrivada.

**OBS:** Não é necessário depois de se criar o _get_ de usar () para chamar o valor da variável.

```javascript
//apesar de altura ser uma função get ela nao precisa de () isso se aplica também as próximas!
const p1 = new Pessoa("Pedro").altura;
```

## 11.3 Funções fábricas

Este tipo de função não necessita escrever new antes da função pois ela já volta um objeto.

```javascript
// Factory function (Função fábrica)
function criaPessoa(nome, sobrenome, a, p) {
  // privador
  ID = 1; // imagina a função para pegar ID
  return {
    nome, // quando se atribuido assim o nome da variável se tornara o valor da chave
    sobrenome,

    // Getter
    get nomeCompleto() {
      return `${this.nome} ${this.sobrenome}`;
    },

    // Setter
    set nomeCompleto(valor) {
      valor = valor.split(" ");
      this.nome = valor.shift();
      this.sobrenome = valor.join(" ");
    },

    fala(assunto = "falando sobre NADA") {
      return `${this.nome} está ${assunto}.`;
    },

    altura: a, // aqui por exemplo especifico a chave
    peso: p, // pois desejo ela diferente do nome da variável

    // Getter
    get imc() {
      const indice = this.peso / this.altura ** 2;
      return indice.toFixed(2);
    },
  };
}
const p1 = criaPessoa("Luiz", "Otávio", 1.8, 80);
const p2 = criaPessoa("João", "Otávio", 1.9, 57);
const p3 = criaPessoa("Junior", "Otávio", 1.5, 110);
```

As coisas já ensinadas ali em cima se repetem aqui só vale ressaltar duas coisas:

-Não precisa de _new_ para criar o objeto

-Nesta nova forma podemos isolar valores e funções de dentro dos objetos utilizando eles dentro da função porém fora do return.

É uma forma diferente de se criar objetos, no final vai de gosto de cada um, eu mesmo por exemplo não gosto muito das _factorys_.

## 11.4 Classe

Agora neste último exemplo, temos um simulador de Classe, ela tenta imitar o formato de classes de outras linguagens, afim de facilitar a vida dos programadores, porém, vale lembrar que no final ela sera apenas uma _factory_ function disfarçada e facilitada para você

```javascript
// Symbol para criar uma variável "protegida"
// Para quebrar essa proteção bastaria você getOwnPropertySymbols eu explico dps
const _idade = Symbol("idade");
class Pessoa {
  constructor(nome, idade) {
    this.nome = nome;
    this[_idade] = idade;
  }

  get idade() {
    return this[_idade];
  }

  set idade(idade) {
    if (idade >= 100 || typeof idade !== "number" || idade <= 0) return;
    this[_idade] = idade;
  }

  aniversario() {
    if (this[_idade] >= 100) return;
    this[_idade]++;
  }
  falar() {
    console.log(`Meu nome é ${nome} e eu tenho ${idade} anos`);
  }
}
```

É uma forma muito mais fácil de se criar objetos, porém algumas vezes não é muito performática.

Neste exemplo que eu escolhi eu usei através de _Symbol_, aquele tipo primitivo que nós vimos lá trás uma forma de transformar uma variável como idade em uma variável privada, pois mesmo se você tentasse usar pessoa.idade você não poderia acessar ela diretamente. Até existe alguma forma de acessar esta variável, eu creio, porém eu não sei kkk.

No final cabe a você conhecer as três e escolher a sua forma de programar, cada um com seu gosto e foco. Muitas vezes também vai depender muito do trabalho para quem você irá prestar...

Para continuar nosso aprendizado devemos olhar sobre como os objetos são criados pelas classes e como podemos fazer classes se implementares. Então agora iremos abordar herança

# 12. Herança

Bom herança na linguagem POO é a habilidade de uma classe adquirir atributos de uma outra classe, assim criando herança, uma classe pai (abstrata) e uma classe filha (específica)

Por exemplo uma classe Eletrônico pode ser pai de uma classe Celular, pois, um celular é um eletrônico + ...

e antes de irmos ao assunto de como _codar_ as heranças irei ensinar o funcionamento delas dentro do javascript

Javascript é um caso peculiar, pois ela funciona por protótipos. Na mesma natureza dela não ter classes em si, elas também não tem herança em si. Oque existe no JavaScript é uma herança por protótipos

Dito isso quando se cria uma classe que ganha atributos de outra classe, é como se pegássemos a antiga classe e colocássemos ela dentro de outra

Toda classe tem seu _prototype_ que é o protótipo que os objetos criados pela classe seguem. Normalmente dentro dela tem duas coisas, o construtor da classe e o \__proto\_\_ ou \_underprototype_

O construtor se refere a própria classe já a _underproto_ se refere ao pai. Apenas passando aqui para lembrar quem _underproto_ é uma variável de referência e não duplica o valor da classe pai, ou seja, não impacta no uso de memória

Falando assim fica muito abstrato vamos ao que ver mais de perto :)

_Underproto_ é uma variável de referência que liga o objeto a classe do pai, no caso a função construtora. Caso seja uma classe o _underproto_ dela irá apontar para a classe pai dela.

**OBS:** NÃO MEXA NELA QUANDO SE USA CLASSE! Recomendação do MDN

Ok, um fato para você! Toda classe que você cria, não importa quantas heranças, todos virão do mesmo lugar no final Object()

Isso nós podemos observar no _underproto_ das classes, se você observar nos objetos criados por exemplo nas funções criadora de pessoas "exemplo anterior", você vera que dentro do _underproto_ do objeto haverá o _prototype_ da classe Pessoa, e se você ver de novo o _underproto_ terá Object assim criando uma herança de protótipos.

Curiosidade o _underproto_ de Object é _undefined_ ou seja não existe!

Algumas linhas de código para exemplificar para vocês

```javascript
Pessoa.prototype.__proto__ == Object.prototype; // true
p = new Pessoa("z", 1);
p.__proto__ == Pessoa.prototype; // true
p.__proto__.__proto__ == Object.prototype; // true
```

Com isso temos o conhecimento básico para entender oque é herança de objeto para classe e de uma classe para outra

Vou mergulhar primeiro dentro do assunto de herança de classe para objeto depois de classe para classe.

## 12.1 Herança classe objeto

Agora vem o pulo do gato, dentro de uma classe o _prototype_ é dividido dentre todos os objetos ou seja:

```javascript
Pessoa.prototype.func = () => console.log("OLA");
p2 = new Pessoa("z", 1);
p3 = new Pessoa("z", 1);
p2.func == p3.func; //true pois a referencia é a mesma
```

Isto ocorre devido ao encadeamento da herança de protótipos, quando chamo algo em um objeto e não exite em suas propriedades ele olha dentro de _underproto_ que seria o _prototype_ da classe , se não encontra de novo vai para o _underproto_ da classe e assim por diante

Aos gênios de plantão que já perceberam o potencial disso aqui parabéns, aos que ainda não entenderam, pode relaxar, vou explicar agora

Seguinte, imagina um servidor com 20000 requisições diárias, agora imagina esse servidor rodando nossos códigos da função construtora de Pessoa. A cada 1 requisição 1 pessoa nova dentro da memória... 20000 funções falar, instanciadas na memória... Isso é realmente necessário? A resposta é não! Podemos através do uso do _prototype_ criar um local aonde as funções sejam armazenadas apenas uma vez na memória.

Agora vou dar um exemplo

```javascript
//SEM PROTOTYPE
function Teste2() {
  this.test = () => console.log("test");
}
let list_obJava Script = [];

console.time("Teste");

for (let i = 0; i < 20000; i++) {
  list_obJava Script.push(new Teste2());
}

console.timeEnd("Teste"); // 5 ~ 9 ms

//PROTOTYPE
function Teste() {}
Teste.prototype.test = () => console.log("test");
let list_obJava Script = [];

console.time("Teste");

for (let i = 0; i < 20000; i++) {
  list_obJava Script.push(new Teste());
}

console.timeEnd("Teste"); // 2 ~ 4 ms
```

Apenas mais uma observação, caso você use class ele já irá deixar os métodos todos preparados dentro de _prototype_ da classe!

Agora vamos para como executar a herança de uma classe para outra

## 12.2 Herança classe classe

Eu só sei criar herança nas construtoras e nas classes, nas fábricas **acho** que isso não existe, pois, todas elas são da classe Object.

Bem vamos começar pelas funções construtoras

Para os exemplos criarei classes contendo conta como classe genérica, pai ou Super

E classes conta corrente e conta poupança para classes especificas ou filho

```javascript
function Conta(agencia, conta, saldo) {
  // SuperClass / Classe pai
  this.agencia = agencia;
  this.conta = conta;
  this.saldo = saldo;
}

Conta.prototype.sacar = function (valor) {
  if (valor > this.saldo) {
    console.log(`Saldo insuficiente, o saldo restante é: ${this.saldo}`);
    return;
  }

  this.saldo -= valor;
};

Conta.prototype.depositar = function (valor) {
  this.saldo += valor;
};

function ContaCorrente(agencia, conta, saldo, limite) {
  Conta.call(this, agencia, conta, saldo);
  this.limite = limite;
}
ContaCorrente.prototype = Object.create(Conta.prototype);
ContaCorrente.prototype.constructor = ContaCorrente;

ContaCorrente.prototype.sacar = function (valor) {
  if (valor > this.saldo + this.limite) {
    console.log(`Saldo insuficiente: ${this.saldo}`);
    return;
  }

  this.saldo -= valor;
};

function ContaPoupanca(agencia, conta, saldo) {
  Conta.call(this, agencia, conta, saldo);
}
ContaPoupanca.prototype = Object.create(Conta.prototype);
ContaPoupanca.prototype.constructor = ContaPoupanca;
```

Como se pode observar, primeiro foi criado a função Conta, nela é criado o modelo básico do objeto, depois adicionei dentro da classe Conta em seu prototype duas função padrão para todos os objetos, sacar e depositar

Então criarmos a primeira Classe filho, ContaCorrente, nela nós chamamos a classe pai através da função call(). Está função por sua vez invoca dentro de um objeto as propriedades de uma outra classe.

Logo após existe duas linhas para a vinculação do _prototype_ da classe pai, com o prototype da classe filha e a especificação do _constructor_. Fazemos isso para vincular as funções do _prototype_ da SuperClase (Conta) no _prototype_ da filha (ContaCorrente).

Na primeira linha nós criamos um _prototype_ novo usando a função da classe Object, e usamos o _protype_ da Super classe para pegar as funções da mesma e atribuímos esse _prototype_ no _prototype_ da classe filho

depois nós adicionamos um construtor a esse novo _prototype_, para que os objetos criados pela classe consiga encontrar a cadeia de heranças

Com isso nós fizemos uma herança, através do método call chamando as propriedades da classe super, da criação de um _prototype_ contendo o _prototype_ da conta e da especificação do _constructor_ desse novo _prototype_.

depois disso é feito uma instanciação de função com o mesmo nome para subscrever o método sacar da classe Super, seguido da criação da nova classe ContaPoupanca, que por sua vez foi só criada para mostrar que não haverá nenhuma alteração nela, pois ela herda de conta não de conta corrente.

E agora vamos para a sintaxe de classe

```javascript
class Conta {
  constructor(agencia, conta, saldo) {
    this.agencia = agencia;
    this.conta = conta;
    this.saldo = saldo;
  }
  depositar(valor) {
    this.saldo += valor;
  }

  sacar(valor) {
    if (valor > this.saldo) {
      console.log(`Saldo insuficiente, o saldo restante é: ${this.saldo}`);
      return;
    }

    this.saldo -= valor;
  }
}

class ContaCorrente extends Conta {
  constructor(agencia, conta, saldo, limite) {
    super(agencia, conta, saldo);
    this.limite = limite;
  }
  sacar(valor) {
    if (valor > this.saldo + this.limite) {
      console.log(`Saldo insuficiente, o saldo restante é: ${this.saldo}`);
      return;
    }

    this.saldo -= valor;
  }
}

class ContaPoupanca extends Conta {
  constructor(agencia, conta, saldo) {
    super(agencia, conta, saldo);
  }
}
```

Seguindo o mesmo exemplo porém com a sintaxe de classes

Ufaaa, passamos por classes rapaziada!!!

Agora vamos para uma parte mais tranquila para relaxar nossas cabeças... Bem vindo ao javascript Síncrono

# 13. Sync

Lembra que eu te falei sobre os _callbacks_? Então essa é a forma antiga de se resolver o paradigma da não sincronicidade do javascript. Hoje me dia nós resolvemos esses problemas com uma forma mais moderna chamada _promise_

Antes de irmos ao código de como trabalhar com isso, gostária de falar rapidamente como básicamente o JavaScript funciona no quesito `async`

Bom, como já comentado antes JavaScript tem apenas uma _thread_ que executa o código, e o funcionamento dele é executar linha por linha sem esperar a finalização da linha passada. Mas para aonde vai essa linha que não foi finalizada? Isso depende muito onde você está executando, mas em linhas gerais existe um padrão no funcionamento que é o seguinte:

O código fica em segundo plano executando e quando termina vai para alguma das filas de espera, como por exemplo _call back_, aonde é colocada para executar no _call stack_ do Java Script assim que o mesmo fica vazio.

Um exemplo é o do _browser_ onde um _event listener_ de _load_ é adicionado a uma imagem... Este carregamento vai ficar executando em segundo plano até sua finalização, quando acabar será passado para o _call back_ e depois para o _call stack_ aonde será executado.

Quando ocorre essa passagem de _call back_ para _call stack_ é oque as pessoas chamam de _event loop_.

Lembra que eu falei que existem mais de uma fila? Então, dependendo do ambiente que o Java Script está sendo executado essas filas podem mudar... Por exemplo no _browser_, além do _call back_ existe também o _microservice queue_, que funciona básicamente igual ao _call stack_, porém ele tem preferência na hora de ser executado sobre o _call back_. Básicamente o _microservice queue_ são linhas de códigos criadas para serem executadas depois do fluxo normal de forma sincrona no meio do Java Script. Você pode criar uma através de uma função `queueMicrotask()`, **que eu não recomendo** ou por `promise` que é oque vamos aprender agora!

**OBS: Eu ACREDITO que no JavaScript puro só exista o _microservice queue_, mas isso eu não tenho certeza... Eu acho que vale a pena você dar uma pesquisada e se achar a resposta disso poderia comentar aqui para me ajudar a deixar isso aqui tinindo!**

## 13.1 Promise

_Promises_ são objetos que podem ser bem sucedido ou mal sucedido ou em resolução "funcionou ou não ou em progresso", isso possibilita que elas possam fazer uma cascata de acontecimentos como nas _callback_

Sua utilização é bem diferente das funções _callback_, e para mostrar na pratica as _promise_ suas funções, usarei do mesmo exemplo da _callback_

```javascript
function func(qualfunc, tempo) {
  return new Promise((resolve, rejected) => {
    setTimeout(() => {
      if (typeof qualfunc !== "string") {
        rejected("ERROR");
        return;
      }
      resolve(qualfunc);
      return;
    }, tempo);
  });
}

func("primeiro", 5000)
  .then((resposta) => {
    console.log(resposta);
    return func("segundo", 1000);
  })
  .then((resposta) => {
    console.log(resposta);
    return func("terceiro", 3000);
  })
  .then((resposta) => {
    console.log(resposta);
  })
  .catch((er) => {
    console.log("Erro encontrado=>" + er);
  });
```

Explicando o código, a nossa querida função retorna o nosso objeto _promise_, que por sua vez vai executar uma função. Está função normalmente é inserida como uma _arrow function_ e na maioria dos casos irá receber resolve e _rejected_ "ou qualquer nome que você quiser", essas duas variáveis irão mostrar para o código quando deu certo e quando deu errado. Quando seu código cair no resolve ele será evocado com o then, quando seu código cair no _rejected_ será evocado pelo _catch_. Podemos observar que o return do objeto _promise_ executa seu método then quando terminado a função e isso faz que tenhamos um ciclo de funções

Você pode brincar com o _catch_ trocando os valores das função exemplo de terceiro para 3 ou primeiro para 1 etc... o importante que para cair no _catch_ é necessário que caia no _rejected_ para simular um erro

## 13.2 Sync Await

Mas as soluções não pararam por ai, os deuses do javascript decidiram criar uma forma ainda melhor para lidar com necessidades síncronas, então criaram as duas palavras sync a qual permite uma função rodar de forma síncrona e await que especifica aonde o código da função deve esperar para continuar seu _debug_.

vamos ao mesmo exemplo porém com async e await

```javascript
function func(qualfunc, tempo) {
  return new Promise((resolve, rejected) => {
    setTimeout(() => {
      if (typeof qualfunc !== "string") {
        rejected("ERROR");
        return;
      }
      resolve(qualfunc);
      return;
    }, tempo);
  });
}

async function rodar() {
  try {
    const func1 = await func("um", 2000);
    console.log(func1);
    const func2 = await func("dois", 1000);
    console.log(func2);
    const func3 = await func("tres", 500);
    console.log(func3);
  } catch (er) {
    console.log("ERRO " + er);
  }
}
rodar();
```

Apenas lembrando toda função `async` tem como seu _return_ uma _promise_

Pronto olha que sintaxe linda! criamos uma função que permite variáveis await através da _keyword_ `async`, depois usando um _try_ rodamos nossas _promissies_, e caso alguma delas não de certo, elas irão terminar no _catch_

Uma nota, no _default_ das _promises_ todas elas irão parar quando uma voltar _rejected_, por conta do `try` e `catch`

## 13.3 Funções úteis

Agora irei falar sobre algumas ferramentas super legais que existem dentro das _promisies_

- all - > executa uma lista de _promisies_, e só entrega o resultado quando todas terminarem. Se uma _promise_ for rejeitada todas serão
- race - > executa uma lista de _promisies_ e só entrega a primeira _promise_ que terminar. Não para as demais _promisies_
- resolve - > retorna o valor de sucesso de uma função
- reject - > retorna o valor de fracasso de uma função
- any - > retorna a primeira que terminar positivamente e para as outras
- allSettled -> executa uma lista de _promisies_, e entrega todas, rejeitadas ou não.

Agora irei exemplificar em código essas funções

```javascript
// função promise para executar os exemplos
function func(qualfunc, tempo){
    return new Promise((resolve, rejected) => {
        setTimeout(() =>{
            if(typeof qualfunc !== "string"){
                rejected("ERROR")
                return;
            }
            resolve(qualfunc)
            return;
        }, tempo)
    })
}

// uma promise depois que resolvida não voltara sozinha ao estado de espera, então não
// saia executando as funções com a mesma lista
const promiselist = [
    'ola',
    func("1", 3000),
    func("2", 4000),
    func("3", 2000)
]
// all
Promise.all(promiselist) // isso resultara numa _promise com 4 valores, aproveite e já
// de uma olhada dentro do objeto promise, olha o status (andamento, rejeitada, fulfilled)
// Também olhe aonde se encontra os valores
// Outra coisa dentro da promiselist haverá também todas as promises resolvidas separadas

// race
Promise.race(promiselist) // isso executara todas as promisies e irá devolver a
// primeira que concluir sua execução, só um adendo todas promisies são resolvidos

//resolve e rejected
function baixapagina(page){
    if(page)
        return Promise.resolve("Pagina carregada") //  ou Promise.rejected("string")
    return Promise((acp,rej) => {...Carregar a Página...})
} // Este exemplo serve para você observar como o resolve pode ser útil
// neste caso você que já programou toda uma base para resolver as promises
// não precisa fazer um if fora caso a pagina já exista

// any
// Criando as promises
const promise1 = Promise.reject(0);
const promise2 = new Promise((resolve) => setTimeout(resolve, 100, 'quick'));
const promise3 = new Promise((resolve) => setTimeout(resolve, 500, 'slow'));

// Criando Array
const promises = [promise1, promise2, promise3];

//Executando a função any que voltará a primeira promise que der certo, e para as outras
Promise.any(promises).then((value) => console.log(value)); // "quick"

// allSettled
//Criando as promises e colocando em array
const promise1 = Promise.resolve(3);
const promise2 = new Promise((resolve, reject) => setTimeout(reject, 100, 'foo'));
const promises = [promise1, promise2];

// Executando allSettled executa todas e volta a resposta, mesmo sendo uma falha
Promise.allSettled(promises).
  then((results) => results.forEach((result) => console.log(result.status)));// "fulfilled" "rejected"


```

Essas ferramentas são muito utilizadas em _requests_, ou seja quando se precisa de algo de fora do seu código e que você chama através um pedido http

Caso não conheça quais são os códigos de status http de uma olhada [link](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Status)

até onde eu sei existe dois tipos padrões de _request_ no javascript o xml que é antigo e o _fetch_ mais novo. Vale a pena ir no MDN depois dar uma olhada neles

Eu não uso nenhum dos dois hoje em dia, pois existem ferramentas que facilitam essas requisições, a minha predileta é Ajax do Jquery, porém existem pessoas que usam o Axios e ai vai por outros

## 13.4 XMLHTTPREQUEST

Neste local irei exemplificar como utilizar os dois nativos do javascript o XML

```javascript
const request = (obj) => {
  return new Promise((resolve, reject) => {
    const xhr = new XMLHttpRequest();
    xhr.open(obj.method, obj.url, true);
    xhr.send();

    xhr.addEventListener("load", () => {
      if (xhr.status >= 200 && xhr.status < 300) {
        resolve(xhr.responseText);
      } else {
        reject(xhr.statusText);
      }
    });
  });
};

const objConfig = {
  method: "GET", // POST, DELETE ou UPDATE
  url: "link", // LINK
};

request(objConfig)
  .then((res) => console.log(res))
  .catch((er) => console.log(er));
```

Explicarei o código acima, primeiro este código é um xmlhttprequest, ele tem que ser envolvido em uma Promise para que o código não execute antes do termino da requisição, após isso temos que falar para o objeto xml qual sera o método, ou seja _get_, _post_, _delete_ ou _update_, depois falamos a url, ou seja o link da onde ele pega a informação

Após isso colocamos um _listener_, que dispara quando o arquivo foi carregado ou _load_. Quando esse _trigger_ é disparado verificamos o status do request e usamos o comando de _promise_ normal, neste exemplo eu uso then e _catch_

## 13.5 fetch

```javascript
var myHeaders = new Headers(); // Isso é para caso precise passar alguma chave de acesso
// Nunca usei isso com maestria para ser sincero

var myInit = {
  method: "GET", // POST, DELETE ou UPDATE
  headers: myHeaders,
};

async function func() {
  try {
    const response = await fetch("link", myInit);
    if (response.status >= 200 && response.status < 300)
      throw new Error("Erro no req");
    const text = await response.text(); // blob(), Java Scripton() existem varias formas para
    //obter os dados
    console.log(text);
  } catch (er) {
    console.log(er);
  }
}
```

Já neste exemplo eu uso o _fetch_, está função não precisa estar em volta de uma _promise_, pois ela já devolve uma. Esse modo que eu fiz é apenas para mostrar algumas possibilidades, porém, existem tantas que eu nem vou tentar falar kkkk

Continuando crio um objeto contendo o formato do meu _request_ e apenas insiro dentro do _fetch_ o link e o objeto de configuração

Como você deve ter reparado neste exemplo usei o async await try catch. Uma peculiaridade do _fetch_ é que ele devolve uma _promise_, ou seja, antes de acessar a informação você deve rodar outra função que resultara na informação. Essas funções podem ser blob, Java Scripton, text etc...
Essas funções vão variar do tipo de dado que você está requirindo

No código antes de você acessar a informação em si é recomendável você verificar o status do seu response, como é feito. Uma coisa que pode te levantar duvida é o _throw new Error_(), está classe irá ativar o _trigger_ do _catch_ e dará erro na função

Esses códigos você não poderá testar no seu navegador, eles são apenas para você entender o básico do funcionamento dos _request_, para mais informações olhem o MDN

[Fetch API](https://developer.mozilla.org/pt-BR/docs/Web/API/Fetch_API/Using_Fetch)
[XmlHTTPRequest](https://developer.mozilla.org/pt-BR/docs/Web/API/XMLHTTPRequest)

**OBS**:Uma ultima observação, entre o async await e o _then_ _catch_. Saiba os dois, pois muitas vezes um vai ser melhor que o outro, vai depender muiiito do contexto!

# 14. Regex

Agora vamos para uma parte muito interessante do javascript que são as expressões regulares.
Expressões regulares ou Regex são strings para pesquisas em textos grandes

Por exemplo imagina nós tenhamos um texto GIGANTESCOOOO, e precisaremos passar um for ou _while_ em todas as frases/caracteres, isso poderia ser muito complexo quando por exemplo, de um texto grande você precisa-se tirar todos os e-mails

Imagina só a quantidade de tipos de e-mail... Bem não seria fácil, porém com Regex isso se torna um pouco mais acessível

Regex é uma palavra em torno de /barras/, elas são _uppercase sensitive_, ou seja faz diferença se a letra é maiúscula. Caso não seja especificado o Regex irá parar na primeira ocorrência do texto

Regex não precisa ser apenas uma palavra existente no texto, existe diversos tipos de códigos que você pode expressar dentro deles, por exemplo /[a-z]/ significa um regex desde a até z.

Regex é uma coisa GIGANTE dentro do javascript e vale a pena você dar uma olhadinha e fazer algumas anotações para deixar na ponta da lápis, mas aqui vou ressaltar as que eu mais uso em meus estudos e práticas

Agora vou fazer uma lista com o nome e uma pequena explicação, e darei alguns padrões que eu uso ai no mundo a fora

Só lembrando existe MUITO MAIS QUE ISSO, esses são apenas oq eu lembro, para ter uma noção completa veja no [MDN](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Guide/Regular_Expressions)

## 14.1 Base

Esses são os formatos padrões dentro do Regex

- [] ou conjunto -> isto representa um intervalo de valores ou como o nome diz conjunto
- \- ou range -> determina dentro de um conjunto o tamanho dele tipo [a-z] "a até z"
- [^] ou conjunto negação -> a mesma coisa de um conjunto porém afirmando com negação
- ^ ou começa com -> fora do conjunto o ^ é uma expressão que diz que o regex tem que começar com
- $ ou termina com -> a mesma coisa do ^, porém, para terminar. Normalmente tanto $ quanto ^ são utilizados em formulários, elas também melhoram o uso da memória
- () ou grupo -> permite ao Regex ser flexível e também permite a referencia com \$ exemplo abaixo
- \ ou carácter escape -> faz que o próximo carácter não seja lido na ponta da língua como por exemplo os anteriores que caso sem o \ seria apenas uma letra
- | ou ou -> o ou da Regex kkkk
- (?:) ou não salva -> serve para não salvar o grupo para economizar memória, pois muitas vezes criamos grupos e não reutilizaremos ele depois

## 14.2 Keywords

Keywords são atalhos para expressões que utilizamos muito dentro de Regex

- \w ou Word -> [a-z], [A-Z] e [0-9] e \_ tudo que é letra, oque não entra é caracter especial
- \W ou noWord -> é a negação do \w
- /d ou numbers -> tudo que é numero vem aqui
- \D ou nonumbers -> tudo que não é número
- \s ou space -> espaço em branco como próprio nome kkk. Seja ele _tab_ ou qualquer outro tipo de espaço
- /n ou quebra de linha -> pega tudo que quebra linha
- /f ou avanço de página -> pega avanços de página
- \S ou nospace -> tudo que não é espaço
- . ou qualquer carácter -> QUALQUER CARÁCTER menos quebra de linha
- \u ou unicode -> serve para você poder utilizar code Unicode dentro de seu Regex

## 14.3 Quantificadores

Qualificadores servem para verificar a quantidade de ocorrências dentro do Regex, por exemplo, se dentro do regex estiver /2{1,3}/ ele ira verificar se a string tem "2", "22", "222"

- \* ou {0, n} -> serve para verificar se existe nenhuma ou infinitas ocorrências do Regex a esquerda
- \+ {1, n} -> serve para verificar se existe uma ou infinitas ocorrências do Regex a esquerda
- ? {0, 1} -> serve para verificar se existe nenhuma ou uma ocorrência do Regex a esquerda, pelo fator dele ser limitado a 1, algumas vezes ele é usado no Regex para transformar a requisição em uma requisição _lazy_, isso significa que o Regex irá parar o quanto antes possível
- {mim, max} -> serve para verificar se existe minimo ou máximo ocorrência do Regex a esquerda

## 14.4 Flags

_Flags_ são letras pós Regex que servem para determinar o padrão/funcionamento do mesmo

- g ou global -> faz que o Regex corra até o final da string, pois o padrão é até a primeira ocorrência
- m ou multiline -> faz que o Regex rode separadamente para cada linha
- i ou insensitive -> faz que o Regex seja _insensitive_ a _lower_ ou _uppercase_ (Caixa alta)

## 14.5 Retrovisor

Retrovisor é a habilidade do Regex de reutilizar um grupo determinado antes em código, lembra que eu falei da expressão ?:, então ela não salva o grupo em memória, pois, o padrão é salvar.

Quando um grupo é salvo na memória ele pode ser reutilizado através da \numero do grupo. Aqui um exemplo: /<(\w+)?>.+?<\/\1?>/, este exemplo é um Regex que pega blocos html e o \1 é um retrovisor do primeiro grupo (\w+)

## 14.6 Lookarround

_Lookarround_ serve para verificar o Regex sem consumi-lo, ou seja, um Regex dentro do Regex que não voltara resultado, isso é muito efetivo para quando você tiver uma flag dizendo sim ou não, porém você não precisará dessa flag no seu código. Ela por padrão tem que estar dentro de um grupo

Este intra regex são divididos em quatro

- (?=) ou Positive lookahead -> Verifica se no final da linha ou texto encontra o Regex que você escreveu dentro do grupo e as devolve
- (?!) ou Negative lookahead -> Verifica se no final da linha ou texto encontra o Regex que você escreveu dentro do grupo e NÃO as devolve
- (?<=) Positive lookbehind -> Verifica se no começo da linha ou texto encontra o Regex que você escreveu dentro do grupo e as devolve
- (?<!) Negative lookbehind -> Verifica se no começo da linha ou texto encontra o Regex que você escreve dentro do grupo e NÃO as devolve

## 14.7 Exemplos

Como dito antes agora alguns exemplos que você pode acabar utilizando mundo a fora ai

```javascript
// Encontra todas as palavras
const palavrasRegEx = /([\wÀ-ú]+)/g

// Não números
const naoNumerosRegEx = /\D/g

// Pega tag
<(\w+?)>.*?<\/\1>

// Valida IP
/((25[0-5]|2[0-4][0-9]|1\d{2}|[1-9]\d|\d)(\.)){3}(25[0-5]|2[0-4][0-9]|1\d{2}|[1-9]\d|\d)/g

// Valida CPF
/(?:\d{3}\.){2}\d{3}-\d{2}/g

// Valida telefones
/^(\(\d{2}\)\s*)?(9\s*)?(\d{4})-(\d{4})$/g

// Validar senhas fortes
/^(?=.*[a-z])(?=.*[A-Z])(?=.*[0-9])(?=.*[!@#$%\]\)]).{8,}$/g

// Validar e-mail NÃO perfeito porém funcional
 /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/

```

O Regex não entende uma letra como por exemplo "a", como simplesmente "a", ele entende como 97, pois este valor é equivalente a letra "a" dentro da tabela Unicode, então as vezes na hora de criar seus ranges valerá a pena você dar uma olhada na lista Unicode e achar seus ranges, aqui esta o [link](https://en.wikipedia.org/wiki/List_of_Unicode_characters)

Mas você provavelmente deve estar se perguntando, MAS COMO EU USO ISSO AI?
Bem existe algumas funções dentro dos objetos string ou Regex que você insere seu Regex ou string, que permitem esse funcionamento.

Essas funções são diversas, porém, irei abordar as que EU CONHEÇO, para mais informa... você ja sabe né [MDN](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Guide/Regular_Expressions)

- reg.exec(str) -> volta uma lista contendo todas as ocorrências do Regex dentro da string
- str.test() -> volta true caso o Regex tenha ocorrências dentro da string
- str.split() -> volta uma lista contendo as substrings cortadas aonde ocorre o seu Regex
- str.match(reg) -> volta uma lista contendo todas as ocorrências do Regex dentro da string
- str.replace(reg, "str") -> recebe um Regex e aonde ele acontecer dentro da string troca pelo segundo valor que é uma string. Existe uma coisa também, lembra os grupos ()? então eles podem ser usados nessa função basta dentro da string que você inserir dentro da função colocar $ e o numero do grupo ex: "$1"

Apenas um adendo dentro da função exec e a função _match_, elas tem outra forma de executar quando o Regex não tem a flag g ou global ou quando se coloca uma string dentro do método(Sim podemos usar uma string neste método). Quando não existe essa flag dentro do Regex oque ocorre é que ele volta uma lista contendo primeiro a ocorrência, depois o index inicial da ocorrência e por final a string toda

# 15. Dicas

Agora iremos para as considerações finais!!

Eu falei para vocês a maioria das coisas que eu sabia dentro do mundo do javascript, claro que eu não consegui abordar tudo e nem fui muito didático. Mas isso de certa forma é proposital, pois meu desejo aqui como dito antes é de que a apostila seja um _shortcut_ para acessar a base das informações, porque as vezes nós esquecemos algumas coisas fundamentais da linguagem

Chega de enrolação vamos para as DICAS!!!! _ - _

Seguinte nessa etapa irei falar sobre algumas funções de diversos objetos dentro do javascript que podem te salvar de um trabalhão, e também irei falar sobre algumas peculiaridades do Java Script

Começarei por:

## 15.1 String

Bem as strings como você já sabe podem ser criadas através de "", '' ou \``, porém, oque talvez você ainda não tenha pego através dos exemplos é que existe um formato de string ``, que permite a inserção de código javascript dentro dele

```javascript
`Òla eu sou uma ${"strin" + "g"}`;
```

Próxima coisa é, strings permitem a nós iterarmos sobre ela através de index, um adendo você não pode alterar o valor de apenas uma das casas. E também se pode descobrir o tamanho da _stirng_ digitando _lenght_ dentro dos colchetes ou .lenght depois da string.

```javascript
const string = "String";
string[0]; // S
string[1]; // t
string[2]; // r
string[3]; // i
string[4]; // n
string[5]; // g
string[5] = "p"; // não muda
string; // String
string["length"]; // 6
string.lenght; // 6
```

Agora vamos para as funções presente dentro de uma string.

- slice(str, end) -> corta uma string do index inicial até a final, caso só passe o começo, sera do começo até o final da _stirng_
- concat() -> une duas ou mais string é só ir colocando como argumentos da função
- search() -> Este pode receber um Regex ou uma string e ele volta o index inicial da ocorrência da pesquisa, quando não encontra volta -1
- indexOf() -> parecido com _search_ porém você pode especificar como segundo parâmetro da onde você começa a pesquisa
- lasIndexOf -> parecido com indexOf() porém invertido começa no final
- split() -> divide uma string quando encontrar uma string que você inserir, também pode colocar um segundo valor que limita a quantidade de divisões voltadas
- charAt() -> pega o valor correspondente ao index dentro da _stirng_ parecido com []
- charCodeAt() -> volta o valor em Unicode correspondente ao index
- padStart() -> Uma função que adiciona uma string no começo da string que chama a função até chegar ao tamanho que você passa
- padEnd() -> Uma função que adiciona uma string no final da string que chama a função até chegar ao tamanho que você passa

Agora trarei alguns exemplos para facilitar a absorção

```javascript
//Strings
const string = "String";
const str = "str";
const exp = "aaaabaaaabaaaa";
//slice
string.slice(2); // ring
string.slice(2, 3); // r
string.slice(2, 2); // ""
// concat
str.concat(" ", string);
// search
str.search("t"); // 1
string.search("tri"); // 1
str.search(/t/); // 1
str.search("z"); // -1
// indexOf
exp.indexOf("b"); // 4
exp.indexOf("b", 6); // 9
// lastIndexOf
exp.lastIndexOf("b"); // 9
exp.lastIndexOf("b", 6); // 4
// split
exp.split("b"); // ["aaaa", "aaaa", "aaaa"]
exp.split("b", 1); // ["aaaa"]
// charAt
str.charAt(1); // t
// charCodeAt
str.charCodeAt(1); // 116
//padStart
string.padStart(10, "oi"); // "oioiString"
//padEnd
string.padEnd(10, "oi"); // "Stringoioi"
```

Pronto! agora vamos para os _numbers_ e _math_

## 15.2 Math & Number

Vamos começar pela lista dos _Numbers_

- toString() -> passa o numero para string
- toFixed() -> passa o número para string e você escolhe quantas casas você quer passar como parâmetro
- Number.isInteger() -> verifica se o numero que sera inserido como argumento é um número
- Number.isNaN() -> verifica se o valor passado por argumento do método é _Not a Number_
- Number.isFinite() -> verifica se o valor passado nos argumentos do método é finito
- parseInt() -> recebe uma string e transforma em numero
- parseFloat() -> recebe uma string e transforma em um numero com casas decimais
- Math.abs() -> recebe um número e passa ele para valor absoluto, ou seja positivo

Agora os exemplos

```javascript
//numeros
const num1 = 1;
const num2 = 3;
const num3 = 15.55;
const num4 = -15.55;
// toString
num3.toString(); // "15.55"
// toFixed
num3.toFixed(); // "15"
num3.toFixed(2); // "15.55"
// isInteger
Number.isInteger("aaa"); // false
Number.isInteger(); // false
Number.isInteger(num1); // true
Number.isInteger(2); // true
// isNaN
Number.isNaN(2); // false
Number.isNaN("ola"); // false
Number.isNaN(2 * "ola"); // true
// isFinite
Number.isFinite(num1); // true
Number.isFinite("a"); // false
Number.isFinite(); // false
Number.isFinite(Infinity); // false

parseInt("5"); // 5
parseInt("5.5"); // 5
parseFloat("5"); // 5
parseFloat("5.5"); // 5.5

Math.abs(num4); //  15.55
Math.abs(num3); // 15.55

// Bonus
+"23"; // vira number 23, a soma de um numero em string com nada é igual ao numero em number
```

Agora vamos falar sobre as dicas matemáticas

- floor() -> arredonda para baixo o número
- ceil() -> arredonda para cima o número
- round() -> arredonda o numero para o mais próximo possível, no caso de 5 arredonda para cima
- max() -> pega todos valores passados no método é volta o maior
- mim() -> pega todos valores passados no método é volta o menor
- random() -> devolve um valor entre 0 e 1 totalmente aleatório

```javascript
function getRandomInt(min, max) {
  min = Math.ceil(min);
  max = Math.floor(max);
  return Math.floor(Math.random() * (max - min)) + min;
} // função que volta um inteiro aleatório entre mim e max

Math.floor(2.9); // 2
Math.ceil(2.1); // 3
Math.round(2.9); // 3
Math.round(2.1); // 2
Math.round(2.5); // 3
Math.max(1, 2, 3); // 3
Math.min(1, 2, 3); // 1
Math.min(); // infinity
Math.max(); // -infinity
```

Agora que passei pelos valores do tipo primitivo, irei começar com as dicas dos objetos de referência, começaremos com Array

## 15.3 Array

Aqui irei falar sobre funções e delete

- push() -> adiciona um valor no final da lista e volta o tamanho da lista como resultado
- unshift() -> adiciona um valor no começo da lista e volta o tamanho da lista como resultado
- shift() -> retira um valor do começo da lista e o volta como resultado da função
- pop() -> retira um valor do final da lista e o volta como resultado da função
- ...[1,2] -> _spread operator_, é um operador que faz a desestruturarão da lista, basicamente desmonta a lista em todos seus valores
- splice() -> altera o conteúdo de uma lista, adicionando novos elementos enquanto remove elementos antigos.
- join() -> Volta uma string contendo todos os valores, se passa uma string dentro da função como parâmetro para ser o separador dos valores, por padrão é ,
- reduce() -> é uma função criada para reduzir os valores da lista em apenas 1, ela funciona através da inserção de uma função e de um valor inicial
- filter() -> é uma função que passa por todos os valores do array, essa função recebe uma função que executara em cada laço da iteração e caso o return seja true ele este valor será passado para a nova lista que sera o retorno do _filter_
- map() -> é uma função que passa em todos o valores do array, e essa função também recebe uma função que executara em cada laço da iteração, porém no return da função que você passou, irá alterar o valor da iteração
- delete -> uma palavra que se colocado na invocação do valor da lista deixa o valor _empty_
- some() -> verifica se dentro da lista existe valores que passem em uma função que você oferece
- every() -> verifica se todos elementos de uma lista passam em uma função que você oferece
- flat() -> ele quebra listas dentro da lista que você utilizar essa função, ela recebe um parametro que é a quantidade de níveis você quer abrir. PS essa função retirar espaços em brancos
- sort() -> essa função organiza sua lista através de uma função que você passa, caso resultado da sua função for r>=0 mantem r<0 troca a posição. A função que você passar só vai parar de executar quando toda a lista der positivo uma vez. Por padrão o _sort_ será alfabético
- from() -> uma funçao que ajuda passar vários tipos de valores para array, ela tem como pirmeiro valor o que você quer passar para lista, e segundo uma função que vai fazer como o `map()`
- find() -> volta o primeiro valor da lista que passe na função que você oferecer para a função

```javascript
let lista = [];
lista.push(1); // [1]
lista.push(2); // [1, 2]
lista.unshift(3); // [3,1,2]
let res = lista.shift(); // [1,2]  res = 3
res = lista.pop(); // [1] res = 2

// lembra do exemplo max e mim? então vou usar ele aqui combinando com spread operator
let listas = [1, 2, 3, 4];
Math.max(...listas); // 4 o spread jogou todos os valores dentro da função como valores separados

//splice é uma função que tem 4 inputs, 1 é o index que se deve começar
// segundo valor quantidade de valores a serem removidos
// depois um spread operator que vai receber quanto valores você quiser para colocar de volta

let list = [1, 2, 3, 4];

let result = list.splice(1, 0, 10);
//list [1,10,2,3,4]
//result []

result = list.splice(3, 1);
//list [1,10,2,4]
//result [3]

result = list.splice(2, 1, 5);
//list [1,10,5,4]
//result [2]

result = list.splice(0, 2, 2, 2, "ex");
//list [2,2,"ex",5,4]
//result [1,10]

result = list.splice(3, 300);
//list [2,2,"ex"]
//result [5,4]

//join
[1, 2, 3]
  .join() // "1,2,3"
  [(1, 2, 3)].join("") // "123"
  [(1, 2, 3)].join("opa") // "1opa2opa3"

  [
    // reduce como dito antes funciona quando é inserido uma função e um valor para ser
    // o primeiro valor do acumulador
    // essa função recebe 4 valores acumulador, valorAtual, index, array
    // acumulador é um valor que como próprio nome diz vai de função em função através do return
    // valorAtual é o valor atual da iteração do laço
    // index é o índice que o valor atual se encontra
    // e o array é o array inteiro que se esta trabalhando com reduce

    (0, 1, 2, 3, 4)
  ].reduce(function (acumulador, valorAtual, index, array) {
    return acumulador + valorAtual; // valorAtual === array[index]
  }, 10);
// 20
// filter
[0, 1, 2, 3, 4]
  .filter(function (valor) {
    //verifica se o valor é par
    return valor % 2 === 0;
  }) // ele irá executar essa função em cada iteração e caso return seja true ele pasará a resp
  [
    // [0,2,4]

    // map é uma função parecida com filter porém invés de decidir se o valor pasará
    (0, 1, 2, 3, 4)
  ].map(function (valor) {
    // ele altera o valor da lista como o return da função
    return valor * 2;
  });
//[0,2,4,6,8]

const x = [1, 2, 3];
delete x[0]; // [empty,2,3]
delete x[2]; // [empty,2,empty]

const listExemplo = [1, 2, 3, 4, [1, 2, 3, [1, 2, 3]]];

listExemplo.some((valor) => {
  return valor > 3;
}); // verifica se alguem é maior que 3 espect: true
listExemplo.every((valor) => {
  return valor > 3;
}); // verifica se todos os valores são maior que 3 espect: false
const listaExemploFlated = listExemplo.flat(); // espected: [1,2,3,4,1,2,3,[1,2,3]]
const listaExemploFlated2 = listExemplo.flat(infinity); // espected: [1,2,3,4,1,2,3,1,2,3]

listaExemploFlated2.sort((val1, val2) => {
  // sort de numeros crescentes
  return val1 - val2;
});

listaExemploFlated2.sort((val1, val2) => {
  // sort de numeros decrescentes
  return val2 - val1;
});

const setObj = new Set([1, 2, 3, 4, 5]);
Array.from(setObj); // [1,2,3,4,5]
Array.from(setObj, (valor) => valor * 2); // [2,4,6,8,10]

setObj.find((val) => val <= 4); // 4
```

Agora vamos para as "listas com chaves" kkkkk. Brincadeira vamos para algumas dicas sobre objetos

## 15.4 Object

Isso aqui poderia ser um for né? kkk
Bom antes da lista apenas um aviso, muitas das minhas funções eu passei na parte de classe, então não irei as repetir

- keys() -> uma função que recebe um objeto e devolve as chaves do mesmo
- values() -> uma função que recebe um objeto e devolve os valores do mesmo
- entries() -> uma função que recebe um objeto e devolve os dois
- freeze() -> uma função que recebe um objeto e não permite alteração nele só clonando para "destravar"
- assign() -> recebe dois ou mais objetos e "soma" os objetos
- defineProperty() -> muda a configuração de uma propriedade, recebendo o objeto, a chave e a configurações como um objeto
- delete -> deleta a chave do objeto
- getOwnPropertySymbols -> Devolve uma lista com todos os symbols utilizados dentro de um objeto

```javascript
const obj = { nome: "Pedro", idade: 12 };
Object.keys(obj); //[("nome", "idade")];
Object.values(obj); //[("Pedro", 12)]; você pode utilizar isso para simular um for of em objetos ;)
Object.entries(obj); //[(["nome", "Pedro"], ["idade", 12])]; Pode facilitar muito seu trabalho utilizando em for com destruturação

Object.freeze(obj); // não existe um esquentar() kk uma vez congelado, congelado 4ever
// Você pode usar deepfake para mudar o objeto explico isso no prox topico
obj.nome = "Jose"; // não mudara

const obj2 = { nome: "Pedro", idade: 12 };
const obj3 = { nome: "Pedro", idade: 13 }; // quando é igual só altera o valor
const obj4 = { prop: true };
Object.assign(obj2, obj3, obj4); //{nome: "Pedro", idade: 13, prop: true}

// Como nós vimos no passado
Object.defineProperty(obj, "nome", {
  writable: false,
  configurable: false,
});
delete obj4["prop"]; // retorno true e obj4 == {}

// Isso pode fazer você acessar propriedades com symbol
const obj5 = { [Symbol("name")]: "joão" };
Object.getOwnPropertySymbols(obj5); // ["Symbol('name')"]
```

Existe também uma coisa chamado _key interpolation_ que é o fato de utilizar uma varirável do JavaScript para ser uma chave dentro de um _array_

```javascript
const listAge = { Bruno: 22, Ana: 24, Lucas: 18 };

const nome = "Bijega";

const idade = 21;

const newListAge = { ...listAge, [nome]: idade };
// resultado {Bruno: 22, Ana:24, Lucas:18, Bijega:21}
```

Então por exemplo dentro de um objeto nós podemos criar uma chave utilizando uma variável do Javascript desdeque elá esteja dentro de parênteses

Existe uma ferramenta nova chamada _optional chaining_ que permite que dentro de objetos possamos verificar se existe uma propriedade ou varias propriedades. A sintax é simples, vou mostrar para vocês

Imagina, nós temos uma aplicação, aonde temos usuários que são cadastrados e possuem tel e outros que não são cadastrados e não possui tel, toda vez que você queira utilizar um dos objetos dentro de tel você terá que fazer 1 `if` antes, porém, existe uma sintax do _optional chaining_ que permite a nós perguntar isso diretamente sem o uso de um `if`

```javascript
const pessoa = {
  nome: "Vlad",
  idade: 21,
  tel: { contry: 55, DDD: 12, number: 99999999 },
};
const pessoa2 = { nome: "Luiz", idade: 20 };

pessoa2.tel?.contry; // undefined
pessoa2.tel.contry; // Error
```

Nós podemos fazer varias perguntas em série utilizando esse _optional chaining_, por exemplo se tiver uma objeto dentro de objeto dentro de objeto

```javascript
const pessoa = {
  nome: "Vlad",
  endereco: {
    rua: "rua tanana",
    numero: 54,
    complemento: { proximoAResidencia: "mercadinho", apto: 200 },
  },
};
const pessoa2 = { nome: "Luiz" };
const pessoa3 = { nome: "Bruno", endereco: "rua tanani 54" };

pessoa2.endereco?.complemento?.apto; // undefined
pessoa2.endereco?.complemento.apto; // undefined
pessoa2.endereco.complemento?.apto; // Error

pessoa2.endereco?.complemento?.apto; // undefined
pessoa2.endereco?.complemento.apto; // Error
pessoa2.endereco.complemento?.apto; // undefined
```

Teremos esse resultado, pois o fucionamento dessa ferramenta se consiste básicamente caso em algum desses `?.` o resultado de `undefined` ou `null` ignora as próximas propriedades e volta `undefined` ou `null`

**OBS: Você pode utilizar essa _feature_ com `[]` também**

Antes de irmos para o ultimo objeto que irei abordar nesta apostila gostaria falar sobre um conceito chamado desestruturarão

## 15.5 Proxy

Proxy básicamente é uma Classe que te permite clonar e sobre-escrever um objeto, ou seja você pode copiar um objeto X (Jquery)
e acrescentar ou alterar algum metodo!

```javascript
const obj = { name: "lucas", idade: 19 };

const proxy = new Proxy(obj, {
  get(target, name) {
    console.log("get name");
    return target[name];
  },

  set(target, name, value) {
    console.log("setname");
    target[name] = value;
  },
});

proxy.name; // get name "lucas"
proxy.name = "rodrigo"; // set name "rodrigo"
```

## 15.6 Desestruturação

Desestruturação é um termo que usamos no javascript para falar sobre o desmembramento de valores dentro de um objeto ou lista

Vou mostrar as possibilidades no código e já comentá-las

```javascript
//ARRAY
// "Deepfake" o porque é caso tenha outro objeto por referência
// dentro do seu objeto, ele não sera clonado, e sim sua referência
const list = [1, 2, 3, 4, [1, 2, 3], 5];
const listCop = [...list]; // mesma coisa do objeto, pois, também é por referência

// um exemplo que é um Deepfake e não Deepclone é
list[4] === listCop[4]; // true

// Copiando valores de dentro do Array
const [num1, num2] = list; // num1 = 1, num2 = 2
const [, , num3] = list; // num3 = 3
const [, , , ...nums] = list; // nums = [4,[1,2,3],5]
const [, , , , [, inside2, inside3, inside4 = 4]]; // inside2 = 2 inside3 = 3 inside4 = 4

//OBJETO
// Deepfake mesma coisa
const objPri = {
  nome: "Jose",
  idade: 22,
  tel: { pais: 55, DDD: 12, num: 9999999 },
};
const objCop = { ...objPri }; // Fazemos isso, pois se apenas fizessemos objCop = objPri
// Iriamos apenas copiar a referência

// Copiando valores de dentro do objeto
const { nome } = objPri; // pega o valor da chave nome de dentro do objeto

const { sobrenome = "Santos" } = objPri; // Pega o valor padrão

const { nome: nomeVar } = objPri; // pega o valor da chave nome e joga dentro de nomeVar

const { tel: telefone } = objPri; // telefone pega o objeto tel

const {
  tel: { num },
} = objPri; // copia num para fora do objeto

const {
  tel: { num: numero },
} = objPri; // copia o num para fora do objeto dentro de um const numero

// Em um caso muito específico aonde você quer alterar duas variáveis que já existem
// nos valores do array podemos utilizar a seguinte sintax
let idade = 0(({ idade } = objPri)); // Utilizamos essa sintax para explicitar ao código que queremos fazer uma atribuição
// Caso não fizessimos o JavaScript entenderia como um bloco de código não desestruturação
```

Agora vamos para os outros formatos de lista

## 15.7 Set

Vamos falar sobre a principais funções e propriedades do `Set`

- size -> uma propriedade para ver o tamanho do set
- has() -> uma função que verifica se o valor já existe dentro do set
- add() -> uma função para adiciar algum valor ao set
- delete() -> uma função que deleta algum valor do set
- clear() -> uma função que limpa o set

```javascript
const arrayObj = [1, 2, 2, 2, 3, 3, 3, 4, 5, 6, 6, 2];
const setObj = new Set(arrayObj);
setObj.size; // 6
setObj.has(2); // true
setObj.has(10); // false
setObj.add("Ola");
setObj.size; // 7
console.log(setObj); //  [1,2,3,4,5,6,'Ola']
delete "Ola";
console.log(setObj); //  [1,2,3,4,5,6]
setObj.clear();
console.log(setObj); //  []

// Uma dica para criar Arrays sem nenhuma reptção
const arrayRep[1,1,1,1,2,2,2,2,3,3,3,3];
const arrayNoRep = [...new Set(arrayRep)];
```

Agora vamos continuar na ondas dos iteráveis

## 15.8 Map

Começando pelas propriedades e funções como sempre

- size -> uma propriedade para ver o tamanho do map
- set() -> uma função para adicionar um valor ao map, por chave depois valor
- get() -> uma função para ver qual valor está em determinada chave dentro do map
- has() -> uma função que verifica se existe uma chave dentro do map
- delete() -> uma função que deleta uma chave e seu valor dentro de um map
- clear() -> uma função que limpa o map

```javascript
const mapObj = new Map([
  ["a", 2],
  [2, 3],
  ["m", 4],
]);
mapObj.size; // 3
mapObj.set("key", "val");
mapObj.has("key"); // true
mapObj.has("val"); // false
mapObj.delete("key"); // retirou pela chave
mapObj.clear(); // limpou o map
```

## 15.9 Date

Date é uma classe que lida com os horários dentro do javascript, ela no fundo vem de uma coisa chamada unix timestamp

Unix timestamp é basicamente quantos milésimos de segundos se passaram desde 1 de jan 1970 no fuso 0

Porém em cima desse unix timestamp existe uma abstração e quem faz isso é o nossa querida classe Date e agora irei passar algumas dicas de como lidar com ela

- new Date() -> é a função construtora dessa classe, ela cria um objeto data, esta função pode receber a data em unix timestamp ou seja o número de milésimos de segundos, ou em string, por padrão se não colocar nada ele irá criar uma data com o valor de agora
- getYear() -> um método do objeto criado pela classe que devolve apenas o ano
- getMonth() -> volta o mês (0-janeiro 11-dezembro)
- getDate() -> volta o dia do mês
- getDay() -> volta o dia da semana (0-domingo, 6-sábado)
- getMinutes() -> volta os minutos
- getSeconds() -> volta o segundos
- getMileseconds() -> volta o mile segundos
- now() -> volta agora em unix timestamp
- getTimezoneOffset() -> volta a diferença entre hora local e GMT em minutos
- toGMTString() -> volta data e hora no formato GMT
- toLocaleString() -> volta a data e depende da onde você está ou seu SO ou navegador
- toString() -> volta a data completa e depende da onde você está ou seu SO ou navegador

Só um aviso, o browser muitas vezes vai saber aonde você estará e já colocara seu UTC na seu horário

```javascript
new Date(); // Agora
new Date(0); // 1/1/1970 pois é um integer então a classe lê como um unix timestamp
const date = new Date(0);
date.getYear(); // 1970
date.getMonth(); // 0
date.getDate(); // 1
date.getDay(); // 4 ou seja quinta-feira
date.getMinutes(); // 0
date.getSeconds(); // 0
date.getMilliseconds(); // 0
date.getTimezoneOffset(); // 180
date.toGMTString(); // diaSemana, dd/mmm/yyyy hh:mm:ss GMT
date.toLocaleString(); // me Ex: dd/mm/yyyy hh:mm:ss
date.toString(); // me Ex: diaSeman mmm dd yyyy hh:mm:ss FMT-0300 (Horário Padrão de Brasília)
Date.now(); // Um numero grande kkk
```

Para alguns os _get_ existem também os sets, e para usá-los basta colocar o valor que você deseja altera, aqui alguns exemplos

```javascript
const date = new Date(0);
date.setYear(2020);
date.setMonth(7); // agosto
date.setDate(18);
date.setMinutes(12);
date.setSeconds(50);
date.setMilliseconds(2);
```

Caso seu _set_ seja maior que a quantidade normal de minutos por exemplo 60, ele irá acrescentar no próximo no caso horas e assim por diante

Existe também como você pegar o valor ou alterar o valor usando UTC apenas colocando depois do _set_ ou _get_ a palavra UTC

```javascript
const date = new Date(0);
date.setUTCFullYear(2020);
date.setUTCMonth(7);
date.setUTCDate(18);
date.setUTCMinutes(12);
date.setUTCSeconds(50);
date.setUTCMilliseconds(2);
date.getUTCFullYear();
date.getUTCMonth();
date.getUTCDate();
date.getUTCDay();
date.getUTCMinutes();
date.getUTCSeconds();
```

Ufa, agora vamos para algumas funções e informações úteis na hora de se programar

## 15.10 Funções

Dentro da funções existem algumas ferramentas que podem quebrar 1 galho violento as vezes

- call() -> essa função permite você chamar uma função e escolher o escopo que ela rode
- bind() -> essa função permite você setar um valor fixo para uma entrada dentro da sua função e seu escopo

```javascript
const obj1 = {
  nome: "João",
  falar: function (frase) {
    console.log(`${this.nome} disse:${frase}`);
  },
};
const obj2 = { nome: "Joana" };
obj1.falar("Ola");
const funcFalar = obj1.falar;
funcFalar.call(obj2, "Ola");
const funcFalarOi = funcFalar.bind(obj2, "Oi");
funcFalarOi();
```

Agora vou passar sobre um formatador de números e datas

## 15.11 Intl

Intl é uma API para facilitar formatação de números e datas, por exemplo para você formatar uma data de qualquer UTC para qualquer outro UTC usando:

```javascript
const date = new Date(Date.UTC(2020, 11, 20, 3, 0, 0));

new Intl.DateTimeFormat("en-US").format(date); // "12/20/2020
new Intl.DateTimeFormat("en-GB").format(date); // "20/12/2020
```

Ou no caso dos números podemos passar para outras linguas, diferença de ponto e virgula etc...

```javascript
let numero = 123456.789;

console.log(new Intl.NumberFormat("de-DE").format(numero)); //  123.456,789

console.log(new Intl.NumberFormat("ar-EG").format(numero)); //  ١٢٣٤٥٦٫٧٨٩
```

Nos dois ainda existe uma opção de incluir opções, então por exemplo você pode criar um objeto de configuração...

Nas configurações de data você pode colocar expecificações qual parte da data você quer por extenso o ou time/zone ou quantas casas de precisão etc...

E nos números pode colocar a moeda, quantos digitos e etc...

Agora alguns exemplos

```javascript
// DATE
let date = new Date(Date.UTC(2012, 11, 20, 3, 0, 0, 200));

let options = {
  year: "numeric",
  month: "numeric",
  day: "numeric",
  hour: "numeric",
  minute: "numeric",
  second: "numeric",
  hour12: false,
  timeZone: "America/Los_Angeles",
};
console.log(new Intl.DateTimeFormat("en-US", options).format(date)); //12/19/2012, 19:00:00"

options = { weekday: "long", year: "numeric", month: "long", day: "numeric" };
console.log(new Intl.DateTimeFormat("de-DE", options).format(date)); //"Donnerstag, 20. Dezember 2012"

// NUM
let numero = 123456.789;
// o yen japonês não tem uma unidade menor
console.log(
  new Intl.NumberFormat("ja-JP", { style: "currency", currency: "JPY" }).format(
    numero
  )
);
// → ￥123,457

// limitando a três dígitos significativos
console.log(
  new Intl.NumberFormat("en-IN", { maximumSignificantDigits: 3 }).format(numero)
);
// → 1,23,000
```

## 15.12 Web Hack

Nesta parte vou falar sobre algumas dicas na hora de utilizar as API/funcionalidades que são integradas junto ao JS dentro dos navegadores

Bem o javascript tem alguns _pop-ups_ que já são prontos eles são

- alert() -> uma função que recebe uma mensagem e cria um _pop-up_
- confirm() -> mesma coisa que o _alert_, porém, contem dois botões de sim ou não e volta um valor _boolean_ contendo a resposta
- prompt -> mesma coisa que o _alert_, porém, contem um _input_ e volta o valor do _input_ em uma string

```javascript
alert("Message");
const resp = confirm("msg"); // true ou false
const resp2 = prompt("msg"); // qualquer string
```

Agora irei falar de algumas formas de falar dentro do console

- console.log() -> escreve uma mensagem normal
- console.warn() -> escreve uma mensagem em amarelo demonstrando perigo
- console.error() -> escreve uma mensagem em vermelho demonstrando erro
- console.table() -> desenha uma tabela quando é inserido um objeto ou lista dentro dele, caso não apenas executa o log

```javascript
console.log("info");
console.warn("perigo");
console.error("ERROOOOO");
console.table([1, 2, 3, 4]);
```

Agora irei falar de funções que podemos utilizar para fazer o javascript dar uma dormidinha, já utilizei ele aqui mas irei re-abordá-lo

- setInerval() -> recebe um função e o tempo que ele tem que demorar antes de executar e executa sem parar até você usar a função clearinterval
- clearInterval() -> recebe um _timer_ e para de executá-lo
- setTimeOut() -> recebe um função e o tempo que ele tem que demorar antes de executar e executa apenas uma vez

```javascript
const interval = setInterval(function () {
  console.log("oi");
}, 2000); // deixa executar uns 10 segs

clearInterval(interval); // quando passar os 10 segs a cima execute essa linha

setTimeout(function () {
  console.log("oi");
}, 2000); // deixa rolar uns 10 segs tmb observe
```

Agora irei falar sobre algumas ferramentas para ajudar a experiência do usuário.

Existe uma API chamada DOM dentro dos navegadores que é responsavel por interligar os códigos JavaScript com os próprios navegadores

O DOM pega desdas _tags_ HTML até funcionamentos da _view_ do usuário, oque a torna muito grande e muito complexa. No caso do HTML ele pega as _tags_ e as tranforma em objetos _nodes_.

Quase todo _node_ tem funções como:

- `textContent`, a qual retorna todo o texto dentro do mesmo
- `childNodes`, a qual os _nodes_ filhos dentro do mesmo
- `parentNode`, a qual o _node_ pai do mesmo
- `cloneNode`, a qual clona o mesmo
- etc...

Além de diversas funções todo _node_ tem 4 pontos importantes:

- `Element`, que é um objeto da _tag_, como o `<p>, <div>, <a>, etc..`
- `Text`, que é o texto da _node_
- `Comment`, que é o comentário em cima dele no HTML
- `Document`, que seria a _tag_ no documento HTML

E é neste `Element` que existem a maioria das funções e propriedades que nós desenvolvedores utilizamos para mexer com HTML, como por exemplo:

- `innerHTML` -> Altera todo o valor interno de uma _tag_, usando essa propriedade você sobrescreve tudo que tinha dentro da _tag_
- `innerText` -> Altera o texto que existe dentro da _tag_, outra propriedade que sobscreve todo o texto que tinha dentro da _tag_
- `children` -> Traz uma lista de objetos HTML ou `elemets` que são filhas desse `element`
- `parentElement` -> Traz o `element` pai
- `getElementById` -> Busca um `elemet` pelo ID
- `getElementByClassName` -> busca um ou mais `elemets` pelo nome da classe ao mesmo atribuído, volta uma lista de `elements`
- `querySelector` -> Busca dentro do DOM e retorna o **`NODE`**
- `querySelectorAll` -> Traz uma lista de objetos **`NODE`**
- `style` -> Um objeto que auxilia você a alterar as propriedades de estilo do `element`
- `classList` -> Um Objeto que auxilia você a mexer com as classes do `element`
- `inserAdjacentHTML` -> Inseri algum `node` após algum `element` específico
- `appendChild` -> Inseri um `node` como filho de outro `node`
- `removeChild` -> Remove algum `node` de um `node` pai
- `left` -> Quanto o `element` está longe no eixo x do começo da tela
- `top` -> Quanto o `element` está longe no eixo y do começo da tela
- `nextElementSimbiling` -> Pega o próximo `element` filho
- `previousElementSimbiling` -> Pega o `element` filho anterior
- `closest` -> Pega o `element` mais perto do `element` que executa a função
- `scrollToView` -> Uma função que movimenta a _view_ até o `element` que chamou a função, ela pode receber um objeto de configuração
- etc...

Essa API é tão grande que vale a pena você pesquisar sobre ela... Como aqui eu quero falar sobre Java Script eu só deixei as funções que eu mais uso, caso você queria utilizar algumas delas apenas busque `element.função` ou `element.propriedade` ou apena so nome com HTML depois fica a sua vontade!

Outra coisa que também vale a pena deixar em evidencia são dois objetos que são fundamentais para os navegadores, `window` e `document`.

Básicamente `document` é o documento HTML inteiro, todos os _nodes_ estão dentro dele e com ele que você fará sua primeira pesquisa dentro da API DOM

Já o `window` é um Objeto que contém informações do usuário que está utilizando o navegador

Agora eu vou destacar algumas das propriedades/funções que você pode utilizar desses dois objetos

- window
  - `PageXOffSet` -> Quanto a página escrolou no eixo x
  - `PageYOffSet` -> Quanto a página escrolou no eixo y
  - `scrollTo` -> Uma função que recebe três valores, quanto no eixo X é para mexer, quanto no eixo Y é para mexer e um objeto de configuração que diz como mexer
  - `location` -> Um Objeto que contem a URL, link e muitas outras informações sobre aonde está aquela _tab_
  - `navigator.geolocation.getCurrentPosition` -> Função que acessa a posição geografica daonde está sendo acessado o site
- document
  - `documentElement.ClientHeight` -> Ve qual o tamanho da altura da _view_ do usuário
  - `documentElement.ClientWidht` -> Ve qual o tamanho da largura da _view_ do usuário
  - `createElement` -> Função que cria um `element` de qualquer tag que quiser, sem precisar vincular ela com o HTML
  - E todas as outras funções de `element` ou `node`, porque afinal ele também é um!

Outra coisa que é MUITO importante dentro da DOM é a parte de _event listener_, que básicamente são funções que permitem você programador a observar os objetos do DOM e executar ações reativas as modificações do DOM.

Então por exemplo podemos criar um _event listener_ para quando um botão é clickado, ou para quando o _pointer_ passa em cima de algum elemento etc...
o uso é muito básico, apenas sendo pegar o objeto do DOM e executar uma função passando oque queremos observar e oque fazer quando ocorrer.

```javascript
const btn_submit = document.querySelector("#button");

btn_submit.addEventListener("click", (ev) => {
  console.log(ev.target);
});
```

Um adendo é que a função que você passar para executar quando ocorrer o primeiro paramêtro, recebra em seu argumento um objeto chamado evento, que tera todas as informações sobre oque ocorreu, por exemplo: Com quem, em qual lugar da tela, oque etc...

Nota que também vale a pena você ler no [site da mdn](https://developer.mozilla.org/pt-BR/docs/Web/API/EventListener) sobre todos os evento que existem.

Uma coisa que também acontece dentro dessa parte de eventos é _bubbling effect_ que básicamente é o ato de que o efeito que ocorre em um elemento filho sobe até o docuento do DOM, isso quer dizer que você pode colocar um _listener_ no elemento pai e clickar no filho, que automáticamente em algum momento esse evento chegará no pai.

O evento sobe de qualquer maneira a menos que você use uma função presente no objeto evento passado dentro da função `ev.stopPropagation()`.

A propragação pode também ser alterada a ordem através de um terceio valor dentro do `addEventListener` que é uma _flag_ que quando `true` aumenta a prioridade colocando ele em primeira posição de execução.

Esse é um daqueles casos que é muito mais facil de se aprender na prática doque se falando então eu montei um exemplo básico para você brincar e testar tudo que está escrito...

```HTML

<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <style>
    .container {
      width: 260px;
      height: 170px;
      background-color: maroon;
      padding-top: 40px;
    }

    .outter {
      width: 200px;
      height: 80px;
      background: orange;
      margin: 0 auto;
      padding-top: 35px;
    }

    #inner {
      background: purple;
      width: 100px;
      height: 50px;
      margin: auto;
    }
  </style>
</head>

<body>

  <div class="container">
    <div class="outter">
      <div id="inner"></div>
    </div>
  </div>

  <script>
    innerDiv = document.getElementById("inner");
    innerDiv.addEventListener("click", function (e) {
      console.log("PURPLE");
      //e.stopPropagation(); // stops event from bubbling up the DOM
    })

    outterDiv = document.getElementsByClassName("outter")[0];
    outterDiv.addEventListener("click", function () {
      console.log("ORANGE");
    }, true)

    containerDiv = document.getElementsByClassName("container")[0];
    containerDiv.addEventListener("click", function () {
      console.log("RED");
    })
  </script>
</body>

</html>
```

Ai você vai colocando `true`, trocando o `console.log`, brincando com a ordem aprendendo esse efeito...

Uma coisa que você também deve saber que quando você está utilizando um arquivo Java Script na web e quer que ela funcione em um escopo diferente do global, você pode escrever no começo do arquivo... **NO COMEÇO** a string `"use strict";`, isso fará que todo seu arquivo funcione dentro de um escopo de função

Também existe outro fato sobre o uso de Java Script na Web que é quando você importa um arquivo você pode colocar duas flags:

- **defered** que permite o carregamento do arquivo Java Script junto com o do HTML e CSS e depois da finalização dos 3 ele executa o arquivo JavaScript
- **async** que permite o carregamento e execução instantanea do arquivo JavaScript junto com HTML e CSS

no caso do normal ele vai carregar quando for chamado dentro do arquivo HTML, então caso não coloque nenhuma _flag_, deixe o JavaScript no final do seu arquivo

**INTERSECTIONOBSERVER - ESTUDAR /./**

# 16. Conclusão e referência

Bem gente era isso que eu queria passar aqui nesta apostila, esse foi meu conhecimento que me possibilitou chegar até meu primeiro emprego como Engenheiro de software :)

Espero que isso ajude vocês! UM BEIJÃOOOOOO

Referencias foi o site do MDN, OS CARS SÃO MT BOMSSSSSSSSSSSSSSSSSSSSSSS e um dos vários cursos que fiz na udemy [Udemy curso](https://www.udemy.com/share/1026xaAkYad11aTHg=/).

Até a próxima
Att José Roberto
