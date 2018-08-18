## Caso de Uso
Cadastrar Usuário
## Descrição
Nesse processo o usuário digitará seu nome de usuário e senha, e caso exista algum registro correspondente com essas informações, o usuário será autenticado e redirecionado para a página inicial do software.
## Ator Primário
Visitante.
## Pré-condições
O Visitante estar com a página de cadastro aberta.
## Pós-condições
Deve cadastrar o usuário e redirecioná-lo para a página principal.
## [FP] Fluxo Principal
1. Sistema exibe a tela com a possibilidade de cadastrar usuário.
2. Usuário preenche os dados de cadastro no formulário e clica no botão "Enviar".
3. Sistema insere os dados no BD.
4. Sistema redireciona o usuário para a página inicial.
## [FA4] Fluxo Alternativo: Exceções
1. Caso o campo "Nome" esteja vazio, Sistema exibe uma mensagem de aviso e redireciona o Visitante para [FP1]. 
2. Caso o campo "Nome" possua mais de 255 caracteres, Sistema exibe uma mensagem de aviso e redireciona o Visitante para [FP1].
3. Caso o campo "Usuário" esteja vazio, Sistema exibe uma mensagem de aviso 
e redireciona o Visitante para [FP1].
4. Caso o campo "Usuário" possua mais de 255 caracteres, Sistema exibe uma mensagem de aviso e redireciona o Visitante para [FP1].
5. Caso o campo "Senha" esteja vazio, Sistema exibe uma mensagem de aviso 
e redireciona o Visitante para [FP1].
6. Caso o campo "Senha" possua mais de 20 caracteres, Sistema exibe uma mensagem de aviso e redireciona o Visitante para [FP1].
8. Caso o Usuário já exista no BD, Sistema exibe
uma mensagem de aviso e redireciona para [FP1].