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

## Rodar testes unitários (com o docker compose em execução)
```bash
docker exec -it camaar_rails bash
bundle exec rspec
```
## Executar migrations e popular o banco de dados(com o docker compose em execução)
```bash
docker exec -it camaar_rails bash
rails db:migrate
rails db:seed
```

## Gerar documentação no padrão Rdocs

```bash
docker exec -it camaar_rails bash
rdoc -all app/controllers app/services app/models -o doc/html --title "CAMAAR Backend Documentation"

```
Um novo diretório chamado 'doc' será criado, contendo os arquivos HTML com a documentação do código (a página 'index.html' centraliza todas as classes/controllers/models do projeto).

Cabe ressaltar que, como a maioria dos métodos estão na Controller, algumas models não possuem método e, portanto, não possuem comentários de documentação.
---

## Executar os passos dos cenários BDD
```bash
docker exec -it camaar_rails bash
bundle exec cucumber features/nome-da-feature.feature
```
---

## Gerar ABC Score utilizando rubycritic
```bash
docker exec -it camaar_rails bash
bundle exec rubycritic
```
O arquivo 'overview.html' com a revisão do código deste projeto estará no diretório "/app/tmp/rubycritic". Abra esta página em algum navegador/servidor (utilizando a extensão Five Server do VSCode, por exemplo) para visualizá-la. Apenas os arquivos de models/controllers são relevantes nesta página.

---

## Verificar cobertura de testes utilizando SimpleCov
```bash
docker exec -it camaar_rails bash
bundle exec rspec
```
Ao executar os arquivos de teste RSpec, automaticamente será criada um diretório 'coverage', onde dentro dele estará um arquivo HTML contendo a análise de cobertura de testes do nosso programa.

## ABC Score 
É necessário estar com o container do Docker funcionando para conseguir gerar o ABC Score.
Para testagem do ABC Score foi instalada a gema _"RubyCritic"_ e, após isso, os comandos _"docker exec -it camaar_rails bash"_ e _"bundle exec rubycritic app"_ são executados para verificar se algum método tiver resultado maior ou igual a 20. Após essa verificação, a maioria dos métodos que cumpriam esse pré-requisito foram refatorados. Ao rodar o comando _"bundle exec rubycritic app"_, serão gerados arquivos HTML no diretório "tmp/rubycritic"(dentro de CAMAAR_backend), com o resultado da análise de código. A análise da complexidade de cada arquivo está em "code_index.html" (foi definido a restrição "app" ao rodar o comando do rubycritic para excluir métodos auxiliares/de testes).
### ABC Score antes da refatoração

| Arquivo | ABC Score | Mudanças realizadas |
|---------|-----------|--------------------------------------------------|
| app/services/email_service.rb | 39.1 | Centralizar e simplificar o envio de emails, reduzir duplicação e complexidade, e garantir tratamento consistente de erros. Métodos criados: process_first_access_email(user): (user) gera token, cria email, entrega e constrói resultado para primeiro acesso (chamado por send_first_access_emails); deliver_email(email, user, type): (email, user, type) centraliza entrega de email e mensagem de status (chamado por process_first_access_email e send_password_reset_email). |
| app/controllers/data_import_controller.rb | 61.8 | Separar validação, leitura e parsing de JSON em helpers privados, padronizar respostas e facilitar testes. Métodos criados: json_files_exist?(classes_path, members_path): (classes_path, members_path) verifica existência dos arquivos JSON (chamado por import); read_json_files(classes_path, members_path): (classes_path, members_path) lê arquivos JSON (chamado por import); valid_json?(data): (data) valida estrutura do JSON (chamado por import); send_first_access_emails_if_needed(new_users): (new_users) envia emails de primeiro acesso (chamado por import); success_response(discentes_result, classes_result, email_results): helpers para resposta JSON de sucesso (chamado por import); error_response(discentes_result, classes_result, all_errors, email_results): helpers para resposta JSON de erro (chamado por import); internal_error_response(e): (e) resposta para erro interno (chamado por import). |
| app/controllers/passwords_controller.rb | 24.6 | Simplificar o fluxo de redefinição de senha e centralizar helpers de resposta. Métodos criados: forgot: (params) inicia fluxo de recuperação (chamado por rotas de recuperação); reset: (params) redefine senha (chamado por rotas de redefinição); set_first_password: (params) define senha inicial (chamado por rotas de primeiro acesso); test_email: (params) testa envio (chamado por rotas de teste); render_missing(*fields): (*fields) renderiza erro de campos obrigatórios (chamado por outros métodos); render_error(message, status, details): (message, status, details) renderiza erro genérico (chamado por outros métodos); render_success(message): (message) renderiza sucesso (chamado por outros métodos). |
| app/controllers/formularios_controller.rb | 40 | Refatoração para centralizar lógica de exportação, normalização de respostas aninhadas e simplificar ações do controller. Métodos criados: formulario_json_options: (nenhum argumento) opções de renderização para JSON (chamado por render_formulario_json); all_questions_headers(formularios): (formularios) gera cabeçalhos de todas as questões (chamado por exportação/relatórios); unique_question_headers(formularios): (formularios) gera cabeçalhos únicos (chamado por exportação/relatórios); build_excel_row(formulario, headers): (formulario, headers) monta linha da planilha (chamado por exportação/relatórios); respostas_hash_for_excel(formulario): (formulario) normaliza respostas para exportação (chamado por build_excel_row); render_formulario_json(formulario, status): (formulario, status) renderiza formulário em JSON (chamado por index/show); process_resposta_attributes(resposta_attr, respostas_to_destroy_ids, respostas_to_add): processa respostas aninhadas (chamado por create/update); process_resposta_attributes_for_create(formulario_attrs): (formulario_attrs) processa respostas na criação (chamado por create); process_additional_respostas: (nenhum argumento) adiciona respostas extras (chamado por update); update_existing_resposta(resposta_attr): (resposta_attr) atualiza resposta existente (chamado por update); formulario_params: (nenhum argumento) normaliza parâmetros do formulário (chamado por create/update); normalize_respostas_attributes(permitted): (permitted) normaliza respostas_attributes para nested (chamado por formulario_params). |
| app/controllers/templates_controller.rb | 20.9 | Refatoração para padronizar exportação/edição de templates, normalizar parâmetros e facilitar manutenção. Métodos criados: set_template: (nenhum argumento) busca template (chamado por create/update/destroy); template_params: (nenhum argumento) normaliza parâmetros (chamado por create/update); template_not_found: (nenhum argumento) resposta para template não encontrado (chamado por show/update/destroy); process_questoes_attributes(template, questoes_attrs): (template, questoes_attrs) processa questões do template (chamado por create/update); process_legacy_questoes(template, questoes): (template, questoes) processa questões legadas (chamado por importação); create_questao_with_alternativas(template, questao_attrs): (template, questao_attrs) cria questão com alternativas (chamado por create/update). |
| app/services/json_processor_service.rb | 105 | Refatoração para centralizar processamento de dados JSON, separar responsabilidades e facilitar testes. Métodos criados: import_all_data: (nenhum argumento) importa todos os dados (chamado por importação); process_classes(data): (data) processa dados de turmas (chamado por import_all_data); create_or_update_user(aluno_data, role): (aluno_data, role) cria ou atualiza usuário (chamado por process_discentes); associate_user_to_turma(aluno, turma): (aluno, turma) associa usuário à turma (chamado por process_classes/process_discentes); process_discentes(data): (data) processa dados de discentes (chamado por import_all_data). |


## Cobertura dos testes (RSpec)
É necessário estar com o container do Docker funcionando para conseguir executar a análise de cobertura de testes.

Em seguida, a gema _"SimpleCov"_ foi instalada e a análise do código foi feita. Após rodar os comandos _"docker exec -it camaar_rails bash"_ e _"bundle exec rubycritic app"_ foi possível verificar a porcentagem de cobertura dos testes unitários com o RSpec, e assim, foram implementados mais testes para os **controllers/models** que possuiam cobertura menor que 90%. Um novo diretório chamado "coverage" será criado dentro de CAMAAR_backend, com um arquivo HTML contendo a análise de cobertura de testes do nosso código (apenas cobertura de models/controllers são relevantes). 


## Happy Path e Sad Path nas features do Cucumber/Rspec

Os testes unitários acima, que foram criados para aumentar a taxa de cobertura, foram criados usando Happy Path e Sad Path, além disso, como mencionado nas instruções, nas features do Cucumber foram adicionadas Happy Path e Sad Path sem alteração nas features.


## Documentação do código com RDoc

Por fim, após a adição de comentários em todos os métodos do programa da forma indicada na documentação da gema, a gema _"RDoc"_ foi instalada e usada para documentação do código, e então para cada método foi feito os seguintes passos:
a. Uma breve descrição do que faz o método
b. O método recebe argumentos? Se sim, quais/o que?
c. O método retorna algum valor? Possui mais de uma possibilidade de
retorno?
d. O método possui algum efeito colateral? (Redireciona para alguma página?
Faz alterações no
banco de dados?)
Após isso, os comandos _"docker exec -it camaar_rails bash"_ e "_rdoc -all app/controllers app/services app/models -o doc/html --title "CAMAAR Backend Documentation""_ são usados para gerar a documentação. Com ele, um novo diretório chamado 'doc' será criado, contendo os arquivos HTML com a documentação do código (a página 'index.html' centraliza todas as classes/controllers/models do projeto).

## Implementação de Features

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
