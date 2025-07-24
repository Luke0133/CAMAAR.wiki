Universidade de Brasília - Instituto de Ciências Exatas - Departamento de Ciência da Computação

CIC0105 – Engenharia de Software - Turma 02 - 2025/1

Professora: Genaína Nunes Rodrigues

# Wiki da Aplicação CAMAAR
_Atualizada para Sprint 3_

_Documentação presente [aqui](https://github.com/Luke0133/CAMAAR/tree/Sprint3/doc)_

## Integrantes do grupo
Daniel Lincoln Lopes de Souza - 202042829

Elis Rodrigues Borges - 231018875

Isabela Souza Sisnando De Araujo - 231018884

José Edson Martins Bezerra da Silva - 231003380

Luca Heringer Megiorin - 231003390

## Descrição do projeto
O CAMAAR é um sistema de avaliação de atividades acadêmicas desenvolvido para alunos e professores da UnB. Os usuários podem responder formulários avaliando as atividades das quais participaram; os administradores do sistema podem gerenciar os formulários criados e suas respostas, bem como criar ou atualizar a base de dados do sistema com dados importados do SIGAA.

## Instruções de execução
Para acessar o CAMAAR, é necessário ter Ruby (versão 3.4.4) e Rails (versão 8.0.2) instalados no seu computador. O sistema não é compatível com Windows nativamente, então caso esteja utilizando um computador com Windows, é recomendado o uso do WSL (Windows Subsystem for Linux) para rodar a aplicação em um ambiente Linux. Tendo essas condições satisfeitas, clone o repositório e, no diretório raiz do projeto, execute os seguintes comandos:

1. ```bundle install```, para instalar as dependências do projeto
1. ```rails db:create```, para criar o banco de dados
1. ```rails db:migrate```, para configurar o banco de dados

### Para executar os testes
1. ```rspec``` ou ```bundle execute rspec```, para rodar os testes localizados na pasta **spec**
1. ```cucumber``` ou ```bundle execute cucumber```, para rodar os testes localizados na pasta **features** 

Também é possível executar ```cucumber features/nome_do_arquivo.feature``` ou ```rspec spec/features/nome_do_arquivo.rb``` para rodar um arquivo de teste específico.

**OBS.:** Como há testes que dependem da interação com javascript, é necessário ter instalado algum navegador no sistema que está executando os testes cucumber (windows, linux ou wsl, sendo que para a wsl é recomendado instalar google chrome, para evitar problemas de instalação). Além disso, é possível que esses testes demorem. No caso de haver erro nos testes de javascript, reinicie os testes ou altere o timeout no arquivo ```env.rb```.
 
### Para inicializar a aplicação
Execute o comando ```rails server``` e acesse o link fornecido ao final da mensagem de resposta. Para interromper a conexão com o servidor, digite Ctrl-C no terminal.

### Para popular o banco de dados com os dados de exemplo
1. Execute ```rails db:seed```, para ser criado um usuário inicial com propriedades de administrador
1. Inicie a aplicação e utilize o e-mail "admin@teste.com" com a senha "1234" para fazer login e acessar a aba de Gerenciamento
1. Clique no botão "Importar dados" para fazer a importação do arquivo ```class_members_edit.json``` da pasta ```spec/fixtures``` (isso adicionará 3 turmas com 10 alunos cada)
1. Utilize os botões da tela de Gerenciamento para criar exemplos de template e formulário para as turmas

**OBS.:** Caso desejado, há como descomentar partes do arquivo ```seeds.rb``` para popular com template e formulário inválidos (checar casos de dados inválidos) ou usar usuários sem a necessidade de importa dados. 

**OBS2.:** Por decisão de projeto e para facilitar a verificação da feature bônus de visualizar respostas por matéria, decidiu-se que todo professor (cargo = 2) também tem cargo de admin (cargo = 1). Dessa forma, todo professor pode receber formulários (o que é necessário para a feature bônus de formulários separados para docentes e discentes) e quanto a ver respostas.

### Para acessar o CAMAAR como um aluno ou professor
1. Após realizar a importação de dados por meio da tela de Gerenciamento, utilize o ícone superior direito para sair da conta
1. Vá para a pasta ```log```, onde haverá o arquivo ```emails_enviados.log```, com os emails dos alunos e professores adicionados e os tokens e URLs usados para realizar a definição de senha deles (os quais seriam enviados por e-mail)
1. Faça o logout da conta atual
1. Acesse alguma das URLs para ir à página de definição de senha
1. Após definir uma senha para a conta de aluno ou professor, o site será redirecionado para a tela devida (gerenciamento ou avaliações, dependendo do cargo)

**OBS.:** Para a feature bônus de redefinir senha, o mesmo fluxo deve ser seguido (logout -> acessar url mais recente presente no log, do email desejado -> definir senha) 
