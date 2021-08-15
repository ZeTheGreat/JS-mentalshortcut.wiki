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

<br></br>
<br></br>
<br></br>

# 1. Introdução e Foco

Antes de tudo gostaria de comentar sobre os princípios do TypeScript

## 1.1. Princípios do TypeScript 

O TypeScript é um `superset` da linguagem de programação chamada JavaScript, ou seja, ela é feita em JS, porém, coberta com mais funcionalidades que vão além do JS.

Para entender melhor é só imaginar o JS normal, porém, com alguns comando a mais que só vão ficar no código na maioria das vezes na máquina do desenvolvedor, pois elas só serão utilizadas para garantir a tipagem e organização do código.

É importante falar que no final das contas, o seu código TS vai terminar sendo convertido em JS na maioria das vezes.

Isso pode causar uma certa confusão, porque você vai ter que compilar o seu código antes de ver o mesmo funcionando.

Uma coisa que é legal falar é que enquanto você programa em TS constantemente terá um código TS rodando e verificando se você está utilizando todas as normas corretas, para garantir o funcionamento, tanto do código quanto das diferenças.

Mas oque que o TS vai além do JS?
Bom é isso que vamos abordar aqui em diante! :)

Apenas um lembrete! Caso você não saiba JS a fundo, eu recomendo que você estude o mesmo e que leia minha apostila de JS, para poder absorver TS por completo!

## 1.2 Oque existe no TypeScript

Antes de irmos para as _features_ do TS eu gostaria de te falar algumas coisas que é muito bacana você saber sobre o mesmo ;)

- Contexto: O TS vai por default criar dois contextos dentro dos suas compilações, _script_ e _module_
  - _Script_ vai ser aonde todo os seus códigos serão jogados juntos quando compilados normalmente
  - _Module_ vai ser aonde seu código que tem `export default` vai ser jogado para encpsular do escopo global
- _Structural Type System_ é o formato de tipagem do TS, isso quer dizer que toda vez que o mesmo fizer alguma comparação de tipo, ele vai apenas comparar o formato e não o nome do tipo
- _Declaration Files_ São files que podem fazer integração de libs em JS para seus arquivos TS, então caso queira as vantagens do TS em uma lib JS que tenha _declaration files_ você pode instala-la utilizando `npm i @types/nameOfLib`

Como dito antes vamos adentrar ao mundo dessa `superset` chamada TypeScript

### 1.2.1 Type Annotations

Uma das features mais importantes do TS é o `type annotations`, porque ele permite a nós programadores, restringir quais serão os tipos de variáveis inseridas em determinado local e o famoso _auto-complete_.

Dentro do mundo das anotações de tipos você pode específicar desde criações de variáveis primitivas, quanto de referências complexas com irearquia, então vamos aborda-las separadas agora para trazer da forma mais fácil possível:

#### 1.2.1.1 Primitivos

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

#### 1.2.1.2 Arrays e Tuplas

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

#### 1.2.1.3 Objetos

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

#### 1.2.1.4 Funções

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

#### 1.2.1.5 Void e Undefined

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


#### 1.2.1.6 Never

Esse tipo de notação básicamente quer dizer que ela não retornará nada! Você pode agora me perguntar, mas isso não poderia ser `void`, ou `undefined`?

Pera ai! Não é que ela não volta nada... É que quando o código cai em um local que o return é `never` quer dizer que o código irá quebrar alí e não haverá nada além daquilo para processar depois dessa estrutura de código

Acho difícil, mas irei comentar... Também pode ser caso seu código entre em um looping infinito!

Mas o uso é bem similar ao `void`

```typescript
function sendErro(): never{
  throw new Erro('Erro')
}
```

#### 1.2.1.7 Enum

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

#### 1.2.1.8 Unkown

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

#### 1.2.1.9 Literal 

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


#### 1.2.1.10 Alias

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

### 1.2.2 União e Intersecção 

Nós podemos também dentro dessa área de anotações de tipos criar uniões e intersecções de tipos para validar variáveis

#### 1.2.2.1 União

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

#### 1.2.2.2 Intersecção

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

### 1.2.3 Type assertions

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


### 1.2.4 Utilizando Classes no TypeScript

No JS nós não temos uma classe de verdade, nem no TS, porém, ela é **identica** a uma classe normal, porém, como no final será JS ela voltara a ser uma função construtora.

Bom eu não vou adentrar muito nos conceitos de POO (programação orientada a objeto), se você quiser pode pesquisar ou ir em outras apostilas minhas que tem mais sobre isso e coisas bem parecidas.

Só para garantir um intendimento minimo, eu irei passar de forma breve sobre os quatros paradgimas de POO

- Abstração -> Esse diz que devemos pegar coisas complexas como pessoa e abstrair para coisas simples, por exemplo, uma pessoa tem amigos, orgão, contas, bems etc... Porém, oque é importante no nosso projeto? Abstraia até o máximo possível.
- Encapsulamento -> Já esse diz que devemos mostrar apenas oque é nescessário, por exemplo, um celular, ele te da uma interface para o utilizar. Então proteja as variáveis por escopos e apenas deixe para fora oque for nescessário para o uso.
- Herança -> Esse é literal, utilize de escalas pequenas de 2 a 3 gerações para abstrair o código, por exemplo, uma classe animal, que extende para uma classe gato e outra cachorro. Herança mata código duplicado e facilita manunteção
- Polimorfismo -> Finalmente a mais difícil de se entender, resumindo é você fazer o seu código ser adapitável, por exemplo, criar uma função que recebe um objeto do tipo `Pessoa` e dentro dele executar um metodo de `Pessoa`. Isso faz que o molde da sua ação continue o mesmo, e caso você nescessite mudar alguma funcionalidade baste trocar o ator (objeto da classe).

Ok, chega de enrrolação e bora para o código!

Vou começar explicando um pouco sobre a sintaxes que o TS nos disponibiliza e para não deixar os pilares do POO tão abertos vou trazendo alguns exemplos simples para vocês poderem aprende com mais facilidade

Como existe muitas sintaxes diferentes quando acabar os pilares de POO vou trazendo algumas dicas, ou, formas utilizadas dentro de POO para não perder o flow :)

#### 1.2.4.1 Modificadores de Acesso e Abstração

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


#### 1.2.4.2  Get e Set com Encapsulamento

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
  ) {
    }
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

#### 1.2.4.3 Herança e Super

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

#### 1.2.4.4 Metodos e Propriedades Estáticas Com Polimorfismo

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

#### 1.2.3.5 Constructor privado com Singleton e Factory Method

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

#### 1.2.3.6 Classe Abastratas com Dependência e Associação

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




#### 1.2.3.7

### 1.2.4 Conclusão

Mas porque fazer isso? não é só mais trabalhoso e chato?

Não! Essas inferências, automáticas pelo TS ou não, servem para guiar o programador no momento de programação, por exemplo:

- Imagina que você está utilizando um código que não foi feito por você, que exporta uma classe ou função. Nesse contexto você quer utilizar uma das funcionalidades desse código que por exemplo pode ser criar um bloco HTML.
Para você poder utilizar a função provavelmente você tera que ler documentações ou o próprio código, pois você não sabe quais variáveis tem que insiries, oque elas farão e etc... Muitas pessoas subestimão e falam, "até parece que eu vou errar algo assim", mas quando entramos em códigos que começam a ter dezenas de milhares de linha de código, você certamente irá errar algo alguma hora :). E é ai que por exemplo que o `type annotation` poderia ser muito útil, pois ele ajudaria você entender quais parâmetro e os seus tipos.

Finalizando, ele garante que pelo menos os tipos corretos de variáveis serão inseridos dentro da função, oque já ajuda e muito a prevenir de erros.


# 16. Conclusão e referência

Bem gente era isso que eu queria passar aqui nesta apostila, esse foi meu conhecimento que me possibilitou chegar até meu primeiro emprego como Engenheiro de software :)

Espero que isso ajude vocês! UM BEIJÃOOOOOO

Referencias foi o site do MDN, OS CARS SÃO MT BOMSSSSSSSSSSSSSSSSSSSSSSS e um dos vários cursos que fiz na udemy [Udemy curso](https://www.udemy.com/share/1026xaAkYad11aTHg=/).

Até a próxima
Att José Roberto
