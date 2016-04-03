#### Histórico de Revisões

|Data|Versão|Descrição|Autor|
|----|------|---------|-------|
|17/03/2016|0.1|Criação do documento|Luis Henrique|
|28/03/2016|0.2|Reformulação de alguns tópicos<br>Adição de Licenciamento e Copyright|Jonathan Rufino|

----

### 1. Introdução

Este documento tem como objetivo apresentar os requisitos não funcionais do sistema _SmartStock_. Como os requisitos não funcionais não são capturados na descrição de caso de uso, mas ainda assim são de extrema importância ao projeto, estes devem ser documentados de alguma forma.<br>
Assim, inicialmente, é apresentada uma descrição das categorias de requisitos suplementates. Em seguida são descritos os requisitos suplementares relativos ao _SmartStock_, também conhecidos como FURPS+. Estes estão divididos em categorias como se segue, em usabilidade, confiabilidade, desempenho, suportabilidade, restrições de design, entre outros.

### 2. Usabilidade

#### 2.1 Facilidade de Uso

O sistema deve ser de fácil utilização para os usuários, de forma que não seja necessário treinamento, e que as funcionalidades possam ser aprendidas em um período de tempo curto de aproximadamente 20 minutos. Para as funçoes mais complexas dicas devem orientar o usuário durante a navegação, ou seja, _tooltips_ podem ser utilizados para orientar o usuário.

#### 2.2 Consistência e Padronização

O sistema seguirá padrões já consolidados no desenvolvimento de aplicações Web, para que desta forma o usuário se sinta familiarizado com a navegação. Com a utilização de padrões e associações ao mundo real o usuário sentirá mais facilidade na utilização da ferramenta, o que também afetará positivamente seu aprendizado.

### 3. Confiabilidade

#### 3.1 Disponibilidade

O sistema estará disponível 24h por dia, pois mesmo que a loja esteja fechada, ainda existe o serviço de emergência 24 horas. O serviço 24h a depender do problema que será atendido se faz necessário uma determinada peça, para saber se tal peça existe no estoque será necessário que o sistema esteja disponível.

#### 3.2 Recuperabilidade

Qualquer informação preenchida pelos usuários será armazenada localmente, para que caso haja alguma falha no sistema, os usuários possam recuperar estas informações e continuar a utilização do sistema.

### 4. Desempenho

#### 4.1 Tempo de Resposta

O sistema será capaz de atender às requisições em um intervalo de tempo médio de 3-7 segundos.

#### 4.2 Capacidade

O sistema suportará o acesso de pelo menos 10 usuários simultaneamente, visto que o escopo de abrangencia do sistema é pequeno, mas deve-se ter em vista a expansão do mesmo.

### 5. Suportabilidade

#### 5.1 Padrão de Codificação

O sistema será implementado seguindo os padrões de codificação definidos pela equipe, baseado nos padrões utilizados pela comunidade Java e pela Oracle.

#### 5.2 Facilidade de Manutenção

A linguagem de programação utilizada deve ser portátil.

### 6. Restrições de Design

#### 6.1 Linguagem de Programação

O sistema será desenvolvido utilizando a linguagem de programação Java, versão 1.8.0

#### 6.2 Persistência de Dados

O sistema utilizará o SGBD MySQL, versão 5.6.28, para a persistência de dados

### 7. Padrões Aplicáveis

O sistema será desenvolvido utilizando o padrão MVC, que é um padrão de projeto arquitetural voltado para aplicações _Web_ onde as classes são divididas em 3 camadas:

> **Model:** é a camada que representa os dados, provendo meios de acesso (leitura e escrita) à esses dados. Tudo que diz respeito à escrita, validação e leitura dos dados está dentro da camada model, não necessariamente dentro do model em si, mas dentro da camada model.

> **View:** é na view que o sistema interage com o usuário. Tudo que ele ver (HTML / XML / RSS / CSV) deve ser gerado e exibido através dessa camada. A view, por sua vez, tem como responsabilidade manipular os dados para - e apenas para - exibição; exibir os dados.

> **Controller:** No controller é onde temos os métodos públicos que são chamados de actions, cada action é responsável por uma página do sistema. É a controller quem decide qual model usar; quais pedidos fazer para a model; qual combinação de views será usada para exibir os dados retornados pelo model.

### 8. Licenciamento

O _SmartStock_ será desenvolvido sob o uso da licença _GPL 3.0_. Esta é uma licença do tipo recíproca total, onde o código desenvolvido é aberto, e qualquer trabalho derivado de tal código deve também permanecer aberto, sob pena de leis aplicáveis à violação de licenças de software.

----