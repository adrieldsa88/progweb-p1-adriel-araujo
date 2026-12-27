
# S6 · Parte A — Achados no painel de clientes

Avaliador(a): Adriel Da Silva Araújo

| # | Onde | O que observei | Heurística | Gravidade (0–4) |
|---|---|---|---|---|
| 1 | Cabeçalho | O título apresenta termos técnicos como "MÓDULO CAD_CLI v0.3", pouco compreensíveis para o usuário comum. | 2 (Correspondência com o mundo real) | 2 |
| 2 | Campos do formulário | Os campos apresentam nomes abreviados como "nm_cliente", "nr_doc" e "ds_email", em vez de nomes claros. | 2 (Correspondência com o mundo real) | 3 |
| 3 | Títulos das seções | A tela apresenta "Registros (GET /CLIENTES)", utilizando termos técnicos da API. | 2 (Correspondência com o mundo real) | 2 |
| 4 | Botão de cadastro | O botão apresenta apenas o texto "POST", sem indicar claramente a ação de cadastrar. | 2 (Correspondência com o mundo real) | 2 |
| 5 | Cadastro | Ao tentar cadastrar um cliente com dados inválidos, não percebi uma mensagem explicando o problema. | 9 (Reconhecer, diagnosticar e recuperar erros) | 3 |
| 6 | Ação de edição | A opção de editar aparece abreviada como "alt", sem explicar claramente sua finalidade. | 6 (Reconhecimento em vez de memorização) | 2 |
| 7 | Ação de remoção | A opção de excluir é representada somente pelo símbolo "X", sem uma descrição textual. | 6 (Reconhecimento em vez de memorização) | 3 |
| 8 | Remoção de cliente | Ao clicar para remover um cliente, a exclusão acontece sem uma confirmação prévia. | 5 (Prevenção de erros) | 3 |
| 9 | Edição de cliente | Durante a edição, não existe uma opção visível para cancelar a operação e retornar ao formulário inicial. | 3 (Controle e liberdade do usuário) | 2 |
| 10 | Cabeçalho | São exibidas informações técnicas como versão, quantidade de requisições, ambiente e build, que não ajudam na tarefa do usuário. | 8 (Estética e design minimalista) | 1 |
| 11 | Navegação pelo teclado | Ao pressionar Tab, o foco percorre os elementos, mas não apresenta um contorno visível indicando a posição atual. | 1 (Visibilidade do estado do sistema) | 3 |
| 12 | Formulário de cadastro | Ao pressionar Enter após preencher os campos, o formulário não é enviado. | 7 (Flexibilidade e eficiência de uso) | 2 |

## Lighthouse (Acessibilidade, Desktop)

- Antes dos consertos: 47
- Depois do Passo A6: 93
- Depois do Passo A7: 100
- Depois do Passo A8: 100

## Teste do teclado

- Antes: foco não visível e Enter não enviava o formulário.
- Depois: foco visível, formulário enviado com Enter e ações acessíveis pelo teclado.
