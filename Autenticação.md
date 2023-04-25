# Autenticação

Existem 2 formas de se cadastrar na plataforma

* Criar de forma tradicional: e-mail e senha
* Por plataformas externas: google

---

## Login/Cadastro com Google

rota: **[POST] `/users/external`**

O login/cadastro pelo google é feita na um post na rota . 
Por motivos de segurança é necessário que o frontend enviar o token jwt retornado pelo firebase, no cabeçalho da requisição, no padrão Bearer já conhecido.

O retorno é exemplificado na imagem abaixo:

![image](https://user-images.githubusercontent.com/63938358/234429130-3cda6c94-8c9c-4eb6-8ffb-24280f1b2b8a.png)

No corpo da requisição 

---



