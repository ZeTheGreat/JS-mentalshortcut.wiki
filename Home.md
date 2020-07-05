# Básicos sobre JavaScript

Olá e bem-vindo ao meu resumo sobre os primeiros entendimentos sobre JavaScript, de forma breve irei resumir tudo que aprendi com meus estudos sobre a linguagem, Espero que gostem :)

# Organização

Antes de tudo vamos nos organizar, dentro desse texto irei abordar:

1. Introdução
    1.1. Eu
    1.2. Ponto de vista
2. Variáveis
    2.1 Introdução
    2.2 Primitivos
    2.3 Referência
3. Operadores Aritiméticos
    3.1 \+ Soma
    3.2 \- Subtração
    3.3 \* Multiplicação
    3.4 / Divisão
    3.5 % Resto
    3.6 ** Potencialização
    3.7 ++ Contagem positiva
    3.8 -- Contagem negativa
4. Operadores Atribuição
    4.1 = Atribuição
    4.2 += Atribuição de adição
    4.3 -= Atribuição de subtração
    4.4 *= Atribuição de multiplicação
    4.5 /= Atribuição de divisão
    4.6 %= Atribuição de resto
    4.7 **= Atribuição de exponencial
5. Operadores Comparação
    5.1 == Igual
    5.2 != Não igual
    5.3 === Estritamente igual
    5.4 !== Estritamente Diferente
    5.5 > Maior
    5.6 < menor
    5.7 >= Maior ou igual 
    5.8 <= Menor ou igual
6. Operadores Lógicos
    6.1 && AND
    6.2 || OR
    6.3 ! NOT
7. Operadores Bits
    7.1 & AND
    7.2 | OR
    7.3 ^ XOR
    7.4 ~ NOT
8. Condições
    8.1 If e Else
    8.2 Switch
9. Função
    9.1 Introdução
    9.2 Funcionamento
    9.3 Recursividade
    9.4 Funções geradoras
    9.5 Funções construtoras
    9.6 Funções fábricas
10. Repetição
    10.1 For
    10.2 While
    10.4 break, cotinue
11. Classe
    11.1 Introdução
    11.2 Estrutura
    11.3 Funções
12. Math
13. Array
14. Objetos
15. Condição
16. Date

## Introdução

### eu
Ok primeiro gostaria de dizer, sou um programador júnior e ainda estou em desenvolvimento, então meu olhar será de um iniciante e também por conta disso acredito que as pessoas do nível mais básico teram mais facilidade em relacionar comigo.

### Ponto de vista
Antes de irmos aos conhecimentos de prog, gostaria de falar sobre o ponto de vista DEV, não que de fato exista um ponto de vista que todos os progamadores compartilhem, porém, eu acho que é muito vantagioso ter sempre um propósito para fazer algo. Dito isto introduzo a vocês uma pergunta: **Porque Desenvolver?**

Desenvolver muitas vezes envolve observar um problema, analisar, criar um plano, construir uma solução e implementar em campo. Este ciclo se repete inumeras vezes até a morte do projeto. Mas afinal, **Porque investir meu tempo e esforço para fazer isso?**

Ganhar dinheiro? uma boa, mas não. Tornar-se importante para o mundo? Apenas o efeito colateral. Informatizar as operações? NÃO. A resposta para mim é **MELHORAR A VIDA DAS PESSOAS**, trazer liberdade para as mesmas focarem em outras atividades, eliminar dores, facilitar a evolução das pessoas.

Pois a tecnologia veio para facilitar a vida, não doutrinala. É de suma importancia ter um ponto de vista bem construido, então, antes de começar a ler o conteúdo te convido a descobrir o seu **PORQUE DESENVOLVER?**

## Variáveis 

### Introdução
Imagine a execução de alguma atividade, no mundo real: 
Pessoas, ferramentas, processos, decisões, ambiente, nomes etc...
Na programação é parecido, existe:
Thread, objetos, funções, condições, linguagens, variáveis etc...

Tendo esse ponto de vista vamos começar pelo nível mais básico da progração, que são as váriaveis.

Estas Variáveis são caixas de referencia aonde colocamos, identações, palavras, letras, listas, numeros etc...

Obs:**Não iremos nos apronfundar exatamente um por um, caso exista a importancia de se saber mais sobre o tipo de variável iremos explicar depois!**

Então essas caixas tem valores que podem ser do tipo primitivo ou por referencia, agora iremos explicar cada tipo.

### Primitivos
Variaveis de tipo primitivo são divididas em 6, sendo elas: 
* String Ex:"Palavras", "456", "b". Básicamente tudo em volta de "", '' e ``;
* Number Ex: 1000, 10.6. Números inteiros e não inteiros;
* Boolean Ex: false, true. Se o estado é sim ou não verdadeiro ou falso;
* Null Ex: Null. Quando algo é vazio sem nenhum valor atribuido, porém, com variável inicializada;
* Undefined Ex: Não criar nada. Quando algo não foi definido ainda, sem inicializar a variável;
* Symbol Ex: Symbol('meu simbolo'). Tranformar qualquer valor em unico, para facilitar referencia e poupar memória.

Os tipos primitivos quando são criados e referenciados por variáveis, são diretamente ligados sendo variável = valor.

Boolean não se resume apenas a true e false, pois existe alguns valores que além de seu própios significados ainda tem outro valor de "verdadeiro" ou "falso", exemplo:
    NaN - False
    0 - False
    "", '', `` - False
    null/ undefined - False
    resto - True
    
### Referência
Variaveis de tipo de referência são do tipo Object sendo elas:
* Objetos Ex: {nome:"Luiz", idade:19}. Formato de dado tendo valores própios, funções e muito mais;
* Funções Ex: () =>{console.log(´Ola!´)}. Como se fosse um passo a passo para realizar alguma coisa;
* Arrays Ex: [1,2,3], [1,"a",2]. Listas de variáveis primitivas ou de referência;
* Regex Ex: /Olá/. Serve para pesquisar de forma mais rápida dentro de strings;
* etc.

Esse tipo tem por sua vez uma ligação por "caminho", ou seja eu posso criar várias variaveis para o valor sendo variável = referência = valor. Isso implicaria que ao por exemplo tentar copiar uma variável do tipo referência, eu não copiaria o valor e sim a referência.
Ex:
~~~javascript
    var variavel1 = [1,2,3]
    var variavel2 = variavel1
    variavel1 = [1,2]
~~~
O resultado da variavel2 será [1,2], pois oque foi copiado não foi o valor [1,2,3] e sim a referência ao valor [1,2,3]. 

### Criando Variáveis

Agora que entendemos os tipos de variaves que podemos criar, vamo aprender como crialas.
Parar criar as nossas variáveis é muito simples, temos quatro escolhas:
* var Ex: var num = 2. É antiga e hoje em dia não é recomendada, seu contexto é de função;
* let Ex: let num = 2. É a recomendada hoje em dia, seu contexto é de escopo;
* const Ex: const num = 2. É para quando você quer que um valor seja fixo, seu contexto é de função;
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
    console.log(numero, numero2, numero3, numero4)
    
}
~~~
Não se preocupe de entender oque é função em sí ou oque significa o while, apenas foque nas chaves {}, aquele comando chamado console.log() serve para escrever no console do javascript os seguintes valores "se quiser ai no seu computado, dar um inspect ou ctrl+shft+I no chrome, ir na aba de console e digitar console.log("ola mundo")". o resulto será um erro, pois a variável numero4 não está criada no contexto da função log.

### Operadores Aritiméticos

Os aritiméticos são operadores para executar contas mátematicas. 

* \+ Adição. Ex: 2+4=6, "a" + "b". Serve para somar valores, números e strings, caso tente somar um inteiro com uma string, o resultado será string;
* \- Subtração. Ex: 2-4=-2. Serve para subtrair valores, apenas números;
* \* Multiplicação. Ex: 2*4=8. Serve para multiplicar valores, apenas para números;
* / Divisão. Ex: 2/4=2. Serve para dividir valores, apenas para números;
* % Rsto. Ex: 2%4=0. Serve para resto da divisão entre valores, apenas para números;
* ** Elevação. Ex: 2**4=16. Serve para potencializar valores, apenas para números;
* ++ Mais um. Ex: 1++ = 2. Serve para contar de um em um, apenas para números;
* -- Menos um. Ex: 1-- = 0. Serve para de menos um em menos, apenas para números.

Se pode "somar" string através da concatenação, caso tente usar os operadores aritiméticos errado você tera como retorno NaN, ou seja Not a Number.
Também há a possibilidade de concatenar Arrays ou listas, porém, o resultado sera em texto ou String.

**OBS: Caso você tente somar dois dicionarios não tera o resultado que você espera. hahaha**

### Operadores de atribuição
Estes operadores existem para atribuir valores a variáveis e facilitar e encurtar os códigos, 

*  = Igual. Ex: variavel1 = 10. Serve para tranferir algum valor para alguma variável;
*  += Mais igual. Ex: var1 += 5. Serve para somar algum valor já existente por outro valor;
*  -= Menos igual. Ex: var1 -= 5. Serve para subrtair algum valor já existente por outro valor;
*  *= Vezes igual. Ex: var *= 5. Serve para multiplicar algum valor já existente por outro valor;
*  /= Dividido igual. Ex: var /= 5. Serve para dividir algum valor já existente por outro valor;
*  %= Resto igual. Ex: var %= 5. Serve para pegar o resto da divisão de um valor já existente por outro valor;
*  **= Elevado igual. Ex: var **= 5. Serve para elevar um valor já existente por outro valor.

Eles são bem simples, e economizam linhas de código no final do dia.
Existe um ponto relevante sobre essas atribuições que elas podem vir antes ou depois do igual, oque poderia mudar o resultado da atribuição, ou seja, você quer atribuir o valor antes ou depois de executar a operação. 
Ex: 
~~~~javascript
    var var1 = 10
    var var2 = 2
    var2 += 10  //resultado> var1 = 10, var2 = 12
    var2 = 2
    var2 =+10 // resultado> var1 = 10, var2 = 10
~~~~
 **OBS: Também funciona para o ++ e --**
Também existem os de atribuição bit-a-bit porém eles não seram abordados aqui, porque, eu não conheço eles! kkk

### Operadores de comparação
Estes Operadores servem para verificar valores, o resultado desta comparação sera true ou false.

*  == Igual. Ex: var == 10. Esta verificando se var é igual a 10 ou "10";
*  != Diferente. Ex: var1 != 10. Esta verificando se var1 é diferente de 10 ou "10";
*  === Exatamente igual. Ex: var1 === 10.  Esta verificando se var é igual a 10;
*  !== Exatamente diferente. Ex: var !== 5.  Esta verificando se var é diferente a 5;
*  \> Maior. Ex: var > 5.  Esta verificando se var é maior a 5;
*  < Menor. Ex: var < 5. Esta verificando se var é menor a 5;
*  \>=  Maior igual. Ex: var >= 5. Esta verificando se var é maior ou igual a 5;
*  <= Menos igual. Ex: var <= 5. Esta verificando se var é menor ou igual a 5;


Eles são utilizados muitas vezes como fator de decisão de um laço de repetição, ou para se tomar uma ação. Aprenderemos depois sobre isso nos laçõs de repetição e condições

### Operadores Lógicos
Estes operadores são utilizados para auxiliar os comparadores

*  && AND. Ex: True && False = False. Este operador verifica se os dois valores são ¨verdadeiros¨ ;
*  || OR. Ex: True || False = True. Este operador verificar se um dos dois valores são ¨verdadeiros¨  ;
*  ! NOT. Ex: !True = False.  Ele Inverte o valor.

Eles trazem mais precisão as condicionais, pois permitem invertelas e emparelha-las.

### Operadores Bits
Servem para comparar os bits. Bits para quem não sabe é o valor mais básico do computador, muitas vezes nós no mundo da programação recebemos os bits de um medidor, e temos que utilizar alguns operadores e conversões para podermos mecher com eles.

*  & AND. Ex: 1001 & 1010 = 1000. Ele só aceitara o 1 quando for 1 nos dois valores
*  | OR. Ex: 1001 & 1010 = 1011. Ele aceitara o 1 quando qualquer um dos valores tiver 1 
*  ^ XOR. Ex: 1001 & 1010 = 0010. Ele só aceitara o 1 estiver presente apenas 1 um dos valores.
*  ~ NOT. Ex: ~1001 = 0110. Ele invertera o valor binário.

Estes operadores servem muitas vezes para comparar respostas binárias vindo de sensores, ele meche com a lógica de 0 ou 1.

### Condições
Na programação as vezes nos deparamos com momentos aonde teremos dois ou mais tipos de soluções, no meio do caminho, e usamos dessas ferramentas de condições para poder executar de forma diferenciada cada uma dessas ocorrencias. Os tipos serão abordados agora

#### If e Else
If é uma palavra reserva para fazer condições no código, o else é um complemento, ela serve para falar, caso não seja a ocorrencia do seu if então...
Também podemos fazer uma cascata de if, esta casta pode ter relação ou não depende de como utilizarmos a palavra else.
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

Por exemplo as duas frases que irão aparecer no log são a "X é igual a 2" e "X é equivalente a 3", porque, este if está fora do encadiamento de else.

#### Switch 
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

### Funções
Funções são escopos aonde se alojam linhas de códigos que podem ser chamadas pelos nomes, assim facilitando e reduzindo a repetição de código.
##### Introdução
A função é como uma chave para abrir uma determinada porta. Mas como assim, adimito fica um pouco confuso, porém, imagina você esta em um quarto trancado e deseja sair. Você tem um problema, e a função é a chave para sair do quarto, ou seja, a função é um objeto contendo passo a passo de como executar uma ação para resolver um determinado problema.

Um exemplo de função seria:

~~~~ javascript
function func(variavel1, ...variavel2){
    Escopo com os passo a passo
}
~~~~
**OBS: Lembrando sobre escopo dentro do {}**

#### Funcionamento

Uma função só funciona assim que ser criada/instanciada e chamada, este processo pode ser feito de diversas formas, e vamos abordalas a seguir.

##### Criar
Para criarmos uma função devemos antes escrever a palavra reservada function. Está palavra irá aletar o javascript que vamos criar uma função.

~~~javascript
function func(){
    
}
// OU
let func = function (){
    
}
~~~
Essas duas formas irão criar a função, a diferença é sobre o escopo, a primeira função sempre tera o escopo global.

Também existe uma forma abreviada para se criar e executar funções pequenas, as chamadas arrow function e elas são usadas como funções de uma linha só. Quando há somente um input na função não são nescessarios os parenteses e se pode escrever sem o return. 

~~~javascript
let elevarA2 = (var) => {return var**2}
// ou 
let elevarA2 = var => var**2
~~~

Fiquei atento também na hora de construir funções, sobre os parâmetros, as variáveis que entram dentro da função dentro do parênteses, neles voce pode instanciar variáveis default e até mesmo usar um spread operator, que nada mais é que uma váriavel que receberá vários valores.
~~~~javascript
// valor default
function func(a, b, c=10){
    return a+b+c
}
func(10,10) = 30
// spread operator sempre o último
function func(a, b ...c){
    return c
}
func(1,2,3,4,5,6) = [3,4,5,6]
~~~~

Em alguns casos extremos nós utilizamos um metodo chamado .bind() aonde ele insere uma váriavel dentro de uma func

~~~javascript
function func(){
    return a
}
let a = 2
func.bind(a)
func() = 2
~~~

Existe uma função chamada IIFE Imediatly invoked function expression, ela permite você a isolar um escopo através de uma função que se auto chama automáticamente. Caso queira exportar alguma variável apenas instancia-la de forma global 

~~~javascript
(function(){
    vargolbal = 20
})();
~~~

##### Recursividade
Recursividade é quando uma função chama a sí própia para gera um looping, elas são pirigosas, pois, você pode se botar em um looping infinito.

~~~javascript
function contador(num){
    if(num < 200)
        return contador(num+10)
    return num
}
~~~

#### Funções geradoras

Existe também funções geradoras, nelas se pode fazer se fazer execuções em passos.

~~~javascript
function* idfunc(){
    var index = 0;
    while(true)
        yield index++;
}

var gen = idfuncr();

console.log(gen.next().value); // 0
console.log(gen.next().value); // 1
console.log(gen.next().value); // 2
console.log(gen.next().value); // 3
~~~

#### Funções construtoras
Este tipo de função nescessita da palavra new antes, se não irá se referenciar a window, um objeto global do js.

~~~javascript
function Pessoa(nome){
    this.nome = nome
}
const pessoa = new Pessoa("cleber")
 pessoa.__proto__.falar = function (){console.log(`Prazer! ${this.nome}`)}
~~~

#### Funções fábricas
Este tipo de função não nescessita escrever new antes da função pois ela já volta um objeto.

~~~javascript
function Pessoa(nome){
    return {nome: nome, 
        falar: function(){
            return "oi" + this.nome
        }
    }
}
const pessoa = Pessoa("cleber")
~~~

### Repetição
Na programação existe um meio de fazer loopings sem ser por funções recursivas e agora iremso abordalas

#### For
Este laço de reptição que ocorrera até que a condição seja falsa e ele funciona por base a: Inicio, condição, e incremento

~~~
for(x=0; x>10; x++){
    console.log(x)
}
//resp = 0 1 2 3 4 5 6 7 8 9 10
~~~

Existe também dois tipos distintos de for, o for... of e o for ...in. a diferença entre os dois é que o "of" usa o valor e o "in" usa a chave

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

**OBS: for pode ser usado em array, dicionario, map etc...**

#### while
Este laço de iteração é normalmente usado, quando não sabemos quantos passos precisaremos para chegar ao ponto de parar.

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

Existe também uma forma de executar algo antes de entrar no ciclo com while
~~~javascript
flag = true
do{
    flag = false
    console.log("oi")
}while (flag)
// resp = oi executará uma vez o do e depois só resecutara caso o while seja verdade
~~~

#### Break e Continue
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

### Classes
Classes são formatos de dados criados afim de facilitar a programação, através da criaçao de objeto. Dentro do javascript não existe classe de verdade, essas classes são apenas abstrações.

##### Introdução
As classes são como moldes, para criarmos multiplos objetos com o formato que desejamos. Abordamos algumas funções que podem criar  objetos para nós funções construtoras e fábricas. Agora iremos mergulhar numa nova forma de criar um objeto, e iremos detalhar sobre oque são objetos!
