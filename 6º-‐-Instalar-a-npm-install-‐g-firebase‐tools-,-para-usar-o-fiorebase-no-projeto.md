**O que é firebase-tools?**

firebase-tools é a interface de linha de comando (CLI) do Firebase. Ela permite que você interaja com seus projetos Firebase, como:

- **Inicializar** um novo projeto Firebase.
- **Fazer deploy** de aplicações web, funções do Cloud Functions, regras de segurança, etc.
- **Gerenciar** emuladores locais para desenvolvimento.
- **Visualizar logs** e métricas do seu projeto.
- E muito mais!

**Pré-requisitos**

Antes de começar, você precisa ter:

1. **Node.js e npm instalados:** O npm (Node Package Manager) é usado para instalar o firebase-tools. Se você ainda não tem o Node.js, você pode baixá-lo e instalá-lo do site oficial:

[![nodes](https://nodejs.org/images/logo.svg)](https://nodejs.org/)

2. **Conta do Google:** Você precisará de uma conta do Google para usar o Firebase.

**Instalação**

1. **Abra o Terminal/Prompt de Comando:**
    - **Windows:** Abra o "Prompt de Comando" ou "PowerShell".
    - **macOS/Linux:** Abra o "Terminal".
2. **Execute o comando de instalação:**

``` 
npm install -g firebase-tools
```
2 - Conta do Google: Você precisará de uma conta do Google para usar o Firebase.

**Instalação**

1. **Abra o Terminal/Prompt de Comando:**
    - **Windows:** Abra o "Prompt de Comando" ou "PowerShell".
    - **macOS/Linux:** Abra o "Terminal".
2. **Execute o comando de instalação:**
    
    `npm install -g firebase-tools`
    
    
    - **npm install:** Este comando instrui o npm a instalar um pacote.
    - **g (ou --global):** Este flag indica que você quer instalar o firebase-tools globalmente, para que você possa usá-lo em qualquer diretório do seu sistema.
    - **firebase-tools:** O nome do pacote que você deseja instalar.
3. **Aguarde a instalação:** O processo pode levar alguns minutos. O terminal exibirá mensagens durante a instalação. Se tudo ocorrer bem, você deverá ver uma mensagem informando que o pacote foi instalado.

**Verificando a instalação**

1. **Execute o comando de verificação:**
    
    `firebase --version`
    
        
    Se o firebase-tools foi instalado corretamente, este comando exibirá a versão instalada.
    

**Uso básico do firebase-tools**

Agora você instalou o firebase-tools

**Dicas:**

- Leia a documentação oficial do Firebase Tools: [![Documentação](https://www.google.com/url?sa=E&q=https%3A%2F%2Ffirebase.google.com%2Fdocs%2Fcli)](https://firebase.google.com/docs/cli/?hl=pt&authuser=0&_gl=1*15vv8mh*_ga*MTMzNDM1NTUyMy4xNzM3NzM3ODk5*_ga_CW55HF8NVT*MTczNzgxODgxMS4zLjEuMTczNzgxOTA1Ny4xOC4wLjA.)