Segue a documentação da implementação das issues restantes do projeto, refatorações e testes de cobertura:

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

## Acesso aos Serviços

| Serviço       | URL                          |
|---------------|------------------------------|
| **Backend**   | `http://localhost:3333` |
| **Frontend**  | `http://localhost:3000` |

---

Ao executar os arquivos de teste RSpec, automaticamente será criada um diretório 'coverage', onde dentro dele estará um arquivo HTML contendo a análise de cobertura de testes do nosso programa.

# ABC Score, documentação, cobertura de testes e execução de testes
A seguir, seguem os passos para revisar o código da nossa aplicação (ABC Score, usando rubycritic), gerar a documentação utilizando RDoc, ver a cobertura de testes (utilizando Simplecov) e executar os testes. Vale ressaltar que, para todas essas funcionalidades, é necessário que o container Docker da aplicação esteja rodando.
 
## ABC Score 
Para testagem do ABC Score foi instalada a gema _"RubyCritic"_. Para fazer a análise do código e gerar um documento HTML com o resultado dessa análise, rode os seguintes comandos:
```bash
docker exec -it camaar_rails bash
bundle exec rubycritic
```
Ao rodar estes comandos _"bundle exec rubycritic app"_, serão gerados arquivos HTML no diretório "tmp/rubycritic"(dentro de CAMAAR_backend), com o resultado da análise de código. A análise da complexidade de cada arquivo está em "code_index.html" (foi definido a restrição "app" ao rodar o comando do rubycritic para excluir métodos auxiliares/de testes).

### Resultados da refatoração
Após analisarmos os resultados do ABC Score (gerado pela gema rubycritic) descrita acima, os métodos que possuiam ABC Score (mais especificamente, complexidade/método) maior ou igual a 20 foram refatorados. Os resultados da refatoração são apresentados abaixo. A principal estratégia de refatoração utilizada foi a criação de novos métodos auxiliares para diminuir a complexidade dos métodos já existentes. Com isso, foi possível evitar duplicação de código, seguindo o princípio DRY (Dont Repeat Yourself). 
| Arquivo                                 | ABC Score antes | ABC Score depois | Mudanças realizadas |
|-----------------------------------------|------------------|------------------|----------------------|
| `app/services/email_service.rb`         | 39.1             | —                | Centralizar e simplificar o envio de emails, reduzir duplicação e complexidade, e garantir tratamento consistente de erros. <br>**Métodos criados:**<br>• `process_first_access_email(user)`: gera token, cria email, entrega e constrói resultado para primeiro acesso (chamado por `send_first_access_emails`).<br>• `deliver_email(email, user, type)`: centraliza entrega de email e mensagem de status (chamado por `process_first_access_email` e `send_password_reset_email`). |
| `app/controllers/data_import_controller.rb` | 61.8         | —                | Separar validação, leitura e parsing de JSON em helpers privados e padronizar respostas. <br>**Métodos criados:**<br>• `json_files_exist?`<br>• `read_json_files`<br>• `valid_json?`<br>• `send_first_access_emails_if_needed`<br>• `success_response`<br>• `error_response`<br>• `internal_error_response` — todos chamados por `import`. |
| `app/controllers/passwords_controller.rb`  | 24.6             | —                | Simplificar o fluxo de redefinição de senha e centralizar helpers de resposta. <br>**Métodos criados:**<br>• `render_missing(*fields)`<br>• `render_error(message, status, details)`<br>• `render_success(message)` — todos chamados por `forgot`, `reset`, `set_first_password` e `test_email`. |
| `app/controllers/formularios_controller.rb`| 40               | —                | Centralizar lógica de exportação, normalização de respostas aninhadas e simplificar ações do controller. <br>**Métodos criados:**<br>• `formulario_json_options`<br>• `all_questions_headers`<br>• `unique_question_headers`<br>• `build_excel_row`<br>• `respostas_hash_for_excel`<br>• `render_formulario_json`<br>• `process_resposta_attributes`<br>• `process_resposta_attributes_for_create`<br>• `process_additional_respostas`<br>• `update_existing_resposta`<br>• `formulario_params`<br>• `normalize_respostas_attributes` |
| `app/controllers/templates_controller.rb`  | 20.9             | —                | Refatoração para padronizar exportação/edição de templates, normalizar parâmetros e facilitar manutenção. <br>**Métodos criados:**<br>• `set_template`<br>• `template_params`<br>• `template_not_found`<br>• `process_questoes_attributes`<br>• `process_legacy_questoes`<br>• `create_questao_with_alternativas` |
| `app/services/json_processor_service.rb`   | 105              | —                | Centralizar processamento de dados JSON, separar responsabilidades e facilitar testes. <br>**Métodos criados:**<br>• `import_all_data`<br>• `process_classes`<br>• `create_or_update_user`<br>• `associate_user_to_turma`<br>• `process_discentes` |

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
Após executar esses comandos, um novo diretório chamado 'doc' será criado dentro de 'CAMAAR_backend' (caminho completo: CAMAMC, contendo os arquivos HTML com a documentação do código (a página 'index.html' centraliza todas as classes/controllers/models do projeto). Como apenas os métodos das controllers/models são importantes para a implementação, foram desconsiderados os métodos de teste/outros métodos auxiliares da aplicação. Cabe ressaltar que, como a maioria dos métodos estão na Controller, algumas models não possuem método e, portanto, não possuem comentários de documentação. Através dos comentários e da gema RDoc, foi possível criar uma documentação bem estruturada e completa dos métodos da nossa aplicação.

## Cobertura dos testes (Simplecov)

A gema _"SimpleCov"_ foi instalada e a análise do código foi feita. Foram adicionados novos testess para os métodos que estavam com baixa cobertura.  Para executar a análise de cobertura dos testes do nosso código, rode os seguintes comandos:
```bash
docker exec -it camaar_rails bash
bundle exec rspec
```
Um novo diretório chamado "coverage" será criado dentro de CAMAAR_backend, com um arquivo HTML contendo a análise de cobertura de testes do nosso código (apenas cobertura de models/controllers são relevantes). 


## Happy Path e Sad Path nas features do Cucumber/Rspec

Os testes unitários acima, que foram criados para aumentar a taxa de cobertura, foram criados usando Happy Path e Sad Path, além disso, como mencionado nas instruções, nas features do Cucumber foram adicionadas Happy Path e Sad Path sem alteração nas features.

## Rodar testes unitários 
```bash
docker exec -it camaar_rails bash
bundle exec rspec
```
## Executar migrations e popular o banco de dados
```bash
docker exec -it camaar_rails bash
rails db:migrate
rails db:seed
```
---

## Executar os passos dos cenários BDD
```bash
docker exec -it camaar_rails bash
bundle exec cucumber features/nome-da-feature.feature
```
---


# Implementação de Features

### Sistema de Definição de Senha:
* Implementação do fluxo para definição de senha no primeiro acesso.
* Validação de requisitos de senha (mínimo de caracteres, caracteres especiais, etc).
* Integração com o sistema de autenticação para garantir segurança.
* Feedback visual ao usuário sobre a força da senha.
### Redefinição de Senha
* Permite que o usuário solicite a redefinição de senha via e-mail cadastrado.
* Geração de token seguro e temporário para redefinição.
* Envio automático de e-mail com link para redefinir a senha.
* Validação do token e atualização segura da senha.
* Mensagens de sucesso e erro para o usuário durante o processo.
### Cadastro de Usuários do Sistema
* Tela de cadastro para novos usuários com campos obrigatórios (nome, e-mail, perfil, etc).
* Validação de dados no frontend e backend.
* Envio de e-mail de confirmação de cadastro (Para efeitos de teste o envio foi direcionado a apenas um e-mail).
* Associação do usuário a permissões e perfis do sistema.
### Criar Template de Formulário
* Interface para criação de templates de formulários dinâmicos.
* Suporte a campos customizáveis e questões aninhadas.
* Salvamento e edição de templates existentes.
* Visualização prévia do template antes de salvar.
