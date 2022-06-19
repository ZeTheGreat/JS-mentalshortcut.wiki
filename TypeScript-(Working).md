# Organização

Antes de tudo vamos nos organizar, dentro desse texto irei abordar:

- 1. [Introdução e Foco](#1-Introdução-e-Foco)
  - 1.1 [Princípios do TypeScript](#11-Princípios-do-TypeScript)
  - 1.2 [Curiosidades Sobre TypeScript](#12-Curiosidades-Sobre-TypeScript)
- 2. [Type Annotations Conceitos](#1-Type-Annotations-Conceitos)
  - 2.1 [Exemplos de Tipos](#21-Exemplos-de-Tipos)
    - 2.1.1 [Arrays e Tuplas](#211-Arrays-e-Tuplas)
    - 2.1.2 [Objetos](#212-Objetos)
    - 2.1.3 [Funções](#213-Funções)
    - 2.1.4 [Funções Construtoras](#214-Funções-construtoras)
    - 2.1.5 [Void e Undefined](#215-Void-e-Undefined)
    - 2.1.6 [Never](#216-Never)
    - 2.1.7 [Enum](#217-Enum)
    - 2.1.8 [Unknown](#218-Unknown)
    - 2.1.9 [Literal](#219-Literal)
    - 2.1.10 [Alias](#2110-Alias)
    - 2.1.11 [This](#2111-This)
  - 2.2 [Criando Tipos Separados do Código](#22-Criando-Tipos-Separados-do-Código)
    - 2.2.1 [Qualquer valor primitivo](#221-Qualquer-Valor-Primitivo)
    - 2.2.2 [Objeto](#222-Objeto)
    - 2.2.3 [Array](#223-Array)
    - 2.2.4 [Função](#224-Função)
  - 2.3 [União e Intersecção](#23-União-e-Intersecção)
    - 2.3.1 [União](#231-União)
    - 2.3.2 [Intersecção](#232-Intersecção)
  - 2.4 [Type Assertions](#24-Type-Assertions)
  - 2.5 [Type Predicate](#25-Type-Predicate)
  - 2.6 [Utilizando Classes no TypeScript](#26-Utilizando-Classes-no-TypeScript)
    - 2.6.1 [Modificadores de Acesso e Abstração](#261-Modificadores-de-Acesso-e-Abstração)
    - 2.6.2 [Get e Set com Encapsulamento](#262-Get-e-Set-com-Encapsulamento)
    - 2.6.3 [Herança e Super](#263-Herança-e-Super)
    - 2.6.4 [Metodos e Propriedades Estáticas Com Polimorfismo](#264-Metodos-e-Propriedades-Estáticas-Com-Polimorfismo)
    - 2.6.5 [Constructor Privado com Singleton e Factory Method](#265-Constructor-privado-com-Singleton-e-Factory-Method)
    - 2.6.6 [Classe Abastratas com Dependência e Associação](#266-Classe-Abastratas-com-Dependência-e-Associação)
    - 2.6.7 [Interface](#267-Interface)
    - 2.6.8 [Usando Type Mais Classes](#268-Usando-type-mais-classes)
  - 2.7 [Mas Para Oque Serve?](#27-Mas-Para-Oque-Serve?)
- 3. [Type Annotations Ferramentas](#3-Type-Annotations-Ferramentas)
  - 3.1 [Type Guard](#31-Type-Guard)
    - 3.1.1 [Validação Utilizando Typeof](#311-Validação-utilizando-typeof)
      - 3.1.1.1 [JS Typeof](#3111-JS-typeof)
      - 3.1.1.2 [TS Typeof](#3112-TS-Typeof)
    - 3.1.2 [Validação Keyof](#312-Validação-keyof)
    - 3.1.3 [Validação Por Propriedade](#313-Validação-por-propriedade)
    - 3.1.4 [Validação Instanceof](#314-Validação-Instanceof)
    - 3.1.5 [Overload](#315-Overload)
  - 3.2 [Manutenção de Tipos](#32-Manutenção-de-tipos)
    - 3.2.1 [Reutilização de Tipos](#321-Reutilização-de-tipos)
    - 3.2.2 [Criar em Arquivos Separados](#322-Criar-em-arquivos-separados)
- 4. [Usando Tipos Genéricos](#4-Usando-Tipos-Genéricos)
  - 4.1 [Type](#41-Type)
  - 4.2 [Interface](#42-Interface)
  - 4.3 [Restrições](#43-Restrições)
  - 4.4 [Tipos Genéricos do TS](#44-Tipos-Genéricos-do-TS)
    - 4.4.1 [Record](#441-Record)
    - 4.4.2 [Required](#442-Required)
    - 4.4.3 [Partial](#443-Partial)
    - 4.4.4 [Readonly](#444-Readonly)
    - 4.4.5 [Pick](#445-Pick)
    - 4.4.6 [Extract](#446-Extract)
    - 4.4.7 [Exclude](#447-Exclude)
    - 4.4.8 [Misturando](#448-Misturando)
- 5. [Decorator](#5-Decorator)
  - 5.1 [Decorator no TS](#51-DecDecorator-no-TSorator)
  - 5.2 [Função Fábrica de Decorator](#52-Função-Fábrica-de-Decorator)
  - 5.3 [Decorator de Metodo](#53-Decorator-de-Metodo)
  - 5.4 [Decorator de Parametro](#54-Decorator-de-Parametro)
  - 5.5 [Decorator de Property](#55-Decorator-de-Property)
  - 5.6 [Todos com Exemplos](#56-Todos-com-Exemplos)
- 6. [NameSpace](#6-NameSpace)
- 7. [Conclusão e Referência](#7-Conclusão-e-referência)


- 2.2 [xxxxx](#12-xxxxx)
<br></br>
<br></br>
<br></br>

# 1. Introdução e Foco

Olá E bem-vindo a minha apostila, apenas para esclarecer, ela não tem o intuito de ser um caminho de aprendizado e sim um caminho para relembrar os principais princípios do tópico (no caso TS)

Então aqui eu vou colocar tudo que eu achei de mais importante e que me fizeram entender de uma vez por todas o tópico TS, e deixarei o mais sucinto possível, para que no futuro eu e qualquer um possa utilizar esse material para consultas rápidas!

## 1.1 Princípios do TypeScript 

O TypeScript é um `superset` da linguagem de programação chamada JavaScript, ou seja, ela é feita em JS, porém, coberta com mais funcionalidades que vão além do JS.

Para entender melhor é só imaginar o JS normal, porém, com alguns comando a mais que só vão ficar no código na maioria das vezes na máquina do desenvolvedor, pois elas só serão utilizadas para garantir a tipagem e organização do código.

É importante falar que no final das contas, o seu código TS vai terminar sendo convertido em JS na maioria das vezes.

Isso pode causar uma certa confusão, porque você vai ter que compilar o seu código antes de ver o mesmo funcionando.

Uma coisa que é legal falar é que enquanto você programa em TS constantemente terá um código TS rodando e verificando se você está utilizando todas as normas corretas, para garantir o funcionamento, tanto do código quanto das diferenças.

Mas oque que o TS vai além do JS?
Bom é isso que vamos abordar aqui em diante! :)

Apenas um lembrete! Caso você não saiba JS a fundo, eu recomendo que você estude o mesmo e que leia minha apostila de JS, para poder absorver TS por completo!

## 1.2 Curiosidades Sobre TypeScript

Antes de irmos para as _features_ do TS eu gostaria de te falar algumas coisas que é muito bacana você saber sobre o mesmo ;)

- Contexto: O TS vai por default criar dois contextos dentro dos suas compilações, _script_ e _module_
  - _Script_ vai ser aonde todo os seus códigos serão jogados juntos quando compilados normalmente
  - _Module_ vai ser aonde seu código que tem `export default` vai ser jogado para encpsular do escopo global
- _Structural Type System_ é o formato de tipagem do TS, isso quer dizer que toda vez que o mesmo fizer alguma comparação de tipo, ele vai apenas comparar o formato e não o nome do tipo
- _Declaration Files_ São files que podem fazer integração de libs em JS para seus arquivos TS, então caso queira as vantagens do TS em uma lib JS que tenha _declaration files_ você pode instala-la utilizando `npm i @types/nameOfLib`

Como dito antes vamos adentrar ao mundo dessa `superset` chamada TypeScript

Agora que temos uma noção básica do TypeScript vamos separar e entender quais são suas funções que vão além do JS

# 2. Type Annotations Conceitos

Uma das features mais importantes do TS é o `type annotations`, porque ele permite a nós programadores, restringir quais serão os tipos de variáveis inseridas em determinado local e o famoso _auto-complete_.

Dentro do mundo das anotações de tipos você pode específicar desde criações de variáveis primitivas, quanto de referências complexas com irearquia, então vamos aborda-las separadas agora para trazer da forma mais fácil possível:

## 2.1 Exemplos de Tipos

O tipo primitivo são em quase todas as vezes inferidos automáticamente pelo TS, porém, vamos aos exemplos 

```typescript
// Primitivos
const nome: string = 'José'; //  "", '', ``
const idade: number = 10; // 2.4, -10.2, 0xf00d
const eAdulto: boolean = true; // Apenas true ou false
const simbolo: symbol = Symbol('exemplo');
const bigInt : bigint = 10n;
const vazio : null = null;
```

### 2.1.1 Arrays e Tuplas

_Arrays_ todo mundo aqui já deve conhecer, mas repassando as tuplas, elas são básicamente um array pré-definido, tanto o tipo de valores, valores quanto sua quantidade.
No TS acaba que as tuplas são bem mais mutávies (chegando até a condição de um array normal), mas alguns ainda devs as chamam de tuplas.

Apenas um adendo, claro que vocês já sabem, porém, essas variáveis acabam sendo por referência.

```typescript
  //  Array<T> - T[]  -> T = Type 
const listaDeNumeros: Array<number> = [1,2,3]; 
const listaDeNumeros2: number[] = [1,2,3]; // Igual ao de cima
const listaDeStrings: Array<string> = ['a','b']; 
const listaDeStrings2: string[] = ['a','b']; // Igual ao de cima
  // Tuplas
const tuplaConvencional: readonly[number, number] = [1,2] // tupla convencional
const tuplaDeNumero: [number] = [1] // Tupla alterada
const tuplaDeNumeros: [number, ...number[]] = [1,2,3,4,5] // tupla / Array
const dadosDoCliente: [string, number, ?number] = ['josé', 1900] // pode não ter
```

### 2.1.2 Objetos

Objetos básicamente podem ser estritamente criados, ou seja, quantidade e tipos de valores pré definidos pela instaniação ou podemos utilizar modelos mais abrangentes.

Existe algumas desvantagens em utilizar modelos mais abrangendetes que é a perda do propósito do TS e a perda do auto-complete, então tente evitar ao máximo isso!

```typescript
  //  Objeto
const pessoa : {
  readonly nome:string; // requisito ter a propriedade nome, que é string e const
  idade:number; // requisito ter a propriedade idade e ser number
  adulto?: boolean; // falo que pode ou não ter uma propriedade boolean 
  [key: string]: unknown; //  Permitindo quaisquer outras chaves com qualquer val
  } = {
  'José',
  22,
}
```

Essa propriedade `readonly` basicamente torna a variáv `const`, quando não podemos simplismente escrever `const` no local.

### 2.1.3 Funções

Como para outras variáveis podemos criar tipos para funções sendo o valor entre as chaves e os dois pontos o tipo de valor de retorno!

```typescript
  //  Funções 
  // Os parâmetros são unico que precisariam de inferência 
  // nesses exemplos                     
function soma(x:number, y:number): number{
  return x + y;
}
function printDoisNumeros(x:number, y:number): void{
  console.log(x,y)
}
```

Podemos também ter funções em `arrow functions`
```typescript
const soma = (x:number, y:number): number => {
  return x+y
}

```

Existe também uma adaptação técnica feita no TS que nos permite dar tipo até memo no this que a função tem que ter

```typescript
function functest(this: Date, arg1: string): void {
  console.log(this);
  console.log(arg1);
}

// da erro
functest('José');
// não da erro 
functest.call(new Date(), 'José');

```

### 2.1.4 Funções Construtoras

Muito parecido com funções as funções construtoras ou classes também poder ser tipadas apenas colocandoa palvra `new` antes de uma função

```typescript

class Animal {
  constructor(public name: string) {}
}

// Aqui temos um decorator, não se apegue muito nesse ponto, apenas entenda que para fazer
// Um tipo de classe ou função construtora nós utilizamos uma função + new
function decorator<T extends new (...args: any[]) => any>(target:T): T {
  return class extends target {}
}


```

### 2.1.5 Void e Undefined

Esses tipos tentam validar valores inexistentes, a gente na programação quase nunca vai usar o `undefined` como tipo na anotação, porém quando utilizamos o já sitado antes `?`, podemos acabar tendo ele como tipo valido

```typescript
const exemplo: { nome?: string } = {};
exemplo.nome // pode ser tanto string quanto undefined

```

Já fazendo a coneção, o `void` é a representação do `undefined`, porém, a diferença é que o `void` não limita o return a ser `undefined`, ele apenas faz com que o TS o ignore. Mas na teória, você só deveria usa-lo quando retorna nada :)

```typescript
// não vai dar erro
const f1: () => void = () => {
  return true;
};
//  vai dar erro
const f1: () => undefined = () => {
  return true;
};

```

Esses valores vazios normalmente podem criar esses momentos no TS aonde a variável pode ter dois tipos de valores, então é sempre importante que nós coloquemos depois de instnciar essa variáveis algum tipo de quebra lógica eg: `if`, para poder explicitar para o TS oque queremos fazer com cada tipo de variável dentro da mesma. A gente chama essa quebra lógica de estreitamento


### 2.1.6 Never

Esse tipo de notação básicamente quer dizer que ela não retornará nada! Você pode agora me perguntar, mas isso não poderia ser `void`, ou `undefined`?

Pera ai! Não é que ela não volta nada... É que quando o código cai em um local que o return é `never` quer dizer que o código irá quebrar alí e não haverá nada além daquilo para processar depois dessa estrutura de código

Acho difícil, mas irei comentar... Também pode ser caso seu código entre em um looping infinito!

Mas o uso é bem similar ao `void`

```typescript
function sendErro(): never{
  throw new Erro('Erro')
}
```

### 2.1.7 Enum

Enum é uma estrutura de dados não ordenada que limita uma variável a esta estrutura. Quando ela é passada para o JS ela vira um objeto, Eg:
```typescript
enum Cores {
  Vermelho = 1,
  Azul
}

// Tranlation
// Cores = {
// Vermelho: 1,
// Azul: 2
// }
//
```

Você pode tanto especificar o id quanto colocar o primeiro número que o TS vai continuar a contagem assim em diante, então por exemplo nada te inpede de criar

```typescript
enum Cores {
  Vermelho = 100000,
  Azul = 2
}
// Disclamer, ele funciona para os dois lados
Cores['Azul'] // 2
Cores[2] // 'Azul'

```

O grande problema de enum é que eles não são seguros, pois o TS não consegue identificar se seu input é correto ou não, por isso algumas pessoas opção por utilizar outras ferramentas, (`intersection type` e `union type`) que são mais seguras.

```typescript
enum Cores {
  Vermelho = 100000,
  Azul = 2
}

Cores['309423094820938423'] // não vai dar erro

```

### 2.1.8 Unknown

Unkown é muito parecido com `any`, porém, ele é um pouco mais seguro, pois o `any` não nescessita nenhum tipo de checagem, já o `unknown` não

```typescript

let exemplo: unknown;
let exemplo2: any;

exemplo = 100;
exemplo2 = 2;
exemplo = 'oi';
exemplo2 = 'oi2';
exemplo = 100;
exemplo2 = 2;

console.log(exemplo + 20); // erro
console.log(exemplo2 + 20); // sem erro

```

Isso básicamente acontece pela validação que eu disse antes, para sairmos desse erro teriamos que fazer o estreitamento que eu falei antes

```typescript
let exemplo: unknown;
let exemplo2: any;

exemplo = 100;
exemplo2 = 2;
exemplo = 'oi';
exemplo2 = 'oi2';
exemplo = 100;
exemplo2 = 2;

if (typeof exemplo === 'string') console.log(exemplo + 20) // sem erro 


```

### 2.1.9 Literal 

Tipos literais são tipos que literalmente são os valores que você os da. Elas funcionam para diversos valores, como vamos ver no exemplo: 

```typescript
const dizerOla (): void {
  console.log('oi');
}

let exemplo: 100 = 100
let exemplo1: 'ola' = 'ola'
let exemplo2: true = true
let exemplo3: dizerOla = dizerOla

exemplo = 101; // erro
exemplo1 = '101'; // erro
exemplo2 = false; // erro
exemplo3 = []; // erro
```


### 2.1.10 Alias

Com o `alias`, nós podemos criar nossos própios _types_ da forma que desejamos, isso ajuda principalmente na organização e na não repetição de anotações de tipo, porém, você deve se perguntar... como eu faço isso? Só olhar aki :)

```typescript
type PessoaNormal = {
  name: string;
  salario: number;
  idade?: number;
};

const pessoa: PessoaNormal = { name: 'José', salario: 5400, idade: 22 };

const pessoa1: PessoaNormal = { name: 'José', salario: 5400 };

type funcSoma = (x: number, y: number) => number;

const soma: funcSoma = (x, y) => {
  return x + y;
};

const soma2: funcSoma = function (x, y) {
  return x + y;
};

function doSoma(somaFn: funcSoma, x: number, y: number): number {
  return somaFn(x, y);
}


```

Eu prefiro 1000 vezes utilizar dessa forma... Mas vai do seu gosto! Unica coisa que eu nunca achei é utilizar um `alias` em uma _function_ normal "sem passar para uma variável"


### 2.1.11 This

Nós podemos especificar também o `this` e isso pode te ajudar muito a fazer funções subsequentes. Uma coisa importante é saber que a utilização desse tipo pode ser um tanto quanto dificil, pois ela só pode ser utilizada dentro de escopos que tenham o objeto bem definido (Ex: classes, funções construtoras)

```typescript
  class BuildAdder {
    count = 0
     constructor(init:number){
      this.count = init 
     }
    add(): this {
        this.count++
        return this
    }
  }
  const x = new BuildAdder(0)

  console.log(x.add().add().count) // 2


```

## 2.2 Criando Tipos Separados do Código

Nós podemos criar nossos tipos separados das funções e aqui vai alguns exemplos para consultas futuras ;D

### 2.2.1 Qualquer Valor Primitivo

Troxe aqui alguns exemplos, mas para qualquer valor primitivo assim que funcionará

```typescript
  type justNumber = number
  type justString = string
  type justBoolean = boolean
  type justJose = "José"

```

### 2.2.2 Objeto
Nos objetos podemos utilizar o `type` ou também podemos usar o `interface` para fazermos esse controle de tipos

```typescript
type Pessoa = {name: string, idade:number, falar:() => void}

interface Pessoa {
  name: string
  idade: number
  falar(): void
}


```

### 2.2.3 Array
Podemos especificar o tipo de valores dentro de um `array` utilizando `<>` como mostrados em exemplos passados

```typescript
type pessoaAux = {name: string, idade:number}

type listaPessoas = Array<pessoaAux>
type listaAny = Array<any>
```

### 2.2.4 Função
Uma coisa que vale a pena falar nas funções é que mesmo que o tipo seja criado parecendo uma `arrow function` ele podera ser utilizado para funções normais também

```typescript
  type inputFunc = (props: {
    name: string
  }) => JSX.Element
```

## 2.3 União e Intersecção 

Nós podemos também dentro dessa área de anotações de tipos criar uniões e intersecções de tipos para validar variáveis

### 2.3.1 União

Nós podemos facilmente falar que uma variável pode ser de dois ou mais tipos, por exemplo a mesma variável ser `number` ou `string`, porém, lembra que eu falei que quando temos duas possibilidades devemos fazer estreitamentos? 

```typescript
// Apenas para dar exemplo, nunca faça 1 função com duas funções dentro dela
function addOrConcat(a: number | string, b: number | string): number | string {
  if (typeof a === 'number' && typeof b === 'number') return a + b;
  // Sempre prefira utilizar template, porém, agora estou utilizando
  // para o TS não dar erro achando que o if n serve de nada
  return `${a}${b}`;
}
```

Lembra que eu falei que a união poderia entrar no lugar do `enum` de uma forma mais segura? então aqui vai o exemplo para você entender melhor

```typescript
type cores = 'vermelho' | 'azul';
type sexo = 'F' | 'M' | 'I';
type coresIndisponíveis = 'preto' | 'branco';
// Sim! podemos fazer união de uniões!
type todasCores = cores | coresIndisponíveis;

type Pessoa = {
  name: string;
  sex: sexo;
  corUniforme: cores;
  corPredileta: todasCores;
};

```

Dessa forma você garante que a variável criada só vai poder ser igual ao valores literais que você pré-definir!

Apenas uma dica sobre a união entre tipos que as vezes pode bagunçar sua cabeça! 

```typescript
type requireName = { name: string };
type requireSrName = { srName: string };
type requireAge = { age: number };

type Pessoa = requireName | requireSrName | requireAge;

// Não da erro
const pessoa: Pessoa = {
  name: 'José',
};


```

Mas porque não da erro? eu estou juntando os requerimentos... Sim você está juntando eles com `união` ou mais conhecido como operador `OR`, ou seja apartir do momento que um deles estiver sendo completado, não irá pedir os outros!

Isso é meio estranho porque na notação que ficará na função parecera que eles são nescessários, porém, isso não será aplicado na criação do objeto em sí... Então tome muito cuidado com isso.

Caso queira ver uma solução para esse problema só continuar a sua leitura xD

### 2.3.2 Intersecção

A `intersecção` diferente da união é pouco utilizada, isso se deve ao fato de se ter diversos caminhos para fazer a mesma coisa e isso acaba deixando a mesma um tanto de canto nas sintax escolhidas pelos dev's

Lembra que eu falei que iria te explicar como resolver o problema anterior? Segura então!

```typescript
type requireName = { name: string };
type requireSrName = { srName: string };
type requireAge = { age: number };

type Pessoa = requireName & requireSrName & requireAge;

// Da erro
const pessoa: Pessoa = {
  name: 'José',
};


```

Pelo fato de isso ser uma `intersecção` obrigado o objeto a ter todos as propriedades juntas!

Você pode achar que isso então é um operador `AND`, básicamente sim! Só tome cuidado porque nem sempre você consegue imaginar todos os casos que isso é verdade... quer um exemplo? Pra já!

```typescript
type colorSummer = 'blue' | 'red';
type colorSpring = 'blue' | 'yellow';
type colorFall = 'blue' | 'brown';
type colorWinter = 'blue' | 'white';
// Esse type só podera ser 'blue', pois é a unica intercecção de todos
type colorFullYear = colorSummer & colorSpring & colorFall & colorWinter;
```

## 2.4 Type Assertions

Lembra quenado eu falei que quando temos duas possibilidades temos que fazer o estreitamento no código para que o TS possa garantir o tipo da variável? Então esse `type assetion` é uma forma que você pode utilizar quando tiver **CERTEZA** que sempre vai voltar o mesmo resultado


```typescript
// Type assetion
const body = document.querySelector('body') as HTMLBodyElement;
body.style.background = 'red';

// Apenas para comparação ->
// Conditional
const body1 = document.querySelector('body');
if (body1) body1.style.background = 'red';
// non-null assetion (Não recomendado)
const body2 = document.querySelector('body')!;
body2.style.background = 'red';


```

Se você percebeu a _key word_ `as` pode inferir na mão o tipo que a variável ou valor vai ser... isso abre para nós algumas possibilidades, como por exemplo:

```typescript
//Deixar uma propriedade constante dentro de um objeto
const pessoaLuiz = {
  name: 'Luiz' as const,
};
// Erro
pessoaLuiz.name = 'José';

```

## 2.5 Type Predicate

Nós podemos fazer funções que fação _type assertion_ também dessa forma:

```typescript
function isNumber (value: unknow): valus is number {
  return typeof value === 'number'
}

```

Se não utilizarmos esse `value is number` o código não irá entender que fizermos uma _type assetion_ fora do escopo. Outra coisa que podemos falar é que essa forma só funciona para retuns com valor de `true` ou `false`

## 2.6 Utilizando Classes no TypeScript

No JS nós não temos uma classe de verdade, nem no TS, porém, ela é **identica** a uma classe normal

Bom eu não vou adentrar muito nos conceitos de POO (programação orientada a objeto), se você quiser pode pesquisar ou ir em outras apostilas minhas que tem mais sobre isso e coisas bem parecidas.

Só para garantir um intendimento minimo, eu irei passar de forma breve sobre os quatros paradgimas de POO

- Abstração -> Esse diz que devemos pegar coisas complexas como pessoa e abstrair para coisas simples, por exemplo, uma pessoa tem amigos, orgão, contas, bems etc... Porém, oque é importante no nosso projeto? Abstraia até o máximo possível.
- Encapsulamento -> Já esse diz que devemos mostrar apenas oque é nescessário, por exemplo, um celular, ele te da uma interface para o utilizar. Então proteja as variáveis por escopos e apenas deixe para fora oque for nescessário para o uso.
- Herança -> Esse é literal, utilize de escalas pequenas de 2 a 3 gerações para abstrair o código, por exemplo, uma classe animal, que extende para uma classe gato e outra cachorro. Herança mata código duplicado e facilita manunteção
- Polimorfismo -> Finalmente a mais difícil de se entender, resumindo é você fazer o seu código ser adapitável, por exemplo, criar uma função que recebe um objeto do tipo `Pessoa` e dentro dele executar um metodo de `Pessoa`. Isso faz que o molde da sua ação continue o mesmo, e caso você nescessite mudar alguma funcionalidade baste trocar o ator (objeto da classe).

Ok, chega de enrrolação e bora para o código!

Vou começar explicando um pouco sobre a sintaxes que o TS nos disponibiliza e para não deixar os pilares do POO tão abertos vou trazendo alguns exemplos simples para vocês poderem aprende com mais facilidade

Como existe muitas sintaxes diferentes quando acabar os pilares de POO vou trazendo algumas dicas, ou, formas utilizadas dentro de POO para não perder o flow :)

#### 2.6.1 Modificadores de Acesso e Abstração

Vou explicar a abstração trazendo junto algumas sintaxes "longas" novas para que você já possa ir se abtuando ao código TS para classes

```typescript
// Aqui estamos criando uma classe que uma vez instanciada nào alterará os valores por conta do readonly
export class Empresa {
  public readonly nome: string; // public não necessário
  protected readonly cnpj: string;
  // O interessante fica que podemos criar anotações de tipos sobre classes nossas
  private readonly colaboradores: Colaborador[] = [];

  constructor(nome: string, cnpj: string) {
    this.nome = nome;
    this.cnpj = cnpj;
  }

  adicionaColaborador(colaborador: Colaborador): void {
    this.colaboradores.push(colaborador);
  }

  mostrarColaboradores(): void {
    for (const colaborador of this.colaboradores) {
      console.log(colaborador);
    }
  }
}

export class Colaborador {
  constructor(
    public readonly nome: string,
    public readonly cargo: string,
  ) {}
}

const empresa = new Empresa('ZéCompany', '55.555.555/5555-55');

// Só lembrando como TS verifica apenas o formato dos tipos ele aceitaria esse valor
const colaborador1 = {nome: 'josé', cargo:'Chefe'};
const colaborador2 = new Colaborador('Pedro', 'Estagiario');
const colaborador3 = new Colaborador('Bijega', 'Corretor de SSD');

empresa.adicionaColaborador(colaborador1);
empresa.adicionaColaborador(colaborador2);
empresa.adicionaColaborador(colaborador3);

console.log(empresa); // mostra o objeto empresa
empresa.mostrarColaboradores(); // mostra os funcionários cadastrados 
```

Então básicamente nesse trecho de código temos algumas coisas "novas":
- Modificadores de acesso 
  - public -> deixa a variável dentro do objeto/classe acessível a todos
  - protected -> deixa a variável dentro do objeto/classe acessível apenas na classe e nas classes filhas 
  - private -> deixa a variável dentro do objeto/classe acessível apenas no objeto/classe criado

E nesse código nós também podemos perceber como funciona o paradigma da abstração, pois pegamos duas coisas super complexas (pessoa e empresa) e tranformamos em duas coisas muito simples!


#### 2.6.2  Get e Set com Encapsulamento

O encapsulamento entra muito bem quando falamos sobre `getters` e `setters`, pois eles básicamente fazem exatamente oque o encapsulamento faz

```typescript
// Criando a classe para servir de exemplo
export class Pessoa {
  constructor(
    private nome: string,
    private sobrenome: string,
    private idade: number,
    // Perceba que quando utilizamos get e set, trocamos o nome da variável
    // Por padrão colocamos o _ antes, avisando que é um atributo encapsulado
    private _cpf: string,
  ) {}
  // Sintax de set não pode ter tipagem
  set cpf(cpf: string) {
    this._cpf = cpf;
  }
  // Sintax de get
  get cpf(): string {
    return this._cpf.replace(/\D/g, '');
  }
}

const pessoa = new Pessoa('Luiz', 'Miranda', 30, '123.456.798-00');
pessoa.cpf = '123.456.798-99';
console.log(pessoa.cpf);

```

No JS e consequentemente no TS existe uma forma um tanto quanto diferente para utilizar `set` e `get`, porém, nada te impede de utilizar de outra forma (exemplo a diante).

A unica coisa que eu acho que vale a pena ressaltar é ação do encapsulamento das variáveis, deixando-as privadas e apenas liberando uma função para acessalas, assim podemos controlar e manter seguro as informações dentro de um objeto filho da classe e que com essa anotação do JS nós podemos acessar a propriedade de forma normal por exemplo `pessoa.cpf`

#### 2.6.3 Herança e Super

Agora no caso da Herança vamos falar sobre a palavra reservada `super`

```typescript
// Criando uma classe solida (não abstrata)
export class Pessoa {
  constructor(
    public nome: string,
    public sobrenome: string,
    private idade: number,
    protected cpf: string,
  ) {}

  // Outra forma de se criar gets
  getIdade(): number {
    return this.idade;
  }

  getCpf(): string {
    return this.cpf;
  }

  getNomeCompleto(): string {
    return this.nome + ' ' + this.sobrenome;
  }
}

// Sintax extends para herança
export class Aluno extends Pessoa {
  // Perceba que agora eu instancio a classe sem utilizar this
  constructor(
    nome: string,
    sobrenome: string,
    idade: number,
    cpf: string,
    public sala: string,
  ) {
    // Note a palavra super aqui referenciando a classe pai
    super(nome, sobrenome, idade, cpf);
    ...
  }

  // Poderiamos sobrescrever o metodo, porém, vou deixar isso para polimorfismo
  getNomeCompletoAluno(): string {
    console.log('FAZENDO ALGO ANTES');
    // Note a palavra super aqui referenciando a classe pai
    const result = super.getNomeCompleto();
    return result + ' HEYYYYYYYY!!';
  }
}

const pessoa = new Pessoa('Luiz', 'Miranda', 30, '000.000.000-00');
const aluno = new Aluno('Luiz', 'Miranda', 30, '000.000.000-00', '0001');

console.log(pessoa.getNomeCompleto());
console.log(aluno.getNomeCompletoAluno());
```

Como você pode ver a palavra `super` referência a classe pai, propriedades e metodos, com esse conhecimento você pode modelar muitas formas diferentes de classes, por exemplo o exemplo do `getNomeCompletoAluno`, aonde você chama a função e faz mais coisas por cima. Outra coisa que podemos destacas é a palavra `extends` que faz a classe Aluno ser filha da classe Pessoa.

#### 2.6.4 Metodos e Propriedades Estáticas Com Polimorfismo

Bom agora vou falar um pouco sobre o polimorfismo, traznedo a sintaxe estática junto

```typescript
class Pessoa {
  // Para criar valores státicos numa classe basta adiconar static antes
  static idadePadrao = 0;
  static cpfPadrao = '000.000.000-00';

  constructor(public nome: string, public sobrenome: string, public idade: number, public cpf: string) {}

  static criaFilho(nome: string, sobrenome: string): Pessoa {
    return new Pessoa(nome, sobrenome, Pessoa.idadePadrao, Pessoa.cpfPadrao);
  }
}

class Cliente extends Pessoa {
  // o mesmo aqui
  static salarioPadrao = 5_500;
   constructor(public nome: string, public sobrenome: string, public idade: number, public cpf: string, public salario: number) {
     super(nome, sobrenome, idade, cpf);
   }
  // Aqui está o exemplo de polimorfismo
  static criaFilho(nome: string, sobrenome: string): Cliente {
    return new Cliente(nome, sobrenome, Pessoa.idadePadrao, Pessoa.cpfPadrao, Cliente.salarioPadrao);
  }
}

const pessoa = Pessoa.criaFilho('Maria', 'Miranda');
const cliente = Cliente.criaFilho('Maria', 'Miranda');

console.log(pessoa); // Objeto da classe Pessoa
console.log(cliente); // Objeto da classe Cliente
console.log(Pessoa.idadePadrao, Pessoa.cpfPadrao); // valores staticos
console.log(Cliente.idadePadrao, Cliente.salario); // valores staticos


```

Aqui eu destaquei como que se usa a sintax estática no TS, seja na criação de variáveis adicionando `static` na frente, quando suas chamadas diretas pelo nome da classe `Classe.metodoStatico`.

E de quebra já mostri um exemplo de polimorfismo aonde uma classe tem a habilidade de se adaptar a um novo contexto, apresentado na classe `criarFilho` que foi subescrita quando foi passada de `Pessoa` para `Cliente`.

#### 2.6.5 Constructor Privado com Singleton e Factory Method

Eu já mostrei um exemplo de `factory method`, porém agora vou apresentalos a vocês. Caso vocês não saibam oque é `singleton` e `facotry method` básicamente são padrões de códigos que estão presente em um livro chamado `Design Patterns` escrito por `Gang of Four` um grupo de 4 pessoas. Este livro é super respeitado, porém, como não trabalho muito com POO acabei nem lendo o mesmo xD

Mas bora lá para o codigo!

```typescript
// Classe para simular uma coneção com DATABASE
export class Database {
  private static database: Database;
  // Construtor privado, ou seja não pode criar um objeto dessa classe
  // fora da classe
  private constructor(
    private host: string,
    private user: string,
    private password: string,
  ) {}

  connect(): void {
    console.log(`Conectado: ${this.host}, ${this.user}, ${this.password}`);
  }

// Factory Method - GoF
  static getDatabase(host: string, user: string, password: string): Database {
    // Singleton - GoF 
    if (Database.database) {
      console.log('Retornando instância já criada.');
      return Database.database;
    }
    console.log('Criando nova instância.');
    Database.database = new Database(host, user, password);
    return Database.database;
  }
}

const db1 = Database.getDatabase('localhost', 'root', '123456');
db1.connect();

const db2 = Database.getDatabase('localhost', 'root', '123456');
db2.connect();

console.log(db1 === db2); // true
```

Então neste pedaço de código temos a sintax de um `constructor` privado, fazendo que nenhum objeto possa ser instanciado fora da classe, e temos dois princípios 
- _Factory Method_ - O qual se baseia básicamente e cria uma função para gerar um objeto ca classe
- _Singleton_ - Que é a instancia de um único objeto de uma classe que servira para todos as variáveis de instanciação, como podemos ver que `db1` é igual a `db2`, porque apontam para o mesmo lugar na memória 

#### 2.6.6 Classe Abastratas com Dependência e Associação

Em todos os exemplos que vimos até agora, só vimos heranças feitas por classes normais, porém, elas não são a melhor respostas muitas das vezes. Isso se deve ao fato que as vezes utilizar a classe pai pode acabar quebrando sua aplicação.

Existe vários casos aonde a classe abstrata vai ser melhor que a classe normal e no final vai de cada desenvolvedor... No meu caso eu prefiro utilizar classes abstratas, porque eu tenho que pensar em menos coisas, pois, ninguem vai conseguir instanciar um objeto da classe pai.

Resumindo a associação é quando uma classe utiliza a outra classe sem depender da mesma para seu funcionamento.

Chega de enrrolação!

```typescript
class Escritor {
  private _ferramenta: Ferramenta | null = null;

  constructor(private _nome: string) {}

  get nome(): string {
    return this._nome;
  }

  set ferramenta(ferramenta: Ferramenta | null) {
    this._ferramenta = ferramenta;
  }

  get ferramenta(): Ferramenta | null {
    return this._ferramenta;
  }

  escrever(): void {
    if (this.ferramenta === null) {
      console.log('Não posso escrever sem ferramenta...');
      return;
    }
    this.ferramenta.escrever();
  }
}

// Instanciação com a palavra abstract já tranforma a classe
export abstract class Ferramenta {
  constructor(private _nome: string) {}
  // Uma classe abstrata pode receber valores abstratos que serão requisito em outras classes filhos
  // Uma coisa que vale ressaltar é metodos e propriedades abstratas não tem valor na classe pai
  abstract escrever(): void;

  get nome(): string {
    return this._nome;
  }
}

// Filho 1
export class Caneta extends Ferramenta {
  escrever(): void {
    console.log(`${this.nome} está escrevendo...`);
  }
}

// Filho 2
export class MaquinaEscrever extends Ferramenta {
  escrever(): void {
    console.log(`${this.nome} está digitando...`);
  }
}

const caneta = new Ferramenta('Bic'); // Da erro 
const caneta = new Caneta('Bic');
const maquinaEscrever = new MaquinaEscrever('Máquina');
const escritor = new Escritor('Luiz');

escritor.ferramenta = caneta;
escritor.ferramenta = maquinaEscrever;
escritor.ferramenta = null;
escritor.escrever();


```

Então por exemplo podemos ver que não da para instanciar um objeto da classe abstrata Ferramenta e não se pode ignorar metodos e propriedades abstratas do pai, elas tem que ser criadas nos filhos. É bem bacana porque você garante alguns funcionamento sem precisar criar uma tipagem ou interface :)

Agora comentando sobre a Associação podemos ver o Escritor pode utilizar uma Ferramenta ou não, isso não ira fazer a classe Escritor quebrar, porém, é notório a utilização da ferramenta por parte do escritor.

Outra coisa que vale ressaltar é a utilização da dependência inversa, que traz maior facilidade de alteração ao meu código. Caso você não saiba a dependência inversa é quando ao invés de firmarmos diretamente uma relação classe -> classe, nós fazemos classe -> classe abstrata/interface -> classe, oque permite que nós possamos utilizar por exemplo Caneta ou MaquinaEscrever na mesma função.




#### 2.6.7 Interface

`typealias` é quase a mesma coisa que uma `interface`, porém a `interface` é muito mais especifica para objetos. A sintax é bem parecida vamos ao exemplo:

```typescript
  interface TypeNome {
    nome: string
  }

  interface TypeFalar {
    falar(): string
  }

  interface TypePessoa extends TypeNome, TypeFalar {}

  export class Pessoa implements TypePessoa {...}

```

Uma outra diferença entre `interface` e `typealias` é que quando instanciamos duas ou mais vezes uma `interface` ela irá se `mergear` umas com as outras se somando

```typescript
  interface Pessoa {
    nome: string
  }

  interface Pessoa {
    falar(): string
  }
  // Agora pessoa tem que extender essas duas ao mesmo tempo

```


#### 2.6.8 Usando Type Mais Classes

Nós podemos falar que `types` podem ser implementados por classes no TS, nós utilizamos isso quando queremos dizer que uma classe tem as propriedades descritas no `types`, como por exemplo:

```typescript
type typeNome = {
  nome:string
} 

type typeFalar = {
  falar: () => string
}

class Pessoa implements typeNome, typeFalar {
  constructor (public nome:string) {}

  falar(): string {
    console.log('oi')
  }

}


```

## 2.7 Mas Para Oque Serve?

Mas porque fazer isso? não é só mais trabalhoso e chato?

Não! Essas inferências, automáticas pelo TS ou não, servem para guiar o programador no momento de programação, por exemplo:

- Imagina que você está utilizando um código que não foi feito por você, que exporta uma classe ou função. Nesse contexto você quer utilizar uma das funcionalidades desse código que por exemplo pode ser criar um bloco HTML.
Para você poder utilizar a função provavelmente você tera que ler documentações ou o próprio código, pois você não sabe quais variáveis tem que insiries, oque elas farão e etc... Muitas pessoas subestimão e falam, "até parece que eu vou errar algo assim", mas quando entramos em códigos que começam a ter dezenas de milhares de linha de código, você certamente irá errar algo alguma hora :). E é ai que por exemplo que o `type annotation` poderia ser muito útil, pois ele ajudaria você entender quais parâmetro e os seus tipos.

Finalizando, ele garante que pelo menos os tipos corretos de variáveis serão inseridos dentro da função, oque já ajuda e muito a prevenir de erros.


# 3. Type Annotations Ferramentas

Agora que temos uma noção doque é `type annotations` irei mostrar para vocês algumas ferramentas junto com uma forma de resolver alguns desafios de utilizar tipos em qualquer linguagem de porgramação com tipo

## 3.1 Type Guard

Para começar um dos desafios mais comums dos novos dev's dentro de uma linguagem de tipo é que nela nós muitas vezes temos que fazer o `type guard` que é a proteção dentro do código para os diversos tipos de variável que podem vir naquelas linhas subsequentes como por exemplo:

```typescript
  function exemploSoma(val1: number | string, val2: number | string) {
    // Exemplo de erro, pois essa soma é exclusiva para numeros
    // Temos que fazer um type guard para validar apenas numeros
    return val1+val2
  }
```

Para isso temos algumas ferramentas/dicas que podem nos ajudar e irei falar sobre elas agora!

### 3.1.1 Validação Utilizando Typeof

Antes de irmos para essa validação é importante dizer que temos dois tipos de typeof e vamos abordalos separadamente

#### 3.2.1.1 JS Typeof

Esse `typeof` é uma palavra reservada pelo JS para falar qual é o tipo de valor que tem dentro de uma variável

```typescript
  function exemploSoma(val1: number | string, val2: number | string) {
    if(typeof val1 === 'number' && typeof val2 === 'number')
      return val1 + val2
    return `${val1}${val2}`
  }
```

#### 3.2.1.2 TS Typeof

Já este `typeof` é utilizado pelo TS para pegar todas as propriedades de um objeto e jogar dentro de um tipo, afim de facilitar nossa vida como dev

```typescript
  const objetoPessoa = {
    nome: 'Luis',
    idade: 19
  }
  type Pessoa = typeof objetoPessoa
  // Or
  function alterarPessoa(pessoa: typeof objetoPessoa){
    ...
  }

```

### 3.1.2 Validação Keyof

A ferramenta `keyof` é do TS e permide a nós pergarmos todas as chaves de um objeto, também afim de ajudar nós dev's. Uma coisa importante é que ele só funciona apartir de um tipo do TS

```typescript
  const gift = {
    small: 10,
    medium: 15,
    big: 20
  }

  type giftType = typeof gift
  // small | medium | big
  type giftSizes = keyof giftType

  function pickGift(size: giftSizes, gift: giftType){
    return gift[size]
  }

```

### 3.1.3 Validação Por Propriedade

Também é comum nos códigos TS desenvolvedores criarem tipos apenas para distinguir um tipo de outro tipo de objeto, assim resolvendo problemas de `type guard`

```typescript
  type Pessoa = {tipo: 'p', RG: string}
  type Aluno = {tipo: 'a', RA: string}
  type PessoaOuAluno = Pessoa | Aluno

  function mostraDocumento(obj: PessoaOuAluno) {
    // Aqui usamos a propriedade tipo para proteger o acesso ao documento
    if(obj.tipo === 'p') return obj.RG
    return obj.RA
  }

```

### 3.1.4 Validação Instanceof

Quando nós utilizamos objetos saidos de construtores ou classes, nós temos uma hierarquia de protótipo criada e isso permite a nós utilizar a instancia do objeto para fazer o `type guard`. Só lembrando que isso é um recurso do JS


```typescript
  interface PessoaType {
    nome:string
  }

  interface AlunoType {
    nome:string
  }

  class Pessoa implements PessoaType {
    nome = ''
    constructor (nome:string){
      this.nome = nome
    }
  }
  
  class Aluno extends Pessoa implements AlunoType {
  }

  type PessoaOuAluno = PessoaType | AlunoType

  function diferenciarObjeto(obj: PessoaOuAluno) {
    if(obj instanceof Aluno)
      return console.log(`O objeto ${obj.nome} é Aluno`)
    return console.log(`O objeto ${obj.nome} é Pessoa`)
    
  }

  const pessoa1 = new Pessoa('josé')

  const aluno1 = new Aluno('Pedro')

  diferenciarObjeto(pessoa1)
  diferenciarObjeto(aluno1)

```

Só toma cuidado pois `instanceof` pode pegar hierarquia também, então por exemplo `aluno1` é tanto `Aluno` quanto `Pessoa`



### 3.1.5 Overload

Nós podemos fazer `Overload` em tipagem de funções dentro do TS que é basicamente dar mais de um tipo de uso para uma função, eu não acho essa prática muito legal, pois traz muita compelxibilidade, por isso prefiro separar em outras funções. 

Então aqui vou trazer só a sintax de como seria o funcionamento de um overload em uma função por tipo

Essa ferramenta aqui é para gerar mais desafios de `type guard` ao invés de ajudar a lidar com eles kkk

```typescript
  type Adder = {
    (x: number): number;
    (x: number, y: number): number;
    (...arg: number[]): number;
  }
```

## 3.2 Manutenção de Tipos

Como o TS coloca toda uma nova dimensão de tipos dentro do JS também entra toda uma nova complexibilidade e novas nescessidades. Isso principalmente gera um problema de manutenção, pois as coisas podem demorar muito mais para se desenvolver e por isso é importante termos algumas táticas para minimizar esses impactos 

### 3.2.1 Reutilização de Tipos

Está ferramenta ajuda a reutilizar tipos dentro de outros sem ser pela utilização das uniões e intersecções. Exemplos:

```typescript
  type Veiculo = {
    marca: string;
  }
  type Car = {
    brand: Veiculo['marca']
  }

```

### 3.2.2 Criar em Arquivos Separados

É importante também você criar seus tipos em arquivos separados e depois importalos, isso facilita muitas vezes pois permite que o tipo possa ser utilizado em diversos locais do código evitando repetição desnecessária 

# 4. Usando Tipos Genéricos

Algumas vezes enquanto estamos utilizando TS, não sabemos qual será o tipo exato de algum input numa função ou etc... Então nós podemos fazer uma typagem genérica para pode conter isso para nós

Para utilizar nós devemos usar os caracteres `<>` e é bem simples, é como se fosse os `()` da função, porém funcinando para typagem

Nós temos alguns tipos que são por padrão genéricos como `Array<T>` e `Promise<T>`

Nós podemos utilizalos dentro de `type` e dentro de `interface, vamos abordalos agora:

## 4.1 Type

Para mostrar um tipo usando `type` vou pegar exclusivamente o a função filter do JS

```typescript
  // Aqui estou dizendo que meu tipo irá receber um tipo X o nome que eu coloquei
  // pode ser qualquer um
  type FilterCallback<VT> = (value: VT, index?: number, array?: VT[]) => boolean

  // Aqui estou falando que a função ira receber o o tipo V e irá replicar o mesmo
  // Tipo para todos!
  function filter<V>(array: V[], callback: FilterCallback): V[] {
    const newArray = [];

    for (value of array){
      if(callback(value)){
        newArray.push(value)
      }
    }

    return newArray
  }

```


## 4.2 Interface

Nós tambem podemos receber os tipos genéricos dentro de interfaces e até utilizar valores deault é bem simples!

```typescript
// Para alguem criar alguma intancia de pessoa terá que passar algum tipo de tipo
// Para o Tmoney e se quiser algum tipo o Tname
interface Pessoa<TMoney, Tname = string> = {
  name: Tname
  money: Tmoney
}

const pessoa = Pessoa<number> = {
  nome:"Luiz",
  money:10000
}

const elonMusk = Pessoa<bigInt, string> = {
  nome: "Elon Musk",
  money: 10000000000000n
}

```


## 4.3 Restrições 

Algumas vezes na criação de tipos genéricos nós vamos nos deparar com problemas de um tipo ser genérico de mais e neste momento nós podemos criar algumas restrições para o mesmo como por exemplo quando queremos fazer uma função que recebe dois valores, um objeto e uma chave e o return da função e o valor da chave no objeto

```typescript
  // Se nós não fizermos assim esse tipo irá apresentar erro no futuro
  // Pois tipos genéricos aceitão tudo! mas nem tudo pode ser uma chave
  // de um objeto
  type ObtainValue = <O, K extends keyof O>(object: O, key: K) => O[K]

```

## 4.4 Tipos Genéricos do TS

No TS temos alguns tipos genércos que nos ajudam a fazer os tipos do dia a dia, então vou passar por alguns dos que eu mais uso no dia a dia

### 4.4.1 Record

Essa é um tipo que nos permite criar objetos especificando tanto o tipo das chaves quanto o tipo dos valores, como por exemplo:

```typescript
  // Por exemplo o objeto pessoa tera todas suas chaves do tipo string
  // E todos seus valores entre string e number
  const pessoa: Record<string, string | number> = {
    nome:'José', 
    idade:30
  }

```

### 4.4.2 Required

Agora temos o `required` ele nos permite pegar algum tipo e tranformar todos seus atribitos em _required_

```typescript
  type Pessoa = {
    nome?: string;
    idade?: number;
  }

  type PessoaRequired = Required<Pessoa>

```

### 4.4.3 Partial

Agora temos o `partial` ele nos permite pegar algum tipo e tranformar todos seus atribitos em opicionais

```typescript
  type Pessoa = {
    nome: string;
    idade: number;
  }

  type PessoaPartial = Partial<Pessoa>

```

### 4.4.4 Readonly

Agora temos o `readlonly` ele nos permite pegar algum tipo e tranformar todos seus atribitos em _readlonly_

```typescript
  type Pessoa = {
    nome: string;
    idade: number;
  }

  type PessoaReadlonly = Readlonly<Pessoa>

```

### 4.4.5 Pick

Agora temos o `pick` ele nos permite pegar algum tipo e separar apenas a os tipos que queremos pelas chaves do objeto

```typescript
  type Pessoa = {
    nome: string;
    idade: number;
  }

  type PessoaPick = Pick<Pessoa, 'nome'>

```

### 4.4.6 Extract

Agora temos o `extract` ele nos permite pegar dois tipos e retornar apenas as propriedades que se repetem dos tipos

```typescript
  type Pessoa = {
    nome: string;
    idade: number;
  }

  type Aluno = {
    nome: string;
    idade: number;
    turma: string;
  }
  // nome, idade
  type PessoaExtract= Extract<Pessoa, Aluno>

```

### 4.4.7 Exclude

Agora temos o `exlude` ele nos permite pegar dois tipos e retornar apenas as propriedades que não se repetem do primeiro tipo no segundo

```typescript
  type Pessoa = {
    nome: string;
    idade: number;
  }

  type Aluno = {
    nome: string;
    idade: number;
    turma: string;
  }
  // turma
  type PessoaReadlonly = Exclude<Aluno, Pessoa>

```

Remove os tipos repitidos 

### 4.4.8 Misturando

Nós também podemos utilizar uma mistura de tudo oque vimos! As vezes isso pode ser bem útil, mas tome cuidado para não deixar complexo demais e depois dificultar o entendimento de outras pessoas!

```typescript

type AccountMongo = {
  _id: string;
  nome: string;
  connectId: number
}

// Aqui estou pegando todas as propriedades do accountMongo menos _id
// E adicionando depois o id do tipo string
type AccountApi = Pick<AccountMongo, Exclude<keyof AccountMongo, '_id'>> & {
  id: string;
}

```


# 5. Decorator

Decorator é uma forma de fazer alterações em classes/objetos/valores sem nescessáriamente alteralos no código e sim utilizar uma pequena camada por cima para alterar alguns comportamentos

```typescript
class Animal {
  constructor(public name: string) {}
}


function decorator<T extends new (...args: any[]) => any>(target:T): T {
  return class extends target {
    name: string

    constructor(...args: any[]){
      super(...args)
      this.name = "DECORATOR POWER"
    } 
  }
}

const AnimalDecorated = decorator(Animal)

```

Então por exemplo nesse caso, nós temos uma classe animal e utilizamos um _decorator_ para intervir na classe animal e trazer uma nova "ação" a ela... Pensando nisso de forma mais profunda nós podemos fazer muiiiitas coisas com tal poder se começarmos a olhar para nosso desafios do dia a dia vamos começar a ver que os _decorator_ podem ser uma BELA duma mão na roda

## 5.1 Decorator no TS

O legal de usar o TS junto com os _decorators_ é justamente simplificar a sintax da mesma. Por exemplo  depois que nós habilitamos para o TS o uso de _decorator_ nós podemos usar _decorators_ apenas os chamandos em cima da classe por exemplo.

```typescript
@decorator
class Animal {
  constructor(public name: string) {}
}


function decorator<T extends new (...args: any[]) => any>(target:T): T {
  return class extends target {
    name: string

    constructor(...args: any[]){
      super(...args)
      this.name = "DECORATOR POWER"
    } 
  }
}

```

Só lembrando que um _decorator_ do TS será chamado antes da execução das linhas.

## 5.2 Função Fábrica de Decorator

Outra coisa legal é que podemos utilizar funções fábricas para _decorator_, assim possibilitando a criação de _closure_

```typescript
@decorator("DECORATOR POWER")
class Animal {
  constructor(public name: string) {}
}


function decorator(power: string) {
  return function<T extends new (...args: any[]) => any>(target:T): T {
    return class extends target {
      name: string

      constructor(...args: any[]){
        super(...args)
        this.name = power
      } 
    }
  }
}

```

E nós podemos criar e colocar numa classe quantos decoradores nós quisermos! É só empilhar os decoradores em cima da classe!

## 5.3 Decorator de Metodo

Decoradores em funções ainda é embrionário então tome cuidado ao utilizar, algumas coisas podem não funcionar 100% dentro do TS, no JS vai ser tranquilo!

Bom indo para o funcionamento um decorador de função irá receber a função construtora da metodo, o nome da metodo e também a descrição das propriedade.

Caso você não saiba oque é a descrição da propriedade são basicamente 4 valores:

- value - o valore que a propriedade aponta
- writable - se é alterável
- enumerable - se será mostrado ao usuário
- configurable - se pode alterar as descrições da propriedade novamente

Existem outro valores dentro da descrição de uma propriedade mas esses são os básicões!

As alterações feitas no momento do _decorator_ ainda não são mostradas dentro do TS, mas isso pode mudar no futuro!

```typescript

  function decorator(
    classPrototype:any, 
    nameProp:string, 
    descriptor: PropertyDescriptor
  ): PropertyDescriptor {
    // Se retornar vazio não ira alterar nada!
    // Você tem que retornar um PropertyDescriptor
    return {}
  }

  class Animal {
    nome: string;

    constructor (nome: string){
      this.nome = nome
    }

    @decorator
    falar() {
      console.log(' ... ')
    }

  }

```


## 5.4 Decorator de Parametro

Esse como o decorador de metodos ainda está em desenvolvimento e não faz muita coisa, porém, no futuro provavelmente ele ficará igual o do metodo então é bom conhecer ele pelo menos :)

Parecido com o do metodos o de parametros recebe a função construtora da metodo, o nome da prop e também a descrição das propriedade.

```typescript

  function decorator(
    classPrototype:any, 
    nameProp:string, 
    descriptor: PropertyDescriptor
  ): PropertyDescriptor {
    return 'Não importa oq vc voltar nada vai acontecer por enquanto!'
  }

  class Animal {
    nome: string;

    constructor (@decorator nome: string){
      this.nome = nome
    }

   
    falar() {
      console.log(' ... ')
    }

  }

```

## 5.5 Decorator de Property

Muito parecido com o do metodo podemos também executar um decorator para propriedades da classe seguindo o mesmo padrão até agora 

```typescript
  function decorator(
    classPrototype:any, 
    nameProp:string, 
  ): any {
    let valorPropriedade: any
    return {
      get: () => valorPropriedade
    }
  }

  class Animal {
    @decorator
    nome: string;

    constructor (nome: string){
      this.nome = nome
    }

    
    falar() {
      console.log(' ... ')
    }

  }

```

## 5.6 Todos com Exemplos

```typescript 
// Tipo do construtor da classe
type Constructor = new (...args: any[]) => any;

// Classes
function decoradorDeClasse(construtor: Constructor): any {
  // Chamado na criação da classe
  console.log('CLASSE');
  console.log(construtor);
  console.log('###');

  // Retorno pode ser omitido
  return class extends construtor {
    // faça o que desejar
  };
}

// Método de instância (normal)
function decoradorDeMetodo(
  prototipoDaClasse: any,
  nomeDoMetodo: string,
  descritorDePropriedade: PropertyDescriptor,
): any {
  // Chamado na criação do método (não precisa chamar o método)
  console.log('MÉTODO NORMAL');
  console.log(prototipoDaClasse);
  console.log(nomeDoMetodo);
  console.log(descritorDePropriedade);
  console.log('###');

  // Retorno pode ser omitido
  return {
    // value altera o retorno original:
    // value: (...args: any[]) => console.log(args),
    writable: true,
    enumerable: true,
    configurable: true,
  };
}

// Método estático
function decoradorDeMetodoEstatico(
  classConstructor: Constructor,
  nomeDoMetodo: string,
  descritorDePropriedade: PropertyDescriptor,
): any {
  // Chamado na criação do método (não precisa chamar o método)
  console.log('MÉTODO ESTÁTICO');
  console.log(classConstructor);
  console.log(nomeDoMetodo);
  console.log(descritorDePropriedade);
  console.log('###');

  // Retorno pode ser omitido
  return {
    // Use get/set OU value
    enumerable: true,
    configurable: true,
  };
}

// Parâmetro de método
function decoradorDeParametroDeMetodo(
  prototipoDaClasse: any,
  nomeDoMetodo: string,
  indiceDaPropriedade: number,
): any {
  // Chamado na criação do método
  console.log('PARÂMETRO DE MÉTODO');
  console.log(prototipoDaClasse);
  console.log(nomeDoMetodo);
  console.log(indiceDaPropriedade);
  console.log('###');

  // Retorno é ignorado
}

// Parâmetro de método estático
function decoradorDeParametroDeMetodoEstatico(
  classConstructor: Constructor,
  nomeDoMetodo: string,
  indiceDaPropriedade: number,
): any {
  // Chamado na criação do parâmetro (não precisa chamar o método)
  console.log('PARÂMETRO DE MÉTODO ESTÁTICO');
  console.log(classConstructor);
  console.log(nomeDoMetodo);
  console.log(indiceDaPropriedade);
  console.log('###');

  // Retorno é ignorado
}

// Propriedade
function decoradorDePropriedade(
  prototipoDaClasse: any,
  nomePropriedade: string,
): any {
  // Chamado na criação da propriedade
  console.log('DECORADOR DE PROPRIEDADE');
  console.log(prototipoDaClasse);
  console.log(nomePropriedade);
  console.log('###');

  // Retorno pode ser omitido
  // Use get e set para manipular o valor da propriedade
  let valorPropriedade: any;
  return {
    enumerable: true,
    configurable: true,
    get: () => valorPropriedade,
    set: (valor: any) => {
      if (typeof valor === 'string') {
        valorPropriedade = valor.split('').reverse().join('');
        return;
      }
      valorPropriedade = valor;
    },
  };
}

// Propriedade estática
function decoradorDePropriedadeEstatica(
  classConstructor: any,
  nomePropriedade: string,
): any {
  // Chamado na criação da propriedade estática
  console.log('DECORADOR DE PROPRIEDADE ESTÁTICA');
  console.log(classConstructor);
  console.log(nomePropriedade);
  console.log('###');

  // Retorno pode ser omitido
  return {
    // Use get/set OU value
    enumerable: true,
    configurable: true,
  };
}

// Getter/Setter
function decoradorDeGetterESetterNormal(
  prototipoDaClasse: any,
  nomePropriedade: string,
  descritorDePropriedade: PropertyDescriptor,
): any {
  // Chamado na criação do método
  // (só pode ser aplicado no getter ou no setter - não em ambos)
  console.log('GETTER/SETTER normal');
  console.log(prototipoDaClasse);
  console.log(nomePropriedade);
  console.log(descritorDePropriedade);
  console.log('###');

  // Retorno pode ser omitido
  return {
    // Use get/set OU value
    enumerable: true,
    configurable: true,
  };
}

// Getter/Setter estático
function decoradorDeGetterESetterEstatico(
  classConstructor: Constructor,
  nomePropriedade: string,
  descritorDePropriedade: PropertyDescriptor,
): any {
  // Chamado na criação do método
  // (só pode ser aplicado no getter ou no setter - não em ambos)
  console.log('GETTER/SETTER estático');
  console.log(classConstructor);
  console.log(nomePropriedade);
  console.log(descritorDePropriedade);
  console.log('###');

  // Retorno pode ser omitido
  return {
    // Use get/set OU value
    enumerable: true,
    configurable: true,
  };
}

// A classe e o uso dos decorators

@decoradorDeClasse
export class UmaPessoa {
  @decoradorDePropriedade
  nome: string;
  sobrenome: string;
  idade: number;

  @decoradorDePropriedadeEstatica
  static propriedadeEstatica = 'VALOR PROPRIEDADE ESTÁTICA';

  constructor(nome: string, sobrenome: string, idade: number) {
    this.nome = nome;
    this.sobrenome = sobrenome;
    this.idade = idade;
  }

  @decoradorDeMetodo
  metodo(@decoradorDeParametroDeMetodo msg: string): string {
    return `${this.nome} ${this.sobrenome}: ${msg}`;
  }

  @decoradorDeMetodoEstatico
  static metodoEstatico(
    @decoradorDeParametroDeMetodoEstatico msg: string,
  ): string {
    return UmaPessoa.propriedadeEstatica + ' - ' + msg;
  }

  get nomeCompleto(): string {
    return this.nome + ' ' + this.sobrenome;
  }

  @decoradorDeGetterESetterNormal
  set nomeCompleto(valor: string) {
    const palavras = valor.split(/\s+/g);
    const primeiroNome = palavras.shift();
    if (!primeiroNome) return;
    this.nome = primeiroNome;
    this.sobrenome = palavras.join(' ');
  }

  @decoradorDeGetterESetterEstatico
  static get staticPropertyGetterSetter(): string {
    return UmaPessoa.propriedadeEstatica;
  }

  static set staticPropertyGetterSetter(value: string) {
    UmaPessoa.propriedadeEstatica = value;
  }
}

// Uso da classe

const pessoa = new UmaPessoa('Luiz', 'Otávio', 30);
pessoa.nomeCompleto = 'João Silva Oliveira';
const metodo = pessoa.metodo('Olá mundo!');
const metodoEstatico = UmaPessoa.metodoEstatico('Olá mundo!');
console.log(pessoa);
console.log(metodo);
console.log(metodoEstatico);
console.log(UmaPessoa.propriedadeEstatica);

```



# 6. NameSpace

_Namespace_ são básicamente contextos que o TS permite a gente criar para modularizar nosso código, hoje em dia a gente tem o formato de modulos do ES6 (import/export default), esses caras são considerados melhores como criadores de contexto, porem, voces podem utilizar _namespaces_ para criar contextos caso seja do desejo de vocês, então aqui vai a sintax

```typescript

namespace contextOne {

  const helloWord = () => {
    console.log('Hello Word!!!')
  }

  export const helloWordExported = () => {
    console.log('Hello Word!')
  }

  helloWord()
  helloWordExported()

}
// Erro
helloWord()
// will work
contextOne.helloWordExported()

```

Nós podemos criar _namespace_ dentro de _namespace_ importar exportar como se fossem variáveis! É bem legal, porém, não é muito utilizado por já utilizarmos no JS o _ES6 modules_

**OBS** Para utilizarmos o _namespace_ em sua funcionalidade total (exportando e importando entre arquivos) nós teriamos que alterar como o tsconfig do reposítório funciona, tais como:

- module: ADM, System
- outFile: o path do bundle
- outDir: desligado

Essa necessidade vem porque para o _namespace_ funcionar 100% ele precisa estar todo em um arquivo, então teria que juntar todo código JS em um unico arquivo... Minha dica, continue no ES6 ou no CommomJS


# 7. Conclusão e Referência

Bem gente era isso que eu queria passar aqui nesta apostila, esse foi meu conhecimento que me possibilitou chegar até meu primeiro emprego como Engenheiro de software :)

Espero que isso ajude vocês! UM BEIJÃOOOOOO

Até a próxima
Att José Roberto
