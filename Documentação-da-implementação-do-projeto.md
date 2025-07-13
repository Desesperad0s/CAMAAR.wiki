Segue a documentação da implementação das issues do nosso projeto, com todos os dados de como foram realizadas:
## Criação do banco de dados
Para a criação do banco de dados, foram feitas as _migrations_ necessárias para gerar nosso banco de dados, além de definidas as _models _e _controllers _ básicos (como não utilizamos as views do _Rails_, apenas React, desconsideramos essa parte). 
Foi necessário editar as _migrations_ e _models_ das entidades para adicionar as relações entre elas (adicionar chaves estrangeiras ou criar uma nova tabela, como no caso da relação entre Aluno e Turma). As _migrations _podem ser encontradas no diretório 'CAMAAR_backend/db/migrate', e as _models_ no diretório 'CAMAAR_backend/app/models'.  
Foi utilizado o SQLite como nosso banco de dados, pois é a configuração padrão do projeto de Rails. Para popular o banco de dados, foi utilizado as ferramentas próprias do Rails, e está presente no diretório 'CAMAAR_backend/db/seeds.rb'.

## CRUDs 
Para a criação dos CRUDs das entidades do nosso projeto, foi usado o modelo de Controller e Models do Rails, com as Controllers fornecendo as rotas e impondo as regras de negócio. Para os testes do backend, foram usadas as ferramentas do RSpec, onde foram definidas Factories para fornecer os objetos necessários para testes. 

Conseguimos implementar as seguintes issues para esta sprint:
## Admin criar template para formulários
O frontend desta página está no arquivo `AnswerForm.js`, e o backend utliza o endpoint de Template para cuidar da lógica de implementação. Com isso, um admin logado consegue criar um 

