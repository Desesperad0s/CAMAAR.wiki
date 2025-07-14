Segue a documentação da implementação das issues do nosso projeto, com todos os dados de como foram realizadas:
## Criação do banco de dados
Para a criação do banco de dados, foram feitas as _migrations_ necessárias para gerar nosso banco de dados, além de definidas as _models _e _controllers _ básicos (como não utilizamos as views do _Rails_, apenas React, desconsideramos essa parte). 
Foi necessário editar as _migrations_ e _models_ das entidades para adicionar as relações entre elas (adicionar chaves estrangeiras ou criar uma nova tabela, como no caso da relação entre Aluno e Turma). As _migrations_ podem ser encontradas no diretório 'CAMAAR_backend/db/migrate', e as _models_ no diretório 'CAMAAR_backend/app/models'.  

Foi utilizado o SQLite como nosso banco de dados, pois é a configuração padrão do projeto de Rails. Para popular o banco de dados, foi utilizado as ferramentas próprias do Rails, e o arquivo utilizada tem o nome 'CAMAAR_backend/db/seeds.rb'.

## CRUDs/backend
Para a criação dos CRUDs das entidades do nosso projeto, foi usado o modelo de Controller e Models do Rails, com as Controllers fornecendo as rotas e impondo as regras de negócio. Todas as rotas necessárias para desenvolver as histórias de usuário foram implementadas. Para os testes unitários do backend, foram usadas as ferramentas do RSpec, onde foram definidas Factories para fornecer os objetos necessários para testes. No diretório 'CAMAAR_backend/spec', estão testes para a Controller (testa regras de negócio), Models (simulando o comportamento da interação entre aplicação e banco de dados diretamente), e testes de Request (testa o fluxo completo da requisição HTTP). 

## Testes BDDs
Os testes de BDD (Behavior-Driven Development) foram escritos em linguagem natural estruturada, usando o Cucumber com a sintaxe Gherkin, permitindo descrever comportamentos do sistema do ponto de vista do usuário. Cada cenário é composto por passos como "Dado", "Quando" e "Então", que são mapeados para métodos Ruby chamados *step definitions*. Logo, na pasta 'step definitions' no diretório 'CAMAAR_backend', estão os passos de testes definidos para as histórias de usuário das features que nós implementamos.


## Frontend 
Para criar o frontend, foi utilizado o framework React, com os arquivos CSS sendo gerados separadamente. 

## Integração
Para integrar o frontend e o backend, foram utilizadas requisições HTTP, através do uso da API 'fetch', nativa do JavaScript, onde são passadas como argumento (para os métodos 'POST' e 'PATCH', criação e atualização, respectivamente) e como resposta ('GET', ler do banco de dados) arquivos JSON.

## Divisão de tarefas
Para a realização das atividades do grupo, foram divididas tarefas da seguinte forma:

Emerson: criação de CRUDs; testes unitários com RSpec

Henrique: integração front-backend

Lucas: criação de CRUDS; testes unitários com RSpec; integração front-backend; configuração do Docker

Pedro: definição do banco de dados através de migrations; integração front-backend;

Suzana: front-end; testes BDD

# Features implementadas nesta sprint
Conseguimos implementar as seguintes issues para esta sprint (os sad paths também foram implementados, com verificações de quando uma ação do usuário deve retornar um 'erro' pelo sistema).

## Login/Autenticação 
Pontos da história: 2

O frontend desta feature está implementado no arquivo `Login.js`, que acessa o endpoint `POST /login` mandando como argumento as informações de email e senha fornecidas no formulário. O backend utiliza o sistema de autenticação Rails com sessões persistentes. Com isso, o usuário insere suas credenciais (email e senha), o sistema checa se estas informações estão corretas de acordo com os dados armazenados, e caso o login tenha sucesso, retorna os dados do usuário autenticado, persiste a sessão via cookies, e redireciona baseado no tipo de usuário (admin ou estudante) para as respectivas interfaces do sistema. 

## Admin criar template para formulários
Pontos da história: 3

O frontend desta página está no arquivo `AnswerForm.js`, que acessa o endpoint de criação do Template ('POST'), e o backend cuida da lógica de criação/validação. Com isso, ao adentrar esta página, um admin logado consegue criar um template, adicionado perguntas e podendo criar perguntas de múltipla escolha, e, ao salvar, este template é salvo no banco de dados para futura utilização. 

## Admin criar formulários a partir de Templates
Pontos da história: 2

O frontend desta feature está no arquivo `AdminCreateForm.js` como um modal, acessando o endpoint  `POST /formularios/create_with_questions`. O backend  processa a criação de vários formulários (um template sendo associada a várias turmas). Com isso, um admin logado consegue selecionar um template, marcar múltiplas turmas, e ao clicar em "Criar Formulários", o sistema processa a criação de um formulário individual para cada turma selecionada, aplicando todas as questões do template escolhido e salvando os relacionamentos no banco de dados.

## Estudante visualizar o questionário para responder
Pontos da história: 2

O frontend desta feature está implementado no arquivo `AvailableForms.js`, acessando o backend através dos endpoints (`GET /user/turmas` e `GET /turmas/:id/formularios`) para buscar formulários filtrados por usuário logado (busca as turmas do usuário e os formulários destas turmas). Com isso, um estudante consegue visualizar todos os formulários pendentes e navegar diretamente para responder clicando no formulário desejado.

## Estudante responder formulário
Pontos da história: 2

O frontend desta feature está implementado no arquivo `AnswerForm.js`, que utiliza os endpoints do backend para buscar formulários, questões e alternativas pela API do nosso projeto. O id do formulário é passado através da URL da página, permitindo com que o sistema busque este formulário através da endpoint de 'GET' no controller de Formulário no backend, mostrando as questões desse formulário na tela (múltipla escolha ou questões abertas), exibindo também informações sobre a disciplina e semestre que este formulário se refere, permitindo com que o usuário salve a resposta que será salva no banco de dados (vale a pena ressaltar que as informações do usuário não são atreladas à resposta, para fins de privacidade).

## Visualização de templates
Pontos da história: 2 

O frontend desta feature está implementado no arquivo `Templates.js`, acessando o endpoint `GET/`, e o backend trata da lógica da requisição para acessar todos os templates salvos no banco. Com isso, um admin logado consegue visualizar todos os templates e criar novos templates através do botão de adição (+) que integra com o `CriarTemplateModal`, detalhado na documentação de criação de templates.

## Visualização/ Geração de Relatórios de Formulários
Pontos das histórias: 5 (tanto para ver/gerar relatórios quanto para exportar os resultados)

O frontend desta feature está arquivo `Resultados.js` onde os formulários são exibidos, acessando o backend através da rota e o backend já implementa o endpoint `GET /formularios/report/excel` para gerar relatórios Excel com todas as respostas dos formulários. Com isso, um admin consegue acessar a tela de resultados, visualizar formulários criados e gerar arquivos Excel com dados completos incluindo questões, respostas e informações de formulários.

## Importar dados do SIGAA
Pontos da história: 2

O backend desta feature está implementado no `DataImportController`, utilizando os arquivos JSON de dados do SIGAA (`classes.json` e `class_members.json`) localizados na raiz do projeto. Com isso, um administrador logado consegue importar dados usando o endpoint `POST /import-data`. O sistema valida a estrutura dos arquivos JSON e processa automaticamente os discentes (criando usuários com senha padrão "padrao123"), associa todos os usuários à turma padrão (ID 1), criando automaticamente as estruturas necessárias (departamento, disciplina e turma padrão) caso não existam.
# Features iniciadas
Além das features iniciadas e descritas acima, começamos a desenvolver as seguintes features:

## Edição/exclusão de template

Pontos da história: 5

Já foram criados os métodos no backend para edição e exclusão de um template, além do fluxo básico no frontend, sendo necessário fazer a integração (já foram criados os testes unitários para estas rotas no backend). Além disso, as telas para estas ações também foram implementadas, na tela de 'Gerenciamento.js'.

## Usuário definir senha no primeiro acesso via e-mail de cadastro/enviar emails para usuários cadastrados no sistema
Pontos das histórias: 3 para ambas (definir a senha no primeiro acesso via e-mail e enviar emails para usuários)
Um arquivo de service foi criado para executar o tratamento dos arquivos JSON importados, nessa implementação é feita a instanciação no banco dos registros presentes no JSON, além disso as rotas para a execução foram todas definidas nos respectivos arquivos. Para a definição de senha um email será enviado ao usuario para que ele possa realizar a definição de sua senha, uma vez que eles são registrados inicialmente com uma senha padrão algo que impossibilita o acesso a aplicação. Além disso, as telas necessárias para essas funcionalidades também foram implementadas, na tela de 'Login.js'.

# Kanban
Na pasta de 'Projects' do nosso repositório, está o projeto 'CAMAAR', dentro dele está o Kanban criado para acompanhamento da execução das features. Segue o link: https://github.com/orgs/Desesperad0s/projects/1

# Branch Sprint 2
Nome da branch da sprint 2: Sprint2