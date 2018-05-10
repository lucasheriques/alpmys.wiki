# Plano de Testes

## Testes unitários

### Frontend

A implementação ocorrerá diretamente no código, utilizando o JUnit, conforme a [documentação da Google](https://developer.android.com/training/testing/unit-testing/local-unit-tests).

| O que será testado | Resultado esperado |
| :------------- |:-------------|
| Criação de um usuário com os dados válidos | O usuário será criado |
| Criação de um usuário com com um email inválido (ex: shulambs.com)  | Uma exceção será lançada |
| Criação de um usuário com senhas diferentes | Uma exceção será lançada |
| Criação de um evento com os dados válidos | O usuário será criado |
| Criação de um evento | Será retornado o registro deletado, e o mesmo será apagado do banco de dados |
| Receber um **DELETE** para apagar um registro sem o ID na rota | Será retornado um erro 404 - Not Found, pois não existe rota do tipo DELETE sem o id |

### Backend
A implementação ocorrerá diretamente no código, conforme a [documentação da Microsoft](https://docs.microsoft.com/en-us/dotnet/core/testing/unit-testing-with-dotnet-test?view=aspnetcore-2.1).

| O que será testado | Resultado esperado |
| :------------- |:-------------|
| Receber um **POST** criando um novo registro com os dados válidos | A entidade será criada |
| Receber um **POST** criando um novo registro com dados inválidos | Será retornado um erro 400 - Bad Request |
| Receber um **GET** solicitando a lista de registros de uma entidade | Será retornada a lista      |
| Receber um **PUT** para editar um registro contendo todos os dados | Será retornado 200 (Sucesso). A entidade será editada |
| Receber um **DELETE** para apagar um registro com o ID na rota | Será retornado o registro deletado, e o mesmo será apagado do banco de dados |
| Receber um **DELETE** para apagar um registro sem o ID na rota | Será retornado um erro 404 - Not Found, pois não existe rota do tipo DELETE sem o id |

## Testes de Sistema
Os testes de sistema são criados como roteiros para testes realizados pelo usuário. Cada teste possui a ação e os resultados esperados; caso os mesmos não sejam alcançados, os erros devem ser registrados.

| ID | Objetivo | Papel | Ação ou Caminho | Detalhes | Resultados esperados | Resultados recebidos |
| :------------- |:-------------| :------------- |:-------------| :-------------| :------------- |:-------------|
| 01 | Login no sistema | Usuário | Abrir o aplicativo (tela inicial) | Os campos devem ser validados de acordo com as regras de login (email e senha obrigatórios) | Realizar login com os dados cadastrados | |
| 02 | Cadastro no sistema | Usuário | Abrir o aplicativo (tela inicial) | Os campos devem ser validados de acordo com as regras dos testes unitários | Cadastro foi realizado com sucesso | |
| 03 | Pesquisar por eventos | Usuário | Fazer login no aplicativo -> Clicar no menu -> Pesquisar por eventos | Os campos devem ser validados de acordo com as regras dos testes unitários | Cadastro foi realizado com sucesso | |
| 04 | Criar um evento | Usuário | Fazer login no aplicativo -> Clicar no botão de adicionar -> Preencher os campos | Os campos devem ser validados de acordo com as regras dos testes unitários | Cadastro foi realizado com sucesso | |