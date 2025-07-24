Esta etapa do projeto teve como foco principal a refatoração e documentação do código. Como nem todos os testes estavam completos ou funcionais, a primeira parte dessa sprint consistiu em tornar os testes funcionais. Quando todos os testes estavam funcionais, iniciou-se a refatoração, checando a complexidade por método com o teste ABC e, posteriormente, checando a cobertura dos testes.

# Refatoração de complexidade por método (ABC score)
Após tornar os testes funcionais, a equipe usou a gema rubycritic para testar a complexidade por método em cada arquivo da aplicação (pasta app, apenas arquivos criados e editados pelo grupo), refatorando aquelas que estavam com complexidade por método >= 20. As complexidades por método antes e depois da refatoração podem ser vistas a seguir (as mudanças feitas serão explicadas nas sessões por feature:

| Models                      | Antes | Depois | Após Feature Bônus |
|-----------------------------|-------|--------|--------------------|
| cargo.rb                    | N/A   | N/A    | N/A                |
| formulario_respondido.rb    | N/A   | N/A    | N/A                |
| formulario.rb               | 17    | 2.2    |                    |
| ligacao_pergunta.rb         | N/A   | N/A    | N/A                |
| materia.rb                  | N/A   | N/A    | N/A                |
| opcao.rb                    | N/A   | N/A    | N/A                |
| participante.rb             | N/A   | N/A    | N/A                |
| pergunta.rb                 | N/A   | N/A    | N/A                |
| pessoa.rb                   | 5.9   | 4.5    |                    |
| resposta.rb                 | N/A   | N/A    | N/A                |
| template.rb                 | N/A   | N/A    | N/A                |
| turma.rb                    | N/A   | N/A    | N/A                |

| Controllers                 | Antes | Depois | Após Feature Bônus |
|-----------------------------|-------|--------|--------------------|
| application_controller.rb   | 2.8   | 2.8    |                    |
| avaliacoes_controller.rb    | 20.8  | 10.6   |                    |
| formularios_controller.rb   | 23.5  | 5.7    |                    |
| gerenciamento_controller.rb | 18.7  | 7.4    |                    |
| home_controller.rb          | 25.2  | 18.3   |                    |
| importador_sigaa.rb         | 26.3  | 10     |                    |
| passwords_controller.rb     | 24.9  | 9.6    |                    |
| resultados_controller.rb    | 7.7   | 7.6    |                    |
| sessions_controller.rb      | 11    | 7      |                    |
| templates_controller.rb     | 49.3  | 8.1    |                    |
| template_form.rb            | N/A   | 8.7    |                    |


## Importar dados do SIGAA; Atualizar base de dados com os dados do SIGAA
Desenvolvido por: José Edson

## Cadastrar usuários do sistema
Desenvolvido por: Elis Rodrigues e José Edson

## Sistema de login; Sistema de definição de senha
Desenvolvido por: Elis Rodrigues

As funcionalidades do login e da definição de senha foram mantidas de acordo com a descrição da Sprint 2. Foram feitas correções nos testes Cucumber e RSpec para integrá-los ao restante dos testes do projeto, e todos os testes agora estão funcionais. Quanto ao ABC Score: o método ```SessionsController#create``` possuia um score de **32.5**, mas após a criação dos métodos auxiliares ```successful_login``` e ```failed_login```, todos os métodos da SessionsController ficaram com o score abaixo de 20; já o método ```PasswordsController#update``` possuia um score de **40.7**, mas após a criação dos métodos auxiliares ```successful_password_update``` e ```failed_password_update```, todos os métodos da PasswordsController ficaram com o score abaixo de 20.


## Criar template do formulário
Desenvolvido por: Daniel Lincoln

## Edição e deleção de templates
Desenvolvido por: Daniel Lincoln

## Visualização dos templates criados; Criar formulário de avaliação
Desenvolvido por: Isabela Souza

Essas features envolvem a parte do administrador do sistema, permitindo visualizar os templates válidos e criar formulários de avaliação com base neles. Após tornar os testes (RSpec e BDD) funcionais, foi feito o teste do ABC score, no qual a complexidade por método da controladora ```formularios_controller.rb```era 23.5. Para reduzir essa complexidade, foi criado o método auxiliar ```criar_formularios_para_materias(template)```, que permitiu separar responsabilidades do método ```create```, reduzindo sua complexidade para 5.7.

Em relação à controladora ```templates_controller.rb```, a complexidade média foi de 49.3, e após refatorações foi para 8.1.

Após isso, foi feita a refatoração quanto à cobertura dos testes, garantindo cobertura superior a 90%. Também foi realizada a documentação dos métodos com RDoc, conforme o padrão estabelecido pela equipe.


## Visualização de formulários para responder; Responder formulário
Desenvolvido por: Luca Heringer

Essas features envolvem a parte do usuário (seja aluno, seja professor), que pode ver formulários enviados para ele e respondê-los. Após tornar os testes (RSpec e BDD) funcionais, foi feito o teste do ABC score, no qual a complexidade por método da controladora ```avaliacoes_controller.rb``` era **20.8**. A fim de reduzir um pouco essa complexidade, foram retiradas algumas partes dos métodos originais ```index()``` e ```enviar_respostas()```, criando os métodos ```salvar_respostas(perguntas, respostas_params)```, ```buscar_formularios_validos(turmas_ids, respondidos_ids)``` e ```respostas_completas?(perguntas, respostas_params)```. Com as funcionalidades separadas, os métodos tiveram a sua complexidade reduzida para **10.6**.

Após isso, foi-se feita a [refatoração quanto à cobertura dos testes](https://github.com/Luke0133/CAMAAR/wiki/Sprint-3#refatora%C3%A7%C3%A3o-de-cobertura-dos-testes-rspec) que, no caso dessa feature, já continham a cobertura de 100% depois da refatoração ABC, então nenhum teste quanto a essa feature foi alterado.

## Gerar relatório do administrador; Visualização de resultados dos formulários
Desenvolvido por: Daniel Lincoln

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
| gerenciamento_controller.rb | 80.00 %  | 100.00 % | 100.00 %           |
| formularios_controller.rb   | 90.91 %  | 100.00 % | 100.00 %           |
| home_controller.rb          | 90.91 %  | 100.00 % | 100.00 %           |
| template_form.rb            | 91.49 %  | 100.00 % | 100.00 %           |
| application_controller.rb   | 92.31 %  | 100.00 % | 100.00 %           |
| templates_controller.rb     | 98.33 %  | 100.00 % | 100.00 %           |
| importador_sigaa.rb         | 98.53 %  | 100.00 % | 100.00 %           |
| resultados_controller.rb    | 100.00 % | 100.00 % | 100.00 %           |
| passwords_controller.rb     | 100.00 % | 100.00 % | 100.00 %           |
| sessions_controller.rb      | 100.00 % | 100.00 % | 100.00 %           |
| avaliacoes_controller.rb    | 100.00 % | 100.00 % | 100.00 %           |


Neste caso, apenas alguns testes das controladoras (incluindo a pasta services e forms) precisaram ser modificadas, cobrindo alguns casos de teste adicionais RSpec, sendo que, na maioria dos casos, envolviam apenas algum caso de erro que não tinha sido coberto anteriormente. Para o caso da controladora Home e Application, os testes ainda não haviam sido implementados e, por isso, nem todos os seus casos de teste eram cobertos.

Com isso, todas as features foram implementadas e refatoradas devidamente