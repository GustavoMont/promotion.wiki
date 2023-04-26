Existem 2 formas de se cadastrar na plataforma

* Criar de forma tradicional: e-mail e senha
* Por plataformas externas: google

---

## Login/Cadastro com Google

rota: **[POST] `/users/external`**

O login/cadastro pelo google é feita na um post na rota e caso seja feito com sucesso retornará o token de autenticação da api do projeto e deve ser salva no localStorage ou cookies do usuário.

Por motivos de segurança é necessário que o frontend enviar o token jwt retornado pelo firebase, no cabeçalho da requisição, no padrão Bearer já conhecido.

O retorno é exemplificado na imagem abaixo:

![image](https://user-images.githubusercontent.com/63938358/234429130-3cda6c94-8c9c-4eb6-8ffb-24280f1b2b8a.png)

No corpo da requisição é necessário enviar os dados

```json
{
    "Email":  "obrigatório",
    "Name":  "obrigatório",
    "LastName": "obrigatório",
    "Avatar": "caso o usuário tenga"
}
```

Todas essas informações estão disponíveis do `result.user` mostrado na imagem acima

---

## Login/Cadastro tradicional

### Cadastro

rota: **[POST]`/users`**


Essa rota criará um usuário e retornar o token de autenticação.


No corpo da requisição é necessário enviar os dados

```json
{
    "Email":  "obrigatório",
    "Name":  "obrigatório",
    "LastName": "obrigatório",
    "Password": "obrigatório",
    "ConfirmPassword": "obrigatório"
}
```

Os padrões de regex da senha podem ser observado no DTO CreateUser.


