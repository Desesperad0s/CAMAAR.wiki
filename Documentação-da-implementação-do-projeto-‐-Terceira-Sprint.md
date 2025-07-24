Segue a documentação da implementação das issues restantes do projeto, refatorações e testes de cobertura:

## ABC Score 

Para testagem do ABC Score foi instalada a gema "RubyCritic" e, após isso, os comandos _"docker exec -it camaar_rails bash"_ e _"bundle exec rubycritic"_ são executados para verificar se algum método tiver resultado maior ou igual a 20. Após essa verificação a maioria dos métodos que cumpriam esse pré-requisito foram refatorados.
### ABC Score antes da refatoração

| Arquivo                  | ABC Score |
|--------------------------|-----------|
| email_service            | 39.1      |
| json_processor_service   | 105       |
| data_import_controller   | 61.8      |
| passwords_controller     | 24.6      |
| templates_controller     | 20.9      |


## Cobertura dos testes (RSpec)

Em seguida a gema "SimpleCov"
