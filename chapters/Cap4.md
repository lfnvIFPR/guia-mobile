# Aplicações Externas

* APIs
* Interação assíncrona
* useEffect
* AsyncStorage

---


Para um aplicativo ser útil, ele deve ser capaz de várias coisas, até mesmo algo que você não imaginaria. Mas não é preciso inventar a roda novamente; a maioria dos problemas já foram abordados por outras aplicações. *Então, vamos utilizar outras aplicações para nosso benefício!*

Inclusive, é exatamente o que estamos fazendo com o React Native e o Expo. Sem eles, teríamos que escrever código nativo à mão que interage com a máquina de cada celular. Esse trabalho é muito custoso para o nosso caso, então, utilizamos o framework. 


Este capítulo abordará a interação do aplicativo com o mundo exterior. Para isso, abordará o consumo de APIs, como interagir com elas utilizando o useEffect e assincronismo, e como armazenar informação localmente.

---

## Consumindo APIs
A sigla API significa *Application Programming Interface*, isto é, uma interface que conecta com outra aplicação. Ela serve para "chamar" outros programas que podem ser integrados diretamente aos seus projetos. Um exemplo é uma API que possui informações de todos os *pokémons*: você não precisa formatar todas as informações, já que alguém já fez isso! Basta *consumir* a API para usar essas informações. Frequentemente, as APIs retornam informações em arquivos JSON, abreviação de *JavaScript Object Notation*, fornecendo um padrão que pode ser lido por diferentes linguagens de programação. *(Inclusive, é claro, JavaScript!)*

### Hook useEffect, em detalhe

Para evitar problemas, utilizaremos o hook **useEffect**. O código pode ser visto assim:

```jsx
useEffect(() => {
    console.log("Mensagem a ser exibida no console")
}, [stateMonitorado1, stateMonitorado2]);
```
Note que onde estão escritos as variáveis de "stateMonitorado" define quais valores executarão o **efeito**. Apenas valores definidos por outros hooks podem ser utilizados. Não há necessidade se popular o array, mas ele sempre estará la. Em casos que ele esteja vazio, o efeito será executado sempre que o **componente é renderizado**, que chamamos de *on mount*. Utilizando da sintaxe acima, podemos monitorar os states que serão usados ao consumir as APIs. Exemplo:

```jsx
const [nome, setNome] = useState('');
useEffect(() => {
    console.log("Essa mensagem será exibida sempre que o 'nome' mudar");
}, [nome]);
```

Se lembre de importar os hooks quando for necessário!

```jsx
import { useEffect, useState } from 'react';
import { FlatList, StyleSheet, View } from 'react-native';
```

Vamos preparar um exemplo para consumir uma API com informações de países. É necessário primeiro preparar a variável que armazenará as informações, caso contrário não será possível salvar nada retornado da API.

```ts
const [paises, setPaises] = useState<any[]>([]);
```

```jsx
const url = 'https://www.smartprova.com.br/api-testes/paises/';
const buscarPaises = async () => {
  try {
    const resposta = await fetch(url);
    const dados = await resposta.json();
    setPaises(dados);
} catch (error) {
    console.log("Erro ao buscar países:", error);
  }
};
```
Utilizamos a função `async` para o código não executar de forma **síncrona**, ou seja, interrompendo o fluxo de lógica do programa. Logicamente, isso se chama de **execução assíncrona**, como indicado pela keyword. Funções `async` podem utilizar o `await`, que espera outra função assíncrona finalizar, como se fosse síncrona. Já que a função exterior ainda é assíncrona, ela não bloqueia o nosso programa, mas ainda sim espera as duas funções internas para assegurar fluxo de código. Nesse caso, estamos esperando a informação da API e o seu processamento em JSON. Para chamar a função acima, vamos usar o seguinte código em um `useEffect`:
```jsx
useEffect(() => {
  buscarPaises();
}[]);
```
Agora para exibir as informações vamos criar um *FlatList*, componente útil para renderizar listas de objetos, no componente principal e criar um componente chamado CardPais:

```jsx
return (
  <View style={styles.container}>
    <FlatList
      data={paises}
      renderItem={({ item }: any) =>
      <CardPais conteudo={item} />}
    />
  </View>
);
```

```jsx
import { Image, StyleSheet, Text, View } from 'react-native';

export default function CardPais(props: any) {
  return (
    <View style={styles.container}>
      <View style={{ width: 140 }}>
        <Image style={styles.bandeira} source={{ uri: props.conteudo.bandeira }} />
      </View>
      <View>
        <Text style={styles.title}>{props.conteudo.nome}</Text>
        <Text style={styles.info}>Capital: {props.conteudo.capital}</Text>
        <Text style={styles.info}>População: {props.populacao} habitantes</Text>
        <Text style={styles.info}>Idioma: {props.idioma}</Text>
      </View>
    </View>
  );
}
```

---


## Async Storage

Uma forma prática de evitar a necessidade de enviar todo tipo de informação para um banco de dados é o uso do armazenamento interno, e para isso usamos o **Async Storage**. É uma biblioteca Expo assim como o `expo-router`, e é útil em casos como salvar preferências de usuário e configurações de aplicativo, pois será armazenado apenas pelo próprio dispositivo. Primeiro, inicie um terminal e execute o seguinte comando: 

```sh
npx expo install @react-native-async-storage/async-storage
```

Então, no seu programa, você irá importar da seguinte forma.

```jsx
import AsyncStorage from '@react-native-async-storage/async-storage';
```

Vale também ressaltar que o Async Storage armazena apenas dados do tipo `string`. Vamos criar um state chamado texto para armazenar algo digitado pelo usuário.

```jsx
const [texto, setTexto] = useState("");
```

Agora vamos criar um elemento TextInput que irá chamar o setTexto, usado para atualizar o valor do state texto. Crie também um elemento para ler o texto, que será funcional até o fim do capítulo. O foco principal é no atributo onChangeText, que é usado para atualizar o valor de texto.
```jsx
<TextInput
    style={styles.input}
    onChangeText={ (texto) => setTexto(texto)}
    value={texto}
    placeholder="Digite algo aqui"
/>

<Text style={styles.texto}>O que está salvo no dispositivo?</Text>
<Text style={styles.texto}>{texto}</Text>
```
Atualmente o estado só está sendo alterado pelo TextInput. Para salvá-lo, vamos criar uma função:

```jsx
function atualizarConteudo(conteudo: string){
    setTexto(conteudo);
    storeData(texto);
}
```
Agora, no valor onChangeText do TextInput, altere para:
```jsx
onChangeText={ (texto) => atualizarConteudo(texto)}
```

Mas a função storeData não existe ainda! Vamos a criar em seguida. Seguimos como indica a documentação do Async Storage:

```jsx
const storeData = async (conteudo: any) => {
  try {
    const jsonValue = JSON.stringify(conteudo);
    await AsyncStorage.setItem('my-key', jsonValue);
  } 
  catch (e) {
    console.log(e);
  }
};
```
Agora o armazenamento deve estar funcionando, mas a exibição quebra quando a aplicação é reiniciada. Para arrumar esse problema, criamos a seguinte função para resgatar os dados que foram salvos da última vez. A função irá buscar um dado com o ID `'my-key'` e, caso exista, será recuperado.

```jsx
const getData = async () => {
  try {
    const jsonValue = await AsyncStorage.getItem('my-key');
            
    if(jsonValue != null) {
      console.log(JSON.parse(jsonValue));
      setTexto(JSON.parse(jsonValue));
    }
  } 
  catch (e) {
    console.log(e);
  }
};
```
Como queremos que o dado seja resgatado sempre que for reiniciada a aplicação, vamos utilizar um useEffect cuja lista de dependência não vigia um state específico; assim, a função é executada sempre que o componente renderizar pela primeira vez.

```jsx
useEffect(() => {
    getData();
}, []);
```

O componente final fica assim:


```jsx
export default function Exemplo() {
  const [texto, setTexto] = useState("");
  const storeData = async (conteudo: any) => {
    try {
      const jsonValue = JSON.stringify(conteudo);
      await AsyncStorage.setItem('my-key', jsonValue);
    } 
    catch (e) {}
  };
  const getData = async () => {
    try {
      const jsonValue = await AsyncStorage.getItem('my-key');
      if(jsonValue != null) {
        setTexto(JSON.parse(jsonValue));
      }
    } 
    catch (e) {}
  };

  function atualizar (conteudo: string) {
    setTexto(conteudo);
    storeData(texto);
  }

  useEffect(() => getData(), []);

  return (
    <View>
      <TextInput
        onChangeText={ (texto) => atualizar(texto) }
        value={texto}
        placeholder="Digite algo aqui"
      />
      <Text>O que está salvo no dispositivo?</Text>
      <Text>{texto}</Text>
    </View>
  );
}

```

---

[← Capítulo anterior](Cap3.md)
[Próximo capítulo →](Cap5.md)