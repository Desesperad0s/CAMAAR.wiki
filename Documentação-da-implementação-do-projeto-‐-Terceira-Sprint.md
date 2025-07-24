Segue a documentação da implementação das issues restantes do projeto, refatorações e testes de cobertura:

## ABC Score 

Para testagem do ABC Score foi instalada a gema _"RubyCritic"_ e, após isso, os comandos _"docker exec -it camaar_rails bash"_ e _"bundle exec rubycritic"_ são executados para verificar se algum método tiver resultado maior ou igual a 20. Após essa verificação a maioria dos métodos que cumpriam esse pré-requisito foram refatorados.
### ABC Score antes da refatoração

| Arquivo                  | ABC Score |
|--------------------------|-----------|
| email_service            | 39.1      |
| json_processor_service   | 105       |
| data_import_controller   | 61.8      |
| passwords_controller     | 24.6      |
| templates_controller     | 20.9      |


## Cobertura dos testes (RSpec)

Em seguida, a gema _"SimpleCov"_ foi instalada e a análise do código foi feita. De acordo com a documentação da gema. Após rodar o comando _"bundle exec rspec"_ foi possível verificar a porcentagem de cobertura dos testes unitários com o RSpec, e assim, foram implementados mais testes para os **controllers/models** que possuiam cobertura menor que 90%.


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