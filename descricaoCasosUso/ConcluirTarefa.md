## Caso de Uso
Concluir Tarefa.
## Descrição
Nessa funcionalidade o usuário poderá concluir uma tarefa criada anteriormente.
## Ator Primário
Usuário.
## Pré-condições
O ator deve estar com a página das Tarefas aberta.
## Pós-condições
Deve concluir a tarefa escolhida.
## [FP] Fluxo Principal
1. Sistema exibe a tela com a possibilidade de concluir as tarefas já criadas.
2. Usuário clica no checkbox referente a tarefa desejada.
3. Sistema abre um pop-up com uma mensagem para a confirmação da conclusão.
4. Usuário confirma a conclusão.
5. Sistema conclui a tarefa e salva no BD.
6. Sistema exibe mensagem de aviso e redireciona o usuário para [FP1].
## [FA4] Fluxo Alternativo: Exceções
1. Caso o Usuário não confirmar a conclusão, Sistema redireciona o Usuário para [FP1].