# Execução do Projeto com Docker Compose

## Pré-requisitos
- Docker ([Instalação](https://docs.docker.com/engine/install/))
- Docker Compose ([Instalação](https://docs.docker.com/compose/install/))

## Configuração Inicial
 Criar arquivo `.env` na raiz do projeto:
```env
BACKEND_PORT=3333
FRONTEND_PORT=3000
```

## Iniciar Aplicação
```bash
docker-compose up --build
```
## Executar migrations e popular o banco de dados (necessário antes de realizar os testes/análise de cobertura de testes pela primeira vez)

```bash
docker exec -it camaar_rails bash
rails db:migrate
rails db:seed
```

## Acesso aos Serviços

| Serviço       | URL                          |
|---------------|------------------------------|
| **Backend**   | `http://localhost:3333` |
| **Frontend**  | `http://localhost:3000` |

---

Para esta sprint, foram terminadas as implementações de todas as issues restantes do projeto. Também foi feita a análise do código usando ABC Score (com a gema rubycritic) e foram refatorados os métodos/classes necessários. Mais testes unitários foram criados para aumentar a cobertura de testes do nosso código (a análise da cobertura foi feita utilizando a gema SimpleCov), além de ser feita a documentação do código através de comentários nos métodos/classes (utilizando RDoc). Foram definidos as versões finais dos testes RSpec/BDD. A branch desta sprint se chama Sprint-3. Segue a documentação:


# Resultados da refatoração
Após analisarmos os resultados do ABC Score (gerado pela gema rubycritic) descrita mais a frente, os métodos que possuiam ABC Score (mais especificamente, complexidade/método) maior ou igual a 20 foram refatorados. Os resultados da refatoração são apresentados abaixo. A principal estratégia de refatoração utilizada foi a criação de novos métodos auxiliares para diminuir a complexidade dos métodos já existentes. Com isso, foi possível evitar duplicação de código, seguindo o princípio DRY (Dont Repeat Yourself). 
| Arquivo | ABC Score antes da refatoração | ABC Score depois da refatoração | Mudanças realizadas |
|--------|------------------|------------------|----------------------|
| `app/services/email_service.rb` | 39.1 | 25.5 | Centralizar e simplificar o envio de emails, reduzir duplicação e complexidade, e garantir tratamento consistente de erros. <br>**Métodos criados:**<br>• `process_first_access_email(user)`: gera token, cria email, entrega e constrói resultado para primeiro acesso (chamado por `send_first_access_emails`).<br>• `deliver_email(email, user, type)`: centraliza entrega de email e mensagem de status (chamado por `process_first_access_email` e `send_password_reset_email`). |
| `app/controllers/data_import_controller.rb` | 61.8 | 18.3 | Separar validação, leitura e parsing de JSON em helpers privados e padronizar respostas. <br>**Métodos criados:**<br>• `json_files_exist?(classes_path, members_path)`: verifica existência dos arquivos JSON (chamado por `import`).<br>• `read_json_files(classes_path, members_path)`: lê arquivos JSON (chamado por `import`).<br>• `valid_json?(data)`: valida estrutura do JSON (chamado por `import`).<br>• `send_first_access_emails_if_needed(new_users)`: envia emails de primeiro acesso (chamado por `import`).<br>• `success_response(discentes_result, classes_result, email_results)`: helpers para resposta JSON de sucesso (chamado por `import`).<br>• `error_response(discentes_result, classes_result, all_errors, email_results)`: helpers para resposta JSON de erro (chamado por `import`).<br>• `internal_error_response(e)`: resposta para erro interno (chamado por `import`). |
| `app/controllers/passwords_controller.rb` | 24.6 | 11.6 | Simplificar o fluxo de redefinição de senha e centralizar helpers de resposta. <br>**Métodos criados:**<br>• `render_missing(*fields)`: renderiza erro de campos obrigatórios (chamado por `forgot`, `reset` e `set_first_password`).<br>• `render_error(message, status, details)`: renderiza erro passado como argumento (chamado por `forgot`, `reset`, `set_first_password` e `test_email`).<br>• `render_success(message)`: renderiza sucesso passado como argumento (chamado por `forgot` e `reset`). |
| `app/controllers/formularios_controller.rb` | 40 | 23.3 | Centralizar lógica de exportação, normalização de respostas aninhadas e simplificar ações do controller. <br>**Métodos criados:**<br>• `formulario_json_options()`: opções de renderização para JSON (chamado por `index`).<br>• `all_questions_headers(formularios)`: retorna um cabeçalho padrão mais os cabeçalhos de todas as questões (chamado por `excel_report`).<br>• `unique_question_headers(formularios)`: gera cabeçalhos únicos (chamado por `all_questions_headers`).<br>• `build_excel_row(formulario, headers)`: monta linha da planilha (chamado por `excel_report`).<br>• `respostas_hash_for_excel(formulario)`: normaliza respostas para exportação (chamado por `build_excel_row`).<br>• `render_formulario_json(formulario, status)`: renderiza formulário em JSON (chamado por `update`/`show`/`create`/`create_with_questions`). |
| `app/controllers/templates_controller.rb` | 20.9 | 11.6 | Padronizar exportação/edição de templates, normalizar parâmetros e facilitar manutenção. <br>**Métodos criados:**<br>• `process_questoes_attributes(template, questoes_attrs)`: processa questões do template (chamado por `create`).<br>• `process_legacy_questoes(template, questoes)`: processa questões legadas (chamado por `create`).<br>• `create_questao_with_alternativas(template, questao_attrs)`: cria questão com alternativas (chamado por `process_questoes_attributes`). |
| `app/services/json_processor_service.rb` | 105 | 25.2 | Centralizar processamento de dados JSON, separar responsabilidades e facilitar testes. <br>**Métodos criados:**<br>•  `create_or_update_user(aluno_data, role)`: cria ou atualiza usuário (chamado por `process_aluno`).<br>• `associate_user_to_turma(aluno, turma)`: associa usuário à turma (chamado por `process_aluno`).<br>• `find_turma(errors)`: busca turma padrão e trata erro (chamado por `process_discentes`).<br>• `each_aluno(data)`: itera alunos de cada turma do JSON (chamado por `process_discentes`).<br>• `process_aluno(aluno_data, turma, errors)`: processa e associa aluno individualmente (chamado por `process_discentes`).<br>• `determine_role(aluno_data)`: determina o papel do usuário (chamado por `process_aluno`). |

# ABC Score, documentação, cobertura de testes e execução de testes
A seguir, seguem os passos para revisar o código da nossa aplicação (ABC Score, usando rubycritic), gerar a documentação utilizando RDoc, ver a cobertura de testes (utilizando SimpleCov) e executar os testes. Vale ressaltar que, para todas essas funcionalidades, é necessário que o container Docker da aplicação esteja rodando.
 
## ABC Score 
Para testagem do ABC Score foi instalada a gema _"RubyCritic"_. Para fazer a análise do código e gerar um documento HTML com o resultado dessa análise, rode os seguintes comandos:
```bash
docker exec -it camaar_rails bash
bundle exec rubycritic app
```
Ao rodar estes comandos, serão gerados arquivos HTML no diretório "tmp/rubycritic" dentro de CAMAAR_backend (caminho completo: CAMAAR/CAMAAR_backend/tmp/rubycritic), com o resultado da análise de código. A análise da complexidade de cada arquivo está em "code_index.html" (foi definido a restrição "app" ao rodar o comando do rubycritic para excluir métodos auxiliares/de testes).


## Documentação do código com RDoc

Por fim, após a adição de comentários em todos os métodos do programa da forma indicada na documentação da gema, a gema _"RDoc"_ foi instalada e usada para documentação do código, e então, para cada método, foram adicionados comentários com os seguintes dados:
- Uma breve descrição do que faz o método
- O método recebe argumentos? Se sim, quais/o que?
- O método retorna algum valor? Possui mais de uma possibilidade de retorno?
- O método possui algum efeito colateral? (Redireciona para alguma página? Faz alterações nobanco de dados?)
Para gerar a documentação a partir dos comentários que nós inserimos no código, execute os seguintes comandos:
```bash
docker exec -it camaar_rails bash
rdoc -all app/controllers app/services app/models -o doc/html --title "CAMAAR Backend Documentation"
```
Após executar esses comandos, um novo diretório chamado 'doc' será criado dentro de 'CAMAAR_backend' (caminho completo: CAMAAR/CAMAAR_backend/doc), contendo os arquivos HTML com a documentação do código (a página 'index.html' centraliza todas as classes/controllers/models do projeto). Como apenas os métodos das controllers/models são importantes para a implementação, foram desconsiderados os métodos de teste/outros métodos auxiliares da aplicação. Cabe ressaltar que, como a maioria dos métodos estão na Controller, algumas models não possuem método e, portanto, não possuem comentários de documentação. Através dos comentários e da gema RDoc, foi possível criar uma documentação bem estruturada e completa dos métodos da nossa aplicação.

## Cobertura dos testes (SimpleCov)

A gema _"SimpleCov"_ foi instalada e a análise do código foi feita. Foram adicionados novos testes para os métodos que estavam com baixa cobertura, sendo alcançada uma cobertura de testes de 93.14% para nosso código.  Para executar a análise de cobertura dos testes do nosso código, rode os seguintes comandos:
```bash
docker exec -it camaar_rails bash
bundle exec rspec
```
Um novo diretório chamado "coverage" será criado dentro de CAMAAR_backend (caminho completo: CAMAAR/CAMAAR_backend/coverage), com um arquivo HTML (`index.html`) contendo a análise de cobertura de testes do nosso código (apenas cobertura de models/controllers são relevantes). 


## Happy Path e Sad Path nas features do Cucumber/Rspec

Os testes unitários acima, que foram criados para aumentar a taxa de cobertura, foram criados usando Happy Path e Sad Path, além disso, como mencionado nas instruções, nas features do Cucumber foram adicionadas 'Happy Path e Sad Path sem alteração nas features. Os testes unitários estão no diretório "CAMAAR/CAMAAR_backend/spec", e os testes BDD no diretório "CAMAAR/CAMAAR_backend/features/step_definitions".
## Executar migrations e popular o banco de dados (necessário antes de realizar os testes pela primeira vez)

```bash
docker exec -it camaar_rails bash
rails db:migrate
rails db:seed
```

## Executar testes unitários 
```bash
docker exec -it camaar_rails bash
bundle exec rspec
```
---

## Executar os passos dos cenários BDD
```bash
docker exec -it camaar_rails bash
bundle exec cucumber --tags @api --format pretty
```
---
## Pipeline de CI/CD
Foi feita a configuração automatizada de testes, utilizando uma pipleine CI/CD.

# Fluxo do Sistema

## Fluxo Geral

### Tela de Login
Onde os usuários fazem login com email e senha.
![](https://media.discordapp.net/attachments/1184653721343369306/1398092228164845730/image.png?ex=68841a5a&is=6882c8da&hm=696ac5c5824037215bfa83596e4c012be110769526980a4566e98e1b37ad72ee&=&format=webp&quality=lossless&width=1745&height=864)

## Fluxo de Admin

### Tela de Formulários 
Onde os admins conseguem ver os formulários já criados.
![](https://media.discordapp.net/attachments/1184653721343369306/1398092380363554857/image.png?ex=68841a7e&is=6882c8fe&hm=8af2ff06a9ac36d4ada7c5716cd2f8700b4f82c84d1b3045fb5afbc395142a8b&=&format=webp&quality=lossless&width=1754&height=863)

### Tela de Gerenciamento
Onde os admins conseguem importar dados do SIGAA, ir para a tela de administração de templates, ir para a tela de enviar formulários e gerar um arquivo .xlsx com os resultados dos formulários.
![](https://cdn.discordapp.com/attachments/1184653721343369306/1398092434172411964/image.png?ex=68841a8b&is=6882c90b&hm=40c00487d25c8a17d1931bcde56e3db0c60e1d94d3484dfd1103eb600f72427a&)

### Tela de administração de templates
Onde os admins conseguem criar criar, editar, ou deletar templates e suas questões. Ao clicar em criar, a tela de criação de templates é aberta e ao editar, a tela de edição de templates é aberta.
![](https://media.discordapp.net/attachments/1184653721343369306/1398094297198497792/image.png?ex=68841c47&is=6882cac7&hm=050cd1aa58556141d951d282cc664a2be7fbd0d4d937ba726ba3c643d071761c&=&format=webp&quality=lossless&width=1741&height=864)


### Tela de criação de templates
Onde os admins conseguem criar um template e suas questões.
![](https://cdn.discordapp.com/attachments/1184653721343369306/1398094399350767817/image.png?ex=68841c60&is=6882cae0&hm=9752d8c9d39658044d62ec71ae112c19dcbc71294098df1a468d870d7db7205e&)

### Tela de edição de templates
Onde os admins conseguem editar um template e suas questões.
![](https://cdn.discordapp.com/attachments/1184653721343369306/1398094594402418769/image.png?ex=68841c8e&is=6882cb0e&hm=32e4ae4a4bf03ab762e173bebd728e5c21e6d1d91bc43a7bf5cddef62334e032&)

### Tela de enviar formulários
Onde os admins escolhem um template, o público alvo e uma ou mais turmas para as quais formulários serão criados usando aquele template.
![](https://media.discordapp.net/attachments/1184653721343369306/1398095157538324653/image.png?ex=68841d14&is=6882cb94&hm=5f2a0cecfa677f66a1c1b6b339a0868540aa20343cf33034572a47cfef85e28c&=&format=webp&quality=lossless&width=1743&height=864)

## Fluxo de Professor/Estudante

### Email de redefinição de senha
Após tentar fazer o login pela primeira vez os usuários receberão um email para definição de senha.
![](https://cdn.discordapp.com/attachments/1184653721343369306/1398100908591677480/WhatsApp_Image_2025-07-24_at_21.14.36_9d5a68c3.jpg?ex=68842270&is=6882d0f0&hm=d224133c8b81f4762fd861d133f1f4ab5de7f4fdd2b44aa3fb4de9e3e9adb831&)

### Tela de definição de senha
Onde os usuários escolhem sua senha de acesso ao sistema CAMAAR
![](https://cdn.discordapp.com/attachments/1184653721343369306/1398101214138208327/WhatsApp_Image_2025-07-24_at_21.16.53_94736bde.jpg?ex=688422b8&is=6882d138&hm=eb6877f06afb4a5015cdb9e81760147e7506304c9aec0b924aa7e50282c1d534&)

### Tela de formulários disponíveis
Onde os usuários podem ver os formulários criados e quais eles podem responder
![](https://cdn.discordapp.com/attachments/1184653721343369306/1398101641777119342/WhatsApp_Image_2025-07-24_at_21.29.24_bf1c719e.jpg?ex=6884231e&is=6882d19e&hm=95ee1370dd95b5f8e7fd4a62f2608e2e5db5cd132aefcfadbdd568af556f807d&)

### Tela de resposta de formulário
Ao clicar em um formulário essa tela abre e o usuário pode responder as questões do formulário
![](https://cdn.discordapp.com/attachments/1184653721343369306/1398102224181399623/WhatsApp_Image_2025-07-24_at_21.29.22_d5e45946.jpg?ex=688423a9&is=6882d229&hm=12ae1e454c23e7db7d4a9e3d8b16fa4dc59c4cc7a8bc17ec984c6aa36b10daf3&)


# Implementação de Features
Para logar na aplicação, pode-se utilizar os campos de e-mail/senha presentes no arquivo de seed (CAMAAR/CAMAAR_backend/db/seeds.rb). As seguintes funcionalidades foram implementadas (fazendo a ligação com as issues do repositório original)
### Cadastro de Usuário e Sistema de Definição de Senha no Primeiro Acesso (<a href="https://github.com/EngSwCIC/CAMAAR/issues/105" target="_blank">Issue #105</a>):
* Tela de cadastro para novos usuários com campos obrigatórios (nome, e-mail, perfil, etc).
* Envio de e-mail de confirmação de cadastro, com definição de senha do primeiro acesso (para efeitos de teste, todos os e-mails estão sendo enviados para um e-mail pré-definido, "231003406@aluno.unb.br")
* Validação de requisitos de senha (mínimo de caracteres, caracteres especiais, etc)
* Integração com o sistema de autenticação para garantir segurança

### Login no Sistema (<a href="https://github.com/EngSwCIC/CAMAAR/issues/104" target="_blank">Issue #104</a>)
* Login para estudantes, professores e administradores
* Mensagens de erro para credenciais inválidas ou campos obrigatórios

### Redefinição de Senha (<a href="https://github.com/EngSwCIC/CAMAAR/issues/107" target="_blank">Issue #107</a>) 
* Permite que o usuário solicite a redefinição de senha via e-mail cadastrado
* Envio automático de e-mail com link para redefinir a senha (enviado para um e-mail pré-definido, "231003406@aluno.unb.br")
* Validação do token e atualização segura da senha

### Visualizar, Criar, Editar e Excluir Template (<a href="https://github.com/EngSwCIC/CAMAAR/issues/111 " target="_blank">Issue #111</a>, <a href="https://github.com/EngSwCIC/CAMAAR/issues/102" target="_blank">Issue #102</a> e <a href="https://github.com/EngSwCIC/CAMAAR/issues/112" target="_blank">Issue #112</a> )
* Interface para criação, edição e deleção de templates de formulários
* Validação de campos obrigatórios ao criar/editar template
* Visualização de templates criados pelo administrador
* Restrição de acesso a templates de outros administradores

### Criação de Formulários a partir de Templates (<a href="https://github.com/EngSwCIC/CAMAAR/issues/103" target="_blank">Issue #103</a> e <a href="https://github.com/EngSwCIC/CAMAAR/issues/113" target="_blank">Issue #113</a> )
* Admin cria formulários para turmas, podendo selecionar entre alunos e professores para responderem
* Seleção de template, turma e público-alvo

### Importação e Atualização de Dados do SIGAA  (<a href="https://github.com/EngSwCIC/CAMAAR/issues/98" target="_blank">Issue #98</a> e <a href="https://github.com/EngSwCIC/CAMAAR/issues/108" target="_blank">Issue #108</a> )
* Admin pode importar dados de turmas, matérias e participantes do SIGAA, lendo o JSON presente no projeto
* Atualização da base de dados existente com dados atuais do SIGAA

### Cadastro de Participantes de Turmas do SIGAA (<a href="https://github.com/EngSwCIC/CAMAAR/issues/100" target="_blank">Issue #100</a>) 
* Admin pode cadastrar participantes ao importar dados
* Envio de e-mail para definição de senha no primeiro acesso (todos estão sendo enviados para um e-mail pré-definido, "231003406@aluno.unb.br")

### Gerar Relatório e Exportar Resultados de Formulário (<a href="https://github.com/EngSwCIC/CAMAAR/issues/101" target="_blank">Issue #101</a> e <a href="https://github.com/EngSwCIC/CAMAAR/issues/110" target="_blank">Issue #110</a> )
* Admin pode gerar relatório e exportar resultados de um formulário que ele criou (no formato CSV)

### Gerenciamento de Turmas (<a href="https://github.com/EngSwCIC/CAMAAR/issues/106 (" target="_blank">Issue #106 </a>)
* Admin pode visualizar e gerenciar apenas as turmas do seu departamento
* Restrição de acesso a turmas de outros departamentos

### Visualização de Formulários (<a href="https://github.com/EngSwCIC/CAMAAR/issues/109" target="_blank">Issue #109</a>)
* Usuário visualiza formulários não respondidos das turmas em que está matriculado

### Resposta de Formulários (<a href=" https://github.com/EngSwCIC/CAMAAR/issues/99" target="_blank">Issue #99</a>)
* Usuário responde questionário da turma
