# Colocando em Prática

* React Native Paper
* Firebase
* Autenticação 
* Banco de Dados
* Funcionalidades Nativas
* .env.local 
* EAS

---


Os guias até agora abordaram passos progressivamente maiores; Mas apenas forneceram blocos de informação. Agora, é o seu papel construir um aplicativo utilizando esses blocos soltos. Podemos criar uma entidade coesa unindo a construção de interfaces, o gerenciamento de estados e a persistência de dados. 

Neste capítulo, nosso objetivo é sair do campo da experimentação e adentrar o ecossistema real de produção. Você aprenderá a integrar bibliotecas de design, conectar seu aplicativo a serviços em nuvem, gerenciar dados de usuários e, por fim, compilar o seu projeto para distribuição. Para isso, exploraremos ferramentas indispensáveis no mercado atual: a biblioteca React Native Paper, Firebase (abrangendo Autenticação e Banco de Dados), integração de Funcionalidades Nativas, proteção de chaves com o arquivo `.env.local` e a geração do aplicativo utilizando o EAS (Expo Application Services).

---

## React Native Paper

Ao estudarmos o Princípio da Atomicidade nos capítulos anteriores, ficou claro que fragmentar a interface em Átomos, Moléculas e Organismos é uma prática recomendada para manter o código escalável. No entanto, construir cada botão estilizado, barra de pesquisa ou cartão de informação do absoluto zero pode se tornar uma tarefa árdua e suscetível a inconsistências visuais. É nesse cenário que introduzimos o **React Native Paper**.

O React Native Paper é uma biblioteca de componentes de interface de usuário (UI) de código aberto, rigorosamente baseada nas diretrizes do Material Design, criado pelo Google. Ele atua como um atalho inteligente, fornecendo componentes pré-construídos e altamente customizáveis que já lidam com as complexidades visuais de ambas as plataformas (Android e iOS).

### Por que utilizar uma biblioteca de UI?

A adoção do React Native Paper traz benefícios imediatos para o fluxo de desenvolvimento:

O primeiro foco é a **padronização visual**. Os componentes possuem um design unificado, fato que permite o aplicativo manter uma aparência coesa e profissional em todas as telas. Em seguida há **aceleração do desenvolvimento**; em vez de meticulosamente ajustar o layout para alinhar um ícone dentro de seu botão, você simplesmente utiliza o componente `<Button icon="camera">` fornecido pela biblioteca.
Outro ponto forte é a **tematização simplificada**, já que o framework oferece suporte nativo para temas, permitindo transições fluidas entre o *modo claro* e o *modo escuro*, alterando apenas variáveis globais de cor em vez de refatorar (potencialmente) milhares de estilos localmente. 

Além da facilidade de uso e aparência visual bem feita, a biblioteca também disponibiliza **recursos de acessibilidade** embutida. Isto é, os componentes já vêm otimizados para tecnologias assistivas, como leitores de tela.

### Configuração Básica

Assim como qualquer ferramenta externa que acoplamos ao nosso projeto Expo, a instalação exige o gerenciador de pacotes. Instale via os seguintes comandos:

```sh
npm install react-native-paper

npx expo install \
react-native-safe-area-context \
react-native-reanimated \
react-native-worklets
```

Após a instalação via terminal, a estruturação base requer que o aplicativo inteiro seja encapsulado por um *componente provedor*, permitindo que o tema seja injetado e acessado globalmente. 

```jsx
import { PaperProvider } from 'react-native-paper';
import App from './src/App';

export default function Main() {
  return (
    <PaperProvider>
      <App />
    </PaperProvider>
  );
}
```

Uma vez configurado o `PaperProvider` no ponto mais alto da sua árvore de roteamento (geralmente, você quer utilizar o `app/_layout.tsx`), você substitui componentes estruturais básicos por suas contrapartes mais ricas. Onde antes utilizávamos componentes nativos com grandes blocos de StyleSheet, passamos a compor a tela através de Card, TextInput estilizado, FAB, Appbar, entre outros. Aqui segue uma tabela com componentes padrões e seus substitutos:


|React Native  | Paper  | Observações |
|--|--|--|
| View | Surface | Nem toda view pode ser substituída. Em geral, Views transparentes não devem ser trocadas. |
| Button, TouchableOpacity, TouchableHighlight, etc | Button | Texto incluso deve ser filho, e não prop |
| Text | Text | Tipografia integrada, ver documentação |
| TextInput | TextInput | Pré-estilizada |
| Switch | Switch | Pré-estilizada |
| Modal, Alert| Dialog | Uso consideravelmente mais fácil |

Também há diversos outros componentes sem outros análogos, como *Card, Appbar, FAB,* entre outros. Esses seriam construídos manualmente.


Para utilizar esses componentes, simplesmente troque pela opção análoga.

```ts
// Em vez de:
import { Text, TextInput, Button } from 'react-native'; 
// Use:
import { Text, TextInput, Button, Card, Appbar } from 'react-native-paper';
// Mantenha o que é estrutural!
import { View, ScrollView, StyleSheet } from 'react-native';
```

Essa agilidade de desenvolvimento será a fundação do aplicativo. Com uma interface elegante e funcional estruturada através do Paper, resolvemos o quesito estético do projeto.

---



## Firebase

Até este momento, construímos interfaces elegantes e aprendemos a manipular dados temporários utilizando o *State* e o *Async Storage*. No entanto, um aplicativo do mundo real precisa de uma memória centralizada — um local seguro para autenticar usuários, salvar preferências em nuvem e compartilhar informações entre diferentes dispositivos. É aqui que entra o **Firebase**.

O Firebase é uma plataforma de desenvolvimento de aplicativos (BaaS - *Backend as a Service*) mantida pelo Google. Ele encapsula configurações complexas de servidores, bancos de dados e sistemas de login em uma interface unificada e acessível via código. Para o nosso projeto, focaremos em dois pilares essenciais: a **Autenticação** e o **Banco de Dados**.

Com o módulo de autenticação, poderemos gerenciar fluxos de login com e-mail e senha de forma rápida e segura, delegando ao Firebase a complexidade de criptografia e gerenciamento de tokens. Já com o Banco de Dados (no exemplo desse capítulo, o Firestore), estruturaremos coleções de dados em tempo real, permitindo que a ação de um usuário reflita instantaneamente na nuvem.

Para conectar nosso aplicativo React Native a esse ecossistema, o primeiro passo é criar um projeto no *console web* do Firebase e registrar nossa aplicação. 


Registre uma aplicação web no projeto Firebase. O sistema fornecerá um objeto de configuração contendo diversas chaves de acesso essenciais, como a `apiKey` e o `projectId`. Siga as instruções do site.


<img src="../figuras/firebase.png" alt="As instruções do projeto são listadas no site do Firebase. Há diversos guias no Google, caso necessite.">


Contudo, colar essas chaves sensíveis diretamente no seu código-fonte é uma falha de segurança gravíssima. Mesmo se não publicar seu aplicativo, você pode vazá-las em software de controle de versionamento.

### Segurança e Variáveis de Ambiente `.env.local`

Quando subimos o código do nosso aplicativo para plataformas de versionamento como o GitHub, tudo o que está nos arquivos comuns se torna acessível a quem visualizar o repositório. Expor suas chaves do Firebase significa dar a qualquer pessoa controle sobre o seu banco de dados e sobre a autenticação dos seus usuários.

Para proteger essas informações, adotamos o padrão de variáveis de ambiente. No ecossistema do Expo, utilizamos um arquivo chamado `.env.local` na pasta base do projeto.

A função deste arquivo é simples: ele armazena dados sensíveis localmente na máquina do desenvolvedor e **nunca** deve ser enviado ao repositório de código (certifique-se de que ele esteja listado no seu arquivo `.gitignore`). 

A estrutura de um arquivo `.env.local` segue o formato de chave e valor. No Expo, para que uma variável seja lida e embutida no aplicativo final com segurança, ela deve obrigatoriamente começar com o prefixo `EXPO_PUBLIC_`:

```conf
# Arquivo: .env.local na raiz do projeto
EXPO_PUBLIC_FIREBASE_API_KEY=AIzaSyA-ExemploDeChaveSecreta12345
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=meu-primeiro-app.firebaseapp.com
EXPO_PUBLIC_FIREBASE_PROJECT_ID=meu-primeiro-app
```

No software, importe as chaves utilizando a seguinte interface:

```jsx
// Inicialização do Firebase (ex: src/config/firebase.ts)
import { initializeApp } from 'firebase/app';

const firebaseConfig = {
  apiKey: process.env.EXPO_PUBLIC_FIREBASE_API_KEY,
  authDomain: process.env.EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN,
  projectId: process.env.EXPO_PUBLIC_FIREBASE_PROJECT_ID,
  //...
};

const app = initializeApp(firebaseConfig);
```

Com as chaves devidamente protegidas e o Firebase integrado, nossa aplicação finalmente adquire a capacidade de reconhecer quem é o usuário e preservar seu histórico além das barreiras do dispositivo físico, e se você adicionar esse arquivo ao seu .gitignore, você não irá expor as informações sensíveis do seu aplicativo.

Perceba que criamos um novo arquivo. Para "inicializar" o firebase, apenas importe isso no arquivo de layout base, assim como o PaperProvider.

### Autenticação de Usuários com Firebase Auth

A segurança e a personalização dos dados começam identificando quem está interagindo com o dispositivo. O módulo Firebase Authentication resolve essa demanda gerenciando todo o ciclo de vida dos usuários de forma isolada e segura. Em vez de nos preocuparmos em construir rotinas complexas de hash, criptografia de senhas e tokens de sessão (JWT) em servidores próprios, delegamos essa responsabilidade diretamente ao SDK do Firebase. Primeiro, configure no console a Autenticação. Se tiver dificuldades, busque por recursos online.

Para começar, precisamos importar o serviço de autenticação a partir da nossa inicialização base e expor as funções fundamentais de criação de conta e login por e-mail e senha. Veja como estruturar essa camada de controle:

```ts
import { 
  getAuth, 
  createUserWithEmailAndPassword, 
  signInWithEmailAndPassword, 
  signOut } from 'firebase/auth';
import { app } from './firebase'; // Ou qualquer arquivo que você criou

export const auth = getAuth(app);

export const cadastrarUsuario = async (email: string, senha: string) => {
  try {
    const userCredential = await createUserWithEmailAndPassword(auth, email, senha);
    return userCredential.user;
  } catch (error: any) {
    console.error(error.message);
    throw error;
  }
};

export const logarUsuario = async (email: string, senha: string) => {
  try {
    const userCredential = await signInWithEmailAndPassword(auth, email, senha);
    return userCredential.user;
  } catch (error: any) {
    console.error(error.message);
    throw error;
  }
};

export const deslogarUsuario = async () => {
  try {
    await signOut(auth);
  } catch (error) {
    console.error("Erro ao deslogar:", error);
  }
};
```

Na camada de apresentação (a interface gráfica), esses métodos seriam disparados pela propriedade `onPress` de um componente `<Button>`, capturando as strings digitadas em componentes `<TextInput>` que são controlados em tempo real por estados de `useState`.

### Armazenamento de Dados com Cloud Firestore
Uma vez que o usuário está devidamente identificado pelo sistema, precisamos de um local para salvar suas interações e informações de forma persistente e estruturada. O Cloud Firestore é o banco de dados NoSQL flexível, rápido e escalável fornecido pelo Firebase. Ele armazena dados no formato de documentos (semelhantes a objetos JSON), que por sua vez ficam agrupados dentro de Coleções.

Diferente dos bancos de dados relacionais tradicionais (SQL), o Firestore adota um modelo livre de esquemas (schemaless). Isso significa que você não precisa desenhar tabelas rígidas nem executar migrações antes de começar a salvar dados. Se você enviar um objeto para uma coleção que ainda não existe no console, o Firestore se encarrega de criá-la instantaneamente em tempo de execução.

Novamente, configure o banco no console antes de editá-lo. Configure as regras para permitir fácil acesso. Novamente, dúvidas poderão ser sanadas online.


Vamos expandir a configuração do nosso ecossistema para incluir o acesso ao banco de dados e criar um exemplo prático de escrita de dados: persistir uma "tarefa" associada unicamente ao usuário que a criou.

```ts
import { getFirestore, collection, addDoc, serverTimestamp } from 'firebase/firestore';
import { app } from './firebase';
import { auth } from './auth';

// Inicializa o banco de dados Firestore
export const db = getFirestore(app);

export const salvarTarefa = async (titulo: string) => {
  try {
    const usuarioAtual = auth.currentUser;
    
    if (!usuarioAtual) {
      throw new Error("Operação negada: Usuário não autenticado.");
    }

    const docRef = await addDoc(collection(db, "tarefas"), {
      titulo: titulo,
      userId: usuarioAtual.uid,
      criadoEm: serverTimestamp(),
    });

    return docRef.id;
  } catch (error) {
    console.error("Erro ao salvar documento no Firestore: ", error);
    throw error;
  }
};
```

Para fechar o CRUD, precisamos recuperar essas coleções guardadas na nuvem e renderizá-las para o usuário final. Para isso, unimos as consultas refinadas do Firestore com os hooks fundamentais que estudamos exaustivamente nos capítulos anteriores: usamos o useState para gerenciar a lista local e o useEffect para disparar a busca assim que o componente for montado na árvore de renderização.

```jsx
import { collection, query, where, getDocs, orderBy } from 'firebase/firestore';
import { db } from '../config/firestore';
import { auth } from '../config/auth';

const [tarefas, setTarefas] = useState<any[]>([]);
const [carregando, setCarregando] = useState(true);

const buscarTarefasDoUsuario = async () => {
  try {
    setCarregando(true);
    const usuarioAtual = auth.currentUser;
    if (!usuarioAtual) return;

    const consulta = query(
      collection(db, "tarefas"),
      where("userId", "==", usuarioAtual.uid),
      orderBy("criadoEm", "desc")
    );

    const querySnapshot = await getDocs(consulta);
    const listaTemporaria: any[] = [];

    querySnapshot.forEach((doc) => {
      listaTemporaria.push({
        id: doc.id,
        ...doc.data(),
      });
    });

    setTarefas(listaTemporaria);
  } catch (error) {
    console.error("Erro ao recuperar tarefas: ", error);
  } finally {
    setCarregando(false);
  }
};

useEffect(() => {
  buscarTarefasDoUsuario();
}, []);

```

Essa é a lógica geral do Firestore. Há incontáveis detalhes desse banco e essa foi uma breve demosntração básica; sinta-se livre de buscar informações na documentação do Firebase.

---

## Expo Application Services (EAS)

Agora que o aplicativo possui uma interface padronizada com o React Native Paper e um sistema de dados robusto e seguro alimentado pelo Firebase, perguntamos o seguinte: como transformar esse emaranhado de códigos TypeScript em um arquivo executável real (um `.apk` ou `.aab` para Android, e um `.ipa` para iOS) que possa ser instalado em dispositivos de usuários finais?

No passado, gerar essas *builds* exigia computadores potentes e a configuração exaustiva de ambientes nativos, como o Android Studio e o Xcode (sendo este último exclusivo para o ecossistema Apple). Hoje, o ecossistema do Expo nos fornece o **EAS (Expo Application Services)**, um serviço de nuvem profundamente integrado que realiza o trabalho pesado de compilação em servidores remotos.

No tópico anterior, isolamos nossas credenciais do Firebase em um arquivo `.env.local` para evitar que caíssem em repositórios públicos. Como esse arquivo está registrado no `.gitignore`, ele nunca sai da sua máquina. Mas aqui surge um impasse lógico: se o EAS vai compilar o nosso aplicativo nos servidores do Expo, e o servidor não tem acesso ao nosso `.env.local`, como o aplicativo final saberá se conectar ao Firebase?


Para seguir em frente, Instale o aplicativo de linha de comando `eas-cli` e faça log-in para utilizá-lo. Você necessita de uma conta Expo.

```sh
npm install --global eas-cli
eas login -b
eas build:configure
```

#### Segredos do EAS

Para chaves críticas de produção que você não quer deixar expostas em nenhum arquivo de configuração, o Expo oferece um gerenciador de segredos criptografado. Você pode cadastrar essas variáveis diretamente no painel web do Expo ou através do terminal, utilizando a CLI do EAS.

```sh
eas secret:create --scope project --name EXPO_PUBLIC_FIREBASE_API_KEY --value "AIzaSyA-ExemploDeChaveSecreta12345"
```
Durante o processo de build na nuvem, o EAS injetará essas variáveis com segurança no ambiente, assim como seu servidor local injeta o `.env.local` no seu projeto.

### Build

O desenvolvimento de software raramente envia um código direto da máquina do programador para a loja de aplicativos *(pessoalmente, nunca encontramos isso)*. Então, construímos arquivos diferentes. Aqui, o processo de build possuí 3 *perfis* diferentes:

* `development`: Cria uma versão do aplicativo voltada para testes na sua máquina física, muitas vezes incluindo ferramentas de depuração.
* `preview`: Uma compilação idêntica à versão final, mas distribuída internamente para a equipe validar o aplicativo antes do lançamento.
* `production`: O pacote otimizado, assinado com os certificados definitivos, pronto para a Google Play Store ou Apple App Store.

Execute o build através do seguinte comando:

```sh
eas build --platform PLATAFORMA --profile PERFIL 
```

Troque a plataforma-alvo e o perfil-alvo como querer. Na dúvida, escolha `development`.
No site do EAS, você poderá acompanhar o build do seu projeto. É um processo demorado, então espere alguns minutos (ou horas). No final, você poderá baixar um arquivo instalável no seu celular, que executa seu apliactivo nativamente.

---


## Funcionalidades Nativas

Para os pequenos detalhes de seu aplicativo, precisamos lembrar que estamos construindo para dispositivos móveis. Uma das maiores vantagens dessa plataforma é a capacidade de interagir profundamente com o ecossistema do sistema operacional, comunicando-se de forma fluida com outras funcionalidades.

O React Native e o Expo nos forneçe uma vasta gama de bibliotecas para acessar recursos complexos (como câmera, GPS e biometria), mas dentre todas as ferramentas nativas poderosas e prontas para uso, vamos demonstrar o uso de um exemplo clássico e simples de implementar, que é extremamente útil; a API `Share`, de compartilhamento.

A funcionalidade de compartilhamento permite invocar a interface padrão do sistema (seja a *Share Sheet* do iOS ou o menu de intenções do Android) para enviar textos, links ou arquivos para o *WhatsApp*, *e-mail*, redes sociais ou qualquer outro destino que o usuário escolher.

Vamos imaginar que, no nosso aplicativo de tarefas (agora gerenciado pelo Firebase), o usuário deseje compartilhar os detalhes de uma atividade específica com um colega de trabalho. A implementação dessa ponte entre o seu app e o mundo exterior é concisa!

```jsx
import { Share, Alert, StyleSheet } from 'react-native';
// ...
const compartilharTarefa = async () => {
  try {
    const resultado = await Share.share({
      message: `Olá! Dê uma olhada nesta tarefa que adicionei no nosso app: ${tituloDaTarefa}`,
      title: 'Nova Tarefa Importante', 
    });

    if (resultado.action === Share.sharedAction) {
      if (resultado.activityType) {
        console.log('Compartilhado via:', resultado.activityType);
      } else {
        console.log('Tarefa compartilhada!');
      }
    } else if (resultado.action === Share.dismissedAction) {
      console.log('Ação de compartilhamento cancelada pelo usuário.');
    }
  } catch (error: any) {
    Alert.alert(error.message);
  }
};

return (
  <Button 
    icon="share-variant" 
    mode="contained-tonal" 
    onPress={compartilharTarefa}
    style={styles.botao}
  >
    Compartilhar Tarefa
  </Button>
);
```

Apertando o botão, o código aciona o método `Share.share()`, que pausa o aplicativo, aguardando a interação do usuário com o menu nativo do celular. São poucas linhas que que elevam consideravelmente a utilidade do sistema.


<img src="../figuras/compartilhar.svg" width="40%" alt="Exemplo da tela de compartilhamento">

Há inúmeras capacidades nativas que suportam inúmeros usos diferentes em aplicativos. Consulte cada um deles na documentação do React Native ou na do Expo. Instalar bibliotecas externas também é uma opção!

### Conclusões

Todos os recursos que você necessita jamais poderiam ser descritos nesse guia, já que não escrevemos uma enciclopédia de React Native. Se você deseja adicionar qualquer coisa ou detalhe, você tem a liberdade de pesquisar por si só. É imprescindível reconhecer que a capacidade de buscar informação é crucial para o seu papel como desenvolvedor. Esse guia juntou todas as capacidades básicas e reuniu para que um breve aplicativo seja montado, mas além daqui, você deve buscar o que seja necessário para o seu projeto.

---

[← Capítulo anterior](Cap4.md)
[Recursos on-line →](Recursos.md)