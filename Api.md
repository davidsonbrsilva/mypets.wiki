# Especificação

Acesso         | Verbo     | Recurso          | Rota                         | Descrição
---------------|-----------|------------------|------------------------------|----------
Público        | GET       | Usuário          | /users                       | Lista todos os usuários.
Privado        | POST      | Usuário          | /users                       | Adiciona um novo usuário.
Público        | GET       | Usuário          | /@{username}                 | Lista o usuário especificado.
Privado        | PUT       | Usuário          | /@{username}                 | Atualiza o usuário especificado.
Privado        | DELETE    | Usuário          | /@{username}                 | Apaga o usuário especificado.
Público        | GET       | Usuário          | /@{username}/animals         | Lista os animais do usuário especificado.
Privado        | GET       | Usuário          | /@{username}/orders          | Lista as ordens de serviço do usuário especificado.
Privado        | GET       | Usuário          | /@{username}/orders/accepted | Lista as ordens de serviço do usuário 
Público        | GET       | Animal           | /animals                     | Lista todos os animais.
Privado        | POST      | Animal           | /animals                     | Adiciona um novo animal.
Público        | GET       | Animal           | /:{animal}                   | Lista o animal especificado.
Privado        | PUT       | Animal           | /:{animal}                   | Atualiza o animal especificado.
Privado        | DELETE    | Animal           | /:{animal}                   | Apaga o animal especificado.
Público        | GET       | Animal           | /:{animal}/owners            | Lista os donos do animal especificado.
Privado        | GET       | Animal           | /:{animal}/orders            | Lista as ordens de serviço do animal especificado.
Público        | GET       | Raça             | /animals/bleeds              | Lista todas as raças de animais.
Privado        | POST      | Raça             | /animals/bleeds              | Adiciona uma nova raça de animal.
Público        | GET       | Raça             | /animals/bleeds/{id}         | Lista a raça de animal especificada.
Privado        | PUT       | Raça             | /animals/bleeds/{id}         | Atualiza a raça de animal especificada.
Privado        | DELETE    | Raça             | /animals/bleeds/{id}         | Apaga a raça de animal especificada.
Público        | GET       | Tipo de animal   | /animals/types               | Lista todos os tipos de animais.
Privado        | POST      | Tipo de animal   | /animals/types               | Adiciona um novo tipo de animal.
Privado        | PUT       | Tipo de animal   | /animals/types/{id}          | Atualiza o tipo de animal especificada.
Privado        | DELETE    | Tipo de animal   | /animals/types/{id}          | Apaga o tipo de animal especificada.
Privado        | GET       | Ordem de serviço | /animals/orders              | Lista todas as ordens de serviço.
Privado        | GET       | Ordem de serviço | /animals/orders/open         | Lista todas as ordens de serviço abertas.
Privado        | GET       | Ordem de serviço | /animals/orders/accepted     | Lista todas as ordens de serviço em execução.
Privado        | GET       | Ordem de serviço | /animals/orders/closed       | Lista todas as ordens de serviço encerradas.
Privado        | POST      | Ordem de serviço | /animals/orders              | Adiciona uma nova ordem de serviço.
Privado        | PUT       | Ordem de serviço | /animals/orders/{id}         | Atualiza a ordem de serviço especificada.
Privado        | DELETE    | Ordem de serviço | /animals/orders/{id}         | Apaga a ordem de serviço especificada.
Privado        | GET       | Status           | /status                      | Lista todos os registros de status.
Privado        | POST      | Status           | /status                      | Adiciona um novo registro de status.
Privado        | PUT       | Status           | /status/{id}                 | Atualiza o registro de status especificado.
Privado        | DELETE    | Status           | /status/{id}                 | Apaga registro de status especificado.

# Exemplos

```
https://mypets.com/api/@davidsonbrsilva
https://mypets.com/api/@davidsonbrsilva/animals
https://mypets.com/api/@davidsonbrsilva/orders

https://mypets.com/api/:kadu/
https://mypets.com/api/:kadu/owners
https://mypets.com/api/:kadu/orders

https://mypets.com/api/users
https://mypets.com/api/animals
https://mypets.com/api/animals/bleeds
https://mypets.com/api/animals/bleeds/1
https://mypets.com/api/animals/types
https://mypets.com/api/animals/types/1
https://mypets.com/api/orders
https://mypets.com/api/orders/1
```