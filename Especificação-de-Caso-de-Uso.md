#### Histórico de Revisões

|Data|Versão|Descrição|Autor|
|----|------|---------|-------|
|17/03/2016|0.1|Criação do documento, adição de caso de uso|Laércio Silva|
|24/03/2016|0.2|Edição do UC001|Gustavo Cavalcante|
|24/03/2016|0.3|Inclusão do UC002, UC003, UC004|Gustavo Cavalcante|

----

Template Caso de Uso

<table>
  <tr>
    <td colspan="2"><b>UC000 - Nome do Caso de Uso</b></td>
  </tr>
  <tr>
    <td>Objetivo:</td>
    <td></td>
  </tr>
  <tr>
    <td>Requisitos:</td>
    <td></td>
  </tr>
  <tr>
    <td>Atores:</td>
    <td></td>
  </tr>
  <tr>
    <td>Prioridade:</td>
    <td></td>
  </tr>
  <tr>
    <td>Pré-condição:</td>
    <td></td>
  </tr>
  <tr>
    <td>Frequência de uso:</td>
    <td></td>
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
    <td></td>
  </tr>
  <tr>
    <td>Fluxo alternativo:</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo exceção:</td>
    <td></td>
  </tr>
  <tr>
    <td>Validações:</td>
    <td></td>
  </tr>
</table>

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
    <td>Gerente/td>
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
    <td>Nome do produto<br>descrição<br>quantidade mínima de estoque<br>localização(gaveta, x, y)</td>
  </tr>
  <tr>
    <td>Fluxo principal:</td>
    <td>1) Sistema exibe campos do produto a seerem preenchidos<br>2) Usuario preenche todos os campos<br>3) Usário recebe uma confirmação de cadastro<br>4) Caso de uso encerrado.</td>
  </tr>
  <tr>
    <td>Fluxo alternativo:</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo exceção:</td>
    <td>2a)Se um dos campos não for preenchido<br>a)Mostrar qual campo não foi preenchido</td>
  </tr>
  <tr>
    <td>Validações:</td>
    <td>Nome do produto não nulo, quantidade mínima maior que zero, localização não nula.</td>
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
    <td>Nome do produto<br>descrição<br>quantidade mínima de estoque<br>localização(gaveta, x, y)</td>
  </tr>
  <tr>
    <td>Fluxo principal:</td>
    <td>1) Sistema exibe lista de produtos cadastrados<br>2) Sistema exibe campos do produto a seerem editados<br>3) Usuario edita algum dos campos<br>4) Usário recebe uma confirmação de edição<br>5) Caso de uso encerrado</td>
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
    <td>Nome do produto não nulo, quantidade mínima maior que zero, localização não nula.</td>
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
    <td>2a)Usuário recebe mensagem que não há fornecedores que oferecem aquele produto<br></td>
  </tr>
  <tr>
    <td>Validações:</td>
    <td></td>
  </tr>
</table>

|Definição|Informações|
|------------|------|
|Nome do caso de uso:|UC002 - Registro de fornecedores|
|Objetivo:|Registrar um fornecedor de produtos. |
|Requisitos:|       |
|Atores:|Gerente|
|Prioridade:|Alta|
|Pré-condição:|Estar logado.|
|Frequência de uso:|Alta|
|Pós-condição:|Fornecedor cadastrado|
|Campos:|Nome da empresa, Nome do vendedor,Telefone do vendedor|
|Fluxo principal:|Clicar no menu principal e selecionar registro de fornecedor|
|Fluxo alternativo:||
|Fluxo exceção:||
|Validações:|Nome  da empresa não nulo, Nome  do funcionário não nulo, telefone não nulo e númerico|

|Definição|Informações|
|------------|------|
|Nome do caso de uso:|UC003 - Atualizar status registro de produto|
|Objetivo:|Atualizar o status do produto para Quadro de chaves, Transferido para outra loja, Vendido para um chaveiro, Emprestrado para um chaveiro, trocado com um chaveiro. |
|Requisitos:|       |
|Atores:|Gerente|
|Prioridade:|Média|
|Pré-condição:|Estar logado ter o produto registrado.|
|Frequência de uso:|Média|
|Pós-condição:|Produto com registro atualizado.|
|Campos:|Novo status, (se for vender ou trocar ou emprestar) Nome do chaveiro, (se for vender) preço de venda|
|Fluxo principal:|Clicar no menu principal e selecionar registro de fornecedor|
|Fluxo alternativo:||
|Fluxo exceção:|Clicar no menu principal Atualizar status, não ter o registro de chaveiro para vender, registrar o chaveiro que irá comprar ou trocar ou pegar emprestado |
|Validações:|O preço de venda não pode ser mais baixo que o de compra|

|Definição|Informações|
|------------|------|
|Nome do caso de uso:|UC004 - Visualizar registro de produto|
|Objetivo:|Visualizar informações de registro do produto. |
|Requisitos:|       |
|Atores:|Gerente ou funcionário|
|Prioridade:|Média|
|Pré-condição:|Estar logado ter o produto registrado.|
|Frequência de uso:|Média|
|Pós-condição:|Visualizar as informações do produto.|
|Campos:|Nome do produto, Descrição do produto, Quantidade, Unidade de medida, Localização, Status, preço (o preço só pode aparecer enquanto um botão ("Ver informações adicionais" estar pressionado)|
|Fluxo principal:|Clicar no menu principal e selecionar registro de fornecedor|
|Fluxo alternativo:||
|Fluxo exceção:|Clicar no menu principal Atualizar status, não ter o registro de chaveiro para vender, registrar o chaveiro que irá comprar ou trocar ou pegar emprestado |
|Validações:|O preço de venda não pode ser mais baixo que o de compra|