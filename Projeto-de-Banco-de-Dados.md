### Histórico de Atualização
| Data | Versão | Descrição | Responsável |
|:------:|:-------:|:----------------------------------------------------------------------------------:|:------------------:|
| 03/10/2015 | 1.0 | Criação do Documento | Gustavo Cavalcante |
| 03/10/2015 | 1.1 | Elaboração do Documento| Gustavo Cavalcante |

Modelagem e implementação do banco de dados para o SmartStock, para melhor visualização e entendimento sobre o mesmo.

### Modelo Entidade Relacionamento
[Modelo](https://github.com/BMGWA/SisCot/wiki/Modelo-Entidade-Relacionamento)

### Dicionário de Dados

Entidade: Product

|Atributo|Tipo|Descrição|Observação|
|----|------|---------|-------|
|idProduct|INT|Chave primaria|Não nulo|
|nameProduct|VARCHAR|especifica o nome do produto|Não nulo|
|ProductType_idProduct|INT|Chave estrangeira da tabela ProductType|Não nulo|
|minimumQuantity|INT|Quantidade mínima que o estoque deverá ter do produto|Não nulo|
|Brand_idBrand|INT|Chave estrangeira da tabela Brand|Não nulo|
|quantityStock|INT|Descreve a quantidade no estoque do produto|Valor default = 0|
|location|VARCHAR|Informa a localização do produto no estoque|Formato: numerodagaveta/cordenadax/cordenaday|


