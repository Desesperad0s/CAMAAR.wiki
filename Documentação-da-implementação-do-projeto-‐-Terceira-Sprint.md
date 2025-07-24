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
* Envio de e-mail de confirmação de cadastro.
* Associação do usuário a permissões e perfis do sistema.
### Criar Template de Formulário
* Interface para criação de templates de formulários dinâmicos.
* Suporte a campos customizáveis e questões aninhadas.
* Salvamento e edição de templates existentes.
* Visualização prévia do template antes de salvar.

# Relatório Geral de Refatoração

Este documento resume todas as principais refatorações realizadas no projeto CAMAAR até julho de 2025, incluindo controllers, services, testes e documentação. Cada seção detalha as mudanças, motivações e impactos para facilitar o acompanhamento e futuras manutenções.

## Principais Refatorações

- *EmailService (app/services/email_service.rb):*
  - Extração de helpers para envio e simulação de emails.
  - Redução de complexidade dos métodos principais.
  - Centralização do tratamento de erros e logs.
  - Comentários RDoc detalhados para todos os métodos.

- *DataImportController (app/controllers/data_import_controller.rb):*
  - Extração de métodos privados para validação, leitura e parsing de arquivos JSON.
  - Helpers para enviAo de emails e montagem de respostas JSON.
  - Redução de complexidade do método principal.
  - Documentação clara para cada helper.

- *FormulariosController (app/controllers/formularios_controller.rb):*
  - Extração de helpers para cabeçalho/linha de planilha e renderização DRY de JSON.
  - Centralização e simplificação do tratamento de respostas aninhadas (respostas_attributes).
  - Remoção de métodos redundantes e normalização dos parâmetros.
  - Redução de complexidade e melhor manutenção.
  - Comentários RDoc em todos os métodos relevantes.

- *JsonProcessorService Spec (spec/services/json_processor_service_spec.rb):*
  - Extração de helpers para configuração de stubs e cenários de teste.
  - Redução de duplicação e complexidade dos testes.
  - Documentação dos helpers e cenários.

- *Padronização de Documentação:*
  - Todos os métodos refatorados documentados com RDoc.
  - Facilita manutenção, onboarding e extensão do projeto.

## Impacto Geral

- Código mais limpo, modular e fácil de manter.
- Redução significativa da complexidade (RubyCritic score próximo de zero nos principais controllers/services).
- Testes mais claros e fáceis de expandir.
- Documentação padronizada para todos os métodos e helpers.

---

# Relatório de Refatoração: EmailService & FormulariosController

## EmailService (app/services/email_service.rb)

### Resumo das Alterações

- *Extração de Helpers:*
  - Criado process_first_access_email(user) para lidar com geração de token, criação de email, entrega e construção do resultado para emails de primeiro acesso.
  - Criado deliver_email(email, user, type) para centralizar a lógica de entrega de email e mensagem de status para emails de primeiro acesso e redefinição de senha.
- *Redução de Complexidade:*
  - Métodos principais (send_first_access_emails, send_password_reset_email) agora delegam para helpers, reduzindo a complexidade do RubyCritic para abaixo de 20 por método.
- *Documentação:*
  - Comentários RDoc adicionados e aprimorados para todos os métodos, especificando argumentos, retornos e efeitos colaterais.
- *Tratamento de Erros:*
  - Centralização do log de erros e construção de resultados para falhas de entrega.

- *Princípio DRY:*
  - Remoção de código repetido para geração de token, construção de email e logs.

- *Lógica de Simulação:*
  - Métodos de simulação (simulate_email_sending, simulate_password_reset_email) permanecem, agora claramente separados e documentados.

### Exemplo de Estrutura Refatorada

ruby
def send_first_access_emails(users)
  results = []
  unless email_delivery_available?
    Rails.logger.warn("Email não configurado. Simulando envio de emails...")
    return simulate_email_sending(users)
  end
  users.each do |user|
    next unless user.needs_password_reset?
    results << process_first_access_email(user)
  end
  results.compact
end

def process_first_access_email(user)
  # ...lógica auxiliar para token, email, entrega e resultado...
end

def deliver_email(email, user, type)
  # ...lógica auxiliar para entrega e mensagem de status...
end


---

## FormulariosController (app/controllers/formularios_controller.rb)

### Resumo das Alterações

- *Extração de Helpers:*
  - Lógica de cabeçalho e linha da planilha movida para métodos auxiliares.
- *Renderização DRY do as_json:*
  - Renderização centralizada e simplificada de JSON para formulários e relatórios.
- *Documentação:*
  - Comentários RDoc adicionados aos novos métodos auxiliares e atualizados nos existentes.
- *Redução de Complexidade:*
  - Ações do controller agora delegam para helpers, resultando em score 0.0 no RubyCritic após refatoração.

### Exemplo de Estrutura Refatorada

ruby
def build_worksheet_header
  # ...lógica auxiliar para cabeçalho da planilha...
end

def build_worksheet_row(form)
  # ...lógica auxiliar para linha da planilha...
end

def index
  # ...usa helpers para renderização...
end


---

## Refatoração Avançada do FormulariosController (Jul/2025)
*Responsável:* Pedro Neris  
*Data:* 24/07/2025

Refatoração adicional do FormulariosController para simplificar e centralizar o tratamento de respostas aninhadas (respostas_attributes) durante a criação e atualização de formulários. As principais mudanças incluem:
- Remoção dos métodos redundantes process_resposta_attributes_for_create, process_additional_respostas e normalize_respostas_attributes.
- Centralização da conversão de respostas para respostas_attributes diretamente na action create, garantindo que o formato esteja sempre correto para o Rails.
- Normalização de respostas_attributes para array no método formulario_params, evitando problemas de formato e facilitando o uso de nested attributes.
- Redução da complexidade do controller, tornando o código mais limpo, previsível e fácil de manter.

Essa refatoração garante que a manipulação de respostas associadas aos formulários seja feita de forma consistente e Rails-like, melhorando a qualidade do código e facilitando futuras manutenções.

## Impacto

- *Qualidade do Código:*
  - Ambos os arquivos agora têm complexidade de método significativamente reduzida e melhor manutenibilidade.
- *Documentação:*
  - Todos os métodos novos e refatorados estão documentados com comentários RDoc.
- *Testabilidade:*
  - Extração de helpers facilita testes unitários mais focados.

---

Este relatório resume os principais passos de refatoração e seu impacto. Para diffs completos ou mais detalhes, solicite-os.


## JsonProcessorService Spec (spec/services/json_processor_service_spec.rb)

### Resumo das Alterações

- *Extração de Helpers:*
  - Lógica repetida de configuração de stubs para existência/leitura de arquivos e respostas do service movida para métodos auxiliares:
    - stub_json_files_exist
    - stub_json_files_missing
    - stub_successful_processing
    - stub_processing_error
- *Redução de Complexidade:*
  - Cada contexto de teste agora usa apenas os stubs relevantes, reduzindo duplicação e melhorando clareza.
- *Documentação:*
  - Comentários adicionados ao final do arquivo para explicar a refatoração e o propósito de cada helper.

### Exemplo de Estrutura Refatorada

ruby
# Métodos auxiliares para DRY na configuração repetida
def stub_json_files_exist
  allow(File).to receive(:exist?).and_return(true)
  allow(File).to receive(:read).and_return('[]')
end

def stub_json_files_missing
  allow(File).to receive(:exist?).and_return(false)
end

def stub_successful_processing
  allow(JsonProcessorService).to receive(:process_classes).and_return(true)
  allow(JsonProcessorService).to receive(:process_discentes).and_return(true)
  allow(User).to receive(:count).and_return(10)
  allow(Disciplina).to receive(:count).and_return(5)
end

def stub_processing_error
  allow(JsonProcessorService).to receive(:process_classes).and_raise(StandardError.new('Erro de teste'))
end


### Impacto
- Complexidade dos testes reduzida e melhor manutenibilidade.
- Mais fácil adicionar novos cenários de teste com mínima duplicação.
- Documentação clara para futuros colaboradores.

---

## Padronização de Documentação

Todos os métodos refatorados nos arquivos mencionados foram documentados utilizando o padrão RDoc, incluindo argumentos, retorno e efeitos colaterais. Isso garante clareza, facilita manutenção e contribui para a padronização do projeto.

## EmailService (app/services/email_service.rb)

### Summary of Changes

- *Helper Extraction:*
  - Created process_first_access_email(user) to handle token generation, email creation, delivery, and result construction for first access emails.
  - Created deliver_email(email, user, type) to centralize email delivery and status message logic for both first access and password reset emails.
- *Complexity Reduction:*
  - Main methods (send_first_access_emails, send_password_reset_email) now delegate to helpers, reducing RubyCritic complexity below 20 per method.
- *Documentation:*
  - Added and improved RDoc comments for all methods, specifying arguments, return values, and side effects.
- *Error Handling:*
  - Centralized error logging and result construction for failed deliveries.


- *DRY Principle:*

  - Removed repeated code for token generation, email construction, and logging.

  - Simulation methods (simulate_email_sending, simulate_password_reset_email) remain, now clearly separated and documented.

### Example Refactored Structure

ruby
  results = []
    Rails.logger.warn("Email não configurado. Simulando envio de emails...")
    return simulate_email_sending(users)
  end
  users.each do |user|
    next unless user.needs_password_reset?
    results << process_first_access_email(user)
  end
  results.compact
end

def process_first_access_email(user)
  # ...helper logic for token, email, delivery, and result...
end

def deliver_email(email, user, type)
  # ...helper logic for delivery and status message...
end


---

## FormulariosController (app/controllers/formularios_controller.rb)

### Summary of Changes

- *Helper Extraction:*
  - Moved worksheet header and row building logic into helper methods.
- *DRY as_json Rendering:*
  - Centralized and simplified JSON rendering for forms and reports.
- *Complexity Reduction:*
  - Controller actions now delegate to helpers, resulting in a RubyCritic score of 0.0 after refactor.

### Example Refactored Structure

ruby
def build_worksheet_header
  # ...helper logic for worksheet header...
end

def build_worksheet_row(form)
  # ...helper logic for worksheet row...
end

def index
  # ...uses helpers for rendering...
end


---
