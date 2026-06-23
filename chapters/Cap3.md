# Layouts e Telas

* Telas
* Layouts
* Roteamento de telas 
* Roteamento dinâmico
* Grupo de rotas
* Layout Stack
* Layout Tabs

---


Até agora, o curso apenas guiou a manipulação dos elementos mais básicos de um aplicativo. Existe muita utilidade em juntar um componente inteiro em seu aplicativo, e sim, é um método eficiente, mas aplicativos não são uma lista inteira de componentes. Há um certo nível de interação dinâmica para um aplicativo; quando você abre uma **tela**, você espera ter uma interface com **botões**, que acessam outras **telas**, em um **layout** geral coeso. Criar um componente que lide com essa interação não é complexo com as informações que foram repassadas até agora, porém, é um processo árduo e repetitivo.

Inicialmente no guia, citamos que o ambiente de desenvolvimento se baseia não só no React Native, mas no **framework** Expo. *Mas até agora, o Expo não foi referenciado uma sequer vez!* é uma astúcia que alguém pode exclamar, e essa dúvida vai ser sanada neste capítulo aqui, pois é onde o Expo se aplica.

Até esse ponto do guia, o Expo foi apenas o ambiente mágico que lida com transformar seu código em um aplicativo no seu celular, e sim, é um foco do framework, porém não é onde iremos parar de explorar. O Expo é um conjunto de inúmeras ferramentas que nos ajudam compor o nosso aplicativo com alguma funcionalidade comum que necessitamos no aplicativo. Considere como se fosse uma espécie de canivete suíço. Necessita utilizar a câmera do celular? Armazenar arquivos? Enviar notificações? Puxar informações de localização? Detectar língua e tema do sistema? São todas funcionalidades que o Expo disponibiliza por meio de *pacotes npm*^1^ adicionais que você adiciona ao projeto. Além desses pacotes, que serão abordados com mais detalhe no próximo capítulo, o Expo em si disponibiliza funcionalidades que podem ser descritas como *extremamente comuns* no seu template de projeto base. Dentre elas, se destaca o ***roteamento de telas e layouts***.


Notas
 : ^1^ Todo pacote de extensão Expo deve ser instalado via o Expo em si. É possível adicionar comandos via `npm install expo-xyz`, mas não é instalado corretamente. Instale-os via o comando `npx expo install expo-xyz`.



## Roteamento básico

Para o roteamento de telas, o template inicial de um projeto Expo utiliza o pacote `expo-router`. É provavelmente um dos pacotes mais utilizados em um aplicativo Expo, pois permite que você crie **rotas** no seu aplicativo, isto é, um sistema que altere entre telas. Essas telas seguem **layouts**, que determinam como será exibido as telas da rota. Normalmente, os layouts disponibilizados no framework serão o que você utiliza, mas todas as ferramentas para criar layouts personalizados existem também.

O sistema do `expo-router` é baseado em roteamento via arquivos. Ou seja, a estrutura do projeto determina qual é a rota. Para ficar mais fácil compreender, abra um projeto em branco no navegador do computador.

### Rota
Ao abrir um projeto no seu computador, você provavelmente vê uma tela simples aberta no seu navegador. Veja a barra de endereço ativa; muito provavelmente, está exibindo o link `localhost:8081/`

Dependendo do seu conforto com desenvolvimento de páginas de Web, você pode compreender o que é esse link. O nosso servidor está hospedado no endereço `localhost:8081`, então não há necessidade de considerar essa parte. A *rota ativa*, ou seja, a página exibida, é o *restante* do link atual, que seria o solitário `/`, a rota inicial!

Abra em um editor a pasta do projeto. Verá que na pasta de arquivos código-fonte `app/` ou `src/app/`, temos a seguinte estrutura:

Pasta Base
: `index.tsx` 
: `_layout.tsx`

Os arquivos específicos estão localizados aqui. Por padrão, o roteamento do Expo **sempre** busca os arquivos na pasta `app/`.
Dentro da pasta base, o componente que descreve a tela inicial se localiza no `index.tsx`, e o componente que *determina* o layout da rota é o `_layout.tsx`. 

Se você explorar o arquivo do layout, verá algo similar com isso:

```jsx
import { Stack } from "expo-router";

export default function RootLayout() {
		return <Stack />;
}
```

Esse layout base é o **stack**, que será detalhado em breve. Aqui, o stack está sendo aplicado na sua forma mais básica, sem nenhuma configuração. Isso significa que ele automaticamente registra uma *nova rota* no aplicativo ao criar um novo arquivo. Copie o componente da tela inicial `index.tsx`, e renomeie a cópia para algo como `rota2.tsx`. Faça edições no arquivo, para esclarecer o fenômeno adiante.

Ao salvar o projeto, vá na barra de navegador e adicione ao final do link `rota2`. A rota ativa passará a ser `/rota2`. Veja que agora a página carrega a sua cópia da tela inicial com edições! Você navegou *entre duas rotas* do aplicativo. 

Mas isso requer o navegador! Não queremos esse método, pois não é possível alterar as telas no celular. O método correto de alterar rotas é ou por utilizar um componente padrão do `expo-router` ou utilizar o objeto `router`. Por enquanto, utilizaremos os componentes padrões.

```ts
import { Link } from "expo-router";
```

Esse componente é utilizado de forma bem simples: O instancie com a propriedade `href` definida para a *rota* que quer acessar.

**index.tsx:**
```jsx
<Link href="/rota2">Rota 2</Link>
```

Ao clicar nesse link em qualquer dispositivo, o aplicativo navegará para a rota `/rota2`.

Ao testar no celular, fica bem evidenciado o que o layout stack está fazendo, que não era o caso no navegador.

### Layout Stack
Anteriormente, descrevemos que o **stack** foi instanciado com sua forma mais básica. Mas o que isso significa?

```jsx
<Stack />
```

Quando utilizamos o componente sem nenhuma configuração, o layout automaticamente configura as rotas locais sob o layout de uma **tela stack**. O que isso significa é que todas as telas irão seguir o mesmo padrão: A tela é demonstrada com um cabeçalho (posteriormente referido por *header*), que contém um título com o nome da rota atual, e botões de navegação. Mas se você quer editar alguma dessas opções:

- Editar o título da tela
- Remover o header
- Escolher quais telas são partes do layout Stack

Ou outra opção, você necessita configurar o layout. Não se preocupe, não é um processo difícil. Tudo já está importado quando você utiliza o `Stack`.

```jsx
<Stack>
	<Stack.Screen 
		options={{ headerShown: false }} 
		name="index"
	/>
	<Stack.Screen 
		options={{ headerTitle: "Rota 2" }} 
		name="rota2"	
	/>
</Stack>
```

Veja a documentação do Expo para as opções possíveis para as telas do Stack.

Adicionar um arquivo adiciona uma rota. Mas como funciona uma rota?

## Roteamento, em detalhe

O roteamento do `expo-router` é **baseado em arquivos**. Isto é, a rota é o mapeamento direto da estrutura do sistema. Ter uma estrutura de arquivos como a seguinte:

<img src="../figuras/diretorio1.svg" width="40%">

Disponibiliza as seguintes rotas:

- `/` (padrão)
-  `/rota2/` 
-  `/interno/rota3/`

Perceba que os nomes das pastas e arquivos do projeto modifica quais links estão disponíveis. Em dispositivos que não são o navegador, você os acessa por um link:

```jsx
<Link href="/"> Página Inicial </Link>
<Link href="/rota2/"> Rota 2 </Link>
<Link href="/interno/rota3/"> Rota interna </Link>

```

Há algumas formas únicas de rotear arquivos, que podem ser úteis em seu aplicativo.

### Rotas dinâmicas

<img src="../figuras/diretorio3.svg" width="40%">

O nome de um arquivo cercado por colchetes (`[]`) cria uma **rota dinâmica**. Ou seja, quando roteamos para um link assim:

```jsx
<Link href="/user/34"> Ver usuário </Link>
<Link href="/posts/10"> Ver post </Link>

```

Os arquivos `[id].tsx` capturam a rota e renderizam. Ao chamar o hook do `expo-router` chamado `useLocalSearchParams()`, você coleta o valor atribuído na rota. Por exemplo, na página `/user/34/`, chamar o hook retornaria `34`.

Pastas também têm a capacidade de capturar uma rota dinâmica. Por exemplo, considere um caminho `/user/[id]/edit.tsx`. Ao rotear para `/user/34/edit/`, você consegue capturar o valor 34 dentro de `edit.tsx`.


### Grupos de rotas

<img src="../figuras/diretorio4.svg" width="40%">

O nome de uma pasta cercado por parênteses (`()`) cria um **grupo de rotas**. Considere-os como uma *rota anônima*, isto é, um jeito de agrupar arquivos sem alterar sua rota. No exemplo acima, todos os arquivos são filhos da pasta `(abas)`, porém as páginas são expostas nos seguintes links:

- `/inicio/`
- `/perfil/`
- `/config/`

Perceba que nenhuma rota passa por `(abas)`. São todas rotas que "excluíram" o pai. Servem para agrupar rotas sem modificar os links, úteis para certos casos. Um desses sendo o **layout em abas**.

### Tabs

Como vimos no exemplo dos grupos de rotas, a pasta `(abas)` serve exatamente para isolar essa estrutura de navegação sem interferir nos links do aplicativo. Perceba que restou um arquivo `_layout` no grupo; aqui, ele pode modificar o layout de todas as rotas do grupo. Para isso, uma sugestão é o layout **Tabs**, que organiza as telas em abas.

O layout de abas cria aquela famosa barra de navegação fixada na parte inferior da tela do celular, ideal para as telas principais do sistema. Para converter o comportamento do grupo para abas, a lógica é idêntica à do `Stack`, mas substituindo os componentes correspondentes vindos do `expo-router`.

Abra o arquivo `_layout.tsx` localizado dentro da sua pasta de grupo e configure-o da seguinte maneira:


```jsx
import { Tabs } from "expo-router";

<Tabs screenOptions={{ headerShown: true }}>
	<Tabs.Screen
		name="inicio"
		options={{
			title: "Home",
		}}
	/>
	<Tabs.Screen
		name="perfil"
		options={{
			title: "Meu Perfil",
		}}
	/>
	<Tabs.Screen
		name="config"
		options={{
			title: "Ajustes",
		}}
	/>
</Tabs>
```

Assim como no caso do layout Stack, consulte a documentação do Expo para o layout Tabs para mais configurações. Uma configuração interessante é adicionar ícones, conforme o sistema de ícones do Expo. A propriedade de ícone é disponibilizada pela opção `tabBarIcon`, que aceita um componente React que recebe a prop `color`. Veja o exemplo da documentação:
```jsx
// ...
<Tabs.Screen 
	name="index"
	options={{
		title: "Home",
		tabBarIcon: ({ color }) => 
			<FontAwesome size={28} name="home" color={color} />,
	}}
/>
```

Criamos um layout de abas no celular. Resulta em algo parecido com o exemplo abaixo:

<img src="../figuras/tela1.svg" width="40%" alt="Layout *Tabs*, no celular">

---

[← Capítulo anterior](Cap2.md)
[Próximo capítulo →](Cap4.md)