 <h1 align="center"> Gestão de Inventário da Airbus </h1>
 
 ---
 

      1. Projetar e implementar as APIs REST para integração com o banco de dados SQL

1. GET para todos os produtos de uma determinada categoria

2. GET para todos os produtos

3. POST para adicionar um novo produto

4. PUT para atualizar um produto existente

5. Excluir um produto

2. Implementar APIs com as melhores práticas REST.

3. Implementar tratamento de erros personalizado nas APIs para lidar com todas as exceções de forma adequada.

4. Usar tokens JWT e validar todos os endpoints para segurança.

5. Desenvolver uma interface de usuário:

1. Usar APIs REST para exibir todos os nomes, descrições e unidades dos produtos em uma tabela.

2. Filtros de dados.

3. Adicionar/Atualizar o produto.

4. Buscar produtos por categoria.

Roteiro:

1. Fazer login no aplicativo Angular.

Credenciais de login padrão:

Nome de usuário: airbus02@gmail.com

Senha: 1234

2. Realizar quaisquer operações CRUD.

Ações:

1. Faça um fork deste repositório.

2. Clone o repositório e acesse a pasta do Spring Boot.

3. Instale as dependências usando o comando `npm install` no Angular AirbusInventory.

5. Crie o banco de dados e as tabelas no seu sistema local:

1. Crie um banco de dados no seu sistema: `create database Product`;

2. Crie as tabelas `Product` e `User`.

(Os comandos estão disponíveis abaixo no Roadmap Test e também em Spring -> src/main/resources -> schema.sql)

6. Execute o airbus-management-spring como um aplicativo Spring Boot na porta 8080 do servidor e configure a fonte de dados com suas credenciais de usuário do MySQL (nas Propriedades do Aplicativo).

7. Execute o frontend com o comando `ng serve`, que deverá ser executado na porta 4200.

---

Roteiro para testar o projeto do Sistema de Gerenciamento de Estoque:
-----------------------------------------------------------------------------------------------

Este projeto foi gerado com o Angular CLI: 12.2.3.

Criar Tabelas: Acesse
-----------------------------------------------------------------------------------------------

Credenciais para acessar o MySQL: (alterar no arquivo application.properties do projeto Spring)

1. Criando o Banco de Dados de Produtos:

create database Product;

2. Criando a Tabela de Produtos:

use Product;

drop table Product;

create table Product(
productId varchar(256) Unique not null,
productName varchar(256),
productDescription varchar(3500),
productCategory varchar(256),
units int

);

3. Criando a Tabela de Usuários:

drop table User;

create table User(
username varchar(256),
password varchar(256)

);

4. Inserindo Dados Manualmente na Tabela de Usuários:

use Product;
INSERT INTO User(username,password) VALUES("airbus01@gmail.com","$2a$10$slYQmyNdGzTn7ZLBXBChFOC9f6kFjAqPhccnP6DxlWXx2lPk1C3G6");

INSERT INTO User(username,password) VALUES("airbus02","$2a$10$ZnnAdfh3cc7a/b1aODLeoOjifNPbHL6Vo8kpRJj.muPsVp1697hJO");

//Estas são senhas criptografadas usando Bcrypt. (Utilizamos Bcrypt para que ninguém possa acessar nossas senhas no banco de dados.)

A primeira significa: nome de usuário - airbus01@gmail.com, senha - password

A segunda significa: nome de usuário - airbus02@gmail.com, senha - 1234

Observação: As mesmas instruções SQL também estão presentes no arquivo schema.sql (em src/main/resources)
-----------------------------------------------------------------------------------------------

# Conheça seu servidor:

1. Faça login no aplicativo -

Requisição POST - http://localhost:8080/airbusManagement/JWT/authenticateUser

Dados JSON esperados: {nome de usuário, senha}

Suposições:

1. O nome de usuário deve estar no formato de um endereço de e-mail.

2. O nome de usuário e a senha não podem ser nulos.

Credenciais de login padrão:

nome de usuário: airbus02@gmail.com

senha: 1234

2. GET todos os produtos 1. Solicitação GET - http://localhost:8080/airbusManagement/getAllProducts

Cabeçalho esperado: { 'Authorization', Bearer ${token} }.

2. Solicitação GET de todos os produtos de uma determinada categoria -

Solicitação GET - http://localhost:8080/airbusManagement/getProductsByCategory/{categoryName}

Cabeçalho esperado: { 'Authorization', Bearer ${token} }.

3. Solicitação POST de todos os produtos - http://localhost:8080/airbusManagement/addProduct

Dados JSON esperados: {productId,productName,productDescription,productCategory,units}

Cabeçalho esperado: { 'Authorization', Bearer ${token} }.

4. Solicitação POST de atualização de produto -

Solicitação POST - http://localhost:8080/airbusManagement/updateProduct/{ProductId} Esperando dados JSON - {productId,productName,productDescription,productCategory,units}

Esperando cabeçalho - { 'Authorization', Bearer ${token} }.

6. Excluir produto -

Requisição de exclusão - http://localhost:8080/airbusManagement/deleteProduct/{ProductId}

Esperando cabeçalho - { 'Authorization', Bearer ${token} }.

Stack:

-Aplicação Spring Boot

-Spring MVC

-Spring JDBC

-Maven

-Banco de dados SQL

-Angular

Passos a serem seguidos para executar o Angular:

1. npm install, npm run build, npm serve.
Enviar feedback
Use as setas para ver a tradução completa.


