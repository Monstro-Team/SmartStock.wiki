#### Histórico de Revisões

|Data|Versão|Descrição|Autor|
|----|------|---------|-------|
|17/03/2016|0.1|Criação do documento, adição do UC001 |Laércio Silva|
|24/03/2016|0.2|Edição do UC001 e a inclusão UC002, UC003, UC004, UC005, UC006, UC007, UC008|Gustavo Cavalcante|
|26/03/2016|0.3|Inclusão do UC009,UC010,UC011 e UC012 |Gustavo Cavalcante|
|27/03/2016|0.4|Edição UC001, UC002, UC005 |Laércio Silva|
|01/04/2016|0.5|Corrigindo inconsistências |Gustavo Cavalcante|
|01/04/2016|0.6|Inclusão do UC013 |Gustavo Cavalcante|
|03/04/2016|0.7|Edição dos casos de uso UC001 e UC013|Gustavo Cavalcante|
|03/04/2016|0.8|Corrigindo inconsistências|Gustavo Cavalcante|

----

### 1. Descrição de caso de uso:
<table>
  <tr>
    <td colspan="2"><b>UC001 - Registrar produto</b></td>
  </tr>
  <tr>
    <td>Objetivo:</td>
    <td>Registrar um produto que será vendido.</td>
  </tr>
  <tr>
    <td>Requisitos:</td>
    <td></td>
  </tr>
  <tr>
    <td>Atores:</td>
    <td>Gerente</td>
  </tr>
  <tr>
    <td>Prioridade:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pré-condição:</td>
    <td>Estar logado na aplicação.</td>
  </tr>
  <tr>
    <td>Frequência de uso:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pós-condição:</td>
    <td>Produto cadastrado</td>
  </tr>
  <tr>
    <td>Campos:</td>
    <td>Nome do produto<br>descrição<br>quantidade mínima de estoque<br>localização(gaveta, x, y)<br>tipo do produto<br>descrição do produto<br>Marca do carro<br>Modelo do carro</td>
  </tr>
  <tr>
    <td>Fluxo principal:</td>
    <td>1) Sistema exibe campos do produto a seerem preenchidos<br>2) Usuario preenche todos os campos<br>3) Usuário recebe uma confirmação de cadastro<br>4) Caso de uso encerrado.</td>
  </tr>
  <tr>
    <td>Fluxo alternativo:</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo exceção:</td>
    <td>2a)Se um dos campos não for preenchido<br>a)Mostrar qual campo não foi preenchido<br>3a)Se não existir fonecedor do produto<br>b)ir para tela de registro de fornecedor</td>
  </tr>
  <tr>
    <td>Validações:</td>
    <td>Nome do produto não nulo, quantidade mínima maior que zero, localização não nula, modelo e marca do carro não nulo caso produto for peça.</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>UC002 - Atualizar produto</b></td>
  </tr>
  <tr>
    <td>Objetivo:</td>
    <td>Alterar um ou mais campos de um produto já cadastrado.</td>
  </tr>
  <tr>
    <td>Requisitos:</td>
    <td></td>
  </tr>
  <tr>
    <td>Atores:</td>
    <td>Gerente</td>
  </tr>
  <tr>
    <td>Prioridade:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pré-condição:</td>
    <td>Estar logado na aplicação e ter produtos cadastrados.</td>
  </tr>
  <tr>
    <td>Frequência de uso:</td>
    <td>Baixa</td>
  </tr>
  <tr>
    <td>Pós-condição:</td>
    <td>Produto editado</td>
  </tr>
  <tr>
    <td>Campos:</td>
    <td>Status do produto<br>Nome do produto<br>descrição<br>quantidade mínima de estoque<br>localização(gaveta, x, y)<br>tipo do produto<br>marca</td>
  </tr>
  <tr>
    <td>Fluxo principal:</td>
    <td>1) Sistema exibe lista de produtos cadastrados<br>2) Sistema exibe campos do produto a seerem editados<br>3) Usuario edita algum dos campos<br>4) Usuário recebe uma confirmação de edição<br>5) Caso de uso encerrado</td>
  </tr>
  <tr>
    <td>Fluxo alternativo:</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo exceção:</td>
    <td>3a)Se um dos campos não for preenchido<br>a)Mostrar qual campo não foi preenchido<br>4a)Usuário cancela a ediçao<br>a)Usuário volta a lista de produtos<br></td>
  </tr>
  <tr>
    <td>Validações:</td>
    <td>Nome do produto não nulo, quantidade mínima maior que zero, localização não nula, tipo não nulo, marca não nula</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>UC003 - Deletar produto</b></td>
  </tr>
  <tr>
    <td>Objetivo:</td>
    <td>Excluir um produto já cadastrado.</td>
  </tr>
  <tr>
    <td>Requisitos:</td>
    <td></td>
  </tr>
  <tr>
    <td>Atores:</td>
    <td>Gerente</td>
  </tr>
  <tr>
    <td>Prioridade:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pré-condição:</td>
    <td>Estar logado na aplicação e ter produtos cadastrados.</td>
  </tr>
  <tr>
    <td>Frequência de uso:</td>
    <td>Baixa</td>
  </tr>
  <tr>
    <td>Pós-condição:</td>
    <td>Produto excĺuído.</td>
  </tr>
  <tr>
    <td>Campos:</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo principal:</td>
    <td>1) Sistema exibe lista de produtos cadastrados<br>2) Usuario confirma exclusão de um produto<br>3) Usuário recebe uma confirmação de exclusão<br>4) Caso de uso encerrado</td>
  </tr>
  <tr>
    <td>Fluxo alternativo:</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo exceção:</td>
    <td>3a)Usuário cancelar a exclusão<br>a)Volta a lista de produtos cadastrados</td>
  </tr>
  <tr>
    <td>Validações:</td>
    <td></td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>UC004 - Visualizar produto</b></td>
  </tr>
  <tr>
    <td>Objetivo:</td>
    <td>Exibir detalhes de um produto.</td>
  </tr>
  <tr>
    <td>Requisitos:</td>
    <td></td>
  </tr>
  <tr>
    <td>Atores:</td>
    <td>Gerente</td>
  </tr>
  <tr>
    <td>Prioridade:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pré-condição:</td>
    <td>Estar logado na aplicação e ter produtos cadastrados.</td>
  </tr>
  <tr>
    <td>Frequência de uso:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pós-condição:</td>
    <td></td>
  </tr>
  <tr>
    <td>Campos:</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo principal:</td>
    <td>1) Sistema exibe lista de produtos cadastrados<br>2) Usuário visuliza preços dos fornecedores e quantidades<br>3) Caso de uso encerrado</td>
  </tr>
  <tr>
    <td>Fluxo alternativo:</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo exceção:</td>
    <td>1) Usuário recebe mensagem que não há produtos cadastrados.<br>2a) Usuário recebe mensagem que não há fornecedores que oferecem aquele produto<br></td>
  </tr>
  <tr>
    <td>Validações:</td>
    <td></td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>UC005 - Registrar fornecedor</b></td>
  </tr>
  <tr>
    <td>Objetivo:</td>
    <td>Registrar um fornecedor.</td>
  </tr>
  <tr>
    <td>Requisitos:</td>
    <td></td>
  </tr>
  <tr>
    <td>Atores:</td>
    <td>Gerente</td>
  </tr>
  <tr>
    <td>Prioridade:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pré-condição:</td>
    <td>Estar logado na aplicação.</td>
  </tr>
  <tr>
    <td>Frequência de uso:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pós-condição:</td>
    <td>Fornecedor cadastrado.</td>
  </tr>
  <tr>
    <td>Campos:</td>
    <td>Nome da empresa<br> Nome do vendedor<br> Telefone do vendedor</td>
  </tr>
  <tr>
    <td>Fluxo principal:</td>
    <td>1) Sistema exibe campos do fornecedor a serem preenchidos<br>2) Usuário preenche todos os campos<br>3) Usuário recebe uma confirmação de cadastro<br>4) Caso de uso encerrado.</td>
  </tr>
  <tr>
    <td>Fluxo alternativo:</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo exceção:</td>
    <td>2a) Se um dos campos obrigatorios nao forem preenchidos<br>a) Mostrar ao usuário campos não preenchidos</td>
  </tr>
  <tr>
    <td>Validações:</td>
    <td>Nome da empresa, nome do vendedor e telefone do vendedor não nulos.</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>UC006 - Atualizar fornecedor</b></td>
  </tr>
  <tr>
    <td>Objetivo:</td>
    <td>Alterar algum dos campos de um fornecedor registrado.</td>
  </tr>
  <tr>
    <td>Requisitos:</td>
    <td></td>
  </tr>
  <tr>
    <td>Atores:</td>
    <td>Gerente</td>
  </tr>
  <tr>
    <td>Prioridade:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pré-condição:</td>
    <td>Estar logado na aplicação e possuir fornecedores registrados.</td>
  </tr>
  <tr>
    <td>Frequência de uso:</td>
    <td>Baixa</td>
  </tr>
  <tr>
    <td>Pós-condição:</td>
    <td>Fornecedor atualizado.</td>
  </tr>
  <tr>
    <td>Campos:</td>
    <td>Nome da empresa<br> Nome do vendedor<br> Telefone do vendedor</td>
  </tr>
  <tr>
    <td>Fluxo principal:</td>
    <td>1) Sistema exibe lista de fornecedores registrados. 2) Sistema exibe campos do fornecedor a serem atualizados.<br>3) Usuário altera algum dos campos.<br>4) Usuário recebe uma confirmação de alteração.<br>5) Caso de uso encerrado.</td>
  </tr>
  <tr>
    <td>Fluxo alternativo:</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo exceção:</td>
    <td>2a) Se um dos campos obrigatorios nao forem preenchidos<br>a) Mostrar ao usuário campos não preenchidos</td>
  </tr>
  <tr>
    <td>Validações:</td>
    <td>Nome da empresa, nome do vendedor e telefone do vendedor não nulos.</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>UC007 - Deletar fornecedor</b></td>
  </tr>
  <tr>
    <td>Objetivo:</td>
    <td>Excluir um fornecedor registrado.</td>
  </tr>
  <tr>
    <td>Requisitos:</td>
    <td></td>
  </tr>
  <tr>
    <td>Atores:</td>
    <td>Gerente</td>
  </tr>
  <tr>
    <td>Prioridade:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pré-condição:</td>
    <td>Estar logado na aplicação e possuir fornecedores registrados.</td>
  </tr>
  <tr>
    <td>Frequência de uso:</td>
    <td>Baixa</td>
  </tr>
  <tr>
    <td>Pós-condição:</td>
    <td>Fornecedor atualizado.</td>
  </tr>
  <tr>
    <td>Campos:</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo principal:</td>
    <td>1) Sistema exibe lista de fornecedores registrados. 2) Usuário confirma exclusão de um fornecedor.<br>3) Usuário confirma a exclusão de um fornecedor.<br>4) Usuário recebe uma confirmação de exclusao.<br>5) Caso de uso encerrado.</td>
  </tr>
  <tr>
    <td>Fluxo alternativo:</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo exceção:</td>
    <td>3a) Usuário cancelar a exclusao<br>a) Volta a lista de forncedores registrados</td>
  </tr>
  <tr>
    <td>Validações:</td>
    <td>/td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>UC008 - Visualizar fornecedor</b></td>
  </tr>
  <tr>
    <td>Objetivo:</td>
    <td>Exibir detalhes de um fornecedor.</td>
  </tr>
  <tr>
    <td>Requisitos:</td>
    <td></td>
  </tr>
  <tr>
    <td>Atores:</td>
    <td>Gerente</td>
  </tr>
  <tr>
    <td>Prioridade:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pré-condição:</td>
    <td>Estar logado na aplicação e ter fornecedores cadastrados.</td>
  </tr>
  <tr>
    <td>Frequência de uso:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pós-condição:</td>
    <td></td>
  </tr>
  <tr>
    <td>Campos:</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo principal:</td>
    <td>1) Sistema exibe lista de fornecedores cadastrados<br>2) Usuário visuliza as compras vinculadas aquele fornecedor<br>3) Caso de uso encerrado</td>
  </tr>
  <tr>
    <td>Fluxo alternativo:</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo exceção:</td>
    <td>1a) Usuário recebe mensagem que não há fornecedores cadastrados<br>2a) Usuário recebe mensagem que não há compras vinculadas aquele fornecedor<br></td>
  </tr>
  <tr>
    <td>Validações:</td>
    <td></td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>UC009 - Gerar relatório</b></td>
  </tr>
  <tr>
    <td>Objetivo:</td>
    <td>Gerar relatório contendo uma lista de produtos com baixa quantidade no estoque.</td>
  </tr>
  <tr>
    <td>Requisitos:</td>
    <td></td>
  </tr>
  <tr>
    <td>Atores:</td>
    <td>Gerente</td>
  </tr>
  <tr>
    <td>Prioridade:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pré-condição:</td>
    <td>Estar logado na aplicação e ter produtos cadastrados.</td>
  </tr>
  <tr>
    <td>Frequência de uso:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pós-condição:</td>
    <td></td>
  </tr>
  <tr>
    <td>Campos:</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo principal:</td>
    <td>1) Usuário chama o caso de uso no menu principal. <br>2) Usuário visualiza lista de produtos com baixa quantidade de estoque. <br>3) Caso de uso encerrado</td>
  </tr>
  <tr>
    <td>Fluxo alternativo:</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo exceção:</td>
    <td>2a) Usuário recebe mensagem que não há produtos cadastrados. <br>2b) Usuário recebe mensagem que não há prudutos com baixa quantidade no estoque. <br></td>
  </tr>
  <tr>
    <td>Validações:</td>
    <td></td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>UC010 - Estocar produto</b></td>
  </tr>
  <tr>
    <td>Objetivo:</td>
    <td>Estocar um determinado produto de um fornecedor.</td>
  </tr>
  <tr>
    <td>Requisitos:</td>
    <td></td>
  </tr>
  <tr>
    <td>Atores:</td>
    <td>Gerente</td>
  </tr>
  <tr>
    <td>Prioridade:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pré-condição:</td>
    <td>Estar logado na aplicação , ter produtos e fornecedores cadastrados.</td>
  </tr>
  <tr>
    <td>Frequência de uso:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pós-condição:</td>
    <td></td>
  </tr>
  <tr>
    <td>Campos:</td>
    <td>Produto<br>Fornecedor<br>Quantidade<br>Preço<br>Marca<br>Numero de série<br></td>
  </tr>
  <tr>
    <td>Fluxo principal:</td>
    <td>1) Usuário seleciona o produto que será estocado. <br> 2) Usuário seleciona o fornecedor daquele estoque. <br>3) Usuário preenche a quantidade que será estocada. <br>4) Usuário preenche o preço do estoque a ser adicionado. <br>5) Usuário confirma nova estocagem. <br> 6) Caso de uso atualizar estoque é chamado. <br>7) Caso de uso encerrado.</td>
  </tr>
  <tr>
    <td>Fluxo alternativo:</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo exceção:</td>
    <td>1a) Usuário recebe mensagem que não há produtos cadastrados. <br> a) Usuário é redirecionado ao cadastro de produtos. <br> b) Caso de uso encerrado. <br>3a) Usuário não preenche campo de quantidade.  <br> a) Usuario é informado que não preencheu o campo. <br> 4a) Usuário não preenche campo de preço  <br> a) Usuario é informado que não preencheu o campo. <br> 5a) Usuário cancela a compra. <br> a) Usuário volta ao menu principal. <br></td>
  </tr>
  <tr>
    <td>Validações:</td>
    <td>Produto não nulo, quantidade e preço maior que zero, marca não nula.</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>UC011 - Visualizar estoque</b></td>
  </tr>
  <tr>
    <td>Objetivo:</td>
    <td>Visualizar histórico de todos os produto estocados.</td>
  </tr>
  <tr>
    <td>Requisitos:</td>
    <td></td>
  </tr>
  <tr>
    <td>Atores:</td>
    <td>Gerente</td>
  </tr>
  <tr>
    <td>Prioridade:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pré-condição:</td>
    <td>Estar logado na aplicação e ter estoques registradas.</td>
  </tr>
  <tr>
    <td>Frequência de uso:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pós-condição:</td>
    <td></td>
  </tr>
  <tr>
    <td>Campos:</td>
    <td><br></td>
  </tr>
  <tr>
    <td>Fluxo principal:</td>
    <td>1) Usuário visualiza lista de todos os registros de estoque ordenados pela data. <br>2) Usuário seleciona um registro. <br>3) Usuário visualiza detalhes do registro <br>4) Caso de uso encerrado.</td>
  </tr>
  <tr>
    <td>Fluxo alternativo:</td>
    <td>1a) Usuário seleciona um intervalo de tempo. <br> a) Fluxo principal iniciado. </td>
  </tr>
  <tr>
    <td>Fluxo exceção:</td>
    <td>1a) Usuário recebe mensagem que não há registros de estoque naquele intervalo de tempo.<br></td>
  </tr>
  <tr>
    <td>Validações:</td>
    <td></td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>UC012 - Atualizar estoque</b></td>
  </tr>
  <tr>
    <td>Objetivo:</td>
    <td>Alterar a quantidade de produtos no estoque.</td>
  </tr>
  <tr>
    <td>Requisitos:</td>
    <td></td>
  </tr>
  <tr>
    <td>Atores:</td>
    <td>Gerente</td>
  </tr>
  <tr>
    <td>Prioridade:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pré-condição:</td>
    <td>Estocar produtos ou tra</td>
  </tr>
  <tr>
    <td>Frequência de uso:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pós-condição:</td>
    <td></td>
  </tr>
  <tr>
    <td>Campos:</td>
    <td><br></td>
  </tr>
  <tr>
    <td>Fluxo principal:</td>
    <td>1) Quantidade total de produtos é acrescida ou decrescida no banco de dados.<br>2) Caso de uso encerrado.</td>
  </tr>
  <tr>
    <td>Fluxo alternativo:</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo exceção:</td>
    <td><br></td>
  </tr>
  <tr>
    <td>Validações:</td>
    <td></td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>UC013 - Realizar transação</b></td>
  </tr>
  <tr>
    <td>Objetivo:</td>
    <td>Realizar transação de um determinado produto de um fornecedor.</td>
  </tr>
  <tr>
    <td>Requisitos:</td>
    <td></td>
  </tr>
  <tr>
    <td>Atores:</td>
    <td>Gerente</td>
  </tr>
  <tr>
    <td>Prioridade:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pré-condição:</td>
    <td>Estar logado na aplicação , possuir estoques cadastrados.</td>
  </tr>
  <tr>
    <td>Frequência de uso:</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>Pós-condição:</td>
    <td>Quantidade de produtos no estoque é atualizada.</td>
  </tr>
  <tr>
    <td>Campos:</td>
    <td>produto<br>fornecedor<br>quantidade<br>tipo de transação<br>preço<br></td>
  </tr>
  <tr>
    <td>Fluxo principal:</td>
    <td>1) Usuário visualiza lista de produtos e seleciona o produto a ser negociado. <br>2) Usuário seleciona o estoque vinculado aquele produto. <br>3) Usuário preenche a quantidade que será negociada. <br>4) Usuário seleciona o tipo da transação. <br>5) Usuário confirma nova transação. <br> 6) Caso de uso atualizar estoque é chamado. <br>7) Caso de uso encerrado.</td>
  </tr>
  <tr>
    <td>Fluxo alternativo:</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo exceção:</td>
    <td>2a) Usuário recebe mensagem que não compras daquele produto. <br> a) Caso de uso encerrado. <br>3a) Usuário recebe mensagem que não há produtos restantes daquela compra. <br> a) Caso de uso encerrado. <br> 5a) Usuário cancela a compra. <br> a) Usuário volta ao menu principal. <br></td>
  </tr>
  <tr>
    <td>Validações:</td>
    <td>Quantidade menor ou igual a quantidade de produtos restantes, tipo de transação não nulo.</td>
  </tr>
</table>