Segue a documentação da implementação das issues do nosso projeto, com todos os dados de como foram realizadas:
## Criação do banco de dados
Para a criação do banco de dados, foram feitas as _migrations_ necessárias para gerar nosso banco de dados, além de definidas as _models _e _controllers _ básicos (como não utilizamos as views do _Rails_, apenas React, desconsideramos essa parte). 
Foi necessário editar as _migrations_ e _models_ das entidades para adicionar as relações entre elas (adicionar chaves estrangeiras ou criar uma nova tabela, como no caso da relação entre Aluno e Turma). As _migrations _podem ser encontradas no diretório 'CAMAAR_backend/db/migrate', e as _models_ no diretório 'CAMAAR_backend/app/models'.  
Foi utilizado o SQLite como nosso banco de dados, pois é a configuração padrão do projeto de Rails. Para popular o banco de dados, foi utilizado as ferramentas próprias do Rails, e está presente no diretório 'CAMAAR_backend/db/seeds.rb'.

## CRUDs/backend
Para a criação dos CRUDs das entidades do nosso projeto, foi usado o modelo de Controller e Models do Rails, com as Controllers fornecendo as rotas e impondo as regras de negócio. Para os testes unitários do backend, foram usadas as ferramentas do RSpec, onde foram definidas Factories para fornecer os objetos necessários para testes. No diretório 'CAMAAR_backend/spec. 

## Frontend 
Para criar o frontend, foi utilizado o framework React, com os arquivos CSS sendo gerados separadamente. 

## Integração
Para integrar o frontend e o backend, foram utilizadas requisições HTTP, através do uso da API 'fetch', nativa do JavaScript, onde são passadas como argumento (para os métodos 'POST' e 'PATCH', criação e atualização, respectivamente) e como resposta ('GET', ler do banco de dados) arquivos JSON.
Conseguimos implementar as seguintes issues para esta sprint:



## Login/Autenticação
A página de login está no arquivo '

## Admin criar template para formulários
O frontend desta página está no arquivo `AnswerForm.js`, que acessa o endpoint de criação do Template ('POST'), e o backend cuida da lógica de criação/validação. Com isso, ao adentrar esta página, um admin logado consegue criar um template, adicionado perguntas e podendo criar perguntas de múltipla escolha, e, ao salvar, este template é salvo no banco de dados para futura utilização. 

##  Estudante responder formulário
O frontend desta feature está implementado no arquivo `AnswerForm.js`, que utiliza os endpoints do backend para buscar formulários, questões e alternativas pela API do nosso projeto. O id do formulário é passado através da URL da página, permitindo com que o sistema busque este formulário através da endpoint de 'GET' no controller de Formulário no backend, mostrando as questões desse formulário na tela (múltipla escolha ou questões abertas), exibindo também informações sobre a disciplina e semestre que este formulário se refere, permitindo com que o usuário salve a resposta que será salva no banco de dados (vale a pena ressaltar que as informações do usuário não são atreladas à resposta, para fins de privacidade).




