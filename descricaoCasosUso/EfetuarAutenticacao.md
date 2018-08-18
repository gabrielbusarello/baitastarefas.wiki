## Caso de Uso
Efetuar Autenticação
## Descrição
Nesse processo o usuário digitará seu nome de usuário e senha, e caso exista algum registro correspondente com essas informações, o usuário será autenticado e redirecionado para a página inicial do software.
## Ator Primário
Visitante.
## Pré-condições
Deve haver pelo menos um usuário registrado.
## Pós-condições
Deve Autenticar o usuário.
## [FP] Fluxo Principal
1. Sistema exibe a tela com a possibilidade de realizar autenticação.
2. Usuário preenche os dados de autenticação no formulário e clica no botão "Enviar".
3. Sistema valida os dados no BD.
4. Sistema redireciona o usuário para a página inicial.
## [FA4] Fluxo Alternativo: Exceções
1. Caso o campo "Usuário" esteja vazio, Sistema exibe uma mensagem de aviso 
e redireciona o Visitante para [FP1].
2. Caso o campo "Usuário" possua mais de 255 caracteres, Sistema exibe uma mensagem de aviso e redireciona o Visitante para [FP1].
1. Caso o campo "Senha" esteja vazio, Sistema exibe uma mensagem de aviso 
e redireciona o Visitante para [FP1].
2. Caso o campo "Senha" possua mais de 20 caracteres, Sistema exibe uma mensagem de aviso e redireciona o Usuário para [FP1].
5. Caso o Usuário não confirmar a exclusão, Sistema redireciona o Visitante para [FP1].
4. Caso o Usuário não seja encontrado no BD, Sistema exibe
uma mensagem de aviso e redireciona para [FP1].
5. Caso a Senha não corresponda com o Usuário, Sistema
exibe uma mensagem de aviso e redireciona para [FP1].