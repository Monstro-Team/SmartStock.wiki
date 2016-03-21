#### Histórico de Revisões

|Data|Versão|Descrição|Autor|
|----|------|---------|-------|
|14/03/2016|1.0|Criação do documento|Jonathan Rufino|

----

### 1. Objetivo

Este plano tem como objetivo descrever as tecnologias e ferramentas utilizadas para o desenvolvimento de _software_, como também definir os métodos adotados para o controle de configuração de _software_.

###  2. Introdução

Para evitar problemas de ambiente durante o desenvolvimento, as ferramentas utilizadas foram previamente definidas, como também suas respectivas versões, afim de manter a padronização entre a equipe. Tais ferramentas devem ser sempre atualizadas caso existam novas versões estáveis.

### 3. Ferramentas e Tecnologias

|*Ferramenta/Tecnologia*|*Descrição*|*Versão*|
|-----------------------|-----------|--------|
|Java|Linguagem de programação orientada à objetos, voltada para desenvolvimento de aplicações Web ou Desktop|8u73 / 8u74|
|Apache Tomcat|Servidor web Java que implementa as tecnologias Java Servlet e JavaServer Pages (JSP).|8.0|
|MySQL|Banco de Dados para persistência dos dados utilizados pela aplicação|5.6|
|Git|Ferramenta para controle de versão do código fonte da aplicação|2.5|
|GitHub|Servidor para armazenamento do código fonte|-|
|Eclipse|IDE para desenvolvimento de aplicações Java EE|4.5.2|
|Eclemma|Ferramenta para análise de cobertura de código|2.3.3|
|JUnit|Framework para testes unitários|4.12|

### 4. Respositório

O código fonte da aplicação está disponível em "GitHub - SmartStock":https://github.com/FSW-FGA/SmartStock

#### 4.1 Estrutura

O repositório está dividido em 2 _branchs_ principais, e diversas _branchs_ auxiliares. Esta representação pode ser visualizada na imagem a seguir:    

![Política de branches do repositório](https://github.com/FSW-FGA/SmartStock/blob/documentation_images/images/branches.png?raw=true)

A _branch_ *_master_* é a branch estável, que contém todo o código já finalizado e entregue ao cliente(neste caso, ao professor).
    
A *_devel_* será utilizada para controle de entregas, cada iteração/sprint será desenvolvida dentro desta _branch_. Para cada Caso de Uso ou _Feature_ deverá ser criada uma nova branch, de forma que se torne possível trabalhar em áreas diferentes da aplicação de forma organizada.

Cada funcionadalidade concluída será integrada à branch develop, gerando assim uma tag de versão 0.x, para que a partir de cada tag sejam geradas as métricas de código. Ao término de cada release a branch develop será integrada à branch master, gerando uma tag de versão X.0.
    
Quando uma funcionalidade for declarada concluída, a equipe deverá realizar um _pull_request_ da branch em desenvolvimento para a branch *develop*, e assim outro integrante deverá analisar e aceitar ou não o código enviado. Caso seja aceito, a _branch_ será integrada à _branch_ _devel_. Caso contrário deverá ser solicitado as devidas correções aos propositores do _merge_request_ para que a _branch_ possa ser integrada à _develop_.

#### 4.2 Responsabilidades

A equipe é responsável por revisar todo o código desenvolvido, levando em consideração as convenções de códigos adotadas, qualidade do código, e a cobertura de testes.
