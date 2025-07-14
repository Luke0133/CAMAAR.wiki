# Desenvolvimento e testes

Esta etapa do projeto foi realizada utilizando-se das práticas de BDD (Behavior-Driven Design) e TDD (Test-Driven Development) para garantir que todas as funcionalidades sigam suas especificações corretamente e possam ser verificadas de maneira rápida e prática mesmo ao serem implementadas em conjunto a outras.

Tais práticas foram realizadas, respectivamente, pelo uso das ferramentas "Cucumber" e "Capybara" para descrever e verificar o comportamento do programa por meio de suas especificações, armazenadas na pasta "features"; e da ferramenta "RSpec" para testar o funcionamento interno da aplicação, com seus arquivos de teste e de exemplo salvos na pasta "spec", garantindo, assim, que o programa funcione de maneira esperada e correta.

Cada funcionalidade foi implementada separadamente em uma branch própria (seguindo a convenção de nome "feature/nome-da-feature"), e, uma vez concluídas, todas foram integradas na branch "sprint2". **Todos os testes implementados para cada feature passam em suas respectivas branches de origem**, mas nem todos passam na branch da sprint devido a conflitos.

# Funcionalidades

A 2ª Sprint do projeto ocorreu de 29 de Junho a 13 de Julho, e teve como foco a implementação das 13 features obrigatórias do projeto.
Suas especificações e os integrantes responsáveis por elas foram definidas de acordo com o seguinte:

## Importar dados do SIGAA; Atualizar base de dados com os dados do SIGAA
Desenvolvido por: José Edson

Ambas funcionalidades foram implementadas por meio do botão "Importar dados" na tela de Gerenciamento do usuário administrador (url "/admin/gerenciamento").
Esse botão aceita arquivos ".json" em um formato válido para realizar a definição ou atualização das informações de turmas, seus discentes e seus docentes no banco de dados do sistema.

Formato de ".json" válido para importação de dados do SIGAA:
```
[
  {
    "code": "",
    "classCode": "",
    "name": "",
    "time": "",
    "semester": "",
    "dicente": [
      {
        "nome": "",
        "curso": "",
        "matricula": "",
        "usuario": "",
        "formacao": "",
        "ocupacao": "",
        "email": ""
      }
    ],
    "docente": {
      "nome": "",
      "departamento": "",
      "formacao": "",
      "usuario": "",
      "email": "",
      "ocupacao": ""
    }
  }
]
```

## Cadastrar usuários do sistema
Desenvolvido por: Elis Rodrigues e José Edson

Complementando as funcionalidades do botão de "Importar dados" da aba de gerenciamento, foi definido que quando alunos novos são adicionados ao banco de dados eles também recebem um e-mail de definição de senha, para que sejam cadastrados no sistema e possam acessá-lo. Sendo que esses e-mails não estão sendo verdadeiramente enviados, apenas sendo salvos como logs na pasta "CAMAAR/log/emails_enviados.logs".

## Sistema de login; Sistema de definição de senha
Desenvolvido por: Elis Rodrigues

Ambas as features foram desenvolvidas utilizando a gem Devise para autenticação. Os usuários já cadastrados no sistema recebem um e-mail solicitando a definição de senha com um link que contém um token único. Ao acessar o link, o token é validado para autorizar a definição da senha, que é então registrada no banco de dados. Todo usuário cadastrado que já definiu sua senha pode fazer login no sistema por meio do e-mail ou matrícula e da senha registrada.

## Criar template do formulário
Desenvolvido por: Daniel Lincoln

A criação de templates de formulários foi implementada por meio de um formulário dinâmico acessível na página "/templates". Nessa interface, o administrador pode adicionar perguntas do tipo "botões de opção" (com alternativas personalizáveis) ou "texto livre". Para que o template seja considerado válido, é necessário conter pelo menos uma pergunta preenchida. O sistema inclui validações que impedem o salvamento de modelos incompletos e fornece mensagens claras de feedback para orientar o usuário durante o preenchimento.

## Edição e deleção de templates
Desenvolvido por: Daniel Lincoln

A edição e deleção de templates também são realizadas pela mesma interface. Durante a edição, o sistema remove todas as perguntas anteriores do template e recria as novas com base nas alterações feitas, garantindo consistência nos dados. O formulário de edição é carregado com os dados atuais do template, facilitando o processo de modificação. Já a exclusão remove permanentemente o template e suas perguntas do banco de dados, sendo acompanhada por mensagens de confirmação e sucesso, assegurando uma experiência segura e transparente para o administrador.

## Visualização dos templates criados; Criar formulário de avaliação
Desenvolvido por: Isabela Souza

Sendo a criação de formulários dependente da visualização dos templates, foi inicialmente criada a view da página de templates criados, como também todos os requisitos para acessá-la a partir do botão "Enviar Formulários" da página de gerenciamento. Nesta página de envio de formulários, é possível visualizar os templates já criados e escolher um para ser ligado a uma turma existente no sistema, de forma a criar um formulário que poderá ser respondido pelos alunos daquela turma.

## Visualização de formulários para responder; Responder formulário
Desenvolvido por: Luca Heringer

Como a feature de responder um formulário depende da visualização deles, primeiramente foi desenvolvida a tela de "Avaliações" do CAMAAR, disponível para todo usuário logado e que apresenta para todos os alunos os formulários abertos para as turmas em que eles estão participando. Dessa forma, é utilizado o banco de dados do sistema para definir quais formulários estarão disponíveis para cada aluno e quais serão as perguntas, para então permitir que eles sejam respondidos, com as respostas enviadas sendo salvas anonimamente e os formulários já respondidos não aparecendo novamente para visualização.
- Testes do rspec funcionando para essa feature na branch da sprint2 (arquivo avaliacoes_controller_spec.rb)
- Testes BDD não implementados

## Gerar relatório do administrador; Visualização de resultados dos formulários
Desenvolvido por: Daniel Lincoln 

A funcionalidade de visualização e geração de relatórios foi implementada na página "/admin/resultados", onde são listados todos os formulários válidos. O administrador pode verificar quais já foram respondidos e realizar o download dos dados em formato CSV. O arquivo é gerado automaticamente com as respostas organizadas e nomeado de forma padronizada. Caso o formulário não possua respostas, uma mensagem de alerta é exibida e o download é bloqueado. Também há um aviso caso existam formulários inválidos no sistema. Essa funcionalidade facilita a análise e o armazenamento externo dos resultados.