# Básicos sobre JavaScript

Olá e bem-vindo ao meu resumo sobre os primeiros entendimentos sobre JavaScript, de forma breve irei resumir tudo que aprendi com meus estudos sobre a linguagem, Espero que gostem :)

**Este resumo está focado em lembretes não em ensinamentos! Ou seja é feito para que pessoas usem para lembrar-se de algo que ja viu, dificilmente você irá ler e entenderá oque está escrito!**

# Organização

Antes de tudo vamos nos organizar, dentro desse texto irei abordar:

* 1. [Introdução e Foco](#1-Introdução-e-Foco)   
  * 1.1 [Eu](#11-Eu) 
  * 1.2 [Ponto de vista](#12-ponto-de-vista)   
  * 1.3 [Boas práticas](#13-Boas-práticas)
    * 1.3.1 [Nome de variável tem que ter significado!](#131-nome-de-variável-tem-que-ter-significado)  
    * 1.3.2 [camelCase](#132-camelCase)  
    * 1.3.3 [Classe com letra maiuscula](#133-Classe-com-letra-maiuscula)  
    * 1.3.4 [Refatore e teste seu código](#134-Refatore-e-teste-seu-código)  
  * 1.4 [Iniciando](#14-Iniciando)   
* 2. [Variáveis](#2-variáveis)   
  * 2.1 [Introdução as variáveis](#21-introdução-as-variáveis)  
  * 2.2 [Primitivos](#22-primitivos)  
  * 2.3 [Referência](23-#Referência)
  * 2.4 [Criando variáveis](#24-Criando-variáveis)
* 3. [Operadores Aritiméticos](#3-operadores-aritméticos)  
  * 3.1 \+ Soma  
  * 3.2 \- Subtração  
  * 3.3 \* Multiplicação  
  * 3.4 / Divisão  
  * 3.5 % Resto  
  * 3.6 ** Potencialização  
  * 3.7 ++ Contagem positiva  
  * 3.8 -- Contagem negativa  
* 4. [Operadores de Atribuição](#4-operadores-de-atribuição)  
  * 4.1 = Atribuição  
  * 4.2 += Atribuição de adição  
  * 4.3 -= Atribuição de subtração  
  * 4.4 *= Atribuição de multiplicação  
  * 4.5 /= Atribuição de divisão   
  * 4.6 %= Atribuição de resto  
  * 4.7 **= Atribuição de exponencial  
* 5. [Operadores Comparação](#5-operadores-de-comparação)  
  * 5.1 == Igual  
  * 5.2 != Não igual  
  * 5.3 === Estritamente igual  
  * 5.4 !== Estritamente Diferente  
  * 5.5 > Maior  
  * 5.6 < menor  
  * 5.7 >= Maior ou igual   
  * 5.8 <= Menor ou igual  
* 6. [Operadores Lógicos](#6-operadores-lógicos)  
  * 6.1 && AND  
  * 6.2 || OR  
  * 6.3 ! NOT  
* 7. [Operadores Bits](#7-operadores-bits)  
  * 7.1 & AND  
  * 7.2 | OR  
  * 7.3 ^ XOR  
  * 7.4 ~ NOT  
* 8. [Condições](#8-condições)  
  * 8.1 [If e Else](#81-if-e-else)  
  * 8.2 [Switch](#82-switch)  
* 9. [Função](#9-funções)  
  * 9.1 [Introdução as funções](#91-introdução-as-funções) 
  * 9.2 [Funcionamento](#92-funcionamento)  
  * 9.3 [Recursividade](#93-recursividade)  
  * 9.4 [Funçao de callback](#94-Funçao-de-callback)
  * 9.5 [Funções geradoras](#95-funções-geradoras)  
* 10.  [Repetição](#10-repetição)  
  * 10.1 [For](#101-for)  
  * 10.2 [While](#102-while)  
  * 10.4 [break, cotinue](#103-break-e-continue)  
* 11.  [Classes](#11-classes)  
  * 11.1 [Introdução as classes](#111-introdução-as-classes)
  * 11.2 [Funções Construtoras](#112-funções-construtoras) 
  * 11.3 [Funções Fábricas](#113-funções-fábricas) 
  * 11.4 [Classe](#114-classe) 
* 12. [Herança](#12-herança) 
  * 12.1 [Herança classe objeto](#121-herança-classe-objeto) 
  * 12.2 [Herança classe classe](#122-herança-classe-classe) 
* 13.  [Sync](#13-sync)  
  * 13.1 [Promisse](#131-promisse)  
  * 13.2 [Sync Await](#132-sync-await)  
  * 13.3 [XMLHTTPREQUEST](#133-xmlhttprequest)  
  * 13.4 [fetch](#134-fetch)  
* 14.  [Regex](#14-regex)  
  * 14.1 [Base](#141-base)
  * 14.2 [Keywords](#142-keywords)    
  * 14.3 [Quantificadores](#143-quantificadores)   
  * 14.4 [Flags](#144-flags)
  * 14.5 [Retrovisor](#145-retrovisor)   
  * 14.6 [Lookarround](#146-lookarround)
* 15.  [Dicas](#15-dicas)   
  * 15.1 [String](#151-string) 
  * 15.2 [Math & Number](#152-math--number)   
  * 15.3 [Array](#153-array)  
  * 15.4 [Object](#154-object)
  * 15.5 [Desustruração](#155-desustruração)
  * 15.6 [Date](#156-date)
  * 15.7 [Utilidades do javascript](#157-utilidades-do-javascript)   
* 16.  [Conclusão e referência](#16-conclusão-e-referência)

<br></br>
<br></br>
<br></br>


# 1. Introdução e Foco

## 1.1 eu
Ok primeiro gostaria de dizer, sou um programador júnior e ainda estou em desenvolvimento, então meu olhar será de um iniciante e também por conta disso acredito que as pessoas do nível mais básico teram mais facilidade em relacionar comigo.

## 1.2 Ponto de vista
Antes de irmos aos conhecimentos de prog, gostaria de falar sobre o ponto de vista DEV, não que de fato exista um ponto de vista que todos os progamadores compartilhem, porém, eu acho que é muito vantagioso ter sempre um propósito para fazer algo. Dito isto introduzo a vocês uma pergunta: **Porque Desenvolver?**

Desenvolver muitas vezes envolve observar um problema, analisar, criar um plano, construir uma solução e implementar em campo. Este ciclo se repete inumeras vezes até a morte do projeto. Mas afinal, **Porque investir meu tempo e esforço para fazer isso?**

Ganhar dinheiro? uma boa, mas não chegara ao limite de sua habilidade com isso. Tornar-se importante para o mundo? Apenas o efeito colateral. Informatizar as operações? NÃO. A resposta para mim é **MELHORAR A VIDA DAS PESSOAS**, trazer liberdade para as mesmas focarem em outras atividades, eliminar dores, facilitar a evolução das pessoas.

Pois a tecnologia veio para facilitar a vida, não doutrinala. É de suma importancia ter um ponto de vista bem construido para o alinhamento seu com a programação, então, antes de começar a ler o conteúdo te convido a descobrir o seu **PORQUE DESENVOLVER?**

## 1.3 Boas práticas

Existem diverasas boas práticas e cada um acaba desenvolvendo as suas, porém, existe algumas que são muito básicas e eu vou citar e explicar elas para nós!

### 1.3.1 Nome de variável tem que ter significado! 
Muitas vezes na programação nós criamos variaveis com nome curtinho só para usar rapidinho, isso pode acelerar alguns segundos na hora de desenvolvimento... PORÉM VAI POR MIM QUERIDÃO, na hora de você fazer manutenção ou outra pessoa fazer... cara que inferno que voce vai fazer.

### 1.3.2 camelCase
Padrão camelCase, no mundo da programação a maioria dos códigos que eu ja vi, os programadores usam o mesmo. Que se resume a primeira letra da primera palavra minuscula, o resto maiuscula. Esse camelCase é utilizado para variáveis. Ex: camelCase kk.

### 1.3.3 Classe com letra maiuscula
Classes com primeira letra maiuscula, por padrão na programação nós colocamos a primeira letra de uma classe como maiuscula, para não confundir com as variáveis.

### 1.3.4 Refatore e teste seu código
Por ultimo refatore e teste seu código, muitas vezes até chegarmos a perfeição nossos primeiros códigos são feios, confusos e pouco perfomático, então sempre teste seus códigos e limpe muito bem eles através da refatoração.

## 1.4 Iniciando
Imagine as nescessidades para uma execução de alguma atividade, no mundo real: 
Pessoas, ferramentas, processos, decisões, ambiente, nomes,  etc...
Na programação é parecido, existe:
Thread, objetos, funções, condições, linguagens, variáveis,  etc...

Essas nescessidades vão subindo sua complexibilidade, até um nivel ridiculamente alto, com isso vamos começar olhando de baixo. Esse inicio da programação pode ser feito em vários ambientes, porém, aqui nesta apostila de shortcuts nós usaremos o ambiente do JavaScript.

Bom no nivel mais básico da programação em minha opnião as variaveis vamos começar este aprendizado.

Só uma nota: Essa apostila é mais uma revisão para quem já sabe algo, doque para aprender, então se voce aprender sozinho usando isso aki tu é mt pika!

# 2. Variáveis 

## 2.1 Introdução as variáveis

Estas variáveis são nomes para valores, parecido com oque acontece nas nossas cabeças, por exemplo, quando eu vejo um objeto com formato parecido com um cilindro de plástico que é oco e tem uma tampa, eu penso garrafa, ou seja para valor cilindro de plastico com tampa eu tenho nome garrafa e toda vez que eu quiser pensar no cilindro de plástico com tampa eu não tenho que chamar o cilindro de plático com tampa eu tenho apenas que chamar garrafa.

Na programação nós criamos variáveis como numeroDaConta e colocamos o valor 10, pois, as vezes vai se mais facil chamarmos as variáveis doque o valor delas. Outra forma de se ver é que, também nem sempre quando programamos já temos todos os valores que serão utilizados pelo código.

~~~javascript
numeroDaConta = 10
~~~

E por padrão no Javascript existe dois tipos de variáveis, as que são diretamente ligadas ao seu valor ou primitivas, e as que são ligados a referência do valor ou referência.

O Javascript é uma linguagem de tipagem dinâmica, ou seja, ao criar uma variável ela já vai entender qual tipo, seja ela qual for. Agora iremos mergulhar sobre os subtipos desses dois tipos de variável!

Obs:**Não iremos nos apronfundar exatamente um por um, caso exista a importancia de se saber mais sobre o tipo de variável iremos explicar depois!**

O primeiro são os primitivos:

## 2.2 Primitivos
Variaveis de tipo primitivo são divididas em 6, sendo elas: 
* String Ex:"Palavras", "456", "b". Básicamente tudo em volta de "", '' e ``;
* Number Ex: 1000, 10.6. Números inteiros e não inteiros;
* Boolean Ex: false, true. Se o estado é sim ou não verdadeiro ou falso;
* Null Ex: Null. Quando algo é vazio sem nenhum valor atribuido, porém, com variável inicializada;
* Undefined Ex: Não criar nada. Quando algo não foi definido ainda, sem inicializar a variável;
* Symbol Ex: Symbol('meu simbolo'). Tranformar qualquer valor em unico, para facilitar referencia e poupar memória.

Os tipos primitivos quando são criados e referenciados por variáveis, são diretamente ligados sendo variável = valor.

Uma coisa também é, a diferençá entre null e undefined é que um eu já criei e outro ainda não foi criado, isso é bem recorrente quando se trabalha com coisas pré-estruturadas, que são mutáveis. Isso é algo que só fara mais sentindo depois, por agora entenda superficialmente, um é sem valor o outro é inexistente. Eles são similares até dentro do código a diferença só pode ser realizada com === que apredere-mos depois

**OBS**:Boolean não se resume apenas a true e false em Javascript, pois existe alguns valores que além de seu própios significados ainda tem outro valor de "verdadeiro" ou "falso". O motivo disso é pelo fato de que obter esses valores na maioria das vezes quer dizer que algo deu "errado" kkkk. Bom vamos aos valores:
* NaN - False
* 0 - False
* "", '', `` - False
* null / undefined - False
* resto - True

Outra coisa é que no JavaScript existe também alguns limites para valores matemáticos, eles são:

* 1e308 quando se passa desse valor qualquer valor é infinity ou infinito
* -1e308 quando se passa desse valor qualquer valor é -infinity ou -infinito
* 1e-323 quando se passa desse valor qualquer valor é 0 
* -1e-323 quando se passa desse valor qualquer valor é -0

Os valores infinitos e zeros funcionam como na matemâtica.

## 2.3 Referência
Variáveis de tipo de referência são as variáveis que não são ligadas diretamente ao valor.

* Objetos Ex: {nome:"Luiz", idade:19}. Formato de dado que contem valores própios, funções e muito mais;
* Funções Ex: () =>{console.log(´Ola!´)}. Como se fosse um passo a passo  para realizar alguma coisa;
* Arrays Ex: [1,2,3], [1,"a",2]. Listas de variáveis primitivas ou de referência;
* Regex Ex: /Olá/. Serve para pesquisar de forma mais rápida dentro de strings será explicada depois, isso aki é mt grande;
* etc.

Esse tipo tem por sua vez uma ligação por "caminho", ou seja eu posso criar várias variaveis para um único valor sendo variável = referência = valor. Isso implicaria que ao, por exemplo, tentar copiar uma variável do tipo referência, não se copiaria o valor e sim a referência.
Ex:
~~~javascript
    var variavel1 = [1,2,3] // variavel aponta para o valor [1,2,3] na memória
    var variavel2 = variavel1 // pego o apontamento da memória para o valor [1,2,3]
    variavel1 = [1,2] // troco o valor para [1,2]
~~~

O resultado da variavel2 será [1,2], pois oque foi copiado não foi o valor [1,2,3] e sim a referência ao valor [1,2,3], no caso essa referencia é algum ID maluco para saber em que espaço da memória está a variável. 

**OBS:** // é uma forma de adcionarmos comentários ao javascript. Comentário é uma parte do código que o leitor do Javascript não vai ler.

Só reforçando a diferença, pois muitas pessoas se perdem nesse momento de diferenciar os tipos de variáveis, os tipos primitivos são valores diretamente atrelados a primitivo:
variavel = valor
idade = 21

Já os valores por referencia eles tem um vinculo pela alocação do valor na memória ex:
variavel = referência = valor
lista   =   89438     = [1,2,3]

Uma coisa que pode te ajudar, muitas pessoa tem dificuldade em entender a diferença entre objeto e lista. A diferença é que uma usa index e a outra chave.

~~~javascript
//       0 1 2 3
lista = [1,2,3,4]
lista[2] // 3 
objeto = {nome:"Jorge", idade:12}
objeto["nome"] // Jorge
~~~
Como foi dito um usa o index, mas oque é o index? Seguinte dentro da lista nós temos valores ordenados por uma contagem que começa de 0 até a quantidade de valores -1. Já no outro temos valores sendo ordenados por chaves, ou seja, outros valores do tipo string.


## 2.4 Criando variáveis

Agora que entendemos os tipos de variaves que podemos criar, vamo aprender como crialas.
Parar criar as nossas variáveis é muito simples, temos quatro escolhas:
* var Ex: var num = 2. É antiga e hoje em dia não é recomendada, seu contexto é de função;
* let Ex: let num = 2. É a recomendada hoje em dia, seu contexto é de escopo;
* const Ex: const num = 2. É para quando você quer que um valor seja fixo, seu contexto é de escopo;
* global Ex: num = 2. É quando você quer que uma váriavel esteja disponível em todo o código.

Para entender melhor a diferença entre var, let, global temos que entender oque é espoco. Escopo é uma área {dentro de chaves}, ou seja qualquer váriavel criada com **let** só vai ser acessivel dentro deste escopo de chaves. Por outro lado o **var** terá sua área de atuação dentro de uma função, ou seja a váriavel fica acessivel dentro de todos os escopos de uma função. Outro ponto é sempre que você criar uma váriavel e ela não for variar, CRIE COM CONST. Ps: Questão de boas práticas.

~~~javascript
numero2 =2
flag = true
function func() {
    while(flag){
        var numero3 = 3
        let numero4 = 4
        flag = false
    }
    console.log(numero2, numero3, numero4)
    
}
~~~
Não se preocupe de entender oque é função em sí ou oque significa o while, apenas foque nas chaves {}, aquele comando chamado console.log() serve para escrever no console do javascript os seguintes valores "se quiser ai no seu computado, dar um inspect ou ctrl+shft+I no chrome, ir na aba de console e digitar console.log("ola mundo")". o resulto será um erro, pois a variável numero4 não está criada no contexto da função log.

Já um dica para ja ir guardando na cabeça de todos, muitas vezes variáveis do tipo referência podem ser consts. Isso porque você normalmente não atribui um valor diferente a ela, apenas altera o seu valor.

~~~javascript  
const listaDeChamada = ["joão", "luiz", "Marinele"] // lista de chamada de uma classe
listaDeChamada.push("Daniel") // o Daniel entra na classe
console.log(listaDeChamada)
~~~

Neste caso nós podemos alterar o valor da lista, pois a variável constante não é o valor da lista, e sim a referência da lista com seus valores. Agora apenas um caso com primitivo para vocês entederem as paradas.

~~~javascript
const nota1= 6
nota1 = 10
~~~

Esse código vai dar erro, pois o valor está diretamente atribuido a variável, então no caso dos primitivos é um pouco mais dificil de se usar const, porém, as vezes é muuuuuiito nescessário, exemplo para proteger seu sistemas de fraudes kkk.

# 3. Operadores Aritméticos

Agora que aprendemos sobre as variáveis seus tipos e como crialas, vamos passar pelos operadores mais fáceis de se aprender, os aritiméticos, eles são mais fáceis no meu ponto de vista, pois eles são matemática simples que nós aprendemos no nosso sistema de ensino.

Os aritiméticos são operadores para executar contas mátematicas. 

* \+ Adição. Ex: 2+4=6, "a" + "b". Serve para somar valores, números e strings, caso tente somar um inteiro com uma string, o resultado será string;
* \- Subtração. Ex: 2-4=-2. Serve para subtrair valores, apenas números;
* \* Multiplicação. Ex: 2*4=8. Serve para multiplicar valores, apenas para números;
* / Divisão. Ex: 2/4=2. Serve para dividir valores, apenas para números;
* % Resto. Ex: 2%4=0. Serve para resto da divisão entre valores, apenas para números;
* ** Elevação. Ex: 2**4=16. Serve para potencializar valores, apenas para números;
* ++ Mais um. Ex: 1++ = 2. Serve para contar de um em um, apenas para números;
* -- Menos um. Ex: 1-- = 0. Serve para de menos um em menos, apenas para números.

Existe a possibilidade de "somar" string através da concatenação, caso tente usar os operadores aritiméticos errado você tera como retorno NaN "aquele valor que é falso", ou seja Not a Number.
Também há a possibilidade de concatenar Arrays ou listas, porém, o resultado sera em texto ou String.
Vou agora fazer alguns exemplos 

~~~javascript
2+"a" //= "2a"
2+2 //= 4
"a"+"a" //= "aa"
2*"a", 2-"a", "aa"/2, "a"%2, "a"**2 //= NaN
true + 2 //= 3 pois true é 1 e false é 0
"1"/2 //= 0.5 isso porque o javascript entende sua inteção kk
[1,2,3] + [4] //= "1,2,34"
{bolo: 2} + {pasta:3} //= "[object Object][object Object]"
~~~
Os contadores ++ e -- também tem 1 peculiaridade eles podem ser invocado antes ou depois do numero. A diferença e quando eles fazem o incremento, segue um exemplo.

 ~~~javascript
 x = 0
 y = x++ // y será igual a zero e x igual a 1
 x = 0
 y = ++x // y será igual a 1 e x igual a 1
 ~~~
 
# 4. Operadores de atribuição
Agora vamos aos atribuidores, já vimos um básico dele que é o igual, estes operadores nos auxiliam na hora de trazer um valor a uma variável.

*  = Igual. Ex: variavel1 = 10. Serve para tranferir algum valor para alguma variável;
*  += Mais igual. Ex: var1 += 5. Serve para somar algum valor já existente por outro valor;
*  -= Menos igual. Ex: var1 -= 5. Serve para subrtair algum valor já existente por outro valor;
*  *= Vezes igual. Ex: var *= 5. Serve para multiplicar algum valor já existente por outro valor;
*  /= Dividido igual. Ex: var /= 5. Serve para dividir algum valor já existente por outro valor;
*  %= Resto igual. Ex: var %= 5. Serve para pegar o resto da divisão de um valor já existente por outro valor;
*  **= Elevado igual. Ex: var **= 5. Serve para elevar um valor já existente por outro valor.


Também existem os de atribuição bit-a-bit porém eles não seram abordados aqui, porque, eu não conheço eles! kkk

# 5. Operadores de comparação

Chegamos a uma parte muito importante da programação, estes operadores auxiliam nós a tomar decisões nos códigos, eles servem para comparar valores e variáveis afim de saber qual decisão tomar. O resltado dessas comparações é em bollean, ou true ou false.

*  == Igual. Ex: var == 10. Esta verificando se var é igual a 10 ou "10";
*  != Diferente. Ex: var1 != 10. Esta verificando se var1 é diferente de 10 ou "10";
*  === Exatamente igual. Ex: var1 === 10.  Esta verificando se var é igual a 10;
*  !== Exatamente diferente. Ex: var !== 5.  Esta verificando se var é diferente a 5;
*  \> Maior. Ex: var > 5.  Esta verificando se var é maior a 5;
*  < Menor. Ex: var < 5. Esta verificando se var é menor a 5;
*  \>=  Maior igual. Ex: var >= 5. Esta verificando se var é maior ou igual a 5;
*  <= Menos igual. Ex: var <= 5. Esta verificando se var é menor ou igual a 5;


Eles são utilizados muitas vezes como fator de decisão de um laço de repetição, ou para se tomar uma ação. Aprenderemos depois sobre isso nos laços de repetição e condições

Uma coisa importante o valor Maior igual ou >= tem que ser assim mesmo, pois o valor => é outra coisa em JavaScript que será abordado depois

Alguns exemplos apra vocês

~~~javascript
2 == "2" // true
2 === "2" // false
2 != "2" //  false
2 !== "2" // true
2 > 2 // false
2 >= 1 // true
2 < 2 // false
2 <= 3 // true
~~~

# 6. Operadores Lógicos
Após ver os comparadores, pode ter nascido uma duvida em sua cabeçá, mas e se exisitir mais de uma condição, ou pior, e se precisarmos de algo apenas quando algo não acontecer! Ai existem os operadores lógicos para nos ajudar. Eles emparelham condições ou até mesmo as invertem.

*  && AND. Ex: True && False = False. Este operador verifica se os dois valores são ¨verdadeiros¨ ;
*  || OR. Ex: True || False = True. Este operador verificar se um dos dois valores são ¨verdadeiros¨  ;
*  ! NOT. Ex: !True = False.  Ele Inverte o valor.

Só uma palinha para vocês

~~~javascript
(5==5 && 5==4) // false 
(5==5 || 5==4) // true
!(5==5 && 5==4) // false 
~~~

Existe um operador condicional ternário ele serve como um auxiliador nas comparações e faz um shortcut entre as linhas de código para atribuiçao de valor.

Este operador é o ? e ele é usado assim

~~~javascript
let fazSol = true
let dinheiro = false
let vouParaPraia = (fazSol && dinheiro) ?  "VOU BORAAAA UHUL" : "Vai code mlk"  
~~~

No exemplo primeiro vem a condição que no caso é fazer sol e ter dinheiro, depois vem dois valores separador por : . O primeiro valor é caso de verdadeiro a condição e outro caso de falso.


# 7. Operadores Bits
Servem para comparar os bits. Bits para quem não sabe é o valor mais básico do computador 0 ou 1, muitas vezes nós no mundo da programação recebemos os bits de um medidor e temos que utilizar alguns operadores e conversões para podermos mecher com eles.

*  & AND. Ex: 1001 & 1010 = 1000. Ele só aceitara o 1 quando for 1 nos dois valores
*  | OR. Ex: 1001 & 1010 = 1011. Ele aceitara o 1 quando qualquer um dos valores tiver 1 
*  ^ XOR. Ex: 1001 & 1010 = 0011. Ele só aceitara o 1 estiver presente apenas 1 um dos valores.
*  ~ NOT. Ex: ~1001 = 0110. Ele invertera o valor binário.

Estes operadores servem muitas vezes para comparar respostas binárias vindo de sensores, ele meche com a lógica de 0 ou 1.

# 8. Condições
Na programação como falado um pouco antes nos operadores de comparação as vezes nos deparamos com momentos aonde teremos dois ou mais tipos de soluções, no meio do caminho, e usamos dessas ferramentas de condições para poder executar de forma diferenciada cada uma dessas ocorrencias. 

Começando pelo básico de condições

## 8.1 If e Else
If é uma palavra reserva para fazer condições no código, o else é um complemento, ela serve para falar, caso não seja a ocorrencia do seu if então...
Também podemos fazer uma cascata de if, esta cascata pode ter relação ou não, depende de como utilizarmos a palavra else.
~~~javascript

let x = 2
if(x == 2){
    console.log("X é igual a 2")
    x=3
} else if(x==3){
    console.log("X é igual a 3")
} else{
    console.log("X não é igual a 2 ou 3")
}
if(x==3){
    console.log("X é equivlae a 3")
}

~~~

Por exemplo as duas frases que irão aparecer no log são a "X é igual a 2" e "X é equivalente a 3", porque, este if está fora do encadiamento de else e sera executado de qualquer jeito, diferente da frase "X é igual a 3" que está dentro do encadeamento de else.

**OBS:** LEMBREM DE COLOCAR PARENTESES NA UTILIZAÇÃO DOS IF`S!!

## 8.2 Switch 
Esta forma de verificar valores não é muito utilizado, mas iremos abordalo, pois ele em alguns casos pode deixar o código mais bonito. :)

~~~javascript
let x = 2
switch (x){
    case 2:
        console.log(2)
    case 3:
        console.log(3)
}
~~~
O resultado disso vocês já podem imaginar no log, certo? 2???? Nàoo a respota vai ser 2 e 3, pois caso seja evocado a primeira condição todas as proximas serão evocadas juntos, caso você não queira que isso acontece basta voce colocar na proxima linha uma condição break

~~~javascript
let x = 2
switch (x){
    case 2:
        console.log(2)
        break;
    case 3:
        console.log(3)
        break;
}
~~~

# 9 Funções
Funções são escopos aonde se alojam linhas de códigos que podem ser chamadas pelo nome da função, assim facilitando e reduzindo a repetição de código.

## 9.1 Introdução as funções
A função é como uma chave para abrir uma determinada porta. Adimito fica um pouco confuso, porém, imagina você esta em um quarto trancado e deseja sair. Você tem um problema, e a função é a chave para sair do quarto, ou seja, a função é um objeto contendo passo a passo de como executar uma ação para resolver um determinado problema.

Um exemplo de função seria:

~~~~ javascript
function func(variavel1, ...variavel2){
    Escopo com os passo a passo
}
~~~~
**OBS: Lembrando sobre escopo dentro do {}**

## 9.2 Funcionamento

Uma função só funciona assim que ser criada/instanciada e chamada, este processo pode ser feito de diversas formas, e vamos abordalas a seguir.

Para criarmos uma função devemos antes escrever a palavra reservada function. Está palavra irá aletar o javascript que vamos criar uma função. Apartir disso nós podemos criar ela dentro de uma variável para caso seja do nosso interesse deixar ela exclusiva a um escopo, ou podemos apenas colocar o nome dela depois da palavra function para deixar ela global. Depois de escolhermos como criar e nomear devemos colocar os (). Essa dupla de paresentes será o local aonde iremos instanciar variáveis para a função, ou seja iremos dentro delas falar todas as variáveis que devemos receber de fora para executar a função. E depois disso devemos criar o par de chaves {} para explicitar o contexto.

~~~javascript
// Criando de forma convencional e globalmente
function func(var1, var2){
    
}
// Criando também globalmente porem usando variável

func = function(var1, var2){
    
}
// Criando a função de forma protejida por um escopo
x = 0
if(x==0){
    let func = function (var1, var2){
        // está função só podera ser acessada dentro do if
    }

}
~~~
Lembrando que as variáveis de fora, que são colocadas dentro dos () da função não precisão ser instanciadas dentro da função, pois elas vem de fora.

~~~
function dizerAlgo(algo){
    console.log(algo)
}
~~~

só para avisar também, para se chamar a função se deve colocar o nome dela abrir os parenteses e colocar os paramêtros da função. Caso não haja nenhum deixe vazio.

~~~
dizerAlgo("JavaScript é muito bom quando ensinado por 1 completo aprendiz kkk")
~~~

Também existe uma forma abreviada para se criar e executar funções pequenas, as chamadas arrow function e elas são usadas como funções de uma linha só. Quando há somente um input na função não são nescessarios os parenteses e se pode escrever sem o return. 

~~~javascript
let elevarA2 = (var1) => {return var1**2}
// ou 
let elevarA2 = var1 => var1**2
elevarA2(5) // 25
~~~

Fiquei atento também na hora de construir funções, sobre os parâmetros, as variáveis que entram dentro da função dentro do parênteses, neles voce pode instanciar variáveis default e até mesmo usar um spread operator, que nada mais é que uma váriavel que receberá vários valores.
~~~~javascript
// valor default
function func(a, b, c=10){
    return a+b+c
}
func(10,10) // 30
// spread operator sempre o último
function func(a, b, ...c){
    return c
}
func(1,2,3,4,5,6) // [3,4,5,6]
~~~~
Por exemplo na primeira função nós definimos que, caso não haja valor para c, quando a função for chamada o valor sera igual a 10.
Na segunda temos o c vindo logo após o spread operator (...) isto implica que depois dos dois primeiros valores a e b, todos os outros serão jogados para dentro de c como uma lista.

Existe uma função chamada IIFE Imediatly invoked function expression, ela permite você a isolar um escopo através de uma função que se auto chama automáticamente. Caso queira exportar alguma variável apenas instancia-la de forma global. E se quiser incluir uma variável basta colocar nos parenteses de fora.

~~~javascript
let jquery = {funcao:"fingir ser o jquery"}
(function(){
    console.log(jquery)
    vargolbal = 20
})(jquery);
~~~

Essas funções por exemplo salvaram muito numa empresa aonde trabalhei, pois eles "neutralizavam", algumas intanciações de classes intanciadas duas vezes. Normalmente não da este erro, porém, era um site GIGANTE numa unica página que chamva diversas vezes várias extenções. E este escopo deu a liberdade de cada um instanciar da forma predileta cada extenção disponível

## 9.3 Recursividade
Recursividade é quando uma função chama a sí própia para gera um looping, elas são pirigosas, pois, você pode se botar em um looping infinito.

~~~javascript
function contador(num){
    if(num < 200)
        return contador(num+10)
    return num
}
~~~

## 9.4 Funçao de callback

Também podemos criar funções que se invocam quando uma acabar formando assim um ciclo de atividades um exemplo desse formato seria

~~~javascript
function func1(callback){
    if(callback) callback()
    console.log("Resto da exec")
}

function func2(){
    console.log("escopo da função")
}

func1(function(){ 
        func2()
    }
)
~~~

Isto é um exemplo de criar funções de callback aonde se passa uma função dentro da outra, isto podé ser um ciclo de quantas funções você quiser!

Funções de callback tem este nomes por serem muito utilizadas em requests, aonde o código tem que ficar esperando a resolução de outro código, essa é uma ferramenta gigantesca dentro da programação do Javascript, pois a mesma é uma lingaguem assincrona, ou seja, a ordem de execução do java script não é linear, por exemplo rode ai:

~~~javascript
function func1(){
    setTimeout(function(){
        console.log("f1")
    }, 1200)
}

function func2(){
    setTimeout(function(){
        console.log("f2")
    }, 1500)
}

function func3(){
    setTimeout(function(){
        console.log("f3")
    }, 800)
}

func1() 
func2() 
func3()

~~~

Qual foi sua respota? exato f3 f1 f2, porque isso? Pois o Javascript roda todas ao mesmo tempo. Agora imagina você faz um request a um servidor, e a respota varia nos dias bom 3 segs e nos dias ruins 20segs... Você perderia muito temo colocando para todos 20 segundos e tomaria erros nos dias ruins com 3 segundos. Qual a solução?

~~~javascript
function func1(callback){
    setTimeout(function(){
        console.log("f1")
        if(callback) callback()
    }, 1200)
}

function func2(callback){
    setTimeout(function(){
        console.log("f2")
        if(callback) callback()
    }, 1500)
}

function func3(){
    setTimeout(function(){
        console.log("f3")
    }, 800)
}

func1(function(){
    func2(function(){
        func3()
    })
})

~~~

deste jeito não importa quanto temp demore seu request, sempre executara na ordem que você deseja no seu código. ISSO É UMA FUNÇÃO CALLBACK!

## 9.5 Funções geradoras

Existe também funções geradoras, nelas se pode fazer se fazer execuções em passos.

~~~javascript
function* idfunc(x){
    var index = x;
    while(true)
        yield index++;
}

var gen = idfunc(2);

console.log(gen.next()); // {value:0, done:false}
console.log(gen.next().value); // 1
console.log(gen.next().value); // 2
console.log(gen.next().value); // 3
~~~

Como visto está função ela pelo fato de estar em um while(true) ela sempre que ser chamada ira continuar o ciclo, porém, estas funções normalmente são muito boas para se usar em requests, pois, você separa a execução em etapas, como por exemplo, chamada do servidor, valor chegou, criação do output do valor

É importante falar que toda vez que você da next() na sua função yield você recebe um dicionarito contendo o value e o status como exemplificado no primeiro console

Quando os passos da função acabar o resultado do value será undefined e a variável done true

Se pode também criar uma cadeia de funções geradoras, apenas colocando a função dentro de um yield com * da outra função

~~~javascript
function* delegate() {
  yield 3
  yield 4
}

// Outer generator function
function* begin() {
  yield 1
  yield 2
  yield* delegate()
}

~~~

Vale a pena comentar que o valode de yield pode ser trocado pelo valor que é inserido na função quando chamada... exemplo:

~~~javascript

function* logGenerator() {
  console.log(0);
  console.log(1, yield);
  console.log(2, yield);
  console.log(3, yield);
}

var gen = logGenerator();

gen.next();             // 0
gen.next('valor1');    // 1 valor1
gen.next('valor2');   // 2 valor2
gen.next('valor3');  // 3 valor3

~~~


Existe mais dois tipos de funções as **contrutoras** e as **fábricas**, porém iremos abodalas na parte de Classe  

# 10. Repetição
Na programação existe um meio de fazer loopings sem ser por funções recursivas e agora iremos abordalas

## 10.1 For
Este laço de reptição que ocorrera até que a condição seja falsa e ele funciona por base a: Inicio, condição, e incremento

~~~
for(x=0; x<10; x++){
    console.log(x)
}
//resp = 0 1 2 3 4 5 6 7 8 9 10
~~~

Existe também outros dois tipos distintos de for, o for... of e o for ...in, eles só trabalham objetos iteráveis. a diferença entre os dois é que o "of" usa o valor e o "in" usa a chave

~~~   
//           0  1   2  Chaves
let notas = [10,6,8] //  valores
let alunosNotas = {Tomas:10,    Bijega:8,   Lucas:6}
                 //chave:valor chave:valor chave:valor
~~~

**OBS:** Iteráveis são atos que se repetem, por exemplo, uma lista tem um padrão de repetição. 

~~~javascript
for(x in [5,6,7]){
    console.log(x)
}
// resp = 0 1 2 Pois ele passara pelas chaves do array
for (x of [5,6,7]){
    console.log(x)
}
// resp = 5 6 7 Pois passará pelos valores do array
~~~

Existe também uma função das Arrays e Dicionarios chamado foreach(), ela é uma função que da a todo ciclo o valor, o seu indice e a lista completa. A forma de utilizar também é um pouco diferente.

~~~javascript
let x = [10,20,30]
x.forEach(function func(valor, indice, listacompleta){
    console.log(valor, indice, listacompleta)
})
~~~
O resultado no log será 10 0 [10, 20, 30], 20 1 [10, 20, 30], 30 2 [10, 20, 30]. É uma forma de fazer a reptição e ter todos os valores possiveis da lista.

## 10.2 while
Este laço de iteração é normalmente usado, quando não sabemos quantos passos precisaremos para chegar ao ponto de parar. Ele é muito utilizado por exemplo em funções que esperam outra, nós deixamos em um while que espera por exemplo 5 em 5 segundos na função A que espera a função B terminar e tirar a função A do while de espera.

É uma diferença pequena mas quando eu entedi fiquei UAAAAU. 

~~~javascript
flag = true
x=1
while (flag){
    x++
    flag = x==3 ? false : true
    console.log(x)
}
// resp = 2 3 pois parará de executar quando x for igual a 3
~~~

Existe também uma forma de executar antes da condição do while usando o do while
~~~javascript
flag = true
do{
    flag = false
    console.log("oi")
}while (flag)
// resp = oi executará uma vez o do e depois só resecutara caso o while seja verdade
~~~

## 10.3 Break e Continue
Essas duas palavras reservadas tem um papel importante dentro das reptções.
Cotinue quando executada, para o circulo de iteração e vai para o próximo, já Break para o ciclo como todo

~~~javascript
x=0
while(true){
   x++
   if(x==2)
        continue;
    if(x==4)
        break;
    console.log(x)
}
// resp = 1 3 Pois quando o x for igual a 2 ele não irá executar até o final e quando for 4 irá parar a iteração.
~~~

# 11. Classes
Classes são moldes para dados afim de facilitar a criação de objetos. Dentro do javascript **não existe classe**, essas classes são apenas abstrações.

## 11.1 Introdução as classes

Antes de irmos ao código temos que entender oque são objetos, objetos são como caixas, essas caixas são armazenamentos de propriedades, e objetos de uma mesma "classe" terão propriedades iguais, porém provavelmente valores diferentes. Uma observação, leia fluido essa parte de introdução iremos exemplificar melhora na hora de mostrar como se cria os objetos.

~~~
//   prop   valor    prop  valor
    {nome: 'Rubens', idade: 19}
    {nome: 'Giovana', idade: 21}
~~~

Por exemplo imagina uma caixa que tem dois atributos dentro dela: Nome e idade. Esta caixa é um objeto, podem existir muitas caixas, cada caixa tem um tipo de nome e idade ou não. Para que nós na programacão não tenhamos que ficar criando na mão toda vez que queremos usar algo com atributos de nome e idade, criamos uma classe que funciona como um molde para criar caixas que suportem tais propriedades.

Essas propriedades na programação em javascript são chamadas de property do objeto, também existe a possibilidade de erdar caracteristicas de uma classe através da herança permitindo até ter polimorfismo.

Essas propertys podem ser qualquer um dos valores primitivos ou por referencias que nós vimos anteriormente.

Dentro dos objetos também existe duas formas para se mexer com as propriedades da mesma, a primeira é o get o qual permite você a entregar a propriedade da forma que você quiser, e a outra é o set, que permite você fazer uma função antes de alterar o valor da propriedade.

Quando queremos definir melhor uma propriedade do objeto temos que usar uma função do JS, essa função está presente em uma classe de escopo global criada automáticamente pelo próprio JS. O nome dessa classe é Object e iremos utilizar um metodo dela chamada defineProperty ou quando é mais de um defineProperties. ela permite a nós configurarmos como a propriedade vai se comportar.

Mais um fator dentro do JS, é que dentro dos objetos nós podemos usar o componente this, this é uma palavra reservada do JS para utilizar o dono do escopo dentro dele mesmo. Por exemplo, quando criamos uma classe nós estamos criando um padrão para objetos, quando estou dentro dessa classe, eu posso invocar o objeto dentro das funções com this.

~~~javascript
function Pessoa(nome, idade){
    this.nome = nome
    this.idade = idade
}

~~~

Neste exemplo estamos criando um objeto pessoa utilizando através de uma função construtora, e nela eu pego o objeto através do this, pois this se refere ao objeto sendo criado pelo molde.

Para finalizarmos essa parte introdutoria vou falar sobre o new, que também é uma palavra reservada do JS para criar um objeto vazio, alguns metodos usam o new para criar objetos pois eles apenas alteram o objeto não os cria.

Agora que expliquei o básico sobre objetos vamos entender como se criar classes. Como dito antes, classe em JS não existe, porém, existe algumas formas de trabalhar de forma semelhante a linguagem do formato POO (Progamação orientada a Objetos). E esta forma de se trabalhar se divide em três.

## 11.2 Funções construtoras
Este tipo de função nescessita da palavra new antes, se não irá se referenciar a window, o objeto global do js.

~~~javascript
function Pessoa(nome, peso, altura){
    // Variáveis privadas
    const chamar_id = function(){
        return 1 // imagina isso aqui faz um request a um servidor
    };
    const ID = chamar_id()
    let alturaPrivada = altura
    
    // Variáveis públicas
    this.peso = peso
    this.falar = function(){
        return `${this.nome} está falando.`
    }
    Object.defineProperties(this,{
        nome:{
        enumerable: true, // mostra a variável no laço de reptição for/in  default quando
        // criado pelo defineproperty = false, quando normal true
        value: nome, // seta o valor da propriedade default undefined
        writable: true, // permite ou não a alteração do valor da propriedade default true
        configurable: true // permite ou não a alteração sobre a propriedade  default true
        },
        altura:{
            enumerable: true,
            set: function(altura){
                if(typeof(altura) == "string"){
                    throw new TypeError("BadValue")
                }
                alturaPrivada = altura
            },
            get :function(){return alturaPrivada},
            configurable: true 
        }
    })
    Object.defineProperty(this, 'imc',{
        enumerable: true,
        configurable: true,
        get: function(){
            return this.peso / alturaPrivada     
        }
    })
}
// Criação através do new
const p1 = new Pessoa("Caio")
const p2 = new Pessoa("Pedro")
const pessoa = new Pessoa("cleber")
p1.imc // não precisa do () pois é 1 get
p1.altura = 200 // não precisa do () pois é 1 set
p1.ID // volta nada pois é uma variável protegida
~~~

A função construtora ela é forma mais perfomática de se criar um objeto, pois ela é exatamentamente oque o java script faria para criar uma "classe". Neste exemplo estamos criando uma função que retorna para nós um objeto do tipo Pessoa.

Agora vamos comentar sobre as peculiaridades, nas funções construtoras podemos criar variáveis e funções privadas, basta não colocar o this.propriedade. Podemos criar propriedades também mais definidas através da função defineProperties ou defineProperties da classe Object. Nela existe settings como enumerable, value, writable, configurable, get, set e não sei se tem mais! Honestidade é uma virtude.

Quando se usa set e get não há nescessidade de usar value e writable.

Uma dica é não usar o set na mesma variável que se aplica. Isto não deve ser feito, pois você entrará num ciclo sem fim, pois, imagina você fará uma alteração em um valor do objeto e no final deste set você ira atribuir o valor no this, oque irá chamar o set novamente, então muito cuidado. Por exemplo eu altero a alturaPrivada não a this.altura e quando eu dou get da altura eu pego o valor da alturaPrivada.

**OBS:** Não é nescessario depois de se criar o get de usar () para chamar o valor da variavel.

~~~javascript
//apesar de altura ser uma função get ela nao precisa de () isso se aplica também as próximas!
const p1 = new Pessoa("Pedro").altura
~~~

## 11.3 Funções fábricas
Este tipo de função não nescessita escrever new antes da função pois ela já volta um objeto.

~~~javascript
// Factory function (Função fábrica)
function criaPessoa(nome, sobrenome, a, p) {
    // privador
    ID = 1 // imagina a função para pegar ID
    return {
    nome, // quando se atribuido assim o nome da variável se tornara o valor da chave
    sobrenome,

    // Getter
    get nomeCompleto() {
      return `${this.nome} ${this.sobrenome}`;
    },

    // Setter
    set nomeCompleto(valor) {
      valor = valor.split(' ');
      this.nome = valor.shift();
      this.sobrenome = valor.join(' ');
    },

    fala(assunto = 'falando sobre NADA') {
      return `${this.nome} está ${assunto}.`;
    },

    altura: a, // aqui por exemplo especifico a chave
    peso: p,  // pois desejo ela diferente do nome da vaiável

    // Getter
    get imc() {
      const indice = this.peso / (this.altura ** 2);
      return indice.toFixed(2);
    }
  };
}
const p1 = criaPessoa('Luiz', 'Otávio', 1.8, 80);
const p2 = criaPessoa('João', 'Otávio', 1.90, 57);
const p3 = criaPessoa('Junior', 'Otávio', 1.5, 110)
~~~

As coisas já ensinadas ali em cima se repetem aki só valte ressaltar duas coisas:

-Não precisa de new para criar o objeto

-Nesta nova forma podemos isolar valores e funções de dentro dos objetos utilizando eles dentro da função porém fora do retrun. 

É uma forma diferente de se criar objetos, no final vai de gosto de cada um, eu mesmo por exemplo não gosto muito das factorys.

## 11.4 Classe

Agora neste último exemplo, temos um simulador de Classe, ela tenta imitar o formato de classes de outras linguagens, afim de facilitar a vida dos programadores, porém, vale lembrar que no final ela sera apenas uma factory function desfarçada e facilitada para você

~~~javascript
// Symbol para criar uma variável "protegida" 
const _idade = Symbol('idade')
class Pessoa{
    constructor(nome, idade){
        this.nome = nome
        this[_idade] = idade
    }
    
    get idade(){
        return this[_idade]
    }
    
    set idade(idade){
    if(idade >= 100 || typeof idade !== 'number' || idade <= 0) return;
        this[_idade] = idade
    }
    
    aniversario(){
        if(this[_idade] >= 100) return;
        this[_idade]++
    }
    falar(){
        console.log(`Meu nome é ${nome} e eu tenho ${idade} anos`)
    }
}

~~~

É uma forma muito mais facil de se criar objetos, porém algumas vezes não é muito perfomática.

Neste exemplo que eu escolhi eu usei através de Symbol, aquele tipo primitivo que nós vimos lá tras uma forma de tranformar uma variável como idade em uma variável privada, pois mesmo se você tentasse usar pessoa.idade você não poderia acessar ela diretamente. Até existe alguma forma de acessar esta variável, eu creio, porém eu não sei kkk.

No final cabe a você conhecer as três e escolher a sua forma de programar, cada um com seu gosto e foco. Muitas vezes também vai depender muito do trabalho para quem você irá prestar...

Para continuar nosso aprendizado devemos olhar sobre como os objetos são criados pelas classes e como podemos fazer classes se implementares. Então agora iremos abordar herança

# 12. Herança

Bom herança na linguagem POO é a habilidade de uma classe adiquirir atributos de uma outra classe, assim criando herança, uma classe pai (abstrata) e uma classe filha (específica)

Por exemplo uma classe Eletronico pode ser pai de uma classe Celular, pois, um celular é um eletronico + ...

e antes de irmos ao assunto de como codar as heranças irei ensinar o funcionamento delas dentro do javascript

Javascript é um caso peculiar, pois ela funciona por protótipos. Na mesma natureza dela não ter classes em sí, elas também não tem herança em sí. Oque existe no JavaScript é uma herança por protótipos

Dito isso quando se cria uma classe que ganha atributos de outra classe, é como se pegassemos a antiga classe e colocacemos ela dentro de outra

Toda classe tem seu prototype que é o prototipo que os objetos criados pela classe seguem. Normalmente dentro dela tem duas coisas, o construtor da classe e o \__proto__ ou underprototype

O contrutor se refere a própria classe já a underproto se refere ao pai. Apenas passando aqui para lembrar quem underproto é uma variável de referência e não duplica o valor da classe pai, ou seja, não impacta no uso de memória

Falando assim fica muito abstrato vamos ao que ver mais de perto :)

Ok então vamos ver oque é underproto? Underproto é uma variável de referência que liga o objeto a classe do pai, no caso a função construtora. Caso seja uma classe o underproto dela irá apontar para a classe pai dela.

**OBS:** NAO MEXA NELA QUANDO SE USA CLASSE! Recomendação do MDN

Ok, um fato para você! Toda classe que você cria, não importa quantas heranças, todos virão do mesmo lugar no final Object()

Isso nós podemos observar no underproto das classes, se você observar nos objetos criados por exemplo nas funções criadora de pessoas "exemplo anterior", você vera que dentro do underproto do objeto haverá o prototype da classe Pessoa, e se você ver denovo o underproto tera Object  assim criando uma herança de protótipos.

Curiosidade o underproto de Object é undefined ou seja não existe!

Algumas linhas de código para exemplificar para vocês

~~~javascript

Pessoa.prototype.__proto__ == Object.prototype // true
p = new Pessoa("z", 1)
p.__proto__ == Pessoa.prototype // true
p.__proto__.__proto__ == Object.prototype // true

~~~

Com isso temos o conhecimento básico para entender oque é herança de objeto para classe e de uma classe para outra

Vou mergulhar primeiro dentor do assunto de herança de classe para objeto depois de classe para classe.

## 12.1 Herança classe objeto

Ok, agora vem o pulo do gato, dentro de uma classe o prototype é dividido dentre todos os objetos ou seja:

~~~javascript  
Pessoa.prototype.func =  () => console.log("OLA")
p2 = new Pessoa("z",1)
p3 = new Pessoa("z",1)
p2.func == p3.func //true pois a referencia é a mesma
~~~

Isto ocorre devido ao encadeamento da herança de protótipos, quando chamo algo em um objeto e não exite em suas propriedades ele olha dentro de underproto que seria o prototype da classe , se não encontra denovo vai para o underproto da classe e assim por diante

Aos gênios de plantão que já perceberam o potencial disso aqui parabéns, aos que ainda não entenderam, pode relaxar, vou explicar agora

Seguinte, imagina um servidor com 20000 requisições diarias, agora imagina esse servidor rodando nossos códgios da função construtora de Pessoa. A cada 1 requisiçao 1 pessoa nova dentro da memória... 20000 funções falar, instanciadas na memória... Isso é realmente nescessário? A resposta é não! Podemos através do uso do prototype criar um local aonde as funções sejam armazenadas apenas uma vez na memória.

Agora vou dar um exemplo

~~~javascript
//SEM PROTOTYPE
function Teste2(){this.test = () => console.log("test")}
let list_objs = []

console.time("Teste")

for(let i = 0; i< 20000; i++){
    list_objs.push(new Teste2())
}

console.timeEnd("Teste")// 5 ~ 9 ms


//PROTOTYPE
function Teste(){}
Teste.prototype.test = () => console.log("test")
let list_objs = []

console.time("Teste")

for(let i = 0; i< 20000; i++){
    list_objs.push(new Teste())
}

console.timeEnd("Teste")// 2 ~ 4 ms

~~~

Apenas mais uma observação, caso você use class ele já irá deixar os metodos todos preparados dentro de prototype da classe!

Agora vamos para como executar a herança de uma classe para outra

## 12.2 Herança classe classe

Eu só sei criar herança nas construtoras e nas classes, nas fábricas **acho** que isso não existe, pois, todas elas são da classe Object.

Bem vamos começar pelas funções construtoras

Para os exemplos criarei classes contendo conta como classe genérica, pai ou Super

E classes conta corrente e conta poupanca para classes especificas ou filho

~~~javascript
function Conta(agencia, conta, saldo) { // SuperClass / Classe pai 
  this.agencia = agencia;
  this.conta = conta;
  this.saldo = saldo;
}

Conta.prototype.sacar = function(valor) {
  if(valor > this.saldo) {
    console.log(`Saldo insuficiente, o saldo restante é: ${this.saldo}`);
    return;
  }

  this.saldo -= valor;
};

Conta.prototype.depositar = function(valor) {
  this.saldo += valor;
};

function ContaCorrente(agencia, conta, saldo, limite) {
  Conta.call(this, agencia, conta, saldo);
  this.limite = limite;
}
ContaCorrente.prototype = Object.create(Conta.prototype);
ContaCorrente.prototype.constructor = ContaCorrente;

ContaCorrente.prototype.sacar = function(valor) {
  if(valor > (this.saldo + this.limite)) {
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

~~~

Como se pode observar, primeiro foi criado a função Conta, nela é criado o modelo básico do objeto, depois adicionei dentro da classe Conta em seu prototype duas função padrão para todos os objetos, sacar e depositar

Então criarmos a primeira Classe filho, ContaCorrente, nela nós chamamos a classe pai através da função call(). Está função por sua vez invoca dentro de um objeto as propriedades de uma outra classe.

Logo após existe duas linhas para a vinculação do prototype da classe pai, com o prototype da classe filha e a expecificação do constructor. Fazemos isso para vincular as funções do prototype da SuperClase (Conta) no prototype da filha (ContaCorrente).

Na primeira linha nós criamos um prototype novo usando a função da clase Object, e usamos o protype da Super classe para pegar as funções da mesma e atribuimos esse prototype no prototype da classe filho

depois nós adicionamos um construtor a esse novo prototype, para que os objetos criados pela classe consiga encontrar a cadeia de heranças

Com isso nós fizemos uma herança, através do metodo call chamando as propriedades da classe super, da criação de um prototype contendo o prototype da conta e da expecificação do constructor desse novo prototype.

depois disso é feito uma instanciação de função com o mesmo nome para subscrever o metodo sacar da classe Super, seguido da criação da nova classe ContaPoupanca, que por sua vez foi só criada para mostrar que não havera nenhuma alteração nela, pois ela herda de conta não de conta corrente.


E agora vamos para a sintax de classe

~~~javascript
class Conta{
    constructor(agencia, conta, saldo){
        this.agencia = agencia
        this.conta = conta 
        this.saldo = saldo
    }
    depositar(valor){
        this.saldo += valor
    }

    sacar(valor){
      if(valor > this.saldo) {
        console.log(`Saldo insuficiente, o saldo restante é: ${this.saldo}`);
        return;
      }

      this.saldo -= valor;
    }

}

class ContaCorrente extends Conta{
    constructor(agencia, conta, saldo, limite){
        super(agencia, conta, saldo)
        this.limite = limite
    }
    sacar(valor){
       if(valor > this.saldo + this.limite) {
        console.log(`Saldo insuficiente, o saldo restante é: ${this.saldo}`);
        return;
      }

      this.saldo -= valor;
    }
}

class ContaPoupanca extends Conta{
    constructor(agencia, conta, saldo){
        super(agencia, conta, saldo)
    }
}

~~~

Seguindo o mesmo exemplo porém com a sintax de classes

Ufaaa, passamos por classes rapaziada!!!

Agora vamos para uma parte mais tranquila para relaxar nossas cabeças... Bem vindo ao javascript Sincronô

# 13. Sync

Lembra que eu te falei sobre os callbacks? Então essa é a forma antiga de se resolver o paradgima da não sincronidade do javascript. Hoje me dia nós resolvemos esses problemas com promises

## 13.1 Promisse

Promises são objetos que podem ser bem sucedido ou mal sucedido ou em resolução "funcionou ou não ou em progresso", isso possibilita que elas possam fazer uma cascata de acontecimentos como nas callback

Sua utilização é bem diferente das funções callback, e para mostrar na pratica as promise suas funções, usarei do mesmo exemplo da callback

~~~javascript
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

func("primeiro", 5000).
    then(resposta =>{
        console.log(resposta)
        return func("segundo", 1000)
    }).then(resposta =>{
        console.log(resposta)
        return func("terceiro", 3000)
    }).then(resposta => {
        console.log(resposta)
    }).catch(er => {console.log("Erro encontrado=>" + er)})

~~~

Explicando o código, a nossa querida func retorna o nosso objeto promise, que por sua vez vai executar uma função. Está função normalmente é inserida como uma arrow function e na maioria dos casos irá receber resolve e rejected "ou qualquer nome que você quiser", essas duas variáveis irão mostrar para o código quando deu certo e quando deu errado. Quando seu código cair no resolve ele será evocado com o then, quando seu código cair no rejected será evocado pelo catch. Podemos observar que o return do objeto promise executa seu metodo then quando terminado a função e isso faz que tenhamos um ciclo de funções

Você pode brincar com o catch trocando os valores das func exemplo de terceiro para 3 ou primeiro para 1 etc... o importante que para cair no catch é nescessario que caia no rejected para simular um erro

## 13.2 Sync Await

Mas as soluções não pararam por ai, os deuses do javascript decidiram criar uma forma ainda melhor para lidar com nescessidades sincronas, então criaram as duas plavras sync a qual permite uma função rodar de forma sincrona e await que especifica aonde o código da função deve esperar para continuar seu debug.

vamos ao mesmo exemplo porém com async e await

~~~javascript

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

async function rodar(){
    try{
        const func1 = await func("um", 2000)
        console.log(func1)
        const func2 = await func("dois", 1000)
        console.log(func2)
        const func3 = await func("tres", 500)
        console.log(func3)
    }
    catch (er){
        console.log("ERRO " + er)
    }
}
rodar()

~~~

Pronto olha que sintax linda! criamos uma função que permite vairáveis await através da keyword async, depois usando um try rodamos nossas promisse's, e caso alguma delas não de certo, elas irão terminar no catch

Uma nota, no default das promises todas elas irão parar quando uma voltar rejected

Agora irei falar sobre algumas ferramentas super legais que existem dentro das promises

* all - > executa uma lista de promises, e só entrega o resultado quando todas terminarem. Se uma promise for rejeitada todas serão
* race - > executa uma lista de promises e só entrega a primeira promise que terminar. Não para as demais promisses
* resolve - > retorna o valor de sucesso de uma função
* reject - > retorna o valor de fracasso de uma função

Agora irei exemplificar em código essas funções

~~~javascript
// função promisse para executar os exemplos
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

// uma promisse depois que resolvida não voltara sozinha ao estado de espera, então não 
// saia executando as funções com a mesma lista
const promiselist = [
    'ola',
    func("1", 3000),
    func("2", 4000),
    func("3", 2000)
]
// all
Promise.all(promiselist) // isso resultara numa promisse com 4 valores, aproveite e já
// de uma olhada dentro do objeto promise, olha o status (andamento, rejeitada, fulfilled)
// Também olhe aonde se encontra os valores
// Outra coisa dentro da promiselist haverá também todas as promises resolvidas separadas

// race
Promise.race(promiselist) // isso executara todas as promises e irá devolver a 
// primeira que concluir sua execução, só um adendo todas promises são resolvidos

//resolve e rejected
function baixapagina(page){
    if(page)
        return Promise.resolve("Pagina carregada") //  ou Promise.rejected("string")
    return Promise((acp,rej) => {...Carregar a Página...})
} // Este exemplo serve para você observar como o resolve pode ser útil
// neste caso você que já programou toda uma base para resolver as promises 
// não precisa fazer um if fora caso a pagina já exista

~~~

Essas ferramentas são muito utilizadas em requests, ou seja quando se precisa de algo de fora do seu código e que você chama através um pedido http

Caso não conheça quais são os códigos de status http de uma olhada  [link](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Status)

até onde eu sei existe dois tipos padrões de request no javascript o xml que é antigo e o fetch mais novo. Vale a pena ir no MDN depois dar uma olhada neles

Eu não uso nenhum dos dois hoje em dia, pois existem ferramentas que facilitam essas requisições, a minha predileta é Ajax do Jquery, porém existem pessoas que usam o Axios e ai vai por outros

## 13.3 XMLHTTPREQUEST

Neste local irei exemplificar como utilizar os dois nativos do javascript o XML

~~~javascript

const request = obj => {
  return new Promise((resolve, reject) => {
    const xhr = new XMLHttpRequest();
    xhr.open(obj.method, obj.url, true);
    xhr.send();

    xhr.addEventListener('load', () => {
      if(xhr.status >= 200 && xhr.status < 300) {
        resolve(xhr.responseText);
      } else {
        reject(xhr.statusText);
      }
    });
  });
};

const objConfig = {
    method: 'GET', // POST, DELETE ou UPDATE
    url: 'link' // LINK
};

request(objConfig).then(res => console.log(res)).catch(er => console.log(er))

~~~

Explicarei o código acima, primeiro este código é um xmlhttprequest, ele tem que ser envolvido em uma Promise para que o código não execute antes do termino da requisição, após isso temos que falar para o objeto xhr qual sera o metodo, ou seja get, post, delete ou update, depois falamos a url, ou seja o link daonde ele pega a informação

Após isso colocamos um listener, que dispara quando o arquivo foi carregado ou load. Quando esse trigger é disparado verificamos o status do request e usamos o comando de promisse normal, neste exemplo eu uso then e catch

## 13.4 fetch

~~~javascript

var myHeaders = new Headers(); // Isso é para caso precise passar alguma chave de acesso
                               // Nunca usei isso com maestria para ser sincero

var myInit = { method: 'GET',  // POST, DELETE ou UPDATE
               headers: myHeaders };

async function func(){
    try{
        const response = await fetch("link", myInit) 
        if(response.status >= 200 && response.status < 300) throw new Error('Erro no req')
        const text = await response.text() // blob(), json() existem varias formas para 
        //obter os dados
        console.log(text)
    } catch (er){
        console.log(er)
    }    
}

~~~

Já neste exemplo eu uso o fetch, está função não precisa estar em volta de uma promise, pois ela já devolve uma. Esse modo que eu fiz é apenas para mostrar algumas possibilidades, porém, existem tantas que eu nem vou tentar falar kkkk

Continuando crio um objeto contendo o formato do meu request e apenas insiro dentro do fetch o link e o objeto de configuração

Como você deve ter reparado neste exemplo usei o async await try catch. Uma peculiaridade do fetch é que ele devolve uma promisse, ou seja, antes de acessar a informação você deve rodar outra função que resultara na informação. Essas funções podem ser blob, json, text etc... 
Essas funções vão variar do tipo de dado que você está requirindo

No código antes de você acessar a informação em si é recomendavel voce verificar o status do seu response, como é feito. Uma coisa que pode te levantar duvida é o throw new Error(), está classe irá ativar o trigger do catch e dara erro na função

Esses códigos você não podera testar no seu navegador, eles são apenas para você entender o básico do funcionamento dos request, para mais informações olhem o MDN 

[Fetch API](https://developer.mozilla.org/pt-BR/docs/Web/API/Fetch_API/Using_Fetch)
[XmlHTTPRequest](https://developer.mozilla.org/pt-BR/docs/Web/API/XMLHTTPRequest)

**OBS**:Uma ultima observação, entre o async await e o then catch. Saiba os dois, pois muitas vezes um vai ser melhor que o outro, vai depender muiiito do contexto!

# 14. Regex

Agora vamos para uma parte muito interessante do javascript que são as expressões regulares. 
Expressões regulares ou Regex são strings para pesquisas em textos grandes

Por exemplo imagina nós tenhamos um texto GIGANTESCOOOO, e precisacemos passar um for ou while em todas as frases/caractéres, isso poderia ser muito complexo quando por exemplo, de um texto grande você precisase tirar todos os e-mails

Imagina só a quantidade de tipos de e-mail... Bem não seria facil, porém com Regex isso se torna um pouco mais acessível

Regex é uma palavra em torno de /barras/, elas são uppercase sensitive, ou seja faz diferença se a letra é maiuscula. Caso não seja específicado o Regex irá parar na primeira ocorrencia do texto

Regex não precisa ser apenas uma palavra existente no texto, existe diversos tipos de códigos que você pode expressar dentro deles, por exemplo /[a-z]/ siginifica um regex desde a até z.

Regex é uma coisa GIGANTE dentro do javascript e vale a pena você dar uma olhadinha e fazer algumas anotações para deixar na ponta da lapis, mas aqui vou ressaltar as que eu mais uso em meus estudos e práticas

Agora vou fazer uma lista com o nome e uma pequena explicação, e darei alguns padrões que eu uso ai no mundo a fora

Só lembrando existe MUITO MAIS QUE ISSO, esses são apenas oq eu lembro, para ter uma noção completa veja no [MDN](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Guide/Regular_Expressions)

## 14.1 Base
Esses são os formatos padrões dentro do Regex

* [] ou conjunto -> isto representa um intervalo de valores ou como o nome diz conjunto
* \- ou range -> determina dentro de um cojunto o tamanho dele tipo [a-z] "a até z"
* [^] ou cojunto negação -> a mesma coisa de um cojunto porém afirmando com negação
* ^ ou começa com -> fora do conjunto o ^ é uma exmpressão que diz que o regex tem que começar com
* $ ou termina com -> a mesma coisa do ^, porém, para terminar. Normalmente tanto $ quanto ^ são utilizados em formulários, elas também melhoram o uso da memória
* () ou grupo -> permite ao regex ser flexivel e também permite a referencia com $ exemplo abaixo
* \ ou caracter scape -> faz que o próximo caracter não seja lido na ponta da lingua como por exemplo os anteriores que caso sem o \ seria apenas uma letra
* | ou ou -> o ou da regex kkkk
* (?:) ou não salva -> serve para não salvar o grupo para economizar memória, pois muitas vezes criamos grupos e não reutilizaremos ele depois

## 14.2 Keywords
Keywords são atalhos para expressões que utilizamos muito dentro de Regex

* \w ou Word -> [a-z], [A-Z] e [0-9] e _ tudo que é letra, oque não entra é caracter especial
* \W ou noWord -> é a negação do \w
* /d ou numbers -> tudo que é numero vem aki
* \D ou nonumbers -> tudo que não é número
* \s ou space -> espaço em branco como própio nome kkk. Seja ele tab ou qualquer outro tipo de espaço
* /n ou quebra de linha -> pega tudo que quebra linha
* /f ou avanço de página -> pega avanços de página
* \S ou nospace -> tudo que não é espaço
* . ou qualquer caracter -> QUALQUER CARACTER menos quebra de linha
* \u ou unicode -> serve para você poder utilizar code unicode dentro de seu regex

## 14.3 Quantificadores
Qualificadores servem para verificar a quantidade de ocorrências dentro do regex, por exemplo, se dentro do regex estiver /2{1,3}/ ele ira verificar se a string tem "2", "22", "222"

* \* ou {0, n} -> serve para verificar se existe nenhuma ou infinitas ocorrencias do regex a esquerda
* \+ {1, n} -> serve para veriicar se existe uma ou infinitas ocorrencias do regex a esquerda
* ? {0, 1} -> serve para verificar se existe nenhuma ou uma ocorrencia do regex a esquerda, pelo fator dele ser limitado a 1, algumas vezes ele é usado no regex para tranformar a requisição  em uma requisição lazy, isso significa que o regex irá parar o quanto antes possível
* {mim, max} -> serve para verificar se existe minimo ou máximo ocorrencia do regex a esquerda

## 14.4 Flags
Flags são letras pós Regex que servem para determinar o padrão/funcionamento do mesmo

* g ou global -> faz que o regex corra até o final da string, pois o padrão é até a primeira ocorrencia
* m ou multiline -> faz que o regex rode separadamente para cada linha
* i ou insensitive -> faz que o regex seja insensitive a lower ou uppercase (Caixa alta)

## 14.5 Retrovisor
Retrovisor é a habilidade do regex de reutilizar um grupo determinado antes em código, lembra que eu falei da expressão ?:, então ela não salva o grupo em memória, pois, o padrão é salvar.

Quando um grupo é salvo na memória ele pode ser reutilizado atravez da \numero do grupo. Aki um exemplo: /<(\w+)?>.+?<\/\1?>/, este exemplo é um regex que pega blocos html e o \1 é um retrovisor do primeiro grupo (\w+)

## 14.6 Lookarround
Lookarround serve para verificar o regex sem consumilo, ou seja, um regex dentro do regex que não voltara resultado, isso é muito efetivo para quando você tiver uma flag dizendo sim ou não, porém você não precisará dessa flag no seu código. Ela por padrão tem que estar dentro de um grupo

Este intra regex são divididos em quatro 

* (?=) ou Positive lookahead -> Verifica se no final da linha ou texto encontra o regex que você escreveu dentro do grupo e as devolve
* (?!) ou Negative lookahead -> Verifica se no final da linha ou texto encontra o regex que você escreveu dentro do grupo e NÃO as devolve
* (?<=) Positive lookbehind -> Verifica se no começo da linha ou texto encontra o regex que você escreveu dentro do grupo e as devolve
* (?<!) Negative lookbehind -> Verfica se no começo da linha ou texto encontra o regex que você escreve dentro do grupo e NÃO as devolve

Como dito antes agora alguns exemplos que você pode acabar utilizando mundo a fora ai

~~~javascript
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

~~~

O regex não entende uma letra como por exemplo "a", como simplismente "a", ele entende como 97, pois este valor é equivalente a letra "a" dentro da tabela unicode, então as vezes na hora de criar seus ranges valerá a pena você dar uma olhada na lista unicode e achar seus ranges, aki esta o [link](https://en.wikipedia.org/wiki/List_of_Unicode_characters)

Mas você provavelmente deve estar se perguntando, MAS COMO EU USO ISSO AI? 
Bem existe algumas funções dentro dos objetos string ou regex que você insere seu regex ou string, que permitem esse funcionamento.

Essas funções são diversas, porém, irei abordar as que EU CONHEÇO, para mais informa... você ja sabe né [MDN](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Guide/Regular_Expressions)

* reg.exec(str) -> volta uma lista contendo todas as ocorrências do regex dentro da string 
* str.test() -> volta true caso o regex tenha ocorrências dentro da string
* str.split() -> volta uma lista contendo as substrings cortadas aonde ocorre o seu regex
* str.match(reg) -> volta uma lista contendo todas as ocorrênias do regex dentro da string
* str.replace(reg, "str") -> recebe um regex e aonde ele acontecer dentro da string troca pelo segundo valor que é uma string. Existe uma coisa também, lembra os grupos ()? então eles podem ser usados nessa função basta dentro da string que você inserir dentro da função colocar $ e o numero do grupo ex: "$1"

Apenas um adendo dentro da função exec e a função match, elas tem outra forma de executar quando o regex não tem a flag g ou global ou quando se coloca uma string dentro do metodo(Sim podemos usar uma string neste metodo). Quando não existe essa flag dentro do regex oque ocorre é que ele volta uma lista contendo primeiro a ocorrência, depois o index inicial da ocorrência e por final a string toda

# 15. Dicas

Agora iremos para as considerações finais!!

Eu falei para vocês a maioria das coisas que eu sabia dentro do mundo do javascript, claro que eu não consegui abordar tudo e nem fui muito didático. Mas isso de certa forma é proposital, pois meu desejo aqui como dito antes é de que a apostila seja um shortcut para acessar a base das informações, porque as vezes nós esquecemos algumas coisas fundamentais da linguagem

Chega de enrrolação vamos para as DICAS!!!! * - * 

Seguinte nessa estapa irei falar sobre algumas funções de diversos objetos dentro do javascript que podem te salvar de um trabalhão, e também irei falar sobre algumas peculiaridades do JS

Começarei por:
## 15.1 String
Bem as strings como você ja sabe podem ser criadas através de "", '' ou \``, porém, oque talvez voce ainda não tenha pego através dos exemplos é que existe um formato de string ``, que permite a inserção de código javascript dentro dele

~~~javascript
`Òla eu sou uma ${"strin" + "g"}`
~~~


Próxima coisa é, strings permitem a nós iterarmos sobre ela através de index, um adendo você não pode alterar o valor de apenas uma das casas. E também se pode descobrir o tamanho da stirng digitando "lenght" dentro dos colchetes ou .lenght depois da string.


~~~javascript
const string = "String"
string[0] // S
string[1] // t
string[2] // r 
string[3] // i
string[4] // n
string[5] // g
string[5] = "p" // não muda
string // String
string["length"] // 6
string.lenght // 6
~~~

Agora vamos para as funções presente dentro de uma string.
* slice(str, end) -> corta uma string do index inicial até a final, caso só passe o começo, sera do começo até o final da stirng 
* concat() -> une duas ou mais string é so ir colocando como argumentos da função
* search() -> Este pode receber um regex ou uma string e ele volta o index inicial da ocorrência da pesquisa, quando não encontra volta -1
* indexOf() -> parecido com search porém você pode expecificar como segundo parametro daonde você começa a pesquisa
* lasIndexOf -> parecido com indexOf() porém inverido começa no final
* split() -> divide uma string quando encontrar uma string que você inserir, também pode colocar um segundo valor que limita a quantidade de divisões voltadas
* charAt() -> pega o valor correspondente  ao index dentro da stirng parecido com []
* charCodeAt() -> volta o valor em unicode correspondente ao index

Agora trarei alguns exemplos para facilitar a absorção

~~~javascript
//Strings
const string = "String"
const str = "str"
const exp = "aaaabaaaabaaaa"
//slice
string.slice(2) // ring
string.slice(2,3) // r
string.slice(2,2) // ""
// concat
str.concat(" ", string)
// search
str.search("t") // 1
string.search("tri") // 1
str.search(/t/) // 1
str.search("z") // -1
// indexOf
exp.indexOf("b") // 4
exp.indexOf("b", 6) // 9 
// lastIndexOf
exp.lastIndexOf("b") // 9
exp.lastIndexOf("b",6) // 4
// split
exp.split("b") // ["aaaa", "aaaa", "aaaa"]
exp.split("b",1) // ["aaaa"]
// charAt
str.charAt(1) // t
// charCodeAt
str.charCodeAt(1) // 116
~~~

Pronto! agora vamos para os numbers e math

## 15.2 Math & Number

Vamos começar pela lista dos Numbers

* toString() -> passa o numero para string
* toFixed() -> passa o número para string e você escolhe quantas casas você quer passar como paramêtro
* Number.isInteger() -> verifica se o numero que sera inserido como argumento é um número 
* Number.isNaN() -> verifica se o valor passado por argumento do metodo é Not a Number
* Number.isFinite() -> verifica se o valor passado nos argumentos do metodo é finito
* parseInt() -> recebe uma string e tranforma em numero
* parseFloat() -> recebe uma string e tranforma em um numero com casas decimais

Agora os exemplos

~~~javascript
//numeros
const num1 = 1
const num2 = 3
const num3 = 15.55
// toString
num3.toString() // "15.55"
// toFixed
num3.toFixed() // "15"
num3.toFixed(2) // "15.55"
// isInteger
Number.isInteger("aaa") // false
Number.isInteger() // false
Number.isInteger(num1) // true
Number.isInteger(2) // true
// isNaN
Number.isNaN(2) // false
Number.isNaN("ola") // false
Number.isNaN(2*"ola") // true
// isFinite
Number.isFinite(num1) // true
Number.isFinite("a") // false
Number.isFinite() // false
Number.isFinite(Infinity) // false

parseInt("5") // 5
parseInt("5.5") // 5
parseFloat("5") // 5
parseFloat("5.5") // 5.5
~~~

Agora vamos falar sobre as dicas matemáticas

* floor() -> arredonda para baixo o número
* ceil() -> arrredonda para cima o número
* round() -> arredonda o numero para o mais próximo possiel, no caso de 5 arredonda para cima
* max()  -> pega todos valores passados no metodo é volta o maior
* mim() -> pega todos valores passados no metodo é volta o menor
* random() -> devolve um valor entre 0 e 1 totalmente aleatório

~~~javascript

function getRandomInt(min, max) {
  min = Math.ceil(min);
  max = Math.floor(max);
  return Math.floor(Math.random() * (max - min)) + min;
} // função que volta um inteiro aleatório entre mim e max

Math.floor(2.9) // 2
Math.ceil(2.1) // 3
Math.round(2.9) // 3
Math.round(2.1) // 2
Math.round(2.5) // 3
Math.max(1,2,3) // 3
Math.min(1,2,3) // 1
Math.min() // infinity
Math.max() // -infinity
~~~

Agora que passei pelos valores do tipo primitivo, irei começar com as dicas dos objetos de referência, começaremos com Array

## 15.3 Array

Aqui irei falar sobre funções e delete

* push() -> adiciona um valor no final da lista e volta o tamanho da lista como resultado
* unshift() -> adiciona um valor no começo da lista e volta o tamanho da lista como resultado
* shift() -> retira um valor do começo da lista e o volta como resultado da função
* pop() -> retira um valor do final da lista e o volta como resultado da função
* ...[1,2] -> spread operator, é um operador que faz a destruturação da lista, básicamente desmonta a lista em todos seus valores
*  splice() -> altera o conteúdo de uma lista, adicionando novos elementos enquanto remove elementos antigos.
*  join() -> Volta uma string contendo todos os valores, se passa uma string dentro da função como parametro para ser o separador dos valores, por padrão é ,
*  reduce() -> é uma função criada para reduzir os valores da lista em apenas 1, ela funciona através da inserção de uma função e de um valor inicial
*  filter() -> é uma função que passa por todos os valores do array, essa função recebe uma função que executara em cada laço da iteração e caso o return seja true ele este valor será passado para a nova lista que sera o retorno do filter
*  map() -> é uma função que passa em todos o valores do array, e essa função também recebe uma função que executara em cada laço da iteração, porém no return da função que você passou, irá alterar o valor da iteração
*  delete -> uma palavra que se colocado na invocação do valor da lista deixa o valor empty 


~~~javascript
let lista = []
lista.push(1) // [1]
lista.push(2) // [1, 2]
lista.unshift(3) // [3,1,2]
let res = lista.shift() // [1,2]  res = 3
res = lista.pop() // [1] res = 2

// lembra do exemplo max e mim? então vou usar ele aqui combinando com spread operator
let listas = [1,2,3,4]
Math.max(...listas) // 4 o spread jogou todos os valores dentro da função como valores separados

//splice é uma função que tem 4 inputs, 1 é o index que se deve começar
// segundo valor quantidade de valores a serêm removidos
// depois um spread operator que vai receber quanto valores você quiser para colocar de volta

let list = [1,2,3,4];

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
[1,2,3].join() // "1,2,3"
[1,2,3].join("") // "123"
[1,2,3].join("opa") // "1opa2opa3"

// reduce como dito antes funciona quando é inserido uma função e um valor para ser
// o primeiro valor do acumulador
// essa função recebe 4 valores acumulador, valorAtual, index, array
// acumulador é um valor que como próprio nome diz vai de função em função atravez do return
// valorAtual é o valor atual da iteração do laço
// index é o indice que o valor atual se encontra
// e o array é o array inteiro que se esta trabalhando com reduce

[0, 1, 2, 3, 4].reduce(function(acumulador, valorAtual, index, array) {
  return acumulador + valorAtual; // valorAtual === array[index]
},10);
// 20
// filter
[0,1,2,3,4].filter(function(valor){ //verifica se o valor é par 
    return valor % 2 === 0
}) // ele irá executar essa função em cada iteração e caso return seja true ele pasará a resp 
// [0,2,4]

// map é uma função parecida com filter porém invés de decidir se o valor pasará 
[0,1,2,3,4].map(function(valor){ // ele altera o valor da lista como o return da função
    return valor*2
})
//[0,2,4,6,8]

const x = [1,2,3]
delete x[0] // [empty,2,3]
delete x[2] // [empty,2,empty]
~~~

Agora vamos para as "listas com chaves" kkkkk. Brincadeira vamos para algumas dicas sobre objetos

## 15.4 Object
Isso aqui poderia ser um for né? kkk
Bom antes da lista apenas um aviso, muitas das minhas funções eu passei na parte de classe, então não irei as reptrir

* keys() -> uma função que recebe um objeto e devolve as chaves do mesmo
* values() -> uma função que recebe um objeto e devolve os valores do mesmo
* entries() -> uma função que recebe um objeto e devolve os dois
* freeze() ->  uma função que recebe um objeto e não permite alteração nele só clonando para "destravar"
* assign() -> recebe dois ou mais objetos e "soma" os objetos
* defineProperty() -> muda a configuração de uma propriedade, recebendo o objeto, a chave e a configurações como um objeto
* delete -> deleta a chave do objeto

~~~javascript

const obj = {nome:"Pedro", idade: 12}
Object.keys(obj) ["nome", "idade"]
Object.values(obj) ["Pedro", 12]
Object.entries(obj) [["nome","Pedro"], ["idade",12]]

Object.freeze(obj) // não existe um esquentar() kk uma vez congelado, congelado 4ever
                   // Você pode usar deepfake para mudar o objeto explico isso no prox topico
obj.nome = "Jose" // não mudara 

const obj2 = {nome:"Pedro", idade: 12}
const obj3 = {nome:"Pedro", idade: 13} // quando é igual só altera o valor
const obj4 = {prop:true}
Object.assign(obj2,obj3,obj4) //{nome: "Pedro", idade: 13, prop: true}

// Como nós vimos no passado 
Object.defineProperty(obj,"nome", {
    writable:false,
    configurable:false
})
delete obj4["prop"] // retorno true e obj4 == {}

~~~

Antes de irmos para o ultimo objeto que irei abordar nesta apostila gostaria falar sobre um conceito chamado destruturação

## 15.5 Desustruração

desusturação é um temro que usamos no javascript para falar sobre o desmenbramento de valores dentro de um objeto ou lista

Vou mostrar as possibilidades no código e já comentalas

~~~javascript
//OBJETO
// Deepfake
const objPri = {nome:"Jose", idade:22, tel:{pais:55, DDD:12, num:9999999}}
const objCop = {...objPri} // Fazemos isso, pois se apenas fizessemos objCop = objPri
                           // Iriamos apenas copiar a referência

// Copiando valores de dentro do objeto
const {nome} = objPri // pega o valor da chave nome de dentro do objeto 

const {nome: nomeVar} = objPri // pega o valor da chave nome e joga dentro de nomeVar

const {tel:telefone} = objPri // telefone pega o objeto tel

const {tel:{num}} = objPri // copia num para fora do objeto

const {tel:{num:numero}} = objPri // copia o num para fora do objeto dentro de um const numero

//ARRAY
// Deepfake
const list = [1,2,3,4, [1,2,3],5]
const listCop= [...list] // mesma coisa do objeto, pois, também é po referência

// Copiando valores de dentro do Array
const [num1,num2] = list // num1 = 1, num2 = 2
const [,,num3] = list // num3 = 3
const [,,,...nums] = list // nums = [4,[1,2,3],5]
const [,,,,[,inside2,inside3]] // inside2 = 2 inside3 = 3

~~~

Agora para terminar a parte de variáveis de referência irei falar de uma classe chamada Date

## 15.6 Date

Date é uma classe que lida com os horários dentro do javascript, ela no fundo vem de uma coisa chamada unix timestamp

Unix timestamp é básicamente quantos milésimos de segundos se passaram desde 1 de jan 1970 no fuso 0

Porém em cima desse unix timestamp existe uma abstração e quem faz isso é o nossa querida classe Date e agora irei passar algumas dicas de como lidar com ela

* new Date() -> é a função construtora dessa classe, ela cria um objeto data, esta função pode receber a data em unix timestamp ou seja o número de milésimos de sgundos, ou em string, por padrão se não colocar nada ele irá criar uma data com o valor de agora
* getYear() -> um método do objeto criado pela classe que devolve apenas o ano
* getMonth() -> volta o mês (0-janeiro 11-dezembro)
* getDate() -> volta o dia do mês
* getDay() -> volta o dia da semana (0-domingo, 6-sabado)
* getMinutes() -> volta os minutos
* getSeconds() -> volta o segundos
* getMileseconds() -> volta o milesegundos
* now() -> volta agora em unix timestamp
* getTimezoneOffset() -> volta a diferença entre hora local e GMT em minutos
* toGMTString() -> volta data e hora no formato GMT
* toLocaleString() -> volta a data e depende daonde você está ou seu SO ou navegador
* toString() -> volta a data completa e depende dadonde você está ou seu SO ou navegador 

Só um aviso, o browser muitas vezes vai saber aonde você estará e já colocara seu UTC na seu horário

~~~javascript

new Date() // Agora
new Date(0) // 1/1/1970 pois é um integer então a classe lê como um unix timestamp
const date = new Date(0)
date.getYear() // 1970
date.getMonth() // 0
date.getDate() // 1
date.getDay() // 4 ou seja quinta-feira
date.getMinutes() // 0
date.getSeconds() // 0
date.getMilliseconds() // 0
date.getTimezoneOffset() // 180
date.toGMTString() // diaSemana, dd/mmm/yyyy hh:mm:ss GMT
date.toLocaleString() // me Ex: dd/mm/yyyy hh:mm:ss
date.toString() // me Ex: diaSeman mmm dd yyyy hh:mm:ss FMT-0300 (Horário Padrão de Brasília)
Date.now() // Um numero grande kkk

~~~

Para alguns os get existem também os sets, e para usalos basta chamalos e colocar o valor que você deseja altera, aqui alguns exemplos


~~~javascript

const date = new Date(0)
date.setYear(2020)
date.setMonth(7) // agosto
date.setDate(18)
date.setMinutes(12) 
date.setSeconds(50)
date.setMilliseconds(2)

~~~

Caso seu set seja maior que a quantidade normal de minutos por exemplo 60, ele irá acrescentar no próximo no caso horas e assim por diante

Existe também como voce pegar o valor ou alterar o valor usando UTC apenas colocando depois do set ou get a palavra UTC

~~~javascript


const date = new Date(0)
date.setUTCFullYear(2020)
date.setUTCMonth(7) 
date.setUTCDate(18)
date.setUTCMinutes(12) 
date.setUTCSeconds(50)
date.setUTCMilliseconds(2)
date.getUTCFullYear() 
date.getUTCMonth() 
date.getUTCDate() 
date.getUTCDay() 
date.getUTCMinutes() 
date.getUTCSeconds() 

~~~


Ufa, agora vamos para algumas funções e informações úteis na hora de se programar

## 15.7 Utilidades do javascript

Bem o javascript tem alguns pop-ups que já são prontos eles são

* alert() -> uma função que recebe uma mensagem e cria um pop-up 
* confirm() -> mesma coisa que o alert, porém, contem dois botões de sim ou não e volta um valor boolean contendo a respota
* prompt -> mesma coisa que o alert, porém, contem um input e volta o valor do input em uma string

~~~javascript

alert("Message")
const resp = confirm("msg") // true ou false
const resp2 = prompt("msg") // qualquer string

~~~

Agora irei falar de algumas formas de falar dentro do console

* console.log() -> escreve uma mensagem normal
* console.warn() -> escreve uma mensagem em amarelo demonstrando perigo
* console.error() -> escreve uma mensagem em vermelho demonstrando erro

~~~javascript
console.log("info")
console.warn("perigo")
console.error("ERROOOOO")
~~~

Agora irei falar de funções que podemos utilizar para fazer o javascript dar uma durmidinha, ja utilizei ele aqui mas irei reabordalo

* setInerval() -> recebe um função e o tempo que ele tem que demorar antes de executar e executa sem parar até você usar a função clearinterval
* clearInterval() -> recebe um timer e para de executalo
* setTimeOut() -> recebe um função e o tempo que ele tem que demorar antes de executar e executa apenas uma vez

~~~javascript
const interval = setInterval(function (){console.log("oi")},2000) // deixa executar uns 10 segs
clearInterval(interval)
setTimeout(function (){console.log("oi")},2000) // deixa rolar uns 10 segs tmb observe
~~~

Agora irei falar sobre algumas informações e funções que eu normalmente uso dentro dos meus projeto

* window.location -> nele eu encontro o link que me encontro no momento e varias outras coisas
* document.getElementById() -> existe também por classe, tag e muitos outros 
* Document.createElement() -> cria um objeto html com qualquer nome que você quiser

Essas duas funções são muiiito grandes em sí, leiam sobre elas juro que elas são boas e vão te ajudar bastante caso não use Jquery!!!


# 16. Conclusão e referência

Bem gente era isso que eu queria passar aki nesta apostila, esse foi meu conhecimento que me possibilitou chegar até meu primeiro emprego como Engenheiro de software :)

Espero que isso ajude vocês! UM BEIJÃOOOOOO

Referencias foi o site do MDN, OS CARS SÃO MT BOMSSSSSSSSSSSSSSSSSSSSSSS e um dos vários cursos que fiz na udemy [Udemy curso](https://www.udemy.com/share/1026xaAkYad11aTHg=/).

Até a proxima 
Att José Roberto




