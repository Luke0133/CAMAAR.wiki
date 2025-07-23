Esta etapa do projeto teve como foco principal a refatoração e documentação do código. Como nem todos os testes estavam completos ou funcionais, a primeira parte dessa sprint consistiu em tornar os testes funcionais. Quando todos os testes estavam funcionais, iniciou-se a refatoração, checando a complexidade por método com o teste ABC e, posteriormente, checando a cobertura dos testes.

Com isso, as complexidades por método antes e depois da refatoração podem ser vistas a seguir (as mudanças feitas serão explicadas nas sessões por feature:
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
| templates_form.rb           | N/A   | 8.7    |                    |



# Otimizações