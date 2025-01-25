1º crie um repositório no Github sem readme e nem gitignore ou licença(vc vai incluir depois, o restante o flutter vai criar pra vc automáticamente.
 * Estre no menu repositórios e clique em "New" e de um nome a ele que reflita seu projeto

2º Abra sua IDE e clone o repositório e o abra na Sua IDE, não terá nada nele, nenhum arqruivo.
  * No VSCode use o atalho  <ctrl + shif + p> , e escolha a opção "Git: clonar" e clone o repositorio que você criou para o projeto no github

3º Abra o terminal e faça o seguinte comando 

```
 flutter create <nome-do projeto> --platfmors:android,web
```

#### obs: não pode ser o mesmo nome da pasta aberta inicialmente na IDE: se a pasta chama-se netdrinks, o projeto pode ser por exemplo: app_netdrinks

### Flutter cria o app básico com toda a estrutura de pastas e arquivos(você pode incluir a licença pelo github depois e fazer git pull para puxar ela para sua máquina), para testar entre na pasta do aplicativo e no terminal de o comando "flutter run" escolha seu navegador pagração para abrir ou um emulador ou ainda seu prório celular. Vai depender de quais vão esta disponíveis.