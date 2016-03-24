|Data|Versão|Descrição|Autor|
|----|------|---------|-------|
|23/03/2016|0.1|Criação do documento e adição de regras de negócio|Laércio Silva|

----

Regra de negócio: Validação dos preços.
Descrição: O preço de venda não deve ser menor que o preço de compra.

Regra de negócio: Validação de código de chave.
Descrição: As chaves do modelo yale tem o seu código do fonecedor(numeração) único.

Regra de negócio:  Validação de montadora de veículos.
Descrição: As chaves de carro devem ter obrigatoriamente a marca da montadora de veículos.

Regra de negócio: Produto idêntico, fornecedores diferentes mesmo código interno.
Descrição: As chaves do mesmo modelo devem estar no mesmo código interno da loja.

Regra de negócio: Código interno do produto.
Descrição: Todo produto novo ou cadastrado deve receber um código único da loja, automatico, para a identificação do mesmo. 
Sendo todos produtos do mesmo modelo, mesmo que de fornecedores diferentes, terá o mesmo código.

Regra de negócio: Restrições de funcionalidades.
Descrição: Apenas o gerente terá permissões de apagar um registro da loja sem que ele seja transferido ou vendido.

Regra de negócio: O fornecedor terá acesso limitado ao relatório.
Descrição: O relatório de chaves expedido ao fornecedor deve ter apenas os nome e modelos das chaves, sem mais informações.

Regra de negócio: O preço dos produtos não podem estar visivelmente posto na tela.
Descrição: Para o preço ser exibido na tela, deverá ter um botão de "Informações adicionais" na tela, no qual aparecerá o preço apenas quando mantido pressionado.

Regra de negócio: O cadastramento da senha.
Descrição: a senha poderá ter de 4 a 10 digitos, alfanúmericos obrigatórios em qualquer registro de funcionário.

