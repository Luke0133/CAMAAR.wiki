# Sprint 2
A 2ª Sprint do projeto ocorreu de 29 de Junho a 13 de Julho, e teve como foco a implementação das 13 features obrigatórias do projeto.
Suas especificações e os integrantes responsáveis por elas foram definidas de acordo com o seguinte:

#### Importar dados do SIGAA; Atualizar base de dados com os dados do SIGAA
Desenvolvido por: José Edson

Ambas funcionalidades foram implementadas por meio do botão "Importar dados" na tela de Gerenciamento do usuário administrador (url "/admin/gerenciamento").
Esse botão aceita arquivos ".json" em um formato válido para realizar a definição ou atualização das informações de turmas, seus discentes e seus docentes no banco de dados do sistema.

Formato de ".json" válido para importação de dados do SIGAA:
`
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
`

#### Cadastrar usuários do sistema
Desenvolvido por: Elis Rodrigues e José Edson

Complementando as funcionalidades do botão de "Importar dados" da aba de gerenciamento, foi definido que quando alunos novos são adicionados ao banco de dados eles também recebem um e-mail de definição de senha, para que sejam cadastrados no sistema e possam acessá-lo.

#### Responder formulário

#### Gerar relatório do administrador

#### Criar template do formulário

#### Criar formulário de avaliação

#### Sistema de login

#### Sistema de definição de senha 

#### Visualização de formulários para responder

#### Visualização de resultados dos formulários

#### Visualização dos templates criados

#### Edição e deleção de templates