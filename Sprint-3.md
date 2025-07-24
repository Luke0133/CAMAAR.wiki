Esta etapa do projeto teve como foco principal a refatoração e documentação do código. Como nem todos os testes estavam completos ou funcionais, a primeira parte dessa sprint consistiu em tornar os testes funcionais. Quando todos os testes estavam funcionais, iniciou-se a refatoração, checando a complexidade por método com o teste ABC e, posteriormente, checando a cobertura dos testes. Vale lembrar que a [página inicial da wiki](https://github.com/Luke0133/CAMAAR/wiki) contém instruções de uso. A documentação dos métodos está na pasta [```doc```](https://github.com/Luke0133/CAMAAR/tree/Sprint3/doc) (ou basta rodar o comando ```rdoc```).

# Refatoração de complexidade por método (ABC score)
Após tornar os testes funcionais, a equipe usou a gema rubycritic para testar a complexidade por método em cada arquivo da aplicação (pasta app, apenas arquivos criados e editados pelo grupo), refatorando aquelas que estavam com complexidade por método >= 20. As complexidades por método antes e depois da refatoração podem ser vistas a seguir (onde contém ---- significa que ainda não existia tal arquivo):

| Models                      | Antes | Depois | Após Feature Bônus |
|-----------------------------|-------|--------|--------------------|
| cargo.rb                    | N/A   | N/A    | N/A                |
| formulario_respondido.rb    | N/A   | N/A    | N/A                |
| formulario.rb               | 17    | 2.2    | 2.2                |
| ligacao_pergunta.rb         | N/A   | N/A    | N/A                |
| materia.rb                  | N/A   | N/A    | N/A                |
| opcao.rb                    | N/A   | N/A    | N/A                |
| participante.rb             | N/A   | N/A    | N/A                |
| pergunta.rb                 | N/A   | N/A    | N/A                |
| pessoa.rb                   | 5.9   | 4.5    | 4.5                |
| resposta.rb                 | N/A   | N/A    | N/A                |
| template.rb                 | N/A   | 10.2   | 10.2               |
| turma.rb                    | N/A   | N/A    | N/A                |

| Controllers                 | Antes | Depois | Após Feature Bônus |
|-----------------------------|-------|--------|--------------------|
| application_controller.rb   | 2.8   | 2.8    | 4.8                |
| avaliacoes_controller.rb    | 20.8  | 10.6   | 11.1               |
| formularios_controller.rb   | 23.5  | 5.7    | 7.6                |
| gerenciamento_controller.rb | 18.7  | 7.4    | 8.5                |
| home_controller.rb          | 25.2  | 18.3   | 18.3               |
| importador_sigaa.rb         | 26.3  | 10     | 10.7               |
| passwords_controller.rb     | 24.9  | 9.6    | 9.6                |
| resultados_controller.rb    | 7.7   | 7.6    | 7.3                |
| sessions_controller.rb      | 11    | 7      | 7                  |
| templates_controller.rb     | 49.3  | 8.1    | 8.4                |
| template_form.rb            | ----  | 8.7    | 8.7                |
| base_admin_controller.rb    | ----  | ----   | N/A                |


## Importar dados do SIGAA; Atualizar base de dados com os dados do SIGAA
Desenvolvido por: José Edson

Seguindo as implementações da sprint 2, ambas funcionalidades continuaram sendo executadas pelo botão de importar dados da área de gerenciamento do administrador, sendo que os testes RSpec e Cucumber relacionados a ele foram corrigidos para verificar corretamente suas interações com outras funcionalidades da aplicação, como o login do admin e envio de e-mail. 

Para a otimização do serviço ```importador_sigaa.rb```, principal arquivo de processamento dos dados importados, que tinha um ABC Score de **26.3** e possuía apenas a classe ```ImportadorSigaa```, com 4 métodos para a importação de cada objeto presente no JSON e o método ```processar``` para fazer a chamada dos outros, foi feita a separação dessa classe em outras 6: ```TurmaInfo```, uma classe auxiliar para facilitar o acesso aos dados de uma turma; ```ImportadorBase```, outra classe auxiliar, que serve de superclasse para os importadores de objeto, armazena seus dados e possui métodos usados em comum; ```ImportadorMateria```, ```ImportadorProfessor```, ```ImportadorTurma``` e ```ImportadorAlunos```, que possuem, cada uma, um método ```processar```, chamados por instâncias definidas na classe principal ```ImportadorSigaa```. Após essas mudanças, o ABC Score do arquivo passou a ser **10.1**, e como houve a definição de novos métodos, foi feito o arquivo ```importadores_spec.rb``` com os testes RSpec de cada método criado.

Outro arquivo relacionado às funcionalidades de importação é o ```gerenciamento_controller.rb```, que tinha um ABC Score de **18.7** e foi otimizado para um valor de **7.4**. Além de outros métodos relacionados à tela de gerenciamento, essa controller possui aqueles de importação do arquivo JSON, sendo responsável pela verificação inicial dele e por seu envio ao serviço importador.

## Cadastrar usuários do sistema
Desenvolvido por: Elis Rodrigues e José Edson

Essa funcionalidade se manteve de maneira similar à que foi implementada na sprint 2, ainda ocorrendo por meio de um e-mail de definição de senha enviado para novos alunos cadastrados na importação de dados na tela de gerenciamento, sendo que ela foi otimizada ao ser separada no método ```enviar_email_inicial``` da classe ```ImportadorBase``` no arquivo ```importador_sigaa.rb```. Estando presente em uma superclasse, essa função passou a ser chamada nas classes de importação de alunos e professores, fazendo parte das otimizações que diminuíram o ABC Score do arquivo de **26.3** a **10**.

## Sistema de login; Sistema de definição de senha
Desenvolvido por: Elis Rodrigues

As funcionalidades do login e da definição de senha foram mantidas de acordo com a descrição da Sprint 2. Foram feitas correções nos testes Cucumber e RSpec para integrá-los ao restante dos testes do projeto, e todos os testes agora estão funcionais. Quanto ao ABC Score: o método ```SessionsController#create``` possuia um score de **32.5**, mas após a criação dos métodos auxiliares ```successful_login``` e ```failed_login```, todos os métodos da SessionsController ficaram com o score abaixo de 20; já o método ```PasswordsController#update``` possuia um score de **40.7**, mas após a criação dos métodos auxiliares ```successful_password_update``` e ```failed_password_update```, todos os métodos da PasswordsController ficaram com o score abaixo de 20.

## Criar template do formulário
Desenvolvido por: Daniel Lincoln

A criação de templates, antes da refatoração, era realizada diretamente na controller ```TemplatesController```, com uma lógica extensa e acoplada. A validação do nome e das perguntas, assim como a verificação de opções em perguntas de múltipla escolha, eram feitas manualmente dentro do método ```create```, o que tornava o código mais difícil de manter e testar. Além disso, a lógica de criação das perguntas e opções estava embutida no próprio controller, sem separação de responsabilidades. Com a refatoração, a criação dos templates passou a ser responsabilidade da classe ```TemplateForm```, um form object que encapsula as validações e a lógica de persistência dos dados. Isso reduziu significativamente a complexidade da controller (```TemplatesController#create```), que passou de um ABC Score por método de **49.3** para **8.1**, além de facilitar a reutilização da lógica no método ```update```.

## Edição e deleção de templates
Desenvolvido por: Daniel Lincoln

A edição de templates também apresentava uma lógica bastante acoplada na controller, especialmente no método ```update```, que repetia boa parte da estrutura do método ```create```. Antes da refatoração, tanto a reconstrução das perguntas quanto a atualização do nome e das associações com ```LigacaoPergunta``` e ```Opcao``` estavam todas dentro do controller, tornando o método longo e propenso a erros. Com a introdução do ```TemplateForm```, essa lógica foi movida para uma camada intermediária, centralizando as regras de negócio e reduzindo a duplicação. O método ```destroy```, por sua vez, já possuía uma estrutura simples, mas foi ajustado para utilizar a mesma lógica de busca do método ```edit```, por meio de um ```before_action``` com a flag ```is_delete```. Além disso, um único método foi adicionado à model ```Template```, ficando responsável por remover a ```LigacaoPergunta``` caso ela não esteja mais associada a nenhum template ou formulário, garantindo a integridade e limpeza dos dados após a exclusão de um template; isso fez com que essa model chegasse à complexidade final de **10.2**. Ao final, a complexidade por método da controller foi reduzida de **49.3** para **8.1**, e a cobertura de testes RSpec atingiu **100%**, garantindo maior confiabilidade e manutenibilidade ao sistema.

## Visualização dos templates criados; Criar formulário de avaliação
Desenvolvido por: Isabela Souza

Essas features envolvem a parte do administrador do sistema, permitindo visualizar os templates válidos e criar formulários de avaliação com base neles. Após tornar os testes (RSpec e BDD) funcionais, foi feito o teste do ABC score, no qual a complexidade por método da controladora ```formularios_controller.rb```era 23.5. Para reduzir essa complexidade, foi criado o método auxiliar ```criar_formularios_para_materias(template)```, que permitiu separar responsabilidades do método ```create```, reduzindo sua complexidade para 5.7.

Em relação à controladora ```templates_controller.rb```, a complexidade média foi de 49.3, e após refatorações foi para 8.1.

Após isso, foi feita a refatoração quanto à cobertura dos testes, garantindo cobertura superior a 90%. Também foi realizada a documentação dos métodos com RDoc, conforme o padrão estabelecido pela equipe.


## Visualização de formulários para responder; Responder formulário; 
Desenvolvido por: Luca Heringer

Essas features envolvem a parte do usuário (seja aluno, seja professor), que pode ver formulários enviados para ele e respondê-los. Após tornar os testes (RSpec e BDD) funcionais, foi feito o teste do ABC score, no qual a complexidade por método da controladora ```avaliacoes_controller.rb``` era **20.8**. A fim de reduzir um pouco essa complexidade, foram retiradas algumas partes dos métodos originais ```index()``` e ```enviar_respostas()```, criando os métodos ```salvar_respostas(perguntas, respostas_params)```, ```buscar_formularios_validos(turmas_ids, respondidos_ids)``` e ```respostas_completas?(perguntas, respostas_params)```. Com as funcionalidades separadas, os métodos tiveram a sua complexidade reduzida para **10.6**.

Após isso, foi-se feita a [refatoração quanto à cobertura dos testes](https://github.com/Luke0133/CAMAAR/wiki/Sprint-3#refatora%C3%A7%C3%A3o-de-cobertura-dos-testes-rspec) que, no caso dessa feature, já continham a cobertura de 100% depois da refatoração ABC, então nenhum teste quanto a essa feature foi alterado.

## Visualização e Criação de formulários para docentes/discentes
Desenvolvido por: Luca Heringer

Esta feature extra tinha como o propósito conseguir separar formulários entre os alunos e os professores. Para isso, foi necessário modificar os arquivos relativos às features de criar formulários (```formularios_controller.rb```) e de visualizar e responder formulários (```avaliacoes_controller.rb```). Neste caso, apenas foi necessário alterar a view e controller da criação de formulários para conter 3 botões para selecionar se seria enviado para todos, apenas alunos ou apenas professores. A partir disso, a controladora dos formulários iria indicar na nova coluna dos formulários (```:destino```, o que implicou na alteração da estrutura de banco de dados e da factory de formulários) o valor 1 para alunos, 2 para professores ou 3 para todos. Quanto à parte do usuário de ver apenas aquilo referente ao seu cargo, alterou-se a função que pegava formulários válidos não respondidos para pegar apenas aqueles cujo destino era 3 (todos) ou o número do seu cargo (2, para professores, ou 1, para alunos). Foi-se criado um teste BDD para essa feature, testando apenas os casos comuns de criação de formulário (para aluno, professor ou todos, neste caso, já abrangido no BDD de criar formulários) e alguns testes rspec das controladoras foram adicionados para abranger tais casos.

Com tudo funcional, foi-se feita a checagem ABC da complexidade por métodos na controladora ```formularios_controller.rb``` aumentou para **7.6**, enquanto que a ```avaliacoes_controller.rb``` subiu para **11.1** (medidas feitas após a feature de redefinição de senha ser implementada), ambas sendo ainda pouco para haver necessidade de uma refatoração, então nada se foi feito.

## Gerar relatório do administrador; Visualização de resultados dos formulários
Desenvolvido por: Daniel Lincoln

Após a implementação correta das features de visualização de resultados e geração de relatórios, assegurada pela execução com sucesso dos testes implementados, foi constatado que a complexidade da controladora era de **7.7** por método, tornando assim a refatoração desnecessária. Um método para geração de arquivo csv, presente na model ```formulario.rb```, possuía complexidade de **17**, o que não tornava obrigatória sua refatoração; mas dividindo sua lógica em arquivos adicionais ```formulario_csv_exporter.rb``` e ```resposta_csv_presenter.rb```, a complexidade final por método foi reduzida para **2.2**, **6.5** e **2.6**, respectivamente. A implementação da feature extra de filtro de resultados para um professor que seja admin se deu por meio de um botão criado na view, fazendo uso de javascript, o que não acrescentou complexidade na controller ou em qualquer model.

A feature extra de gerenciar resultados por departamento foi levemente alterada, sendo que, no caso, o docente poderá filtrar por turma ministrada ao invés (mais útil para o professor).

## Filtro de resultados por professor quando um admin professor está logado
Desenvolvido por: Daniel Lincoln

A implementação da feature extra de filtro para professores administradores foi feita diretamente na view com JavaScript, aplicando a lógica de forma client-side. Como os dados já estavam carregados, isso permitiu filtragem instantânea e uma experiência de uso mais fluida. Por se tratar de uma funcionalidade visual, sem impacto em regras de negócio ou persistência, a lógica foi mantida no front-end, preservando a simplicidade da controller, evitando acoplamento desnecessário e respeitando os princípios de separação de responsabilidades da arquitetura MVC.



## Sistema de redefinição de senha
Desenvolvido por: Elis Rodrigues

A feature extra de redefinição de senha foi implementada durante essa sprint, bem como os testes Cucumber e RSpec relativos a ela, utilizando a configuração do Devise que já havia sido feita anteriormente para o sistema de definição de senha. Foi criado um botão "Redefinir Senha" no menu pop-up lateral do usuário. Ao clicar nesse botão, será enviado um e-mail para o usuário contendo um link personalizado com um token que pode ser utilizado para redefinir a senha. Como esse botão está presente em várias views, tanto do usuário quanto do administrador do sistema, foi preciso implementar os métodos necessários para essa funcionalidade em duas controllers diferentes: ```AvaliacoesController``` (para a view do usuário) e ```GerenciamentoController``` (para as views do admin). O código adicionado às duas é idêntico. Quanto ao ABC Score, o método ```enviar_email_redefinicao``` possuia um score de **20.8**, mas após a criação do método auxiliar ```gerar_url_redefinicao```, todos os métodos ficaram com o score abaixo de 20.

# Refatoração de cobertura dos testes RSpec
Com as features refatoradas, a equipe verificou a cobertura dos testes com a gema simplecov. Como já havia uma certa refatoração, muitos testes também já estavam com uma cobertura boa, como pode ser visto na tabela abaixo:

| Models                      | Antes    | Depois   | Após Feature Bônus |
|-----------------------------|----------|----------|--------------------|
| cargo.rb                    | 100.00 % | 100.00 % | 100.00 %           |
| formulario.rb               | 100.00 % | 100.00 % | 100.00 %           |
| formulario_respondido.rb    | 100.00 % | 100.00 % | 100.00 %           |
| ligacao_pergunta.rb         | 100.00 % | 100.00 % | 100.00 %           |
| materia.rb                  | 100.00 % | 100.00 % | 100.00 %           |
| opcao.rb                    | 100.00 % | 100.00 % | 100.00 %           |
| participante.rb             | 100.00 % | 100.00 % | 100.00 %           |
| pergunta.rb                 | 100.00 % | 100.00 % | 100.00 %           |
| pessoa.rb                   | 100.00 % | 100.00 % | 100.00 %           |
| resposta.rb                 | 100.00 % | 100.00 % | 100.00 %           |
| template.rb                 | 100.00 % | 100.00 % | 100.00 %           |
| turma.rb                    | 100.00 % | 100.00 % | 100.00 %           |

| Controllers                 | Antes    | Depois   | Após Feature Bônus |
|-----------------------------|----------|----------|--------------------|
| gerenciamento_controller.rb | 80.00 %  | 100.00 % | 97.44% -> 100.00 % |
| formularios_controller.rb   | 90.91 %  | 100.00 % | 96.15% -> 100.00 % |
| home_controller.rb          | 90.91 %  | 100.00 % | 100.00 %           |
| template_form.rb            | 91.49 %  | 100.00 % | 100.00 %           |
| application_controller.rb   | 92.31 %  | 100.00 % | 84.62% -> 100.00 % |
| templates_controller.rb     | 98.33 %  | 100.00 % | 100.00 %           |
| importador_sigaa.rb         | 98.53 %  | 100.00 % | 100.00 %           |
| resultados_controller.rb    | 100.00 % | 100.00 % | 100.00 %           |
| passwords_controller.rb     | 100.00 % | 100.00 % | 100.00 %           |
| sessions_controller.rb      | 100.00 % | 100.00 % | 100.00 %           |
| avaliacoes_controller.rb    | 100.00 % | 100.00 % | 98.0% -> 100.00 %  |


Neste caso, apenas alguns testes das controladoras (incluindo a pasta services e forms) precisaram ser modificadas, cobrindo alguns casos de teste adicionais RSpec, sendo que, na maioria dos casos, envolviam apenas algum caso de erro que não tinha sido coberto anteriormente. Para o caso da controladora Home e Application, os testes ainda não haviam sido implementados e, por isso, nem todos os seus casos de teste eram cobertos. Alguns casos novos surgiram após a adição de features novas, o que foi necessário adicionar casos de cobertura (foco para cobertura maior no RSpec, mas os testes BDD também contém alguns casos comuns e mais prováveis de acontecer).

Com isso, todas as features foram implementadas e refatoradas devidamente. Antes de finalizar, foi-se adicionada, além da checagem de login, a checagem de cargo, bloqueando usuários de acessar domínios contendo "admin" e admins de acessarem domínios contendo "user" (por isso a adição da controladora ```base_admin_controller.rb``` e a necessidade de expandir os testes na ```application_controller.rb```)

Vale lembrar que a [página inicial da wiki](https://github.com/Luke0133/CAMAAR/wiki) contém instruções de uso.