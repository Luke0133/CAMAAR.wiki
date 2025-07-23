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
| importador_sigaa.rb         | 26.3  | 9      |                    |
| passwords_controller.rb     | 24.9  | 9.6    |                    |
| resultados_controller.rb    | 7.7   | 7.6    |                    |
| sessions_controller.rb      | 11    | 7      |                    |
| templates_controller.rb     | 49.3  | 8.1    |                    |
| template_form.rb           | N/A   | 8.7    |                    |


## Importar dados do SIGAA; Atualizar base de dados com os dados do SIGAA
Desenvolvido por: José Edson

## Cadastrar usuários do sistema
Desenvolvido por: Elis Rodrigues e José Edson

## Sistema de login; Sistema de definição de senha
Desenvolvido por: Elis Rodrigues

## Criar template do formulário
Desenvolvido por: Daniel Lincoln

## Edição e deleção de templates
Desenvolvido por: Daniel Lincoln

## Visualização dos templates criados; Criar formulário de avaliação
Desenvolvido por: Isabela Souza
Essas features envolvem a parte do administrador do sistema, permitindo visualizar os templates válidos e criar formulários de avaliação com base neles.

Na feature de visualização de templates, os testes RSpec inicialmente apresentavam alta complexidade no bloco it "atribui apenas os templates válidos" com ABC score de 23.3. Esse teste foi refatorado em dois blocos menores: atribui os templates válidos corretamente (12.3) e não inclui templates inválidos nos templates válidos (14.1), além de melhorias no uso de let! e divisão de contexts. Após a refatoração, a complexidade dos blocos se manteve abaixo de 15, e a lógica tornou-se mais clara e segmentada.

Na controller templates_controller.rb, os métodos relacionados à feature (index) já apresentavam boa estrutura e complexidade média de 6.7, não exigindo refatorações.

Na feature de criação de formulários, a controladora formularios_controller.rb apresentava o método create com complexidade de 54.8 no início. Após a refatoração, ele foi dividido em métodos auxiliares (carregar_dados_formulario, criar_formularios_para_materias, criar_formulario_para_materia, construir_formulario), reduzindo a complexidade para 19.2 no método principal e distribuindo melhor a lógica.

Além disso, foram implementados testes RSpec e BDD para essas features, com cobertura superior a 90% segundo o SimpleCov. A documentação com RDoc também foi aplicada nos métodos da controller, conforme o padrão da equipe.

## Visualização de formulários para responder; Responder formulário
Desenvolvido por: Luca Heringer

Essas features envolvem a parte do usuário (seja aluno, seja professor), que pode ver formulários enviados para ele e respondê-los. Após tornar os testes (RSpec e BDD) funcionais, foi feito o teste do ABC score, no qual a complexidade por método da controladora ```avaliacoes_controller.rb``` era **20.8**. A fim de reduzir um pouco essa complexidade, foram retiradas algumas partes dos métodos originais ```index()``` e ```enviar_respostas()```, criando os métodos ```salvar_respostas(perguntas, respostas_params)```, ```buscar_formularios_validos(turmas_ids, respondidos_ids)``` e ```respostas_completas?(perguntas, respostas_params)```. Com as funcionalidades separadas, os métodos tiveram a sua complexidade reduzida para **10.6**.

Após isso, foi-se feita a [refatoração quanto à cobertura dos testes](https://github.com/Luke0133/CAMAAR/wiki/Sprint-3#refatora%C3%A7%C3%A3o-de-cobertura-dos-testes-rspec) que, no caso dessa feature, já continham a cobertura de 100% depois da refatoração ABC, então nenhum teste quanto a essa feature foi alterado.

## Gerar relatório do administrador; Visualização de resultados dos formulários
Desenvolvido por: Daniel Lincoln 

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