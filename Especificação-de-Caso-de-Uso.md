#### Histórico de Revisões

|Data|Versão|Descrição|Autor|
|----|------|---------|-------|
|17/03/2016|0.1|Criação do documento, adição de caso de uso|Laércio Silva|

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
    <td colspan="2"><b>UC001 - Registro de produtos</b></td>
  </tr>
  <tr>
    <td>Objetivo:</td>
    <td>Registrar um produto do estoque.</td>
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
    <td>Estar logado e ter cadastro de fornecedor do produto no banco de dados</td>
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
    <td>Nome do produto<br>descrição<br>quantidade<br>unidade de medida(pacote ou unidade)<br>quantidade mínima de estoque<br>preço de compra<br>localização(gaveta, x, y)</td>
  </tr>
  <tr>
    <td>Fluxo principal:</td>
    <td>a) Clicar no menu principal<br>b) Selecionar registro de produto</td>
  </tr>
  <tr>
    <td>Fluxo alternativo:</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo exceção:</td>
    <td>1)Se não existir fonecedor do produto<br>a)ir para tela de registro de fornecedor</td>
  </tr>
  <tr>
    <td>Validações:</td>
    <td>Nome não nulo, preço maior de compra maior que zero, quantidade maior que zero</td>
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
