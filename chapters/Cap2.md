# Fundamentos do React Native

* Componentes
* Props
* Estilos
* Hooks
* Atomicidade

---

Neste capítulo, serão exploradas a lógica e a arquitetura do React Native. A compreensão da estruturação de interfaces, do gerenciamento de dados e da reatividade do sistema é essencial para o desenvolvimento de aplicações escaláveis.

## Conceitos Básicos do Framework

O desenvolvimento em React Native é fundamentado na **Componentização**. Em termos práticos, componentizar significa fragmentar a interface do aplicativo em unidades *menores, independentes e reutilizáveis*. Em vez de elaborar uma tela complexa em um arquivo único e extenso, o fluxo de trabalho ideal envolve a construção de módulos funcionais, como botões ou barras de pesquisa, que são posteriormente agrupados para formar a interface final. Essa prática é referida de Atomicidade, e iremos abordá-la com mais detalhe no final do capítulo.

Essa abordagem traz diversas vantagens. A **reutilização de código** é uma das principais, pois um componente padronizado pode ser instanciado em múltiplas telas do sistema. Além disso, a **manutenção** se torna muito mais eficiente, já que alterações no design ou na lógica de um componente refletem globalmente no aplicativo. Por fim, o **isolamento de responsabilidade** facilita a identificação de bugs e a leitura da estrutura do projeto.

Todo componente React Native apresenta a seguinte estrutura:

```jsx
// Espaço fora da função: importações, definições, etc;
import { useState } from 'react';
import { View, Text, Button, StyleSheet } from 'react-native';

const VALOR_INICIAL = 0;

// Componente: função Javascript que retorna um fragmento HTML
export default function Contador() {
  // Esse espaço antes de retornar serve 
  // para organizar lógica no componente

  // Hooks são funções React que lidam com estado variável
  // (ou funções personalizadas que chamam funções React)
  const [quantidade, setQuantidade] = useState(VALOR_INICIAL);

  // Antes de retornar, podemos definir funções de callback
  // para atribuír a nossos componentes
  function adicionarClique() {
    setQuantidade(quantidade + 1);
  }

  // A função retorna um fragmento HTML SINGULAR!
  // É como se fosse uma espécie de HTML que interage com JS
  // Perceba os parênteses ( () ). Eles permitem a quebra de
  // linha entre a keyword "return" e o fragmento, desse jeito:
  return (
    <View style={styles.container}>
      <Text style={styles.texto}>Você clicou {quantidade} vezes</Text>
      <Button onPress={adicionarClique} title="Registrar Clique"/>
    </View>
  );
}
```

## Componentes Nativos e Estilização

Diferente do ambiente Web que utiliza tags HTML clássicas, o React Native emprega componentes nativos fornecidos pelo framework. Estes componentes são mapeados e convertidos nas interfaces equivalentes de Android e iOS durante a compilação.

Entre os principais componentes essenciais, destaca-se a **View**, que funciona como um elemento estrutural básico e é utilizada para agrupar e organizar outros componentes. Para a renderização de caracteres tipográficos, utiliza-se o **Text**, sendo obrigatório que qualquer texto no aplicativo seja encapsulado por este componente. Quando há a necessidade de entrada de dados via teclado pelo usuário, entra em cena o **TextInput**. Já para conteúdos que excedem os limites da tela, o **ScrollView** atua como um contêiner de visualização que implementa a rolagem automática.

A formatação visual desses componentes é realizada através de uma API própria de estilos. Sua sintaxe assemelha-se muito ao CSS tradicional^1^, com a distinção técnica de que o layout de posicionamento no React Native depende primariamente do **Flexbox**. Por padrão, a direção dos elementos é configurada como coluna. 

Já que a formatação dos estilos é feita via um objeto JavaScript, podemos notar que não há *necessidade* de criar um StyleSheet via a função `StyleSheet.create()`. Você pode simplesmente criar um objeto dentro do atributo style. Essa estilização se chama *inline*, e é útil para pequenos detalhes.

Você pode passar um array de valores para a propriedade `style` de um componente. A ordem deles dita a precedência de estilos, iniciando do primeiro, e finalizando pelo último.


Observe o exemplo a seguir, com as três características descritas:

```jsx
import { StyleSheet, Text, View } from 'react-native';

export default function ExemploEstilo() {
  return (
    <View style={styles.tela}>
      <View style={styles.caixaAzul}>
        <Text style={styles.texto}>Caixa 1</Text>
      </View>
      <View style={styles.caixaVerde}>
        <Text 
          style={[
              styles.texto, 
              { color: 'yellow' }
            ]}
        >Caixa 2</Text>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  tela: {
    flex: 1, 
    backgroundColor: '#f5f5f5',
    justifyContent: 'center', 
    alignItems: 'center', 
  },
  caixaAzul: {
    width: 100,
    height: 100,
    backgroundColor: 'blue',
  },
  caixaVerde: {
    width: 100,
    height: 100,
    backgroundColor: 'green',
  },
  texto: {
    color: 'white',
    fontWeight: 'bold',
  }
});
```
Caso não seja acostumado com o Flexbox, há diversos recursos online que explica em detalhes seu uso. Dentre elas, a mais comum é a propriedade `flex-direction`. Para um guia visual de como ela funciona, segue a figura abaixo:

<img src="../figuras/flexDirection.svg" width="40%" alt="Descrição visual da propriedade `flex-direction`">


Notas
 : ^1^ Nem todas as propriedades CSS existem no React Native. Algumas foram omitidas. Perceba que propriedades CSS estão escritas utilizando hífen (chamado de `kebab-case`). Não é possível utilizar essa nomenclatura no código JavaScript, portanto utilizamos o `camelCase`, que alterna entre caixa alta e baixa a cada palavra. Então `flex-direction` vira `flexDirection`.

---

## Propriedades

As propriedades, referidas como **Props**, funcionam como os parâmetros de uma função; elas representam a forma mais simples de enviar informações de um componente para outro. Elas permitem que um componente pai envie dados personalizados para um componente filho.

É importante ressaltar que as props são imutáveis. O componente que as recebe não tem autorização para modificá-las, limitando-se apenas a exibi-las ou utilizá-las internamente. 

Para entender melhor de forma prática e direta (sem a necessidade de criar interfaces complexas), imagine um componente simples que dá boas-vindas a um usuário. Em vez de criar um componente diferente para cada pessoa ou copiar e colar o mesmo código várias vezes, podemos usar a propriedade genérica `props` e acessar um valor chamado `nome` para personalizar a mensagem diretamente:

```jsx
import { Text, View } from 'react-native';

export function Saudacao(props) {
  return (
    <Text style={{ fontSize: 18, margin: 5 }}>
      Olá, {props.nome}! Seja bem-vindo ao app.
    </Text>
  );
}

export default function App() {
  return (
    <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
      <Saudacao nome="Ana" />
      <Saudacao nome="Carlos" />
      <Saudacao nome="Beatriz" />
    </View>
  );
}
```

## Estado e o Hook useState

Enquanto as Props lidam com dados fixos recebidos externamente, o **Estado**  *(State)* é a memória local e mutável de um componente. Ele gerencia informações que se alteram de acordo com as interações do usuário. 

A manipulação de estado em funções React é realizada pelos Hooks. O hook de estado permite declarar uma variável de memória e sua respectiva função de atualização. Sempre que essa função é invocada, o React Native re-renderiza o componente automaticamente. Segue um simples programa que executa a funcionalidade do hook:

```jsx
import { useState } from 'react';
import { View, Text, Button, StyleSheet } from 'react-native';

export default function Contador() {
  const [quantidade, setQuantidade] = useState(0);

  function adicionarClique() {
    setQuantidade(quantidade + 1);
  }

  return (
    <View style={styles.container}>
      <Text style={styles.texto}>Você clicou {quantidade} vezes</Text>
      <Button onPress={adicionarClique} title="Registrar Clique"/>
    </View>
  );
}
```

*Mas qual a necessidade de uma variável de estado?* Se você executar um código que apenas define uma varíável, verá que o código não funciona.

```jsx
let quantidade = 0;

function adicionarClique() {
  quantidade += 1;
}

return (
  <View>
    <Text>Você clicou {quantidade} vezes</Text>
    <Button onPress={adicionarClique} title="Registrar Clique"/>
  </View>
);
```

Perceba que isso é uma função. Quando registramos esse valor para o motor do React Native, o texto apenas exibirá um 0 fixo. Para que o texto atualize durante a execução, necessitamos que o sistema *observe* nossos valores. Assim, explica a necessidade do hook. Toda chamada de `useState()` segue a mesma lógica:

```ts
const [estado, setterEstado] = useState(0);
```

O valor que atribuímos no parâmetro é o **valor inicial** da variável. Chamamos a função `setterEstado` para atribuír outro valor para a variável `estado`. Caso utilize arquivos *TypeScript* (`.ts`), a função vai ser restringida ao tipo do valor inicial, ou a que você queira definir.


```ts
const [msg, setMsg] = useState<string>("Texto!");
//...
setMsg("Outro!");
```

Os nomes da variáveis de estado e de sua função *setter* não têm restrições. Pode utilizar qualquer nome, até mesmo o que não é prático:

```ts
const [tentativas, setTentativas] = useState(3);
const [acordado, acordar] = useState(true);
const [ok, nao] = useState<boolean | undefined>();
// ...
setTentativas(5);
acordar(true);
nao(false); // ???
```

Assim como no exemplo anterior, para utilizar valores no *fragmento* retornado na função, escreva seu nome entre chaves (`{}`):

```jsx
const [msg, setMsg] = useState<string>("Texto!");
//...
return <Text>A mensagem é {msg}.</Text>
```

## Efeitos Colaterais e o Hook useEffect

O hook de efeito é empregado para gerenciar efeitos colaterais no ciclo de vida de um componente. Isso abrange operações como consumo de APIs externas, assinaturas de eventos ou manipulações assíncronas no momento em que a tela é montada ou atualizada. O uso desse hook será abordado com muito mais detalhe no Capítulo 4, *Aplicações Externas*, deste guia.

Esse hook recebe dois argumentos: uma função de retorno e um **lista de dependências** que determina quando a função deve ser reexecutada. O que isso significa é que quando o React *observa* uma mudança em qualquer estado dentro da lista, ele executará a função. Por padrão, sempre executará quando o componente *carregar pela primeira vez*, que se chama **montar** (*mounting*).

```jsx
import { View, Text, StyleSheet } from 'react-native';

export default function CarregamentoDados() {
  const [status, setStatus] = useState('Processando dados...');

  useEffect(() => {
    const timer = setTimeout(() => {
      setStatus('Dados carregados com sucesso!');
    }, 3000);
    
    return () => clearTimeout(timer);
  }, []);

  return (
    <View style={styles.container}>
      <Text style={styles.texto}>{status}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', alignItems: 'center' },
  texto: { fontSize: 18 }
});
```

## O Princípio da Atomicidade

À medida que o projeto ganha escala, a organização do código torna-se indispensável. Para manter essa estrutura de forma eficiente, adota-se o conceito de *Design Atômico*. Essa metodologia classifica os componentes do aplicativo com base em seu nível de complexidade, partindo do elemento mais básico até a construção da tela completa.

Nessa abordagem, a interface é dividida em quatro estágios principais. O primeiro deles é composto pelos **Átomos**, que são os elementos indivisíveis e fundamentais da interface, como um simples texto, um ícone ou um botão. Quando unimos dois ou mais átomos para executar uma função específica, formamos as **Moléculas**, a exemplo de um campo de busca que integra uma caixa de texto e um ícone de lupa.

Avançando na estrutura, o agrupamento de moléculas e átomos resulta nos **Organismos**, que são seções maiores e independentes, como um cabeçalho superior ou um formulário completo de cadastro. Por fim, a união de diversos organismos compõe as **Páginas** ou Telas, que representam o resultado visual final com o qual o usuário irá interagir.

Na prática, a aplicação desse conceito reflete diretamente na organização dos arquivos do projeto, separando os códigos em pastas dedicadas para átomos, moléculas e organismos, além de um diretório exclusivo para as telas. Com essa base arquitetônica e estrutural estabelecida, o próximo passo no fluxo de desenvolvimento exige o entendimento de como realizar a navegação e a transição entre as telas recém-criadas, tema que será explorado no próximo capítulo.

Quando criarmos componentes que definem pequenas estruturas de nosso aplicativo, como cabeçalhos, cartões *(cards)*, listas, grupo de botões, menus, ou qualquer outra funcionalidade do aplicativo, veja qual categoria ela se encaixa. Em geral, esse princípio não é *dogmático*, mas sim uma recomendação. A sugestão é iniciar o desenvolvimento de certa funcionalidade com isso em mente para organizar bem o projeto.

<img src="../figuras/atomicidade.svg" width="80%" alt="Descrição visual da Atomicidade">

---

[← Capítulo anterior](Cap1.md)
[Próximo capítulo →](Cap3.md)