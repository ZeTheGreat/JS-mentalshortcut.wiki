# Organizar

Antes de tudo vamos organizar, nas próximas linhas eu irei explicar meus conhecimentos sobre HTML e CSS. Falarei tudo oque eu sei sobre como criar um site bonito

- 1. [Introdução](#1-introdução)
- 2. [HTML](#2-html)

# 1. Resumo

Para podermos criar sites bonitos, acessíveis e responsivos nós temos que entender a trindade dos sites.

Essa trindade é conhecida por:

- HTML: ou Hypertext Markup Language, oque seria os ossos da aplicação, nela se da o formato, são através dessas pessas desencaixadas que se depositam as outras partes do site, nesta parte nós decidimos os componentes e seus tipos
- CSS: ou Cascading Style Sheets, sua comparação seria com a pele, pois ela é quem da a cara final, nesta área nós decidimos formatos, tamanhos, cores, animações, transições etc...
- JavaScript: Uma lingaguem de programação que seria como o musculo, ela quem da a possibilidade de ações e mudanças de comportamento, aqui decidimos funcionamento, alterações

Nessa apostilinha nós vamos abordar a beleze e estrutura do site "CSS e HTML", depois caso queira continuar a entender os sites você pode avançar a apostila de JavaScript

Agora que deixei as coisas claras como o dia irei começar falando do básico ao avançado, primeiro do HTML depois do CSS!

Bora lá

# 2. Fundamentos

## 2.1 HTML

### 2.1.1 Introdução do que é HTML

HTML é a estrutura do site, nele nós vamos específicar, quais componentes teremos, se vão ser textos, imagens, botões etc...

Vamos também falar quais desses componentes pertence a quais, então por exemplo, temos um componente `form` que contem componetes filhos como `input`, `button`, `label`

Cada um desses componenetes são como "ossos"
e serviram como base para toda uma camada de ações em JavaScript e toda uma beleza pelo CSS

Dentro desse mundo existe mais ou menos 100 `tags`, mas não são todas elas utilizadas

Mesmo assim vale a pena você manter na sua cabeça algumas, para utilizar elas de forma correta

Antes de irmos para uma lista de `tags` gostaria de mostrar para vocês como as `tags` funcionam

Cada `tag` tem sua forma de se criar, e essa forma se diverge em dois tipos:

- _open close tag_

```HTML
<tagname> Content </tagname>
```

- _auto open close tag_

```HTML
<tagname>
```

A diferença entre elas é que uma `tag` não precisa abrir seu escopo para receber texto, enquanto a outra pode vir a precisar

Outra coisa importante dentro das tags são suas propriedades. Propriedades são palavras chaves que tem funcionamentos dentro da tag

Por exemplo dentro de uma `tag` de `img` você pode colocar uma propriedade `src` para colocar o _link_ da imagem que você quer utilizar

```HTML
<img src="linkfoto.png">
```

Existem muitas propriedades diferentes para você conhecer e cada tag tem as suas

Esse é o básico que você tem que entender de HTML para poder começar a escrever. Lembre-se sempre toda `tag` tem sua forma de ser criada e suas propriedades. As propriedades de uma `tag` podem fazer diversas coisas desde determinar o tamanho da `tag` ou até mesmo qual imagem ela irá mostrar

Agora você está apto para a lista de `tags` e suas mais impotantes

### 2.1.2 Lista de componentes HTML

Existe um [link para todas as tags e suas explicações](https://www.w3schools.com/TAGS/default.ASP), eu vou destacar aqui as que eu mais utilizo:

- Organização
  - \<!DOCTYPE html>
  - \<html>
  - <meta>
  - \<!-->
  - \<meta>
  - \<style>
  - \<script>
  - \<title>
  - \<div>
  - \<body>
  - \<head>
  - \<header>
  - \<nav>
  - \<footer>
  - \<section>
  - \<figure>
  - \<link>
- Listas
  - \<ul>
  - \<ol>
  - \<li>
- Texto
  - \<a>
  - \<p>
  - \<br>
  - \<em>
  - \<strong>
  - \<i>
  - \<u>
  - \<code>
  - \<stike>
  - \<samp>
  - \<h1> até \<h6>
- Imagens
  - \<img>
- WebSites
  - \<iframe>
  - \<frame>
- Table
  - \<table>
  - \<th>
  - \<tr>
  - \<td>
  - \<capition>
- Formulários
  - \<form>
  - \<input>
  - \<textarea>
  - \<select>
  - \<option>

Porem nem só de `tag` vive um site, precisamos deixa-los organizados visualmente e agora vamos entender um pouco sobre CSS

## 2.2 CSS

### 2.2.1 Introdução ao CSS

CSS como já dito antes é um formato de texto que permite salvar códigos que iram modificar visualmente suas `tags` HTML

Bom existem três formas de aplicarmos CSS no nosso HTML, sendo elas:

- Inserindo o código diretamente na tag utilizando a propriedade padrão de todas as tags chamada `style`

```HTML
<p style="font-color:red;"> Oi </p>
```

- Criando em seu arquivo HTML uma `tag` de `style` e colocando seus estilos dentro dela e depois as referênciando em outra `tag`

```HTML
<head>
  <style>
  p {
    font-size:50px;
  }

  input[type="submit"]{
    font-weight:bold;
  }

  .content p {
    font-size:20px;
  }

  .classe{
    font-color:red;
  }

  #id{
    font-color:green;
  }

  </style>
</head>
<body>
  <div class="content"><p>Olá</p></div>
  <p class="classe">Sou um texto</p>
  <p id="id">Sou outro texto</p>
  <input type="submit">
</body>
```

- Importando de um arquivo CSS o estilo e utilizando igual o exemplo a cima. A unica coisa que muda é que invés de criar uma `tag stryle`, se criar um _link_ utilizando a `tag link` para chamar seu código CSS para sua página HTML

```HTML
<link rel="stylesheet" href="estilos/homepage.css">
```

A forma mais convencional e organizada de se utilizar CSS é criar um arquivo separado apenas para estilos e depois criar um _link_ entre os dois

Para se criar os estilos deve se entender como é organizado o arquivo

```CSS
/*Seletores*/
h1, #id, .class {
                    /*Valor*/
  background-color: green;   /*Escopo*/
 /*Propriedade*/
}
```

Então nna parte do seletores podemos falar oque queremos aplicar o escopo que será descrito nas próximas linhas rodeados por chaves ou `{}`

Os seletores podem ser definidos de diversas formas, por exemplo:

- Por `tag`

```CSS
p{
  font-size: 20px;
}
```

- Por propriedade `class`

```CSS
.btn-sucess{
  background-color:green;
}
```

- Por propriedade `id`

```CSS
#principal-content{
  width:100%;
}
```

- Por a propriedade de uma `tag`

```CSS
button[type='submit']{
  backgroung-color: green;
  color: white;
}
```

- Por a propriedade de uma `tag`, classe ou id

```CSS
button:hover{
  backgroung-color: white;
  color: green;
}
```

- Por uma união de seletores

```CSS
h1.title{
  color: red;
}
```

- Para mais de um seletor

```CSS
h1, h2, h3{
  backgroung-color: green;
  color: white;
}
```

### 2.2.2 Lista de propriedades CSS

Como no HTML existem muitas referências de estilo para se customizar seu site, e seguindo o padrão irei separar algumas mais importantes e deixarei um [link com todas e suas explicações](https://developer.mozilla.org/pt-BR/docs/Web/CSS/CSS_Reference) para que vocês possam estudar as `tags`

- Organização
  - display
  - float
  - margin
  - border
  - border-radius
  - padding
  - width
  - max-width, min-width
  - height
  - max-height, min-height
  - position
  - z-index
- Texto
  - text-align
  - color
  - font-size
  - font-family
  - font-style
  - font-weight
  - font-spaceing
  - word-spaceing
  - line-height
  - text-decoration
  - text-ident
  - font
- Imagem
  - transition
  - scroll-behavior
  - background
  - background-color
  - background-repeat
  - overflow
  - transform

Existe também ums site muito bom que explica com mais detalhes, ele não tem tudo que o primeiro que passei tem, porém, tera muitas dicas [o link está aqui](https://css-tricks.com/)

Dando uma olhada na variedade gigantesca de propriedades que podemos utilizar dentro do CSS vou ensinar como utilizar e vincular com as `tags` HTML

# 3. Pré aplicação

Agora vamos aprender uma série de conceitos e metodos para se desenvolver um _layout_ profissional, começando pela teoria depois pelo metodo de abordagem

## 3.1 Teoria

- Fontes
  - texto normal fica entre 15px a 25px
  - _header text_ tem que ser grande, não existe limite para elas, porém, nunca deixe abaixo de 32px
  - _line spacing_ deve utilizar 120% a 150%
  - 45 a 90 caracteres por linha
  - Use boas fontes, normalmente use duas, uma para ser mais impactante outra mais _soft_, assim você consegue direcionar a atenção inicial e trazer depois conforto na leitura
  - Exemplo de boas fontes _soft_: Open Sans, Lato, Raleway, Monsterrat, etc...
  - Exemplo de boas fontes impactantes: Cardo, Merriweather, PT Serif, robot, etc..
  - Procure suas fontes no [site do google](https://fonts.google.com/)
- Color
  - Tome cuidado com uso de muitas cores normalmente utilizamos uma ou duas cores princípais **no máximo três**
  - Das suas cores princípais escolha alguns tons dela, por exemplo um mais escuro, meio termo e claro
  - Escolha também toms de cinza para utilizar em coisas básicas como texto, bordas etc...
  - **Não** utilize preto absoluto, use um cinza bem escuro no lugar
  - Pense bem antes de escolher e aonde usar suas cores, se você quer ser disrruptivo utilize contraste, se quer oferecer suporte utilize cores complementares
  - Para escolher suas cores contratantes, complementares, etc... Utilize [Color whell](https://color.adobe.com/pt/create/color-wheel), essa ferramente te ajuda na hora de escolher cores, pois, com sua cor principal escolhida, basta colocar na roda e escolher o efeito que você deseja causar
  - Entenda as cores e suas funções para escolher suas cores princípais:
    - Vermelho: chama a atenção e transmite poder, força, exitação e fome, toms mais claros são energéticos e escuros poderosos e elegantes
    - Laranja: chama atenção de forma mais moderada e transmite amizade, alegria, criatividade e normalmente está associada a confiança e coragem
    - Amarelo: transmite felicidade, vivacidade e também se associa com brilho, inteligência
    - Verde: é a cor da harmonia, natureza, vida e saúde pode ser associado com dinheiro
    - Azul: transmite paciência, paz, confiabilidade e estabilidade é associado a confiança, honra e profissionalismo
    - Roxo: passa a ideia de poder, nobreza e riqueza vinculado a sabedoria, realeza luxo e mistério
    - Rosa: expressa romance, passividade, cuidado associada ao amor, doçura etc...
    - Marrom: é a cor do relaxamento e da confiança marrom significa natureza da sua forma mais básica, durabilidade e confiabilidade
  - Lembre-se não saia utilizando todas as cores porque você quer todas as qualidades, isso só fará seu site confuso
- Imagens
  - Entenda aonde irá utilizar a imagem, por exemplo caso utilize com um texto em cima, você deve escolher as cores da imagem para constratar com as letras, lembre-se para focar nas palavras, texto claro e fundo escuro
  - Já entrando no primeiro exemplo use sobreposição para facilitar o constrate da letra e imagem
  - Outra opção para sobreposição é criar uma caixa de texto sobre a imagem
  - Quando a imagem ou alguma parte dela não for o foco da atenção utilize _blur_ para desfocar a imagem levando a atenção para aonde você deseja
  - Use imagens grandes dentro de um site, pois o site tem que estar preparado para apresentar-se em um monitor de grande e baixa resolução! Quando uma imagem maior fica menor não há tanto estrago, porém, quando uma imagem pequena é esticada para ficar grande é **horrível**
- Icon
  - Icones normalmente são utilizados para relatar produtos que você oferece ou passos que o usuário tem que seguir
  - Existe um terceiro caso de utilizaçao de icons que é dentro de menus, porém, para utilizar nesse sentido tem que seguir duas regras
    - o icone deve ser reconhecivel instantaneamente, bater o olho e já saber oque é
    - quando tiver espaço "por exemplo com menu aberto" de nome aos icones
  - Icones nunca devem fazer parte da parte princípal do seu site, eles devem auxiliar a passar a sua ideia principal
  - Quando for utilizar icones utilize um vetor, pois eles podem ser esticados quanto quiser
- Spacing e layout
  - Espacamento de seus _content_ é a chave para ter uma aparência profissional
  - Use espaço entre seus elementos, entre os grupos de elementos e entre suas seções sem exagerar
  - Com espaço você também vai ditar a hierarquia então preste atenção no _flow_ de leitura que você vai criar em seu site
  - Lembre-se existe 4 marcações de tamanho de tela em média, 480px celular, 768px tablet, 1024px tablet deitado e 1200px monitor HD. Existem outras como 1920px monitor Full HD, 2048px ulta wide ou 2k e 3840 4k. Todas essas medidas também são importantes, porém, normalmente elas se encaixam sozinhas como no monitorr 1200px! Existem ainda mais algumas mas elas não são tão importantes!

E lembre-se tudo isso que falei até agora seria relacionado a UI ou _user interface_, porém, criar um site vai além disso e por isso existe outra área chamda UX ou _user experience_, nela nós não tratamos apenas de como aparenta ou oque passa para o usuário, mas também de como funciona!

Então em suma pense como que você vai fazer as funcionalidades, tem que ser prático e funcional além de bonito e conceitual

Uma ultima dica é busque inspiração em sites lindos, padrões de _design_ principalmente no começo para você poder criar referência e exercitar seu aspecto criativo

## 3.2 Metodo de Abordagem

Agora que expliquei a parte Teórica vou abordar como sair do nada e temrinar com um site profissional

Antes de começar a escrever o código do seu site você deve ter algumas perguntas respondidas tais como:

- Qual é seu objetivo?
- Qual é seu publico alvo? o que os define?

Tendo essas resposta em mente você deve criar um esboço contendo o formato dos conteúdos as `tags` HTML, pensar em qual deve ser visto primeiro, pensar nos espaços em branco, navegação etc... Ou seja tudo que é fundamental para o funcionamento deve ser mapeado e já separado em blocos

Depois disso procure inspirações veja sites parecidos com o _layout_ que você deseja para o seu site, veja as cores, os formatos, animações etc...

Lembre-se essa etapa de inspiração não deve durar muito tempo é jogo rápido para ter ideías

Com tudo isso você estará aquecido e pronto para desenvolver seu _design_, essa etapa é a mais longa e complicada pois requer um dominio tecnico sobre HTML e CSS então caso seja dificil e lerdo utilizar as `tags` e os estilos, não se cobre muito vá com calma

Depois de desenvolver repasse seu código e reveja suas estruturas, observe seu fluxo dentro do site, o aprimore no sentido de perfomace!

Uma dia é o tamanho das imagensm, elas podem deixar o site muito lento! Para isso verifique o tamanho nescessário, na maioria das vezes coloque o dobro doque você utiliza no site!!

Existe também um [site de optimização de imagems](https://imagecompressor.com/), aonde você pode diminuir a qualidade da sua imagem para agilizar o site. Use com sabedoria!

Além disso mimifique seus arquivos CSS e JS.

Lembre-se de criar um _layout_ responsivo, para funcionar em todas as telas

Quando acabar veja as regras de SEO (Search engine optimisation) para deixar seu site visível aos robos do Google assim almentando seu alcance!

Tá parece muito facil na fala, porém, como passar isso parra o mundo real? Vamos falar disso AGORA!

## 3.3 SEO

Ou Searrch Engine Optimization é uma técnica para melhorar e promover o seu site assim almentando os seus usuáriios

SEO são `tags` html que você disponibiliza no seu site para que seja mais facil do Google o encontralo

As princípais tags são

- Sitemap é um mapa para ajudar o Google a mapear seu site existem diversas _tools_ para te ajudar! esse [este link apresenta oque é sitemap](https://support.google.com/webmasters/answer/156184), já [este liink fala sobre as _tools_](https://code.google.com/archive/p/sitemap-generators/wikis/SitemapGenerators.wiki)
- robots.txt é um arquivo de texto que fala para o Google qual página pode ou não pode ser requisitada pelo seu site, é utilizada para não ficar asseçando essecivamente seu site! Não serve para deixar a página invisível ao Google. Dentro desse txt você coloca imagens e arquivos que você não julga importante para o Google.
- Use a `tag` `<title>` dentro da `tag` `<head>`, esse valor será o link azul do google
- Use a `tag` `<meta>` no mesmo lugar do `<title>`, esse valor será a descrição embaixo do link, existem vários tipos de `meta`, por exemplo: _description_, _viewport_, \_charset etc...
- Use as _head tags_ (`h1`,`h2`, etc..) apenas para relatar pontos ou sub-pontos, como em um documento importante, a _engine_ do google irá olhar esses dados!
- Você pode utilizar também dados estruturados para facilitar o Google a te encontrar, além de
  gerar um resultado diferenciados na sua pesquisa [Aki está um link de exemplo](https://developers.google.com/search/docs/guides/intro-structured-data#search-appearance)
- Utilize https sempre que possível!
- Tenha dominio com www e non-www
- Não crie URL com nomes estranhos ou nome de arquivos
- Deixe seu projeto organizado e com a navegação fluída
- Escreva texto fáceis de ler
- Tenha dados suficientes para que usuários se sintam bem em sua página
- Mantenha o alto padrão de seus _posts_ em seu site
- Não coloque muitas propragandas
- Use as a propriedade rel das _ancors tags_ para avisar o google quando o _link_ não for para ser seguido pelo robo `nofollow`, quando for uma propaganda `sponsored`, `ugc` para quando for um _link_ de algum comentário dentro de seu site e não seja de sua responsabilidade
- PS: o `nofollow` não deve ser utilizado quando o link for para o seu própio dominio, isso fica dentrro do robots.txt
- Use imagens optimizadas dentro das `tags <img> <pictures>`
- Podemos facilitar o trabalho do google utilizando [Image sitemaps](https://support.google.com/webmasters/answer/178636)
- Use JPEG, GIF, PNG, BMP e WebP para formato de imagens
- Deixe seu site responsivo para _mobile_ e coloque dentro do `head` um `<meta name="viewport">`
- Cuidado para não bloquear arquivos CSS ou JS que fazem a responsividade do site, isso pode confundir o google
- Utilize a propriedade `alt` dentro de _images tag_ para trazer acessibilidade a deficientes
- Criar relação de outros sites colocando seu _link_ em seus própios dominios, isso aumenta seu alcance no Google

O básico é isso, caso queiram ver em mais detalhes os assuntos ditos a cima [disponilbilizo o link da google](https://support.google.com/webmasters/answer/7451184?hl=en&ref_topic=9460495)

# 4. Execução

Agora que sabemos como devemos abordar vamos entender na prática quais são as regras do jogo!

## 4.1 Navegadores

A primeira cooisa que devemos prestar atenção é que cada navegador tem sua forma de interpretar CSS e HTML (Chrome, safari, opera, Internet Explorer, FireFox), então é importante sempre ter duas coisas com você na hora de desenvolver!

A primeira é [este link chamado Can I use](https://caniuse.com/), nele você escreve a propriedade que você deseja utilizar e verifica se ela roda sim ou não no navegador tanto para HTML quanto para CSS e até mesmo JS

Não precisa ser compátivel para todos, porém, é bom entender qual seu público alvo e entender qual ele navegador ele utilizara

A segunda é que algumas propriedades tem que ser ditas de formas separadas para cada navegador, um exemplo é a propriedade `border-radius` então serria mais ou menos assim

```
Android, IOS, Chrome, Safari: -webkit-
Firefox: -moz-
Internet Explorer: -ms-
Opera: -o-

-webkit-boder-radius:25px;
-moz-boder-radius:25px;
-o-boder-radius:25px;
boder-radius:25px;

```

Nas versões mais novas esse problema muitas vezes não existe, porém, nos navegadores mais antigos... é complicado meu amigo!!

Finalmente chegou a hora de aplicar os conhecimentos!!

## 4.2 Desenvolvimento

Animate.css
real favicon generatorr.net
Bootstrap, semantic ui, flexbox
Google Analytics

Nele você pode observar oque está indo bem no seu site, oque está indo mal, ver como o google olha parra seu site em suas pesquiisas e muito mais
