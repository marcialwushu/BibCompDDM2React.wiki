# React Native: O que é e como funciona

![](https://cdn-images-1.medium.com/max/800/1*8LtfhtjIw7MwgQFSCv26xw.jpeg)

A tendência de usar o React Native para desenvolver aplicativos iOS e Android está crescendo. Mas o que exatamente é o React Native e como funciona sob o capô? Para entender isso, precisamos primeiro saber um pouco sobre o React.

## O que é react?

React é uma biblioteca JavaScript para criar interfaces com o usuário. Um conceito-chave no React é o de um componente. Um componente é uma parte específica da interface do usuário, como este campo de entrada do Facebook.

![Um exemplo de um componente de interface do usuário](https://cdn-images-1.medium.com/max/800/1*3HaqRjux0ihmncKqeR2ZfA.png)

Para exibir este componente usando o React, nosso código deve ser algo como isto:

```
render () { 
  return <WriteComment />; 
}

```

Os componentes no React são compostos e reutilizáveis. Um componente pode consistir em outros componentes e em primitivos. No caso de um componente da web, exemplos de um primitivo seriam elementos HTML, como ```div``` e ```span```.

```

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

## O que é Reagir Nativo?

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

