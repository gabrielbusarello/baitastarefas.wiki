## Caso de Uso
Manter Tarefas.
## Descrição
Nessa funcionalidade o usuário poderá adicionar, editar ou excluir uma tarefa.
## Ator Primário
Usuário.
## Pré-condições
O ator deve estar com a página das Tarefas aberta.
## Pós-condições
Deve adicionar, editar ou excluir uma tarefa.
## [FP] Fluxo Principal
1. Sistema exibe a tela com a possibilidade de criar novas tarefas, editar ou excluir tarefas.
## [FA1] Fluxo Alternativo: Inserir
1. Usuário aperta no botão "Nova Tarefa".
2. Sistema redireciona para a página de inserção.
2. Usuário preenche os dados da tarefa no formulário e clica no botão "Enviar".
3. Sistema insere os dados no BD.
4. Sistema exibe mensagem de aviso e redireciona o usuário para [FP1].
## [FA2] Fluxo Alternativo: Alterar
1. Na lista de tarefas, Usuário seleciona a opção "Alterar" referente à tarefa desejada.
2. Sistema redireciona para a página de alteração, mostrando os dados já cadastrados da tarefa selecionada no formuláio.
3. Usuário altera os dados da tarefa no formulário e clica no botão "Enviar".
4. Sistema altera os dados no BD.
5. Sistema exibe mensagem de aviso e redireciona o usuário para [FP1].
## [FA3] Fluxo Alternativo: Excluir
1. Na lista de tarefas, Usuário seleciona a opção "Excluir" referente à tarefa desejada.
2. Sistema abre um pop-up com uma mensagem para a confirmação de exclusão.
3. Usuário confirma a exclusão.
4. Sistema exclui os dados no BD.
5. Sistema exibe mensagem de aviso e redireciona o usuário para [FP1].
## [FA4] Fluxo Alternativo: Exceções
1. Caso o campo "Tarefa" esteja vazio, Sistema exibe uma mensagem de aviso e redireciona o Usuário para [FA1.2] ou [FA2.2].
2. Caso o campo "Tarefa" possua mais de 255 caracteres, Sistema exibe uma mensagem de aviso e redireciona o Usuário para [FA1.2] ou [FA2.2].
3. Caso o campo "Previsão Término" esteja vazio, Sistema exibe uma mensagem de aviso e redireciona Usuário para [FA1.2] ou [FA2.2].
4. Caso o campo "Previsão Término" possua mais de 15 caracteres, Sistema exibe uma mensagem de aviso e redireciona o Usuário para [FA1.2] ou [FA2.2].
5. Caso o Usuário não confirmar a exclusão, Sistema redireciona o Usuário para [FP1].