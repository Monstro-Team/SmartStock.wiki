#### Histórico de Revisões

|Data|Versão|Descrição|Autor|
|----|------|---------|-------|
|14/03/2016|0.1|Criação do documento|Jonathan Rufino|
|15/03/2016|0.2|Adição da Introdução, Problemas e Descrição da Solução|Laércio Silva|
|17/03/2016|0.3|Alteração da Introdução, Solução, _Stakeholders_<br>Adição de Outros Requisitos|Laércio Silva|
|24/03/2016|0.4|Reestruturação do documento, revisão e adição de novas especificações|Luis Henrique|

----

### 1. Introdução
#### 1.1 Finalidade
Este documento apresenta os principais fatores que levaram ao desenvolvimento do projeto _SmartStock_. Este que será desenvolvido pelos alunos da disciplina Desenho de Software da UnB-FGA, Gama/DF. Também são apresentadas informações tais como suas características, finalidades e motivos para o desenvolvimento, como exposição conclusiva de dados.

#### 1.2 Escopo
Em qualquer loja que presta serviços ou venda de produtos, é necessário ter um controle de mercadorias, quando esse controle é feito por um _software_ o trabalho de gerenciar as mercadorias fica otimizado. A loja na qual o cliente presta serviço é uma loja relacionada a *chaveiro*, onde o cliente vende peças e chaves.

### 1.3 Definições, Acrônimos e Abreviações
* **FGA**: Faculdade UnB Gama.
* **MVC**: Model, View, Controller.

#### 1.4 Referências
[1] **Template Visão**. Disponível em: <http://www.wthreex.com/rup/webtmpl/templates/req/rup_vision.htm>

#### 1.5 Visão Geral
Este documento se apresenta pelas seguintes seções:

* **Introdução**: Fornece uma visão geral do conteúdo do documento.

* **Posicionamento**: Descreve os problemas que o projeto busca solucionar, contextualizando a importância do projeto.

* **Partes envolvidas**: Apresenta uma descrição do perfil dos envolvidos e dos potenciais usuários do sistema.

* **Descrição da solução**: Resume e organiza os principais benefícios e recursos que o produto oferece.

* **Capacidades**: Lista e descreve os recursos do produto que são percebidos pelo usuário. A apresentação está focada em justificar a importância dos recursos.

* **Restrições do Projeto**: Apresenta as principais dificuldades relacionadas ao projeto.

* **Intervalos de Qualidade**: Define parâmetros esperados para garantir um bom desempenho do produto.

### 2. Posicionamento
#### 2.1 Descrição do problema
É necessário que todo o processo da empresa seja otimizado a fim de que o serviço demore o menor tempo possível. Além de obter o controle completo de seus produtos em estoque.

A tabela abaixo resume o problema a ser solucionado.

|Título|Descrição|
|----|------|
|_O problema_|Falta de controle dos produtos da empresa|
|_Afeta_|Chaveiros|
|_O impacto desse problema é_|Quando não há clareza nos dados do estoque, o dono da empresa perde o controle de seus produtos|
|_Uma solução ideal permitiria_|Uma visualização das informações, além dos serviços de controle de estoque.|

#### 2.2 Sentença de Posição do Produto
A seguir, tem-se um quadro para exibição da sentença de posição do produto.

|Título|Descrição|
|----|------|
|_Para_|Chaveiros.|
|_Que_|Necessitam ter uma visão melhor sobre seu estoque.|
|_O produto_|Caracteriza-se como um Sistema WEB.|
|_Que_|A partir da utilização do produto, será possível ter uma vizualização geral dos produtos da empresa.|
|_Diferente de_|Anotações e controles internos em papel.|
|_Nosso produto_|Nosso produto será capaz de exibir dados de como está o estoque atual da empresa, cadastrar os fornecedores da empresa, fazer relatórios do produtos que estão acabando, além de compra e venda de produtos.|

### 3. Partes Envolvidas
#### 3.1 Resumo dos Envolvidos

|Título|Descrição|Responsabilidades|
|----|------|--------------|
|_Disciplina de Desenho de Software_|O professor da disciplina exige o projeto pela ementa.|Acompanha o andamento do projeto, ajudando e orientando sempre que possível.|
|_Chaveiro 24 horas_|Empresa que presta serviço de _chaveiro_.|Informar os requisitos para o desenvolvimento do sistema.|

#### 3.2 Resumo dos Usuários
|Nome|Descrição|
|----|------|
|_Chaveiro 24 horas_|O alvo principal do sistema, será o usuário principal.|

#### 3.3 Principais Necessidades dos Usuários ou dos Envolvidos
Organizar seu estoque, pois trata-se de um estoque de 300 modelos de chaves com uma quantidade mínima de 10 chaves por modelo e um máximo de 100 chaves por modelo, além de peças, fechaduras, ignições de carro, transponder de chaves codificadas, controles de alarme e de portão.

#### 3.4 Alternativas e Concorrência
Em vasta pesquisa foi identificado um sistema com propostas dentro do mesmo contexto do sistema WEB para chaveiro.

|Nome da alternativa|Descrição|
|----|------|
|_KAD CHAVEIRO_|O alvo do sistema e bem parecido com o nosso, porém obtém de mais funcionalidades.|

### 4. Descrição da Solução
#### 4.1 Perspectiva do Produto
A proposta do **SmartStock**, Sistema de estoque é o desenvolvimento de um sistema web em Java-Web que possibilite que o cliente tenha facilmente todas as informações possivel de seus produtos na sua empresa.

#### 4.2 Resumo dos Recursos

|Benefício para o Usuário|Recursos do Sistema|
|----|------|
|_Fácil acesso as informações para o usuário_|Sistema lista dados de forma à escolha do usuário.|

### 5. Capacidades
|Capacidade|Descrição|
|----|------|
|_Controle de estoque_|Organizar a quantidade de produtos, relacionando o que há na empresa com os comprados e vendidos.|
|_Cadastro de fornecedores_|Cadastrar fornecedores de produtos para empresa.|
|_Compra e venda de produtos_|Informações precisas para atualização do estoque da empresa.|
|_Gerar relatórios_|Gera realatórios de estoque, mostrando quais produtos estão acabando.|

### 6. Restrições do Projeto
Este projeto possui três restrições principais:
* O usuário necessita ter internet ou uma rede interna, para que o sistema consiga manter os dados sincronizados em todos os locais que a empresa possui. 
* É necessário que o usuário obtenha a versão jre8, para que funcione o Java-Web em seus equipamentos.
* O usuário deve ter mozilla firefox 44.0 ou superior. Então os usuários que não possuírem a versão 44.0 ou superior, não há garantia que o software funcionará.

### 7. Intervalos de Qualidade
Para este tópico, temos um documento específico que trata do mesmo chamado de "Plano de Medição".

---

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

1.                  Introdução

[A finalidade deste documento é coletar, analisar e definir necessidades e recursos de nível superior do <<Nome do Sistema>>. Ele se concentra nos recursos necessários aos envolvidos e aos usuários-alvo e nas razões que levam a essas necessidades. Os detalhes de como o <<Nome do Sistema>> satisfaz essas necessidades são descritos no caso de uso e nas especificações suplementares.]

[A introdução do documento Visão fornece uma visão geral de todo o seu conteúdo. Ela deve incluir a finalidade, o escopo, as definições, os acrônimos, as abreviações, as referências e a visão geral deste documento Visão.]
1.1               Finalidade

[Especifique a finalidade deste documento Visão.]
1.2               Escopo

[Uma breve descrição do escopo deste documento Visão; a que Projeto(s) ele está associado e tudo o mais que seja afetado ou influenciado por este documento.]
1.3               Definições, Acrônimos e Abreviações

[Esta subseção fornece as definições de todos os termos, acrônimos e abreviações necessárias à adequada interpretação do documento Visão. Essas informações podem ser fornecidas fazendo referências ao Glossário do projeto.]
1.4               Referências

[Esta subseção fornece uma lista completa de todos os documentos mencionados em qualquer outra parte do documento Visão. Identifique cada documento por título, número do relatório (se aplicável), data e organização de publicação. Especifique as fontes a partir das quais as referências podem ser obtidas. Essas informações podem ser fornecidas por um anexo ou outro documento.]
1.5               Visão Geral

[Esta subseção descreve o que o restante do documento Visão contém e explica como o documento está organizado.]
2.                  Posicionamento
2.1               Oportunidade de Negócios

[Faça uma breve descrição da oportunidade de negócios atendida por este projeto.]
2.2               Descrição do Problema

[Forneça uma descrição resumindo o problema que está sendo resolvido pelo projeto. Poderá ser usado este formato:]