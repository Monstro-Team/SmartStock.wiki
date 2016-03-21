#### Histórico de Revisões

|Data|Versão|Descrição|Autor|
|----|------|---------|-------|
|14/03/2016|0.1|Criação do documento|Jonathan Rufino|
|15/03/2016|0.2|Adição da Introdução, Problemas e Descrição da Solução|Laércio Silva|
|17/03/2016|0.3|Alteração da Introdução, Solução, _Stakeholders_<br>Adição de Outros Requisitos|Laércio Silva|

----

### 1. Introdução
Em qualquer loja que presta serviços ou vende produtos é necessário ter um controle de mercadorias, quando esse controle é feito por um software o trabalho de gerenciar as mercadorias fica otimizado. A loja na qual se encontra o cliente presta serviço de chaveiro, vende peças e chaves. Muitas vezes o chaveiro é realiza serviço de urgência, o cliente de um chaveiro não espera perder a chave do carro quando está atrasado para o trabalho, mas acontece. É necessário que todo o processo seja otimizado a fim de que o serviço demore o menor tempo possível. Além de vender peças e chaves, elas podem ser transferidas para outra loja(do mesmo cliente) ou vendidas(para outros chaveiros) ou emprestadas(para outros chaveiros). Trata-se de um estoque de 300 modelos de chaves com uma quantidade mínima de 10 chaves por modelo e um máximo de 100 chaves por modelo, além de peças, fechaduras, ignições de carro, transponder de chaves codificadas, controles de alarme e de portão. As chaves não podem ser separadas por numeração do modelo pois, cada marca de chave, que são 3 marcas (Gold, Dovale e Jas), possuem numerações de modelo diferentes.
### 2. Posicionamento

#### 2.1 Descrição do Problema
##### 2.1.1 Problema 1: Tempo para localização de uma peça ou chave.
Há momentos nos quais se perde 15 minutos para procurar uma peça no estoque. Procurando caixa por caixa da loja.
##### 2.1.2 Problema 2: Registro de empréstimo de peça ou chave a outros chaveiros.
Existem registros de empréstimos que são perdidos ou anotados em lugares incorretos, fazendo com que não se retorne o objeto de empréstimo ou a loja ressarcida.
##### 2.1.3 Problema 3: Registro de transferência de peça ou chave.
Não se sabe quantas chaves foram para o quadro ou foram transferidas para outra loja. Perdendo os dados de quantidades de chaves feitas na semana e atrapalhando o pedido de novas chaves.
##### 2.1.4 Problema 4: Tempo para localização de uma chave que não está no estoque.
Há momentos nos quais se perde 15 minutos para procurar uma peça no estoque e após isso a chave ou peça não é encontrada no estoque pois, o estoque não a possui.
##### 2.1.5 Problema 5: Realizações de pedidos incompletos.
Pedidos que não foram incluídos chaves que faltavam no estoque. Sendo assim algum cliente do chaveiro pode querer fazer as chaves em uma quantidade que o estoque não possui.
##### 2.1.6 Problema 6: Não ter registro histórico de preços dos fornecedores. 
Algumas peças ou chaves podem ser compradas por um preço acima do mercado já que não possuem registro histórico.
##### 2.1.7 Problema 7: O mesmo produto ter várias númerações de modelo, mas não tem um código interno.
As chaves podem ter 3 marcas, sendo que cada marca tem sua numeração de um mesmo modelo de chave dificultado a organização dos produtos. 
#### 2.2 Descrição da Solução
Visto os problemas apresentados, um software de controle de estoque será a opção mais aceitável para uma otimização do serviço de chaveiro prestado. O software terá as principais funcionalidades: 
#### 2.2.1 Registro de produtos: 
Onde as mercadorias da loja serão registradas.
#### 2.2.2 Registro de fornecedores: 
Onde os fornecedores de peças e chaves serão cadastrados para a vinculação no produtos.
#### 2.2.3 Registro de chaveiros: 
Onde chaveiros que poderão comprar peças e chaves devem ser cadastrados.
#### 2.2.4 Atualização de status de mercadoria:
A mercadoria já cadastrada pode ser atualizada para os status de vendida, transferida, emprestada ou trocada.
#### 2.2.5 Gerar relatório de mercadorias:
O relatório vai conter mercadorias em baixa quantidade no estoque. 
#### 2.2.6 Gerar etiquetas para os produtos:
Cada modelo de chave terá um código interno, a função de gerar essas etiquetas será necessário para a organização dos pacotes comprados.
#### 2.2.7 Registro de produtos novos:
Existem modelos novos de chaves e peças nos quais não estão no estoque e já existe demanda, sendo essa informação não registrada em lugar nenhum para realizar o pedido dessses produtos novos.

### 3. _Stakeholders_
|Nome|Representa|Papel|
|----|----------|-----|
|Gerente|Resposável por gerenciar o  estoque|Terá as principais funções administrativas do sistema|
|Funcionário|Funcionário que presta serviços no chaveiro|Terá funcionalidade de pesquisar, trocar, vender, emprestar peças.|
|Clientes do Chaveiro|Contratante de serviços do chaveiro| Contratar serviços de chaveiro, mas não terá acesso ao sistema.|
|Outros chaveiros|Chaveiro de outras lojas|Pessoa na qual pode trocar, comprar ou alugar peça/chaves.|
|Fornecedores|Vendedor de chaves e peças|Vender chaves e peças a loja. Mas não terá acesso ao sistema.|
### 4. Visão Geral do Produto

#### 4.1 _Features_

### 5. Outros Requisitos do Produto
#### 5.1 Requisitos não funcionais:
##### 5.1.1 Sistema WEB:
O sistema deve ser web, principalmente por conta da sua mobilidade.
##### 5.1.2 Sistema não pode demorar mais que 1 segundo para retornar o resultado de uma pesquisa:
Um dos problemas idetificados na organização da empresa  é a demora para identificar a localização de uma determina peça/chave.