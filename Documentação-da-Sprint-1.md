# CAMAAR
Sistema para avaliação de atividades acadêmicas remotas do CIC

A branch utilizada para esta sprint se chama Sprint1.
<h2>💻 Autores</h2>

<table>
  <tr>
    <td align="center"><a href="https://github.com/lucasdbr05" target="_blank"><img style="border-radius: 50%;" src="https://github.com/lucasdbr05.png" width="100px;" alt="Lucas Lima"/><br /><sub><b>Lucas Lima - 231003406</b></sub></a><br /></td>
    <td align="center"><a href="https://github.com/EmersonJr" target="_blank"><img style="border-radius: 50%;" src="https://github.com/EmersonJr.png" width="100px;" alt="Emerson Junior"/><br /><sub><b>Emerson Junior - 231003531</b></sub></a><br /></td>
    <td align="center"><a href="https://github.com/hsaless" target="_blank"><img style="border-radius: 50%;" src="https://github.com/hsaless.png" width="100px;" alt="Henrique Sales"/><br /><sub><b>Henrique Sales - 231034841</b></sub></a><br /></td>
    <td align="center"><a href="https://github.com/pedro-neris" target="_blank"><img style="border-radius: 50%;" src="https://github.com/pedro-neris.png" width="100px;" alt="Pedro Neris"/><br /><sub><b>Pedro Neris - 231018964</b></sub></a><br /></td>
    <td align="center"><a href="https://github.com/suzanassm" target="_blank"><img style="border-radius: 50%;" src="https://github.com/suzanassm.png" width="100px;" alt="Suzana Miranda"/><br /><sub><b>Suzana Miranda - 231037020</b></sub></a><br /></td>
</table>

<h2>👥 Funções no Projeto</h2>
<table>
    <tr>
        <th>Função</th>
        <th>Membro</th>
    </tr>
    <tr>
        <td>Scrum Master</td>
        <td>Lucas Lima - 231003406</td>
    </tr>
    <tr>
        <td>Product Owner</td>
        <td>Pedro Neris - 231018964</td>
    </tr>
</table>
<h2>🧭 Behavior Driven Design</h2>
<p>O projeto utiliza a abordagem de Behavior Driven Design (BDD) para descrever e organizar os comportamentos esperados do sistema. Para facilitar a visualização e o acompanhamento das features, utilizamos um quadro no Miro:</p>

<p><a href="https://miro.com/app/board/uXjVIo1uymc=/?share_link_id=280323628784" target="_blank">Quadro BDD no Miro</a> (https://miro.com/app/board/uXjVIo1uymc=/?share_link_id=280323628784)</p>

<ul>
  <li><strong>Amarelo</strong>: Feature (funcionalidade principal a ser implementada) - ao final da feature está o nome do responsável por fazer o BDD dela e com uma estimativa de pontos dados para a dificuldade da tarefa (definido em conjunto). As features são definidas pelas issues abertas do  repósitório <b>EngSWCiC/CAMAAR</b>, que podem ser encontradas também na pasta de <b>features</b> desse projeto, com cenários que seguem as regras de negócio definidas e presentes nas histórias de usuário</li>
  <li><strong>Verde</strong>: Happy Path (fluxo principal de sucesso da feature)</li>
  <li><strong>Vermelho</strong>: Sad Path (fluxos alternativos ou de erro)</li>
  <li><strong>Azul</strong>: Spikes e dúvidas (pesquisas técnicas ou pontos que precisam de esclarecimento)</li>
</ul>

No código, os Happy e Sad Paths foram descritos nos arquivos dentro do diretório 'feature' de 'CAMAAR_backend'. De acordo com a votação do grupo, foram definidos os pontos atribuídos a cada história, de acordo com sua complexidade percebida.

As seguintes funcionalidades serão desenvolvidas, com cada uma sendo uma issue do repositório original, onde cada issue também define as regras de negócio da funcionalidade (o membro responsável por desenvolver o BDD de cada funcionalidade está no arquivo Miro criado, juntamente com os cenários que ele criou).
<h2> Features e pontos atribuídas para cada uma </h2>
  <li> Admin criar template para formulários ([Issue 102](https://github.com/EngSwCIC/CAMAAR/issues/102)) - pontos: 3 - Responsável por criar BDD: Pedro </li>
  <li> Usuário (participante de uma turma) responder questionário da turma ([Issue 99](https://github.com/EngSwCIC/CAMAAR/issues/99)) - pontos: 2 - Responsável por criar BDD: Lucas </li>
  <li> Admin criar formulário a partir de um template para as turmas que escolher ([Issue 103](https://github.com/EngSwCIC/CAMAAR/issues/103)) - pontos: 3 - Responsável por criar BDD: Pedro </li>
  <li> Admin criar formulário a partir de um template para alunos ou professores (bônus) ([Issue 113](https://github.com/EngSwCIC/CAMAAR/issues/113)) - pontos: 2 - Responsável por criar BDD: Suzana </li>
  <li> Admin exportar resultados de formulário como um arquivo csv ([Issue 101](https://github.com/EngSwCIC/CAMAAR/issues/101))- pontos: 5 - Responsável por criar BDD: Lucas </li>
  <li> Admin editar e deletar templates criados ([Issue 112](https://github.com/EngSwCIC/CAMAAR/issues/112)) - pontos: 5  - Responsável por criar BDD: Emerson </li>
  <li> Admin importar dados do SIGAA ([Issue 98](https://github.com/EngSwCIC/CAMAAR/issues/98)) - pontos: 2 - Responsável por criar BDD: Emerson </li>
  <li> Usuário fazer login no sistema ([Issue 104](https://github.com/EngSwCIC/CAMAAR/issues/104)) - pontos: 2 - Responsável por criar BDD: Pedro </li>
  <li> Admin gerenciar turmas do departamento que pertence (bônus) ([Issue 106](https://github.com/EngSwCIC/CAMAAR/issues/106)) - pontos: 1 - Responsável por criar BDD: Suzana </li>
  <li> Usuário definir senha no primeiro acesso via e-mail de cadastro ([Issue 105](https://github.com/EngSwCIC/CAMAAR/issues/105))- pontos: 3 - Responsável por criar BDD: Lucas </li>
  <li> Usuário redefinir senha a partir do e-mail (bônus) ([Issue 107](https://github.com/EngSwCIC/CAMAAR/issues/107)) - pontos: 3 - Responsável por criar BDD: Lucas </li>
  <li> Administrador cadastrar participantes de turmas do SIGAA ([Issue 100](https://github.com/EngSwCIC/CAMAAR/issues/100)) - pontos: 3 - Responsável por criar BDD: Emerson </li>
  <li> Administrador gerenciar templates criados ([Issue 111](https://github.com/EngSwCIC/CAMAAR/issues/111)) - pontos: 2 - Responsável por criar BDD: Suzana </li>
  <li> Admin atualizar base de dados já existente com os dados atuais do SIGAA ([Issue 108](https://github.com/EngSwCIC/CAMAAR/issues/108))- pontos: 2 - Responsável por criar BDD: Henrique</li>
  <li> Usuário (participante de uma turma) deve ver os formulários não respondidos das turmas que está matriculado ([Issue 109](https://github.com/EngSwCIC/CAMAAR/issues/109))- pontos: 2 - Responsável por criar BDD: Henrique </li>
  <li> Admin ver os formulários criados e gerar relatório das respostas ([Issue 110](https://github.com/EngSwCIC/CAMAAR/issues/110)) - pontos: 5 - Responsável por criar BDD: Pedro</li>
</ul>


## Convenções:
### Mensagem de Commit
Deve ter seguinte formato {prefixo}+':'+{mensagem com verbo conjugado na 3º pessoa do presente do indicativo}. Ex.: `feat:adiciona implementação da função signIn`

- **feat:** Adiciona uma nova feature
- **fix:** Conserta bugs
- **refactor:** Refatora código sem mudar funcionalidade
- **test:** Adiciona ou altera testes
- **docs:** Adiciona ou altera documentação

### Nomes de Branches
Deve ter o seguinte formato: {prefixo} + '/' + {nome da branch em kebab case}. Os prefixos são os mesmo das mensagens de commit. Por exemplo:
`docs/corrige-documentacao-das-noticias`

