# Introdução e Configuração de Ambiente

* React Native
* Expo e Expo Go
* Node.js
* Criando projetos

---

## Introdução

O presente trabalho tem como objetivo apresentar os conceitos básicos do desenvolvimento mobile utilizando o framework React Native. Entre os tópicos que serão abordados ao longo do material, incluem-se o processo de baixar um emulador Android, a instalação do framework Expo e do Node.js, a criação do primeiro projeto mobile, a execução do projeto pelo Expo e a utilização do aplicativo Expo Go para acompanhar as alterações em tempo real.

### O que é o React Native?
O React Native é um framework de código aberto que permite o desenvolvimento de aplicações nativas para iOS e Android utilizando uma única base de código em JavaScript. Baseado na biblioteca React, ele utiliza o conceito de componentização, o que permite ao desenvolvedor criar interfaces modulares e reutilizáveis. Seu grande diferencial é a capacidade de renderizar componentes de interface nativos em vez de apenas simular um site dentro do celular, garantindo alta performance e uma experiência de usuário fluida.

### O que é o Expo?
O Expo é um framework de desenvolvimento com React Native que utiliza ferramentas para facilitar a criação de aplicativos. Ele dispõe de várias bibliotecas prontas que acessam recursos nativos do dispositivo, como câmera, GPS e notificações, dispensando configurações complexas e isoladas para Android e iOS.

### O que é o Expo Go?
O Expo Go é um aplicativo móvel que permite visualizar o aplicativo rodando e atualizando em tempo real, conforme o código-fonte é alterado e salvo no computador.

---

## Criando seu projeto

Antes de iniciar o desenvolvimento, é necessário ter um editor de código adequado instalado no computador. A recomendação padrão para este guia é o **Visual Studio Code (VS Code)**.

### Instalando um emulador

Para rodar o aplicativo diretamente no computador, você tem a opção de executar no navegador ou de fazer a instalação de um Emulador Android. Caso queira instalar um emulador, acesse o site oficial do **Android Studio**, onde você pode realizar o download e seguir a instalação padrão do programa. 

Com o Android Studio aberto, acesse o gerenciador de dispositivos virtuais, representado pelo ícone de um dispositivo móvel no menu superior, e selecione a opção para criar um dispositivo virtual. A partir daí, basta escolher um modelo de hardware, baixar a versão mais recente e recomendada do sistema Android e finalizar o processo. Na lista de dispositivos virtuais, basta clicar no botão de iniciar para abrir o emulador, deixando-o aberto durante o desenvolvimento.

Para mais detalhes, leia a documentação do Expo para interação com emuladores.

Notas
 : A utilização de um dispositivo físico com o aplicativo **Expo Go** é a forma mais leve e ágil de testar a aplicação. Caso essa seja a escolha, esta seção pode ser ignorada.


### Instalando o Node.js e o Expo

Para a utilização do Expo na criação do projeto, é fundamental ter o Node.js instalado, pois ele fornece o ambiente de execução JavaScript necessário para a máquina. Abrindo o terminal do seu computador, execute o comando `node --version` para verificar a disponibilidade da ferramenta. Se uma versão for exibida, o ambiente já está preparado. Caso o comando não seja reconhecido, acesse o site oficial do Node.js, baixe a versão de suporte de longo prazo (LTS) e realize a instalação padrão.

Após a instalação, reinicie o terminal. A organização de arquivos talvez seja desejada, então crie uma pasta específica para armazenar projetos React Native. Você pode navegar até o local que quiser e criar um diretório estrutural utilizando os comandos `cd` e `mkdir`:

```sh
cd # <caminho desejado...>
mkdir React_Native
cd React_Native
```

Agora, dentro da pasta criada, é o momento de baixar o Expo para estruturar o nosso projeto. Execute o comando de criação a partir de um template vazio em TypeScript e aguarde alguns minutos para que a configuração seja concluída:

```sh
npx create-expo-app@latest meu-primeiro-app \
--template blank-typescript
```

### Executando o aplicativo Expo

Com o projeto gerado, acesse a pasta recém-criada do aplicativo pelo terminal utilizando o comando `cd meu-primeiro-app` e inicie o servidor de desenvolvimento com o comando `npx expo start`. Se tudo ocorrer perfeitamente, um **QR Code** e algumas informações sobre o Expo serão exibidos diretamente na tela do terminal.

Para visualizar o projeto ganhando vida, baixe o aplicativo **Expo Go** no seu dispositivo móvel, disponível nas lojas oficiais de aplicativos. Ao abrir o app no celular, leia o QR Code exibido no terminal do computador. Há também a alternativa de inserir a URL manualmente, caso prefira. Após o carregamento, a tela do seu celular deverá exibir a mensagem inicial do template.

### Editando a tela do aplicativo

Para iniciar a personalização da interface e ver como o código reflete no visual, é preciso primeiro interromper a execução atual do servidor. Volte ao terminal e pressione as teclas de interrupção (`CTRL + C`) para parar o Expo. Em seguida, abra a pasta atual do projeto diretamente no Visual Studio Code executando o comando `code .`. Caso utilize outro editor, abra-o neste instante.

Com o editor aberto, você pode rodar o Expo novamente em qualquer terminal digitando `npx expo start`. No explorador de arquivos, localize e abra o arquivo `App.tsx` e altere o texto contido dentro do componente principal de texto. O código completo deverá ficar semelhante à estrutura abaixo:

```jsx
import { StatusBar } from 'expo-status-bar';
import { StyleSheet, Text, View } from 'react-native';

export default function App() {
  return (
    <View style={styles.container}>
      <Text>Olá, Mundo! Meu primeiro app</Text>
      <StatusBar style="auto"/>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
    alignItems: 'center',
    justifyContent: 'center',
  },
});
```

Ao salvar o arquivo, observe o seu celular ou emulador. A tela do aplicativo será atualizada *quase* instantaneamente com o novo texto escrito, refletindo as mudanças sem a necessidade de reiniciar o processo.

---

[← Capítulo anterior](../README.md)
[Próximo capítulo →](Cap2.md)