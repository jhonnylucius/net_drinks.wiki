#### Instalar FlutterFire CLI
 
  - use o terminal na raiz do seu projeto

```
dart pub global activate flutterfire_cli
```

   - Login no Firebase

```
firebase login
```

   - iniciar o firebase

```
firebase init
```
   - configurar o firebase

```
flutterfire configure
```
   - configurar a plataforma web

```
flutter build web
```

  - configurar o hosting no fire

```
firebase init hosting
```

  - Deploy para o Firebase Hosting
```
firebase deploy --only hosting
```

### Isso vai publicar o conteúdo da pasta build/web no seu Firebase Hosting.

Seu arquivo manifest.json já está correto para PWA.

Se precisar configurar o caminho de build no firebase.json, certifique-se que está assim:

```
{
  "hosting": {
    "public": "build/web",
    ...
  }
}
```


* Nas perguntas vai seguindos as orientações, escolha android e web, o projeto que você criou no fairebase, e os serviços como hosting(com opção para deploy no github, firestore para configurar o cloud_storage)
