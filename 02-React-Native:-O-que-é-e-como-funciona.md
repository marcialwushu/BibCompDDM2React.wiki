# React Native: O que é e como funciona

![](https://cdn-images-1.medium.com/max/800/1*8LtfhtjIw7MwgQFSCv26xw.jpeg)

A tendência de usar o React Native para desenvolver aplicativos iOS e Android está crescendo. Mas o que exatamente é o React Native e como funciona sob o capô? Para entender isso, precisamos primeiro saber um pouco sobre o React.

## O que é react?

React é uma biblioteca JavaScript para criar interfaces com o usuário. Um conceito-chave no React é o de um componente. Um componente é uma parte específica da interface do usuário, como este campo de entrada do Facebook.

![Um exemplo de um componente de interface do usuário](https://cdn-images-1.medium.com/max/800/1*3HaqRjux0ihmncKqeR2ZfA.png)

Para exibir este componente usando o React, nosso código deve ser algo como isto:

```jsx
render () { 
  return <WriteComment />; 
}

```

Os componentes no React são compostos e reutilizáveis. Um componente pode consistir em outros componentes e em primitivos. No caso de um componente da web, exemplos de um primitivo seriam elementos HTML, como ```div``` e ```span```.

```jsx

render () { 
  return ( 
    <div> 
      <ProfilePicture /> 
      <CommentInput /> 
    </ div> 
  ); 
}

```

React é inteligente. Ele detecta quais componentes precisam ser renderizados novamente com base nas alterações nos dados e quais não. Isso faz com que seja rápido e poderoso, e é por isso que é uma escolha popular para o desenvolvimento de aplicativos da web.

Mas o React não está vinculado ao modelo de objeto de documento (DOM) do navegador. Com o React, também podemos criar outros tipos de interfaces de usuário, como aplicativos para dispositivos móveis.

## O que é React Native ?

O React Native oferece uma maneira de construir aplicativos móveis usando React e JavaScript.

Em vez do ```span``` primitivo, que temos na web, o React Native oferece o ```Text``` primitivo. Se estivermos criando um aplicativo iOS, o React Native garantirá os ```Text``` resultados com um iOS nativo ```UIView``` contendo o texto. Se estivermos criando um aplicativo Android, isso resultará em um nativo ```TextView```.

Isto é muito importante. Apesar de estarmos construindo nosso aplicativo usando JavaScript, não obtemos um aplicativo da Web incorporado ao shell de um aplicativo móvel. O resultado é um aplicativo nativo para iOS ou Android.

## Como funciona?

Existem dois segmentos importantes em execução em cada aplicativo React Native.

Um deles é o segmento principal, que também é executado em cada aplicativo nativo padrão. Ele manipula a exibição dos elementos da interface do usuário e processa os gestos do usuário.

O outro é específico para React Native. Sua tarefa é executar o código JavaScript em um mecanismo JavaScript separado. O JavaScript lida com a lógica de negócios do aplicativo. Também define a estrutura e as funcionalidades da interface do usuário.

Esses dois threads nunca se comunicam diretamente e nunca bloqueiam um ao outro.

![](https://cdn-images-1.medium.com/max/800/1*4OgeQn-kPyWFCJQmg_fYBw.jpeg)

## Como os tópicos interagem?

Entre esses dois segmentos está a chamada ponte, que é o núcleo do React Native. A ponte tem três características importantes.

*Assíncrono*. Permite a comunicação assíncrona entre os encadeamentos. Isso garante que eles nunca bloqueiem um ao outro.

*Em lote*. Ele transfere mensagens de um thread para o outro de maneira otimizada.

*Serializável* Os dois threads nunca compartilham ou operam com os mesmos dados. Em vez disso, eles trocam mensagens serializadas.

![A arquitetura nativa do React](https://cdn-images-1.medium.com/max/800/1*o-lYhSfOzgl9regzTpLc5g.jpeg)

## Como é o processo de desenvolvimento?

Agora entendemos os fundamentos da arquitetura do React Native. Seria interessante verificar como é o processo de desenvolvimento.

Primeiro, abrimos nosso projeto usando nosso editor favorito. Digamos que tenhamos um componente chamado Greeting, que exibe apenas um texto que diz "Olá!"

![Um componente React Native muito simples](https://cdn-images-1.medium.com/max/800/1*9M52wRirJnNNR_kKEt0QTg.jpeg)

Para iniciar o aplicativo iOS, precisamos executar a react-native run-iospartir da linha de comando. Isso iniciará o aplicativo em um simulador ou em um dispositivo real, se tivermos um conectado ao computador. O resultado será assim:

![](https://cdn-images-1.medium.com/max/800/1*aI43-h-4Q7RApHo9doBH2A.jpeg)

Se mudarmos de ideia e quisermos que nosso aplicativo diga "Hello!" Em vez de "Hi!", Poderemos abrir nosso editor e alterar o texto. Então, no simulador, podemos pressionar ```Command + R```, como fazemos ao recarregar uma página da web. A mudança será imediatamente visível! Em vez de esperar por um processo de criação que pode demorar um minuto, temos feedback instantâneo. Isso torna o desenvolvimento bastante rápido.

![Recarregamento instantâneo, como trabalhar em um aplicativo da web](https://cdn-images-1.medium.com/max/800/1*cPVgkURqQ5EhI9FnddPqYg.gif)

Para iniciar o nosso aplicativo para Android, precisamos executá-lo ```react-native run-android```. Para isso, podemos reutilizar completamente nosso ```Greeting``` componente. Isso ocorre porque o componente não contém nenhum código específico da plataforma. O React Native irá garantir que ele forneça um Android em ```TextView``` vez de um iOS ```UIView```. Esse potencial de reutilização de código é um dos lados mais fortes dessa tecnologia.

![Nosso aplicativo para Android, que utiliza o mesmo componente "Saudação"](https://cdn-images-1.medium.com/max/800/1*Wy6gjKC90IHmkCJtdL-5iA.jpeg)

Mas para mim, a característica mais interessante é a maneira como podemos depurar nosso aplicativo. No menu do desenvolvedor do dispositivo, podemos escolher "Depurar JS remotamente". Isso iniciará o Google Chrome e executará o JavaScript no navegador em vez de executá-lo no dispositivo. O React Native irá configurar uma conexão de soquete da web entre o dispositivo e o navegador. Isso nos permitirá usar o poderoso console do desenvolvedor do Chrome. Com ele, a depuração é fácil, especialmente se você estiver vindo de um plano de desenvolvimento web.

![Depurando um aplicativo Reagt Native com o console do desenvolvedor do Chrome](https://cdn-images-1.medium.com/max/800/1*cIZsEw59SseQlCpZkRJt9Q.jpeg)

É isso! Se você quiser dar uma olhada mais de perto no React Native, eu recomendaria as seguintes apresentações:

- [Aprenda uma vez, escreva em qualquer lugar: Introdução à React Native - Aaron Greenwald](https://www.youtube.com/watch?v=LIeqUPvh8qY)
- [React Native : sob o capô - Alexander Kotliarskyi](https://www.youtube.com/watch?v=hDviGU-57lU)
- [React Visão Geral da Arquitetura Nativa - Tadeu Zagallo](https://www.youtube.com/watch?v=Ah2qNbI40vE)
- [Sob o capô de React Native - Martin Konicek](https://www.youtube.com/watch?v=8N4f4h6SThc)
- [Um Mergulho Profundo em React Native - Christopher Chedeau](https://www.youtube.com/watch?v=7rDsRXj9-cU)

---

ARTIGO ORIGINAL :
[MEDIUM - REACT NATIVE](https://medium.com/we-talk-it/react-native-what-it-is-and-how-it-works-e2182d008f5e)


LEITURA ADICIONAL: 
[TABLELESS - REACT NATIVE](https://tableless.com.br/o-que-voce-deve-saber-sobre-funcionamento-react-native/)



