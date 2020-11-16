# Organização

Antes de tudo vamos nos organizar, primeiro antes de vir ver esta apostila tenha certeza que já conferiu a apostila de JavaScript ou sabe o mesmo. Segundo dentro desse texto irei abordar:

- 1. [Introdução e Foco](#1-Introdução-e-Foco)
  - 1.1 [Oque é React](#11-Oque-é-React)
    - 1.1.1 [Component](#114-Component)
    - 1.1.2 [React](#111-React)
    - 1.1.3 [ReactDOM](#112-ReactDOM)
- 2. [Princípios dos Componentes](#2-Princípios-dos-Componentes)
  - 2.1 [Reusability](#21-Reusability)
  - 2.2 [Configuration](#22-Confiration)
  - 2.3 [Nesting](#23-Nesting)
  - 2.4 [Funcionamentos Básicos](#24-Funcionamentos-Básicos)
  - 2.5 [Boas Práticas nos Componentes](#25-boas-práticas-nos-componentes)
  - 2.5.1 [Configuration variables](#251-configuration-variables)
  - 2.5.2 [ContentDefaultProps](#252-contentdefaultprops)
  - 2.5.3 [Funções Auxiliares no render](#253-funções-auxiliares-no-render)
  - 2.5.4 [Componentes Controlados](#254-componentes-controlados)
  - 2.5.5 [Propriedade Key](#255-propriedade-key)
- 3. [Classe React](#3-Classe-React)
  - 3.1 [Os Princípios Sobre Classe](#31-Os-Princípios-sobre-Classe)
  - 3.2 [Component life cycle](#32-component-life-cycle)
  - 3.3 [Passando informações](#33-passando-informações)
  - 3.4 [Reference](#34-reference)
- 4. [Function Hooks](#4-function-hooks)
  - 4.1 [Os Hooks](#41-os-hooks)
    - 4.1.1 [Primitivos](#411-primitivos-princípais)
      - 4.1.1.1 [useState](#4111-usestate)
      - 4.1.1.2 [useEffect](#4112-useeffect)
      - 4.1.1.3 [useContext](#4113-usecontext)
    - 4.1.2 [Adicionais](#412-primitivos-adicionais)
      - 4.1.2.1 [useRef](#4121-useref)
      - 4.1.2.2 [useReducer](#4122-usereducer)
      - 4.1.2.3 [useDebugValue](#4123-usedebugvalue)
      - 4.1.2.4 [useImperativeHandle](#4124-useimperativehandle)
      - 4.1.2.5 [useLayoutEffect](#4125-uselayouteffect)
      - 4.1.2.6 [useCallback](#4126-usecallback)
      - 4.1.2.7 [useMemo](#4127-usememo)
    - 4.1.3 [Personalizados ou Custom](#413-personalizados)
  - 4.2 [Peculiaridades das Funções](#42-peculiaridades-das-funções)
- 5. [Bibliotecas](#5-blibiotecas)
  - 5.1 [ReactRedux](#51-reactredux)
    - 5.1.1 [Redux](#511-redux)
      - 5.1.1.1 [Introdução ao Redux](#5111-introdução-ao-redux)
      - 5.1.1.2 [Exemplo Redux](#5112-exemplo-redux)
        - 5.1.1.2.1 [Action Creator](#51121-action-creator)
        - 5.1.1.2.2 [Reducer](#51122-reducer)
        - 5.1.1.2.3 [Ciclo](#51123-ciclo)
        - 5.1.1.2.4 [Extra](#51124-extra)
    - 5.1.2 [Integrando React e Redux](#512-integrando-react-e-redux)
  - 5.2 [ReactRouter](#52-reactrouter)
    - 5.2.1 [React-Router-Dom](#521-react-router-dom)
    - 5.2.2 [React-Router-Redux](#522-react-router-redux)

    <br></br>  
    <br></br>  
    <br></br>

# 1. Introdução e Foco

Olá e bem-vindo a apostila de React! Aqui passarei sobre os conceitos que aprendi lendo, assistindo videos e praticando sobre React.

Começarei falando de forma superficial e conforme o andamento irei aprofundando aos poucos

Vamos lá!

## 1.1 Oque é React

React é uma _library_ do JavaScript que permite construir interfaces utilizando em sua maior parte JSX, JS.

Você verá depois mas JSX é uma espécie de HTML misturado com Javascript

Resumindo React traduz Javascript para HTML

E o React faz isso através de uma ferramenta chamada Babel que traduz Javascript moderno e React em um Javascript mais antigo e que pode rodar em várias outras máquinas

O Babel pega todo a programação do Javascript/React seja em arquivos diferentes e passa para um único chamado bundle.js

Se fosse explicar passo a passo de seu funcionamento, eu dividiria em 4 passos:

- 1-Passo -> Usuário pede para acesssar o site
- 2-Passo -> Servidor devolve um html quase vazio
- 3-Passo -> html pede um arquivo chamado bundle.js
- 4-Passo -> Servidor entrega bundle.js que é um arquivo que contem todos os arquivos JavaScript resumidos e escrito em ES5

React então pega uma linguagem de alto nível e transforma para de baixo nível, ele muitas vezes não vai ser performático dentro do JavaScript, porém, ele é muito mais fácil de se organizar e construir coisas

Algumas coisas que valem a pena ser dito são:

- Programar as coisas de forma bagunçada dentro do React é meio que uma quebra no conceito da biblioteca, então é uma boa dica seguir as boas condutas na organização dos códigos e pastas!!
- Quebrar os componentes de forma inteligente, quanto mais inteligente for a sua forma de quebrar os mesmo, maior vai ser seu reaproveitamento de código!!

E para entender tudo isso vamos começar com quatro fundamentos básicos do React!

### 1.1.1 Component

_Component_ é uma função ou classe que tem por finalidade criar e retornar um HTML através de JSX. Além de ser responsável por sua criação ele também é responsável por gerenciar os eventos que acontecem no HTML, como _click_, _focus_, _blur_ etc...

Dentro dos _component_ também podemos usar variáveis javascript em sua construção, isso será abordado melhor no futuro!

JSX basicamente é uma forma facilitada de se usar React, você pode conferir indo no [site do babel](https://babeljs.io/) clickar em try it out e escrever

```javascript
//React JSX
const App = () => {
  return (
    <div>
      <ul>
        <li></li>
        <li></li>
        <li></li>
        <li></li>
      </ul>
    </div>
  );
};
```

e você vera a tradução

```javascript
//Javascript normal
const App = () => {
  return React.createElement(
    "div",
    null,
    React.createElement(
      "ul",
      null,
      React.createElement("li", null),
      React.createElement("li", null),
      React.createElement("li", null),
      React.createElement("li", null)
    )
  );
};
```

**Os dois exemplos a cima se equivalem!**

Existe algumas peculiaridades dentro do JSX e irei destacar as principais

- InlineStyled -> Para se executar um estilo escrito direto no _conponent_ ou _tag_ devemos utilizar um objeto dentro da "tag" style = {{objeto}} o JSX irá pegar o objeto que você passou e tranformar no _InlineStyled_
- Objetos -> Objetos diferentes de listas e diferente das outras variáveis não podem ser transformadas diretamente em texto dentro do JSX, eles tem que se específicar a nível propriedade
- Class -> Por conta da palavra _class_ do Javascript foi mudado a _class_ do HTML para className para não bugar o Javascript
- for -> For é uma propriedade de _tag_ do HTML que envia o click para um terceiro de mesmo ID, porém, também em JavaScript é o laço de reptição então usamos `htmlfor` dentro do JSX

**OBS: Essas ocorrências de palavras cruzadas como for e class vão acontecer algumas vezes!!! Fique esperto**

Agora vamos focar nas duas principais partes do React o React e React-DOM

### 1.1.2 React

React é uma parte da biblioteca que cria e trabalha a ligação entre os _component´s_ ele é chamado de reconciliador ou _reconciler_

Por exemplo toda vez que um _component_ chamar outro é o React que vai realizar esse link entre _component_

### 1.1.3 ReactDOM

ReactDOM é a parte que pega os JSX e cria os HTML ele é chamado de renderizador ou _renderer_

A função bem famosa do reactDOM é

```javascript
ReactDOM.render(<App />, document.getElementbyID("root"));
```

ela é quem faz a renderização do _component_

Existe também outra função muito importante do `ReactDOM` que é a `reactPortal`, essa função serve para caso precise invocar um componente fora do 'contexto' que ele está sendo criado

Então imagine você está trabalhando em um componente dentro de diversas _tags_ e você deseja criar um componente que tem o tamanho da tela, como um _modal_, você infrentará algumas dificuldades utilizando o fluxo normal do React

Pensando em evitar _bugs_ e dificuldades você pode utilizar o `createPortal` dessa forma:

Primeiro no seu HTML deve criar uma `div` como a root

```html
<div id="portal"></div>
```

depois chamar em algum lugar a função `createPortal`

```javascript
ReactDOM.createPortal(<Modal />, document.getElementbyID("portal"));
```

**OBS: Isso fará mais sentido no futuro!! Não se preocupe agora**

# 2. Princípios dos Componentes

Dentro do React nós buscamos algumas qualidades para todos os componentes. Essas qualidades são oque irão trazer maior performance e facilidade para mexer no seu código!

E iremos abordá-las agora

## 2.1 Reusability

Ou reusabilidade é a habilidade de um componente de ser utilizado em vários lugares diferentes. Por exemplo um botão de site, eles muitas vezes são bem parecidos, é preciso ficar criando eles na mão toda vez? colocando classe, id, submit etc etc?

A reposta no React é não, podemos criar um componente Botão que sempre criar-rá, usando JSX o HTML!

Então vamos ao exemplo baixem o npm e rode o comando no seu cmd

    sudo apt install npm

Caso não saibam como instalar

    npx create-react-app myapp

Depois abra o arquivo gerado em sua IDLE e apague a pasta SRC e e crie uma nova

Vamos simular um comentário de um post com foto, nome, horário e texto. Não iramos utilizar a imagem por enquanto.

Crie um arquivo dentro da nova pasta src chamado CommentDetail.js ou CommentDetail.jsx

e escreva:

```javascript
import React from "react";

const CommentDetail = () => {
  return (
    <div className="ui container comments">
      <div className="comment">
        <a href="/" className="avatar">
          <img alt="avatar" src="" />
        </a>
        <div className="content">
          <a href="/" className="author">
            Luís
          </a>
          <div className="metadata">
            <span className="metadata">10/10/2010 15:00:56</span>
          </div>
          <div className="text">Boa apostila cara! :)</div>
        </div>
      </div>
    </div>
  );
};

export default CommentDetail;
```

Por exemplo toda vez que quisermos criar um componente de comentário apenas precisamos chamar esse cara! o único problema é que ele não é configurável, ou seja ele não tem a capacidade de ser alterado para cada situação

E com isso vamos ao próximo ponto!

## 2.1 Configurable

Para resolvermos esse problema de configuração devemos usar um atributo dos componentes do React chamado **propriedades**, ele entrará como uma variável e virá no formato de objeto e sera passado dentro das tags do JSX. Fica um pouco dificíl entender sem o código então bora lá!

```javascript
import React from "react";

const CommentDetail = (props) => {
  // recebendo props     *
  return (
    <div className="ui container comments">
      <div className="comment">
        <a href="/" className="avatar">
          <img alt="avatar" src={props.avatar} /> // utilizando o objeto
        </a>
        <div className="content">
          <a href="/" className="author">
            {props.author}
          </a>
          <div className="metadata">
            <span className="metadata">{props.when}</span>
          </div>
          <div className="text">{props.text}</div>
        </div>
      </div>
    </div>
  );
};

export default CommentDetail;
```

Caso você passe apenas o nome de uma propriedade sem valor ela será `true`

Uma nota, dentro do React podemos utilizar {chaves} para adicionar código javascript dentro do JSX

Agora nosso componente consegue ser configurável, porém, e se eu precisar fazer algo maior? e precisar deste componente? 

Bom ai vamos a ultima qualidade

## 2.3 Nesting

_Nesting_ é a habilidade do componente de poder obter outro componente, por exemplo vamos imaginar que nós precisamos que um comentário seja aprovado pelo dono do _post_, nós iriamos criar o componente contendo tudo?? NÃO!!!! Aqui o exemplo

```javascript
import React from "react";

const ApprovalCard = (props) => {
  return (
    <div className="ui card">
      <div className="content">{props.children}</div>
      <div className="extra content">
        <div className="ui two buttons">
          <div className="ui basic green button">Approve</div>
          <div className="ui basic red button">Reject</div>
        </div>
      </div>
    </div>
  );
};

export default ApprovalCard;
```

Mas cara ai só tem o `props.children`... Exato! Quando passamos filhos para um componente ele vai direto para para essa propriedade children dentro de propriedades ou `props`.

Mas como isso funcionaria? o React do jeito que está agora não roda nada!

Bom vamos continuar e mostrarei isso já

## 2.4 Funcionamentos Básicos

Bom lembra que eu falei sobre o ReactDOM.render? Então iremos utilizar ele aqui, e para podemos utilizar esses componentes que criamos iremos criar um arquivo chamado index.js esse nome é por padrão o arquivo que o React irá procurar para rodar.

Isso pode ser alterado no package.json, mas isso eu abordarei depois

Então vamos para o code

```javascript
// Import the React and ReactDOM libraries
import React from "react";
import ReactDOM from "react-dom";
// import Componenetes que criamos
import CommentDetail from "./CommentDetail";
import ApprovalCard from "./ApprovalCard";
// blibioteca faker para simular imagens nomes etc
import faker from "faker";

// Create a react component
const App = () => {
  return (
    <div className="ui container comments">
      // Exemplo dde como o nesting funciona
      <ApprovalCard>
        <h4>Tem alguem ai?</h4>
        Ola? tudo bem? você tem mesmo certeza?
      </ApprovalCard>
      // Exemplo de um comentário dentro de uma box de aprovação
      <ApprovalCard>
        <CommentDetail
          author="Sam"
          text="Holyglory of god"
          when={new Date().toLocaleString()}
          avatar={faker.image.avatar()}
        />{" "}
      </ApprovalCard>
      // Mostrando como esse código pode ser reutilizado
      <ApprovalCard>
        <CommentDetail
          author="Alex"
          text="that was sick!"
          when={new Date().toLocaleString()}
          avatar={faker.image.avatar()}
        />
      </ApprovalCard>
      <ApprovalCard>
        <CommentDetail
          author="Jane"
          text="Nice blog my friend"
          when={new Date().toLocaleString()}
          avatar={faker.image.avatar()}
        />
      </ApprovalCard>
    </div>
  );
};

// Renderizando os componenetes
ReactDOM.render(<App />, document.getElementById("root"));
```

Então lembra dos `props`? eles estão sendo passados pelos valores dentro do componente, é só escrever nomevar=value.

Também vale voltar e olhar o funcionamento de _export_ e _import_, esse que está no code é o básico! Irei aprofundar mais tarde conforme for necessário

Neste exemplo eu uso uma biblioteca chamada faker, que pode ser instalada através do comando

    npm install --save faker

Basicamente oque ele faz é gerar imagens, textos, nomes, endereços aleatórios facilitando o desenvolvimento

Também estou usando `semantic-ul` para utilizar o mesmo você deve ir [na página do cdn](https://cdnjs.com/libraries/semantic-ui) e pegar o link que termina com `semantic.mim.ccs` depois basta ir na pasta `public`, ir no arquivo index.html e fazer o link do arquivo a seu HTML. Exemplo:

    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/semantic-ui/2.4.1/semantic.min.css" />

E também podemos ver como se passar um componente filho, que não precisa ser exatamente um JSX, pode também ser um HTML. Agora vá no diretório de sua pasta e escreva npm start e veja seu projeto funcionando!

## 2.5 Boas Práticas nos Componentes

Ok agora que sabemos como codar um componente vou passar sobre como fazer isso bem! Primeiro irei falar teoricamente sobre essas características e depois irei mostrar um exemplo para vocês poderem entender

Essas boas práticas existem nos dois tipos de componentes funções e classes, não fique preso na sintax agora sobre _state_, componenete classe eu vou explicar depois

Vamos começar entendendo a vida do componente

### 2.5.1 Configuration variables

Crie variáveis constantes para quando seus objetos tiver duas ou mais formas de se apresentar como por exemplo, uma pessoa faz uma prova dentro de sua aplicação e dependendo da nota você mostra um texto e imagem diferente, invés de fazer `if` varias vezes podemos criar objetos que simbolizem o resultado final

Isso facilita muito a leitura e aqui está um exemplo

```javascript
const seasonCofing =  {
  aproved: { text: "That was Great!", iconClass: "ThumbIcon" },
  reproved: { text: "Oh, Dam!", iconClass: "SadIcon" },
};

// Desestruturação do objeto props
class Season extends React.Component {
  render(){
    let resultado = 'reproved';
    if(nota > 6)
      resultado = 'aproved'
    resultado = seasonConfig[resultado]
    return(
      <p>{resultado.text}</p>
      <i nameClass={resultado.iconClass}></i>
    );
  }
}
```

### 2.5.2 Content.defaultProps

Quando criar um componente depois de sua instanciação, vincule um atributo a ele chamado `defaultProps` e dentro dele coloque um `props` default, isso fará que seus objetos funcionem mesmo sem colocarem informações nele

Por exemplo um _loader_ com texto base sendo _loading_ e você pode mudar ele usando o `props` do componente

```javascript
import React from "react";

const Loading = (props) => {
  return <div>{props.message}</div>;
};

Loading.defaultProps = {
  message: "Loading...",
};

export default Loading;
```

### 2.5.3 Funções Auxiliares no render

Dentro da função `render` ou `return` da função tente não colocar condicionais, crie funções auxiliares para facilitar a envelopamento de seus blocos de JSX

```javascript
import React from "react";
import ReactDOM from "react-dom";
import ApprovalComponent from "./ApprovalComponent"; // Apenas para exemplo
import RepprovalComponent from "./RepprovalComponent"; // Apenas para exemplo

class App extends React.Component {
  auxRender() {
    if (this.props.approved) return <ApprovalComponent />;
    return <RepprovalComponent />;
  }

  render() {
    return <div>{this.auxRender()}</div>;
  }
}
ReactDOM.render(<App />, document.getElementById("root"));
```

Isso permite que você possa fazer coisas em volta desses blocos de JSX com muita mais facilidade

Apenas para facilitar a visualização, imagina que invés de apenas duas `div` teríamos uma cadeia gigante de JSX que pode se repetir entre as duas decisões do _if_, teríamos que repetir tudo se não usássemos uma função para tirar a lógica do _render_ e envelopar exatamente oque queriamos que fosse mostrado

```javascript
import React from "react";
import ReactDOM from "react-dom";
import ApprovalComponent from "./ApprovalComponent"; // Apenas para exemplo
import RepprovalComponent from "./RepprovalComponent"; // Apenas para exemplo

class App extends React.Component {
  render() {
    if (this.props.approved)
      return (
        <div>
          <ApprovalComponent />
        </div>
      );
    return (
      <div>
        <RepprovalComponent />
      </div>
    );
  }
}
ReactDOM.render(<App />, document.getElementById("root"));
```

Então evite ao máximo lógica de programação no `render`

### 2.5.4 Componentes Controlados

Existe dentro do React um termo para objetos controlados e não controlados. A diferença entre eles é aonde a informação está alocada. No caso dos objetos controlados, a informação se encontra dentro do React, no caso dos não controlados se encontra dentro do DOM HTML apenas

E no caso quando estamos programando no React sempre vamos querer manter os componente sobre nosso controle

```javascript
import React from "react";

class SearchBar extends React.Component {
  state = { term: "" };

  render() {
    return (
      <div className="ui segment">
        <form className="ui form">
          <label>Image Search:</label>
          <input
            type="text"
            value={this.state.term}
            onChange={(e) => this.setState({ term: e.target.value })}
          />
        </form>
      </div>
    );
  }
}

export default SearchBar;
```

Por exemplo esse componente tem sobre seu controle a informação que está dentro do _value_ do _input_, isso facilita para pegar o valor do componente, no caso não precisaríamos fazer uma consulta ao HTML com algum `document.querySelector()`

um exemplo do mesmo objeto porém sem controle

```javascript
import React from "react";

class SearchBar extends React.Component {
  render() {
    return (
      <div className="ui segment">
        <form className="ui form">
          <label>Image Search:</label>
          <input type="text" />
        </form>
      </div>
    );
  }
}

export default SearchBar;
```

### 2.5.5 Propriedade Key

Esta propriedade é pedida através de _warning_ pelo React quando se usa uma lista de componentes. Isso ocorre pois com a propriedade _key_ do React consegue mapear e carregar a lista de componentes usando menos recursos computacionais.

```javascript
import ReactDOM from "react-dom";
import React from "react";

class NumberInput extends React.Component {
  state = { term: "" };

  onFormSubmit = (event) => {
    event.preventDefault();

    this.props.onSubmitInput(this.state.term);
  };

  render() {
    return (
      <div>
        <form onSubmit={this.onFormSubmit} className="ui form">
          <label>Choose a number:</label>
          <input
            type="text"
            value={this.state.term}
            onChange={(e) => this.setState({ term: e.target.value })}
          />
        </form>
      </div>
    );
  }
}

const List = (props) => {
  const numbers = props.numbers.map((number) => {
    return <p key={number}>{number}</p>;
  });
  return <div className="image-list">{numbers}</div>;
};

class App extends React.Component {
  state = { numbers: [] };

  onSubmitInput = (num) => {
    const listNumbers = [];

    for (let cont = 0; cont <= num; cont++) {
      listNumbers.push(cont);
    }
    this.setState({ numbers: listNumbers });
  };

  render() {
    return (
      <div>
        <NumberInput onSubmitInput={this.onSubmitInput} />
        <List numbers={this.state.numbers} />
      </div>
    );
  }
}

ReactDOM.render(<App />, document.querySelector("#root"));
```

# 3. Classe React

Vimos na maior parte até agora componentes de funções e poucas classes, porém, as funções são "limitadas" perante as classes existem diversas funcionalidades que as classes tem, como _state_, _life events_ etc...

Dentro do React hoje em dia podemos fazer isso tanto por funções usando o sistemas de _hook_, porém, é mais fácil nós começarmos pela alteração feita pela classe

Porém antes de abordarmos diretamente o conteúdo sobre as funcionalidades da classe vamos falar antes sobre os princípios básicos de uma classe

## 3.1 Os Princípios Sobre Classe

Os princípios sobre classe são:

- Ela precisa ser uma `class` javascript
- Ela precisa extender `React.Component`
- Ela precisa ter uma função `render()` que volta JSX
- O props da classe é inseria pelo `constructor()`, e caso você precisa mexer no construtor do objeto "ou seja qualquer programação antes de voltar o JSX" e precise abrir o `constructor()` deve escrever `super(props)` dentro do mesmo
- Existe uma variável dentro das classes que é inicializada dentro do _contructor_ chamada **EXATAMENTE** `state`, está palavra é padrão dentro das classes do React, e ela serve para guardarmos dentro de um **OBJETO** informações úteis para o funcionamento da classe
- A variável `state` não pode ser alterar diretamente a não ser na sua inicialização dentro do construtor, qualquer alteração tem de ser feita em uma função chamada `setState()`, essa função vem de `React.Component` e ela é responsável por alterar o estado e também de chamar a função render novamente

Com esses pontos gostaria de mostra um funcionamento a vocês, dentro de index.js:

```javascript
import React from "react";
import ReactDOM from "react-dom";

class App extends React.Component {
  constructor(props) {
    super(props);

    this.state = { sec: 0 };

    setInterval(() => {
      this.setState({ sec: this.state.sec + 1 });
    }, 1000);
  }

  render() {
    return <div>Seconds: {this.state.sec}</div>;
  }
}
ReactDOM.render(<App />, document.getElementById("root"));
```

Pronto temos uma classe que nos entrega um contador de segundos!!

**OBS: Verifique como o setState funciona, recebendo um objeto contendo a chave e o valor que você deseja mudar!**

Só para ter certeza que você entendeu oque acontece nesse código é

JavaScript carrega -> Classe é instanciada usando `React.Component` -> `constructor` é executado -> `state` é criado -> interval é criado -> JSX é gerado no _render_ -> interval acontece -> JSX é gerado no _render_ ...

## 3.2 Component life cycle

Dentro da classe existe uma sequência que os componentes seguem e essa sequência é:

- constructor -> esta etapa inicia o objeto, nele fica a inicialização das variáveis por exemplo o state, normalmente não colocamos código crú aqui
- render -> a função obrigatória do componente classe, serve para retornar JSX
- componentDidMount -> função executa uma vez depois que o objeto é renderizado serve para _data loading_, seria aqui que colocaríamos o código crú
- componentDidUpdate -> função executa toda vez que o _state_ é atualizado ele é chamado e depois acontece o `render` de novo
- componentWillUnmount -> função que executa depois que um componente vai ser removido, é utilizado para limpar o objeto e ou remover ele

Por exemplo lembra daquele componente de classe que utilizamos para contar segundos? podemos alterar ele para este novo formato e dar um _update_

```javascript
import React from "react";
import ReactDOM from "react-dom";

class App extends React.Component {
  state = { sec: 0 , interval= false}; // Podemos criar o state assim também
  // Babel faz o constructor automáticamente para nós
  componentDidMount() {
    const interval = setInterval(() => {
      this.setState({ sec: this.state.sec + 1 });
    }, 1000);
    this.setState({interval})
  }

  componentWillUnmount(){
    clearInterval(this.state.interval)
  }

  render() {
    return <div>Seconds: {this.state.sec}</div>;
  }
}
ReactDOM.render(<App />, document.getElementById("root"));
```

De acordo com as boas práticas devemos seguir essa sequência, não vai alterar o funcionamento muitas vezes, porém, mantem o código organizado

Existem outros pontos da vida de um componente eles não são muito utilizados, mas só para deixar aqui eles aqui caso algum dia você precise já sabe o básico ou pelo menos o nome

- shouldComponentUpdate
- getDevidedStateFromProps
- getSnapshotBeforeUpdate

## 3.3 Passando Informações

Existe duas formas que eu conheço que se passa informação de um componente pai para o filho, `props` ou `context`

Agora gostaria de fazer uma enfase sobre a forma mais simples de se passar informação de um componente pai para um filho `props`

### 3.3.1 Props

Se você já ta entendendo React, vai perceber que estou falando sobre a configuração do componente, a que sitei antes no capítulo [Configurable](#21-configurable)

É bem simples passar a informação de um componente pai para o filho

```javascript
import React from "react";
// Pegando as informações passadas no componenete pai
const ComponentChildren = (props) => {
  return <div>{props.info + props.info2}</div>;
};

class ComponentFather extends React.Component {
  render() {
    return (
      <div>
        {/** Inserindo as  informações para o componenete filho**/}
        <ComponentChildren info="val1" info2="val2" />
      </div>
    );
  }
}
```

Mas e para passar de filho para pai? Ai as coisas podem começar a ser um pouco mais desafiadoras

Um exemplo é fazermos isso através de _handlers_, basicamente criar uma função no componente pai e passar a referência da função para o filho e passar como input da função os valores do filho para o pai

```javascript
import React from "react";
import SearchBar from "./SearchBar";

class App extends React.Component {
  onSearchSubmit(term) {
    console.log(term);
  }

  render() {
    return (
      <div>
        <SearchBar onSubmit={this.onSearchSubmit} />
      </div>
    );
  }
}

class SearchBar extends React.Component {
  state = { term: "" };

  onFormSubmit = (event) => {
    event.preventDefault();

    this.props.onSubmit(this.state.term);
  };

  render() {
    return (
      <div>
        <form onSubmit={this.onFormSubmit}>
          <label>Image Search:</label>
          <input
            type="text"
            value={this.state.term}
            onChange={(e) => this.setState({ term: e.target.value })}
          />
        </form>
      </div>
    );
  }
}
```

Neste exemplo podemos ver que no componente pai ou `App` é passado a indentação da função `onSearchSubmit` e dentro do filho recebo e coloco ela dentro do _form submit_, então toda vez que o botão disparar o _submit_ do _form_ essa função será chamada e disparada dentro do componente pai. O valor vai viajar de um componente para o outro através do _input_ do valor na função

### 3.3.2 Context

Dentro do React de forma nativa nós podemos passar qualquer informaçao de um componente pai para qualquer componente filho através do _context_, quando eu digo qualquer componente filho eu quero dizer que, tanto os filhos diretos quantos o "netos" podem ser acessados

Pelo formato do Contexto você pode passar informações através de um valor _default_ ou por um componente chamado `Provider` e pode receber por dois jeitos também, por `this.context` e `Consumer`

O primeiro passo para utilizar o contexto é criar-lo

```javascript
import React from 'react';

const Context = React.createContext('english');

export default Context

```

Com esse código estamos criando nosso contexto e colocando ele como valor inicial de `'english'`

Tambem podemos criar uma classe que utiliza o contexto e devolve seu componente filho envelopado pelo contexto do pai


```javascript
export class LanguageStore extends React.Component {
  state = {language : 'english'};

  onLanguageChange = language => {
    this.setState({ language });
  };

  render() {
    return (
      <Context.Provider
        value={{ ...this.state, onLanguageChange: this.onLanguageChange }}
      >
        {this.props.children}
      </Context.Provider>
    );
  }
}
```

Por exemplo, nessa classe nós recebemos do `props` um componente filho e o envelopamos em um Context.Provider, isso irá passar para o componente filho o valor que estiver dentro da propriedad `value` do `Context.Provider`

Mas e agora que colocamos este valor, como podemos retirar??

Bom caso você utiliza apenas um contexto você pode utilizar dentro do `this` a propriedade `context`

```javascript
this.context.prop
```

Agora caso exista mais de um contexto ai tera que usar o `Comsumer`

```javascript
import React from 'react';
import LanguageContext from '../contexts/LanguageContext';
import ColorContext from '../contexts/ColorContext';

class Button extends React.Component {
  renderSubmit(language) {
    return language === 'english' ? 'Submit' : 'Voorleggen';
  }

  render() {
    return (
      <button className={`ui button`}>
        <LanguageContext.Consumer>
          {({ language }) => this.renderSubmit(language)}
        </LanguageContext.Consumer>
      </button>
    );
  }
}

export default Button;

```

Contexto não é muito utilizado no React devido a existencia de uma ferramenta muito mais completa e facil de usar chamada Redux, irei abordala mais a frente na apostila então apenas tenha noção que existe contexto

## 3.4 Reference

Quando queremos usar referência nos objetos do HTML podemos utilizar uma função do React chamada 'createRef', isto cria um _link_ do React para o HTML, assim criando dentro do componente uma forma de acessar as propriedades da _tag_ gerada dentro do HTML como altura, largura, visibilidade, se já foi carregado etc...

**OBS: não use ele como prioridade para criar _listeners_**

Vamos para um exemplo, criar um componente que muda a altura da imagem de acordo com a altura da imagem que é carregado

```javascript
class ImageAutoHeight extends React.Component {
  constructor(props) {
    super(props);

    this.state = { height: 0 };
    // Cria a referência do Componenete com a tag DOM
    this.imageRef = React.createRef();
  }
  // Quando carregado a primeira vez o será colocado um listener no load
  componentDidMount() {
    this.imageRef.current.addEventListener("load", this.setHeight);
  }
  // Quando o load da imagem for finalizado será chamado essa função
  // Que por sua vez seta o valor do state da altura e faz redenrizar dnv
  // o componente
  setHeight = () => {
    const height = this.imageRef.current.clientHeight;
    this.setState({ height });
  };

  render() {
    return (
      <div style={{ height: `${this.state.height}px` }}>
        <img ref={this.imageRef} alt={"a"} src={someurl} />
      </div>
    );
  }
}

export default ImageAutoHeight;
```

Agora que passamos pelo básico do formato componente por classe irei abordar o formato por funções

Como eu disse, antigamente as funções eram bem mais limitas do que as classes, porém, hoje em dia com os _hooks_ podemos utilizar funções como _state_, _ref_ e muitas outras funções das classes nas funções

Uma coisa que vale a pena falar é que não existe um uma forma de se programar melhor que a outra, é tudo questão de gosto e particularidade do projeto. Por exemplo a funções podem ser mais rápidas de escrever, porém, as classes são mais organizadas

Chega de enrolação bora paras as funções!!

# 4. Function Hooks

Dentro do React existe um sistema chamado _Hook_, o mesmo da a possibilidade de componentes funções terem as mesmas funções que os componentes classe oque da como produto uma forma totalmente diferente de se criar componentes

## 4.1 Os Hooks

Aprofundando dentro deste sistema veremos que existem _hook_ primitivo e personalizado ou _custom_

O _hook_ primitivo é aquele que tem como uma única funcionalidade, por exemplo, `useState`, de simular o objeto `state` da classe

Dentro dos primitivos existem os mais utilizados, e alguns que são para casos bem específicos, eu irei separar aqui em primitivos, adicionais e personalizados e iremos abordá-los separadamente, seguindo a ordem que foi citado

### 4.1.1 Primitivos Principais

São os _hooks_ mais básicos e que são normalmente mais presentes nos códigos

Agora vamos entrar no detalhe sobre cada um dos primitivos

#### 4.1.1.1 useState

Este _hook_ quando instanciado recebe em sua função um valor que será o inicial. Ao mesmo tempo provê uma lista contendo dois valores, o primeiro uma referência para o valor inicial e o segundo uma referência para uma função que altera o valor da primeira

Quando o segundo valor é executado o componente será redenrizado novamente, vamos ao exemplo

```javascript
import React, { useState } from "react";

function Counter({ initialCount }) {
  const [count, setCount] = useState(initialCount);
  return (
    <>
      Count: {count}
      <button onClick={() => setCount(initialCount)}>Reset</button>
      <button onClick={() => setCount((prevCount) => prevCount - 1)}>-</button>
      <button onClick={() => setCount((prevCount) => prevCount + 1)}>+</button>
    </>
  );
}
```

Apenas um parentese diferente do _state_ da classe o do _hook_ não faz o _merge_ automático de um objeto

A solução é fazer o merge através de uma função ou usar o reducer

```javascript
//Exemplo Função para executar merge
setState((getState) => {
  return { ...getState, ...newState };
});
```

Tome cuidado também na hora de criar o `useState`, pois ele não espera para criar, então só inicialize com o dado carregado

Ultimo aviso, caso você use o `setState` e o valor for o mesmo o `useState` não vai recarregar os objetos pai e filhos, pois por padrão o React não vai verificar tudo afim de guardar recursos. Porém caso seja do seu desejo este funcionamento verifique o `useMemo`

#### 4.1.1.2 useEffect

Este _hook_ simula o lifecycle que vimos nos componentes classes. A forma de importar ele é a mesma do `useState`

```javascript
import { useEffect } from "react";
```

Basicamente ele recebe dois valores, uma função que contem um bloco de código que executará, já o segundo valor é oque determina quando a primeira função irá executar

O segundo valor pode ser três valores:

- Nada -> executará a função quando o componente for renderizado e todas as alterações posteriores
- [val1, val2] -> executará a função quando o componente for renderizado e todas as vezes que as variáveis passadas na lista forem alteradas
- [] -> executará a função apenas quando o componente renderizar

A função do primeiro valor pode retornar outra função que nós denominamos de _cleaner_, essa função serve para caso você precise limpar algo entre um _effect_ e outro. O funcionamento dos ciclos é dado em 4 passos:

- _Effect_ é chamado e executa o código
- O _return_ é execudado na função e retorna a função _cleaner_
- A função _cleaner_ fica salva esperando a próxima execução do _effect_
- Quando o _effect_ vai ser disparado, antes é executado o _cleaner_

Outro ponto sobre o primeiro valor é que o mesmo não pode ser uma função `async`, porém, pode passar uma função que contem uma função `async` e chama-la, ou uma IIFE asincrona ou utilizar _promise_

Por exemplo imagina um componente `Search` que demonstra uma lista com o resultado da pesquisa de um _input_, e o mesmo tem um _hook_ de `useState` que controla o valor. Temos outro _hook_ da mesma natureza, que por sua vez, controla o resultado da pesquisa. Como iriámos efetuar a pesquisa em si?

Primeiro iriamos chamar o `useEffect`, passando as duas variáveis.

A primeira seria uma função normal ou _arrow function_ que fará um _get_ em outra página contendo as informações da pesquisa

O segundo valor será uma lista contendo o valor de um _hook_ de `useState` que será o valor que que queremos pesquisar, que iria dentro do get o _input_

Quando o valor da variável que passamos for alterada essa função será chamada e irá utilizar outro _hook_ de `useState` entregando o resultado do _get_ e renderizando novamente o componente

```javascript
//aqui estão as três formas que falei sobre
//sincronizar as funções dentro do useEffect
// term é o valor do input

// Criando uma função asyncrona
useEffect(() => {
  const search = async () => {
    const { data } = await axios.get(); //apenas para fingir
    setResults(data.query.search);
  };
  if (term) search();
}, [term]);

// IIFE asyncrona
useEffect(() => {
  if (term)
    (async () => {
      const { data } = await axios.get(); //apenas para fingir
      setResults(data.query.search);
    })();
}, [term]);

// Promise
useEffect(() => {
  const search = () => {
    axios.get().then((response) => {
      setResults(response.query.search);
    }); //apenas para fingir
  };
  if (term) search();
}, [term]);
```

Existe um adendo que todas as variáveis de fora que são utilizadas dentro do `useEffect` **devem**, estar dentro da lista do segundo valor, então preste atenção em como utilizar este _hook_

Por exemplo imagina o componente anterior a pesquisa seria chamada a cada vez que o _input_ fosse alterado. Agora queremos colocar uma condição adicional para fazer a pesquisa, o usuário teria que parar de digitar por um segundo para fazer a pesquisa então agora escrevendo o código completo como que se deve utilizar o `useEffect`

```javascript
// Imports
import React, { useState, useEffect } from "react";
import axios from "axios";

//Exportando a função do search
export default () => {
  // Criando os hooks state
  const [term, setTerm] = useState("programming");
  const [debounchedTerm, setDebounchedTerm] = useState("programming");
  const [results, setResults] = useState([]);

  // Inicializando o hook effect
  // este é para verificar se o usuário parou de digitar
  useEffect(() => {
    const timerId = setTimeout(() => {
      setDebounchedTerm(term);
    }, 1000);

    return () => {
      clearTimeout(timerId);
    };
  }, [term]);

  // Já este é para fazer a pesquisa em sí
  useEffect(() => {
    const search = async () => {
      const { data } = await axios.get("https://en.wikipedia.org/w/api.php", {
        params: {
          action: "query",
          list: "search",
          origin: "*",
          format: "json",
          srsearch: debounchedTerm,
        },
      });
      setResults(data.query.search);
    };
    if (debounchedTerm) search();
  }, [debounchedTerm]);

  // Renderizar a resposta
  const renderedResults = results.map((result) => {
    return (
      <div key={result.pageid} className="item">
        <div className="right floated content">
          <a
            className="ui button"
            href={`https://en.wikipedia.org?curid=${result.pageid}`}
          >
            GO
          </a>
        </div>
        <div className="content">
          <div className="header">{result.title}</div>
          <span dangerouslySetInnerHTML={{ __html: result.snippet }}></span>
        </div>
      </div>
    );
  });

  // Entregar o componente completo
  return (
    <>
      <div className="ui form">
        <div className="field">
          <label>Enter Search term</label>
          <input
            className="input"
            value={term}
            onChange={(e) => {
              setTerm(e.target.value);
            }}
          />
        </div>
      </div>
      <div className="ui celled list">{renderedResults}</div>
    </>
  );
};
```

Perceba que o _input_ altera o valor do _hook_ `term`, ao alterar o primeiro `useEffect` da um tempo de 1 segundo de espera para realizar a troca para a segundo _hook_ de _state_, que este por sua vez quando é alterado puxa um segundo _hook_ de _effect_ que faz a pesquisa dos valores com _get_ numa API do Wikipédia volta o valor e chama uma renderização do componente

Caso queira estilo coloque o CDN do semantic-ui

#### 4.1.1.3 useContext

### 4.1.2 Primitivos Adicionais

Esses _hooks_ também são primitivos, porém, o uso deles é mais situacional

#### 4.1.2.1 useRef

Este _hook_ faz referência do objeto no DOM ao componente React, você acessa a referencia direto pelo objeto Javascript do mesmo. Ela é boa para

- Gerenciamento de foco, seleção de texto e reprodução de mídia
- Ativar _hook_ de animações
- Integrar bibliotecas JavaScript com DOM

O `useRef` só pode ser utilizado depois da primeira renderização do componente, isso de deve ao fator de não existir DOM antes disso

```javascript
function TextInputFocus() {
  const inputRef = useRef();

  const onButtonClick = () => {
    inputRef.current.focus();
  };

  return (
    <>
      <input ref={inputRef} type="text" />
      <button onClick={onButtonClick}>Focus the input</button>
    </>
  );
}
```

#### 4.1.2.2 useReducer

#### 4.1.2.3 useDebugValue

#### 4.1.2.4 useImperativeHandle

#### 4.1.2.5 useLayoutEffect

#### 4.1.2.6 useCallback

#### 4.1.2.7 useMemo

Caso eu não tenha explicado algum _hook_ você pode conferir na [própria páginas deles](https://reactjs.org/docs/hooks-reference.html)

### 4.1.3 Personalizados

Já o _hook_ personalizao não se trata de uma função já programada, se trata sobre criar um _hook_ específico para a aplicação

Todo _hook_ personalizado tem pelo menos um _hook_ primitivo

É a segunda melhor forma para se reutilizar código, vindo atrás apenas dos componentes

Para criar seus _hooks_ personalizados requer um pouco de prática, pois, tem que se entender sobre os propósitos e fluxos de uma aplicação. Eu fiz um curso muito bom, inclusive o qual eu uso como principal inspiração para essa apostila aonde eu aprendi os quatros passos para se criar um _custom hook_

Apenas para esclarecer o link do curso estará no final do texto. Agora eu darei meu jeito aos quatros passos

- Primeiro passo é identificar qual é o propósito do seu código, entender oque ele tem que fazer, e separar eles por pequenos propósitos
- Segundo é identificar quais são os _inputs_ desses códigos já separados
- Depois verificar o processo e identificar os _outputs_
- E por último devemos separar os códigos em funções e verificar se os _inputs_ e _outpus_ são os mesmos

Só lembrando que os _custom hooks_ devem focar na quantidade menor possível de propósito, para que seja mais facil de reutilizá-los

Vamos aos exemplos

```javascript
import { useState, useEffect } from "react";
import youtube from "../apis/youtube";

const useVideos = (defaultSearchTerm) => {
  const [videos, setVideos] = useState([]);

  useEffect(() => {
    search(defaultSearchTerm);
  }, [defaultSearchTerm]);

  const search = async (term) => {
    const response = await youtube.get("/search", {
      params: {
        q: term,
      },
    });

    setVideos(response.data.items);
  };

  return [videos, search];
};

export default useVideos;
```

Este é um _hook_ personalizado para realizar _request_ na api do Google e o faz uso de dois _hook_, por padrão do React é aconselhável utilizar a mesma termologia do `useHook` por exemplo e de retornar uma lista contendo os dois valores normais de um _hook_

## 4.2 Peculiaridades das Funções

Bom agora que passamos pelo _hook_ vamos falar sobre a sintaxe, quem foi esperto já pode ter visto nos exemplos que já foram mostrados, porém, vamos repassar tudo certinho

Os componentes funções diferentemente dos de classes, tem um contexto diferente, devido a exatamente ao fato de serem funções

Isso gera um problema, pois não podemos criar _link_ direto a função no HTML, pois se não ele irá executar de uma vez quando o JSX for criado

A forma de resolver é envelopando as funções em uma _arrow function_, pois assim a mesma irá rodar na criação do JSX entregando função que você deseja no JSX

Lembre de trocar as funções normais por _arrow functions_, isso pois as funções normais tem o escopo de quem a executa elas, já as _arrow functions_ tem o escopo daonde são criadas

```javascript
import React, { useState } from "react";

class App extends React.Component {
  state = { term: "" };

  onFormSubmit(ev) {
    ev.preventDefault();
    console.log("oi");
  }

  render() {
    return (
      <div className="ui segment">
        <form onSubmit={this.onFormSubmit} className="ui form">
          <label>Image Search:</label>
          <input
            type="text"
            value={this.state.term}
            onChange={(e) => this.setState({ term: e.target.value })}
          />
        </form>
      </div>
    );
  }
}

const App2 = () => {
  const [term, setTerm] = useState("");

  const onFormSubmit = (ev) => {
    ev.preventDefault();
    console.log("oi");
  };

  return (
    <>
      // Curiosidade -> React.Fragment
      <form onSubmit={(ev) => onFormSubmit(ev)} className="ui form">
        <div className="field">
          <label>Enter Search term</label>
          <input
            className="input"
            value={term}
            onChange={(e) => {
              setTerm(e.target.value);
            }}
          />
        </div>
      </form>
    </>
  );
};
```

Agora que entendemos React de uma forma mais ampla vamos passar por algumas bibliotecas que podem auxiliar você em seu desenvolvimento

# 5. Bibliotecas

Bom agora iremos entrar nas integrações que o React pode executar com outras bibliotecas que podem ajudar seu código de formas diferentes

## 5.1 ReactRedux

ReactRedux é uma _library_ que auxilia a construção de aplicações complexas utilizando o modelo Redux

O modelo Redux não é algo exclusivo do React, porém, com a forma que o mesmo funciona sua dupla com Redux ficou bem famosa

Basicamente o Redux faz a curva do aprendizado ser mais constante, por exemplo, no começo criar uma aplicação com Redux é mais dificil doque sem, porém, com o passar do crescimento do projeto a complexabilidade não cresce tão rápido quanto sem

Isso acontece porque o Redux faz a organização das ações que ocorrem dentro do código e por mais que o sistema cresça de certa forma ainda está tudo centralizado no Redux

Bom vamos apronfundar para que você possa entender melhor

### 5.1.1 Redux

Redux básicamente é uma _library_ que controla um _store_, ela é muito simples e compacta caso queira acessar o [repositório está aqui o _link_](https://github.com/reduxjs/redux)

#### 5.1.1.1 Introdução ao Redux

O funcionamento do Redux é em um ciclo que separado forma:

- Criador de Ação => Aqui o sistema receberá um pedido e através desse pedido será criado uma Ação
- Ação => Esta parte é um objeto que contem os dados importantes para executar o pedido e o nome da ação que o pedido deseja desempenhar dentro do _store_
- Dispatch => Agora a ação que é um objeto será lida e enviada para todos os `reducers`
- Reducer => Aqui ocorre o _debug_ da ação, ou seja aonde a ação gera alguma alteração no _store_
- State => E por fim é gerado um estado para os dados do sistema

**OBS: No ultimo passo State, no caso do React é aonde causaria o _rerender_**

Todo esse ciclo ocorre dentro de um _store_ que é aonde ficam armazenado todos as informações da aplicação

Cada informação dentro do _store_ tem um `reducer` para controlar tal informação

O objeto final do Redux é facilitar o desenvolvimento de grandes aplicações através de um formato mais legível, reutilizável e organizado

#### 5.1.1.2 Exemplo Redux

Por exemplo imagina uma aplicação que gere dinheiro de um grupo de pessoa

##### 5.1.1.2.1 Action Creator

```javascript
import { createStore, combineReducers } from "redux";

// Action Creaters
const createClient = (name, amount) => {
  return {
    type: "CREATE_CLIENT",
    payload: {
      name: name,
      amount: amount,
    },
  };
};

const deleteClient = (name) => {
  return {
    type: "DELETE_CLIENT",
    payload: {
      name: name,
    },
  };
};

const createWithDraw = (name, amount) => {
  return {
    type: "WITHDRAW",
    payload: {
      name: name,
      amount: amount,
    },
  };
};

const createDeposit = (name, amount) => {
  return {
    type: "DEPOSIT",
    payload: {
      name: name,
      amount: amount,
    },
  };
};
```

Essas funções são as _actions creators_, se você perceber elas retornam um objeto contendo sempre `payload` que são os dados e `type` que é a natureza do objeto. Esses objetos são as ações do Redux

##### 5.1.1.2.2 Reducer

```javascript
// Reducers
const person = (personList = [], action) => {
  if (action.type === "CREATE_CLIENT") {
    return [...personList, action.payload.name];
  } else if (action.type === "DELETE_CLIENT") {
    return personList.filter((name) => name !== action.payload.name);
  }
  return personList;
};

const money = (money = 100, action) => {
  if (action.type === "WITHDRAW") {
    return money - action.payload.amount;
  } else if (action.type === "DEPOSIT") {
    return money + action.payload.amount;
  } else if (action.type === "CREATE_CLIENT") {
    return money + action.payload.amount;
  }
  return money;
};

const ourDepartments = combineReducers({
  person: person,
  money: money,
});

const store = createStore(ourDepartments);
```

Já Aqui temos dois `reducers`, que receberam as _actions_, os mesmos seguem algumas regras que são:

- Não retornar `undefined`
- Todo `reducer` recebe o valor do estado atual como primeiro valor da função, sendo a primeira vez que ele executa o valor vem como `undefined`, por isso sempre temos que colocar um valor padrão, para não dar erro na primeira regra
- Não sair do contexto da função, ou seja _request_ ou um `document.selectQuery` etc...
- Não altera o valor do `reducer` "O primeiro valor da função", isso é uma regra pois dentro do Redux ele faz uma comparação dentro de seu código, que é caso o valor anterior for igual ao novo ele não alterará nada. Então é de extrema importância que você crie um valor novo toda vez que executar a alteração no `reducer`, caso não faça o Redux não perceberá sua alteração quando oo valor do `reducer` for uma variável de referência

Ai rodamos uma função do Redux chamada `combineReducer` para unir os `reducers` em um único e colocar dentro do _store_

Neste exemplo teremos dois dados dentro do _store_ pois temos dois `reducers`, eles são mapeados no objeto passado de argumento a função citada

##### 5.1.1.2.3 Ciclo

```javascript
store.dispatch(createClient("José", 500));
store.dispatch(createClient("Pedro", 100));
store.dispatch(createClient("Bea", 200));

store.dispatch(createWithDraw("José", 200));
store.dispatch(createDeposit("Bea", 500));
```

E nas ultimas linha é quando ocorre realmente aquele ciclo que eu descrevi, oque seria:

- `createClient` ou qualquer _action creator_
- _action_ criada
- _dispatch_ da action para o `reducer`
- `reducer` recebe a ação e executa seu código
- _store_ é alterado

##### 5.1.1.2.4 Extra Reducer

Nesta área gostaria de aprofundar um pouco no `reducer`, para deixar mais claro oque eu descrevi antes

Então por exemplo se você realizar um `reducer` assim:

```javascript
const reducerExemplo = (valorDoReducer, action) => {
  valorDoReducer.push(action);
  return valorDoReducer;
};
```

O Redux não irá avisar o React que ocorreu uma mudança, pois o `valorDoReducer` continua o mesmo!!

Caso esteja confuso é so verificar na [apostila de Javascript](https://github.com/ZeTheGreat/JS-mentalshortcut/wiki/JavaScript) sobre as variáveis de referência ou pesquisar no Google

caso queira ver a parte do código que eu comentei a cima está em src/combineReducer dentro do repositório no final do arquivo, irei destacálo aqui

```javascript
let hasChanged = false;
const nextState: StateFromReducersMapObject<typeof reducers> = {};
for (let i = 0; i < finalReducerKeys.length; i++) {
  const key = finalReducerKeys[i];
  const reducer = finalReducers[key];
  const previousStateForKey = state[key];
  const nextStateForKey = reducer(previousStateForKey, action);
  if (typeof nextStateForKey === "undefined") {
    const errorMessage = getUndefinedStateErrorMessage(key, action);
    throw new Error(errorMessage);
  }
  nextState[key] = nextStateForKey;
  hasChanged = hasChanged || nextStateForKey !== previousStateForKey;
}
hasChanged =
  hasChanged || finalReducerKeys.length !== Object.keys(state).length;
return hasChanged ? nextState : state;
```

Um exemplo parar caso queria alterar os dados do `reducer` mas não sabe como vou deixar uma tabelinha básica

**OBS: Essas dicas só valem para variáveis de referência, não existe esse problema para variáveis primitivas**

| Operação  | Objeto                     | Lista                                         |
| --------- | -------------------------- | --------------------------------------------- |
| Adicionar | {...obj, nova:val}         | [...lista,novVal]                             |
| Alterar   | {...obj, velha:val}        | lista.map(val=> val==="velho" ? 'novo' : val) |
| Deletar   | {...obj, velha:undefinned} | lista.filter(ev=> val!=="velho")              |

Também existem pessoas que fazem a troca do `if` pelo `switch` para deixar o código mais bonito dentro do `reducer`, por exemplo pegando o exemplo que gerenciava pessoas

```javascript
const person = (personList = [], action) => {
  switch (action.type) {
    case "CREATE_CLIENT":
      return [...personList, action.payload.name];
    case "DELETE_CLIENT":
      return personList.filter((name) => name !== action.payload.name);
    default:
      return personList;
  }
};
```

Agora que falamos sobre oque é Redux podemos falar sobre como integrá-lo com o React

### 5.1.2 Integrando React e Redux

Para integrar o React com Redux temos que pensar de uma forma diferente de como/aonde nós utilizamos e locomovemos os dados

Primeiro, o Redux precisa que você centralize as informações para seu funcionamento pleno, e para isso nós utilizamos um componente da bilioteca ReactRedux chamado `Provider`

O `Provider` recebe como parâmetro o objeto do Redux chamado `store` aonde nós centralizamos os dados. E como filho recebe o componente aonde queremos centralizar as informações da nossa aplicação muitas vezes o próprio `App`

E para poder transitar os dados do componente `Provider` para todos os componentes filhos é necessário envolver os mesmos com a função `connect`

Agora vamos a sintaxe para entender melhor!

Por exemplo imagina queremos uma aplicação que contêm musicas, e quando o
usuário escolhe uma música aparece ela maior do lado com informações

Bom primeiro vamos criar a única ação que é selecionar música

```javascript
// Action creator
export const selectSong = (song) => {
  return {
    type: "SONG_SELECTED",
    payload: song,
  };
};
```

Agora vamos criar os Reducer para receberem e processarem as ações

```javascript
import { combineReducers } from "redux";
// Armazenando todas as músicas que temos na aplicação
const songsReducer = () => {
  return [
    { title: "no Scrubs", durations: "4:05" },
    { title: "Macarena", durations: "2:30" },
    { title: "All Star", durations: "3:15" },
    { title: "I Want it That Way", durations: "1:45" },
  ];
};
// Reducer para controlar a ação de seleção
const SelectedSongReducer = (selectedSong = null, action) => {
  if (action.type === "SONG_SELECTED") {
    return action.payload;
  }
  return selectedSong;
};
// Combinando os Reducer para poder criar o store
export default combineReducers({
  songs: songsReducer,
  selectedSong: SelectedSongReducer,
});
```

Até aqui nada demais, porém agora vamos criar nosso componente, primeiro o de listagem das músicas

```javascript
import React, { Component } from "react";
import { connect } from "react-redux";
import { selectSong } from "../actions";

class SongList extends Component {
  renderList() {
    return this.props.songs.map((song) => {
      return (
        <div className="item" key={song.title}>
          <div className="right floated content">
            <button
              className="ui button primary"
              onClick={() => this.props.selectSong(song)}
            >
              Select
            </button>
          </div>
          <div className="content">{song.title}</div>
        </div>
      );
    });
  }

  render() {
    return <div className="ui divided list">{this.renderList()}</div>;
  }
}

const mapStateToProps = (state) => {
  return { songs: state.songs };
};

export default connect(mapStateToProps, { selectSong })(SongList);
```

Percebam que o funcionamento do `connect`, quando se exporta o componente invés
de ser o arquivo `SongList` é exportado o resultado da linha maluca de _export_

Vamo lá explicar essa linha

A primeira coisa que acontece nessa linha é a função `connect` ela recebe duas variáveis a primeira é uma função que pega os dados do `state` e passa para o `props` do componente, esse funcionamento é interno do ReactRedux, essa função receberá dois valores da biblioteca, a primeira o `state` do componente `connect` que está envelopando seu componente, e o segundo é o `ownProps` ou o `props` do componente envelopado, neste caso eu não utilizo, porém é importante saber que caso precise, pode utilizar o valor dentro desta função

O segundo é um objeto que contem as ações. Se você passar o segundo valor não vai precisar utilizar o dispatch, como neste exemplo

Essa funçao `connect` irá retornar outra função que receberá o nosso componente e retornará um componente igualzinho o `SongList`, porém, conectado com o `Provider` que vamos mostra mais a frente

E logo em seguida os detalhes da música

```javascript
import React from "react";
import { connect } from "react-redux";

const SongDetaill = ({ song }) => {
  if (!song) {
    return <div>Selected a song</div>;
  }
  return (
    <div>
      <div>
        <h3>Details for</h3>
        <p>
          Title: {song.title}
          <br />
          Duration: {song.duration}
        </p>
      </div>
    </div>
  );
};

const mapStateToProps = (state) => {
  return { song: state.selectedSong };
};

export default connect(mapStateToProps)(SongDetaill);
```

Agora vamos unir os dois componentes do `App`

```javascript
import React from "react";
import SongList from "./SongList";
import SongDetail from "./SongDetail";

export default () => {
  return (
    <div className="ui container grid">
      <div className="ui row">
        <div className="column eight wide">
          <SongList />
        </div>
        <div className="column eight wide">
          <SongDetail />
        </div>
      </div>
    </div>
  );
};
```

E por fim chamar elas no index.js

```javascript
import React from "react";
import ReactDOM from "react-dom";
import { Provider } from "react-redux";
import { createStore } from "redux";

import reducers from "./reducers";
import App from "./components/App";

ReactDOM.render(
  <Provider store={createStore(reducers)}>
    <App />
  </Provider>,
  document.querySelector("#root")
);
```

Aqui nós vamos ver aquele `Provider` que comentei antes, ele é o local aonde centralizamos o `store`, dentro do ReactRedux ele quem conversa com o connect das outras classes que criamos

E pronto temos os componentes se conversando via Redux!!

### 5.1.3 Async com Redux

#### 5.1.3.1 Explicando o problema

Bom o redux tem alguns empecilhos na hora de criar ações _async_, isso ocorre pois, toda _action creator_ tem que retornar um objeto javascript

E normalmente dentro de funções _async_ usamos `async` `await` que caso você não saiba, é uma simplificação de um código **Trevoso** e esse códio volta uma função, que daria um erro no Redux que só aceita objeto

Só para você ter uma ideia, imagina que a variável y é um axios

```javascript
// Oque você digita
const x = async () => {
  return await y.get();
};

// Oque o computador lê e esse aqui está indentado!

("use strict");

function asyncGeneratorStep(gen, resolve, reject, _next, _throw, key, arg) {
  try {
    var info = gen[key](arg);
    var value = info.value;
  } catch (error) {
    reject(error);
    return;
  }
  if (info.done) {
    resolve(value);
  } else {
    Promise.resolve(value).then(_next, _throw);
  }
}

function _asyncToGenerator(fn) {
  return function () {
    var self = this,
      args = arguments;
    return new Promise(function (resolve, reject) {
      var gen = fn.apply(self, args);
      function _next(value) {
        asyncGeneratorStep(gen, resolve, reject, _next, _throw, "next", value);
      }
      function _throw(err) {
        asyncGeneratorStep(gen, resolve, reject, _next, _throw, "throw", err);
      }
      _next(undefined);
    });
  };
}

var x = /*#__PURE__*/ (function () {
  var _ref = _asyncToGenerator(
    /*#__PURE__*/ regeneratorRuntime.mark(function _callee() {
      return regeneratorRuntime.wrap(function _callee$(_context) {
        while (1) {
          switch ((_context.prev = _context.next)) {
            case 0:
              _context.next = 2;
              return y.get(); // Olha ele retornando uma func

            case 2:
              return _context.abrupt("return", _context.sent);

            case 3:
            case "end":
              return _context.stop();
          }
        }
      }, _callee);
    })
  );

  return function x() {
    return _ref.apply(this, arguments);
  };
})();
```

Uma forma que você pode pensar que funciona para resolver o problema é então utilizar _promise_, porém, isso também não seria viável, pois o `reducer` não iria esperar a _promise_ terminar para executar sua ação

Antes de falar sobre como resolver gostaria de falar o ciclo do Redux no caso de _async_

- 1 Comoponente é renderizado
- 2 Componente executa seu ciclo `componentDidMount` ou `useEffect` aonde estará o _action creator_
- 3 Dentro do _action creator_ é feito o _request_
- 4 Ação criada sem o _request_ terminar
- 5 Ação vai para o _dispatch_ e passa pelos `reducers`, aonde daria erro
- 6 O _state_ que seria mudado e executaria o _render_ do objeto não ocorre pelo erro

Dentro desse passo a passo o nosso problema está entre os passos 3 a 5, pois, precisamos que a _action_ só seja entregue após o _request_ tenha finalizado

#### 5.1.3.2 Solução

E é ai que o nosso _middleware_ Redux thunk entrar para nos ajudar a lidar com o problema de _async_

Antes de falarmos sobre Redux thunk, gostaria de falar que _middleware_ é uma tecnologia que ajuda a conversa entre duas entidades, então nesse caso o _middleware_ irá ajudar o `dispatch` falar com o `reducer`

O que eu irei mostrar é o Redux thunk, existem outros, mas eu aprendi por ele a resolver esse problema!

Ele resolve as com muita simplicidade, sendo ela somente isso

```javascript
function createThunkMiddleware(extraArgument) {
  return ({ dispatch, getState }) => (next) => (action) => {
    if (typeof action === "function") {
      return action(dispatch, getState, extraArgument);
    }

    return next(action);
  };
}

const thunk = createThunkMiddleware();
thunk.withExtraArgument = createThunkMiddleware;

export default thunk;
```

Básicamente ela pega a ação e pergunta se é uma função ou objeto, caso seja objeto já a encaminha aos reducer, caso não seja, executa a função inserindo 3 valores, `dispatch`, `getState` e `extraArgument`, quando a função termina retorna um valor e faz o _dispatch_ de uma nova ação, porém agora com objeto

isso deixaria o _flow_ na nossa aplicação assim

- 1 Comoponente é renderizado
- 2 Componente executa seu ciclo `componentDidMount` ou `useEffect` aonde estará o _action creator_
- 3 Dentro do _action creator_ é feito o ação que devolve uma função
- 4 Ação vai para o _dispatch_ e é mandada para o Redux_thunk
- 5 Dentro do Redux_thunk é verificado o _type_ e no caso da função executado a mesma
- 6 A função retorna uma ação que já vai para o _dispatch_ automáticamente
- 7 Em seguida vai para os `reducers`, aonde muda o _state_/_store_
- 8 Com a mudança do _state_ o componente se _rerender_ terminando o ciclo

Agora que expliquei todos os passos vamos ver isso na pratica!

#### 5.1.3.3 Exemplo Redux Async

A parte do código que mais mudaria na hora de executar uma função _async_ seria a parte das _actions creators_, pois nelas, invés de enviarmos um objeto iriamos enviar uma função

então por exemplo nós iriamos instalar com npm o Redux Thunk através do comando

    npm i --save redux_thunk

após isso seria apenas inviarmos ao _dispatch_ uma função que gera outro _dispatch_ após o a finalização de seu código, assim o Redux thunk iria gerenciar essa parte para nós

```javascript
export const fetchUser = (id) => async (dispatch) => {
  const response = await jsonPlaceholder.get(`/users/${id}`);

  dispatch({ type: "FETCH_USER", payload: response.data });
};
```

Só lembrando essa _action creator_ seria disparada automaticamente no modelo de `connect` que mostrei anteriormente, e retornaria ao dispatch uma função, essa função iria para o _middleware_ que executaria ela, e mandaria no final o _dispatch_ novamente de um objeto completo!

### 5.1.4 ReduxForm

É uma biblioteca que auxilia a utilização do Redux dentro de formulários, através da automação da função `stateMaptoProps`, `actionCreators` e `reducers`

Dentro dessa ferramenta existe vários tipos de _form_, [caso queira ver aqui está o link do site](https://redux-form.com/), depois de acessar é so ir na parte de _examples_ é a unica parte que me ajudou no site kkk

Caso você não consiga ter acesso aos exemplos você pode voltar a versão do ReduxForm na URL por exemplo para a que [funciona no meu dia presente 8.2.2](https://redux-form.com/8.2.2/examples/)

Claro que eu irei passar uma vez com vocês o básico, mas caso queiram entrar mais afundo está o link ai a disposição de vocês

**OBS: Olhem o _Wizard form_ ele é super interessantes para se aprender**

#### 5.1.4.1 Exemplo de ReduxForm

Como dito anteriormente o ReduxForm já disponibiliza algumas partes tais como o `reducer` então no seu arquivo aonde você executa o `combineReducers`, função do Redux para unificar os `reducers` para criar um store, basta voce importa-lo e adicionalo

```javascript
import { combineReducers } from "redux";
import { reducer as formReducer } from "redux-form";
import authReducer from "./authReducer";

export default combineReducers({
  auth: authReducer,
  form: formReducer,
});
```

Após configurar seu `reducer` vamos ao componente, que por sua vez usará duas variáveis do ReduxForm, `Field` que é um componente para mapear os _inputs_ do _form_ e `reduxForm` que é uma função parecida com o `connect` do Redux

Bom por partes, vamos começar com o `Field` o qual é um componente sem nenhum JSX ou HTML dentro dele, é apenas uma forma de ligar os dados do Redux com um _input_

Então você deve passar um `component` para ser rendereizado, além de um nome para identificar dentro do `reducer`. Você também pode passar qualquer variável dentro dele, as variáveis irão para o componente filho

Agora vamos entender oque acontece dentro do componente filho do `Field`!

Dentro do componente é passado pelo menos duas variáveis:

- `input`-> que contem os valores da _tag_ para fazer o sistema controlado de informação do React que eu já comentei no começo das aulas e as funções de alteração do objeto, como `onFocusChange`, `onClick` etc..
- `meta`-> já essa variável virá os valores de erro, um dicionário grande que contem várias informações de erro
- pode vir mais variáveis porém elas tem que ser colocadas dentro do `Field` como eu disse antes

Então por exemplo, um componente _input_ utilizando `Field`

```javascript
renderInput = ({ input, label, meta }) => {
  const className = `field ${meta.error && meta.touched ? "error" : ""}`;
  return (
    <div className={className}>
      <label>{label}</label>
      <input {...input} autoComplete="off" />
      {this.renderError(meta)}
    </div>
  );
};

<Field name="title" component={this.renderInput} label="Enter Title" />;
```

Como pode ver temos uma função que volta um JSX, ela é passada dentro do `Field` como componente filho, outro valor que é colocado no campo é o nome, como dito antes ele é importante para mapear dentro do `reducer`, e o ultimo valor é uma variável solta para facilitar o uso do _input_

Agora já dentro da função podemos observar na primeira linha que é feito uma verificação no `meta` para observa o status do _input_ com `meta.touched` e se tem erro `meta-erro` caso tenha é adiciona na classe do _input_ um estilo de erro

Como dito antes também o `input` recebido pela função é o valor para fazer a _tracking_ do valor sem precisar acessar o _front_

E pronto isso básicamente é a funcionalidade do `Field`!

Agora gostaria de falar sobre o `reduxForm`!

Esta função `reduxForm` tem como objetivo conectar o Componente criado com o Redux, além de adicionar algumas outras funcionalidades, como por exemplo:

- validar-> esta função do `reduxForm` serve para podermos utilizar aquele objeto antes citado, o `meta`. Essa função vai receber um objeto contendo todos os `Field` do componente e retornará um objeto com as mesmas chaves contendo os erros do seu _form_
- nomear o _form_-> ele recebe uma _string_ e nomea o componenete dentro de seu sistema, seria também conhecido como o nome do `reducer`, porque cada `form` é um `reducer`

Quando se utiliza o `reduxForm` dentro do `props` além das informações do Redux, também é passado um `handleSubmit`, ele tem algumas funções tais como:

- faz o papel do `ev.preventDefault` para não recarregar a page

- Passa um objeto contendo todos os valores do _form_ para dentro da função que ele é _handler_

Vou agora dar um exemplo completo de um componente que utilizaria o ReduxForm

```javascript
import React from "react";
import { Field, reduxForm } from "redux-form";

class StreamCreate extends React.Component {
  renderError({ error, touched }) {
    if (touched && error) {
      return (
        <div className="ui error message">
          <div className="header">{error}</div>
        </div>
      );
    }
  }

  renderInput = ({ input, label, meta }) => {
    const className = `field ${meta.error && meta.touched ? "error" : ""}`;
    return (
      <div className={className}>
        <label>{label}</label>
        <input {...input} autoComplete="off" />
        {this.renderError(meta)}
      </div>
    );
  };

  onSubmit(formValues) {
    console.log(formValues);
  }

  render() {
    return (
      <form
        onSubmit={this.props.handleSubmit(this.onSubmit)}
        className="ui form error"
      >
        <Field name="title" component={this.renderInput} label="Enter Title" />
        <Field
          name="description"
          component={this.renderInput}
          label="Enter Description"
        />
        <button className="ui button primary">Submit</button>
      </form>
    );
  }
}

const validate = (formValues) => {
  const errors = {};

  if (!formValues.title) {
    errors.title = "You must enter a title";
  }

  if (!formValues.description) {
    errors.description = "You must enter a description";
  }

  return errors;
};

export default reduxForm({
  form: "streamCreate",
  validate: validate, // ou validate
})(StreamCreate);
```

Então vamos a explicação, esse é um componente que tem a funcionalidade ser um _form_ para criar _streams_

Ele tem duas funções que devolvem JSX, a primeira `renderErro` ela é chamada dentro da segunda `renderInput` e tem como funcionalidade apenas gerar uma mensagem de erro que estará dentro de `meta`

Já a segunda função é a responsável por criar os _inputs_, ela também verifica se tem erro

A próxima função é o _submit_ do _form_, ele no caso é só um `console.log()`

Depois temos o render do componente, perceba o `handleSubmit` dentro de `props` recebendo a função de _submit_

Continue olhando e veja os campos `Field` recebendo a função de criar _input_

Depois saindo já do componente temos a função que faz a validação, ela é passada dentro do `reduxForm`

Esse componente será renderizado toda vez que ocorre uma mudança no _store_

Existe uma coisa importante sobre o `reduxForm` que é o `initialValues` que se pode configurar através da chamada do componenete. Por exemplo, podemos um dia precisar que o `Field` com `name` de _title_ algum dia começe com um texto padrão de 'Insira seu texto'. Isso provavelmente irá acontecer quando se cria um _form_ para _edit_, aonde os valores do objetos são carregados no _input_

O funcionamento é simples, sendo apenas passado como um objeto aonde a chave é nome do `Field` e o valor o valor do _input_

Então no caso do componente assima nós iriamos chamalo utilizando:

```javascript

  const description = 'Escreva uma descrição'
  <StreamCreate
    initialValues={{title:'De um titulo', description:description}}
    onSubmit={this.onSubmit}
  />

```

E é isso _guys_ esse é o basico de ReduxForm!!

### 5.1.5 Redux Dev Tols

Existe uma extenção do Chorme que coloca um _compose_ dentro de toda página, a mesma pode ser acessada pelo nome `window.__Redux_Devtools_extension_compose__`, essa variável quando imbutida no seu código junto com a extenção no navegador permite você verificar seu _store_ de forma facilitada, tendo acesso aos passos, valores finais e muita outras coisas

Permite até mesmo _debug_ de seu Redux, apenas nescessitando colocar no final da URL

    ?debug_session=<someString>

A String apenas será uma forma de diferenciar sua _session_ de _debug_

Para colocar este _compose_ é muito simples basta ir aonde você cria seu _store_ e realizar essas linhas de código

```javascript
import React from "react";
import ReactDOM from "react-dom";
import { Provider } from "react-redux";
import { applyMiddleware, createStore, compose } from "redux";

import App from "./components/App";
import reducers from "./reducers";

const composeEnchancers =
  window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__ || compose;

const store = createStore(reducers, composeEnchancers(applyMiddleware()));

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.querySelector("#root")
);
```

Se você perceber o _compose_ pode ser o normal do Redux ou o do aplicativo, depende se o valor estará ou não inbutido dentor do objeto _window_ pela exteção do Chorme

Apenas comentando que o _compose_ precisa adicionar algum _middleware_ então, caso não tenha nenhum apenas coloque a função vazia

## 5.2 ReactRouter

Bom agoras vamos para biblioteca que ajuda a lidarmos com a navegação entre as páginas de uma aplicação React

Essa blibioteca se divide em quatro principais

- React-router => ela é a mais básica, normalmente não usaríamos ela diretamente, na maioria das vezes ela viria como dependência das outras blibiotecas de Router
- React-router-dom => está aqui é focada em realizar a organização das páginas no ambiente Web
- React-router-native => essa é focada em realizar a organização das páginas no ambiente de celular ou native
- React native-redux => essa não é muito aconselhado a utilizar, está escrito na própria documentação dela... mas se algum dia você quiser usar ela existe

Bem, como essa apostila não foca React-native, eu irei focar nos routers-dom e redux

### 5.2.1 React-Router-Dom

O básico desta blibiotéca é bem simples, existem três tipos de componentes _router_, esses componentes são os pais de componenetes _route_ que por sua vez seriam os dados da páginas.

agora vamos aos tipos de _router_

- BrowserRouter => este funciona através da URL, ele é o mais dificíl de se configurar, pois, alguns servidores antigos podem ter conflitos devido que antigamente quem controla as rotas era o _backend_, no caso do _router_ do React quem controlaria seria o _frontend_. E este fato pode vir dar alguns conflitos. Ex: www.localhost:3000/livros/OPoderDoAgora
- HashRouter => esta forma é quase identica a do _browser_, porém, ela antes de tudo coloca um `#`, este simbulo na URL de uma página fica presente apenas no _browser_ oque tira o problema sitado no primeiro _router_. Isso faz que toda requisição ocorra na rota incial `/` Ex: www.localhost:3000/#/livros/OPoderDoAgora
- MemoryRouter => para finalizar está e a forma que não faz nada na URL do navegador tudo fica salvo internamente pelo _router_

depois que você escolhe qual tipo de _router_, deve-se criar as _route_ elas recebem na maioria das vezes três argumentos,

- _path_ => em que URL essa rota irá ficar visível ele deve aparecer, dentrro dela podemos criar variáveis com a utilização do `:nomeVar`, então qualquer variação após aquele caminho irá para essa rota e as variáveis serão passadas ao componente pelo `props`
- _exact_ => essa é uma flag para dizer se o _path_ é exato, caso não seja ele aparecera de forma _eager_
- _component_ => qual componente deve ser mostrado

**OBS: Caso seja nescessário a apresentação de uma página por rota, pode se utilizar de um componente chamado `Switch`**

Caso não tenha claro, vou exemplificar com código

```javascript
// Router que prefirir
<BrowserRouter>
  <div>
    // Caso coloque um componente direto ele aparecerá em todas as páginas
    <Hedader />
    // Exemplo do Eager, caso você retire o exact o StreamList iria aparecer em
    todos os path que tem a barra inicial
    <Route path="/" exact component={StreamList} />
    <Route path="/streams/create" exact component={StreamCreate} />
    <Route path="/streams/edit/:howClass/:id" exact component={StreamEdit} />
    <Route path="/streams/delete" exact component={StreamDelete} />
    <Route path="/streams/show" exact component={StreamShow} />
  </div>
</BrowserRouter>
```

Existe também dentro dessa biblioteca um componente chamado `Link` ele é quase uma _ancor tag_ ou `<a></a>` do HTML, porém a diferença é que por padrão ele previne o _browser_ de recarregar a página, isso no mundo do React é muito importante, pois, na maioria das vezes não se deve recarregar a página inteira novamente no React

Isso ocorre pois tudo é centralizado em arquivos na hora que o Babel compila o código React e envia, então a sua aplicação toda deve rodar sem que a página precise recarregar uma única vez, oque tira peso dos servidores e torna mais rápido a navegação do usuário

**ENTÃO TOME MUITO CUIDADO EM FICAR RECARREGANDO UMA APLICAÇÃO REACT!!!!**

Agora adentrando um pouco mais nas funcionalidades do `Router`, iremos falar rsobre alguns valores que são inseridos dentro do componente que é envolpado pelo componente `Route`

Quando o componente é passado como propriedade para o `Route` ele irá receber dentro de seu `props` um objeto contendo várias informações úteis para navegação. Dentro do objeto tem várias propriedades mas as duas que eu mais utilizo são `match` e `history`, que por sua vez, tem as informações da página atual como `path`, `url` e `args` da URL e o historico de páginas que foi visitado

No cado do `match` lembra que falei anteriormente sobre a as variáveis de URL? Então aqui que elas serão dispachadas

Outra funcionalidade `history` é a "navegação programada", ou seja, caso precisemos redicericonar alguem, para alguma página específica após alguma ação, podemos utilizar simplismente a `history.push('/url')` e pronto, usuário redirecionado sem uso de _reload_
