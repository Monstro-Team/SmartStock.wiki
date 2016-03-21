#### Histórico de Revisões

|Data|Versão|Descrição|Autor|
|----|------|---------|-------|
|17/03/2016|0.1|Criação do documento|Luis Henrique|

----

### 1. Introdução
[A introdução da Especificação Suplementar fornece uma visão geral de todo o documento. Ela contém a finalidade, o escopo, as definições, os acrônimos, as abreviações, as referências e a visão geral desta Especificação Suplementar.] 
A Especificação Suplementar captura os requisitos de sistema que não são capturados imediatamente nos casos de uso do modelo de casos de uso. Entre os requisitos estão incluídos: 
* Requisitos legais e reguladores, incluindo padrões de aplicativo. 
* Atributos de qualidade do sistema a ser criado, incluindo requisitos de usabilidade, confiabilidade, desempenho e suportabilidade. 
* Outros requisitos, como sistemas operacionais e ambientes, requisitos de compatibilidade e restrições de design.]


#### 1.1 Finalidade
[Especifique a finalidade desta Especificação Suplementar.]

#### 1.2 Escopo
[Uma breve descrição do escopo desta Especificação Suplementar; a que Projetos ela está associada e tudo o mais que seja afetado ou influenciado por este documento.]

#### 1.3 Definições, Acrônimos e Abreviações
[Esta subseção fornece as definições de todos os termos, acrônimos e abreviações necessárias à adequada interpretação da Especificação Suplementar. Essas informações podem ser fornecidas mediante referência ao Glossário do projeto.]

#### 1.4 Referências
[Esta subseção fornece uma lista completa de todos os documentos mencionados na Especificação Suplementar. Identifique cada documento por título, número do relatório (se aplicável), data e organização de publicação. Especifique as fontes a partir das quais as referências podem ser obtidas. Essas informações podem ser fornecidas por um anexo ou outro documento.]

#### 1.5 Visão Geral
[Esta subseção descreve o que o restante da Especificação Suplementar contém e explica como o documento está organizado.]

### 2. Funcionalidade
[Esta seção descreve os requisitos funcionais do sistema que são expressos no estilo de linguagem natural. Para muitos aplicativos, isso poderá constituir o volume do Pacote SRS. Deve-se refletir muito para organizar esta seção. Normalmente, ela é organizada por recurso, mas métodos de organização alternativos (como, por exemplo, organização por usuário ou organização por subsistema) também podem ser apropriados. Os requisitos funcionais podem incluir conjuntos de características, recursos e segurança.
Quando ferramentas de desenvolvimento de aplicativos (como, por exemplo, ferramentas de requisitos, de modelagem, etc.) forem utilizadas para capturar a funcionalidade, esta seção do documento fará referência à disponibilidade desses dados, indicando o local e o nome da ferramenta usada para capturar os dados.]

#### 2.1 Requisito Funcional Um
[A descrição do requisito deve ser feita aqui.]

### 3. Usabilidade 
[Esta seção deve incluir todos os requisitos que afetam a usabilidade. Eis alguns exemplos:
* especifique o tempo de treinamento necessário para que usuários normais e usuários com conhecimentos avançados se tornem produtivos em operações específicas
* especifique períodos de tempo mensuráveis para tarefas típicas ou
* especifique requisitos que estejam em conformidade com padrões de usabilidade comuns (como, por exemplo, os padrões CUA da IBM ou os padrões GUI da Microsoft)]

#### 3.1 Requisito de Usabilidade Um
A descrição do requisito.

### 4. Confiabilidade 
[Os requisitos de confiabilidade do sistema devem ser especificados aqui. Eis algumas sugestões:
* Disponibilidade – especifique a porcentagem de tempo disponível ( xx.xx%), as horas de uso, o acesso à manutenção, as operações de modo degradado, etc.
* Tempo Médio entre Falhas (MTBF) – normalmente especificado em horas, mas também poderá ser especificado em termos de dias, meses ou anos.
* Tempo Médio para Reparo (MTTR) – quanto tempo o sistema poderá ficar sem funcionar após uma falha?
* Exatidão – especifique a precisão (resolução) e exatidão (através de algum padrão conhecido) necessárias na saída dos sistemas.
* Taxa máxima de erros ou defeitos – geralmente expressa em termos de erros/KLOC (thousands of lines of code, milhares de linhas de código) ou de erros/ponto de função.
* Taxa de erros ou defeitos – categorizada em termos de erros de pouca, média ou muita importância: os requisitos devem definir o que se entende por erro “crítico”(por exemplo, perda total de dados ou total incapacidade de usar determinadas partes da funcionalidade do sistema).]

#### 4.1 Requisito de Confiabilidade Um
[A descrição do requisito deve ser feita aqui.]

### 5. Desempenho
[As características de desempenho do sistema devem ser descritas nesta seção. Inclua tempos de resposta específicos. Quando aplicável, faça referência, por nome, aos Casos de Uso relacionados.
* Tempo de resposta de uma transação (médio, máximo)
* Taxa de transferência (por exemplo, transações por segundo)
* Capacidade( por exemplo, o número de clientes ou de transações que o sistema pode acomodar)
* Modos de degradação (o modo aceitável de operação quando o sistema tiver sido degradado de alguma maneira)
* Uso de recursos: memória, disco, comunicações, etc]

#### 5.1 Requisito de Desempenho Um
[A descrição do requisito deve ser feita aqui.]

### 6. Suportabilidade
[Esta seção indica todos os requisitos que aprimorarão a suportabilidade ou manutenibilidade do sistema que está sendo criado, incluindo padrões de codificação, convenções de nomeação, bibliotecas de classes, acesso à manutenção e utilitários de manutenção.]

#### 6.1 Requisito de Suportabilidade Um
[A descrição do requisito deve ser feita aqui.]

### 7. Restrições de Design
[Esta seção deve indicar todas as restrições de design referentes ao sistema que está sendo criado. As restrições de design representam decisões de design que foram impostas e devem ser obedecidas. Entre os exemplos desse tipo de restrição estão linguagens de software, requisitos de processo de software, uso prescrito de ferramentas de desenvolvimento, restrições de design e de arquitetura, componentes comprados, bibliotecas de classes, etc.]

#### 7.1 Restrição de Design Um
[A descrição do requisito deve ser feita aqui.]

### 8. Requisitos de Sistema de Ajuda e de Documentação de Usuário On-line
[Descreve os requisitos (se houver) de documentação de usuário on-line, sistemas de ajuda, observações sobre ajuda, etc.]

### 9. Componentes Adquiridos
[Esta seção descreve todos os componentes adquiridos a serem usados no sistema, restrições de utilização ou de licenciamento aplicáveis e quaisquer padrões associados de compatibilidade/interoperabilidade ou de interface.]

### 10. Interfaces
[Esta seção define as interfaces que devem ser suportadas pelo aplicativo. Ela deve conter especificidades, protocolos, portas e endereços lógicos adequados, entre outros, para que o software possa ser desenvolvido e verificado em relação aos requisitos de interface.]

#### 10.1 Interfaces do Usuário
[Descreva as interfaces de usuário que deverão ser implementadas pelo software.]

#### 10.2 Interfaces de Hardware
[Esta seção define todas as interfaces de hardware que devem ser suportadas pelo software, incluindo a estrutura lógica, os endereços físicos, o comportamento esperado, etc.]

#### 10.3 Interfaces de Software
[Esta seção descreve as interfaces de software para outros componentes do sistema de software. Podem ser componentes adquiridos, componentes reutilizados de outro aplicativo ou componentes que estão sendo desenvolvidos para subsistemas fora do escopo desta SRS, mas com os quais esse aplicativo de software deve interagir.]

#### 10.4 Interfaces de Comunicação
[Descreva todas as interfaces de comunicação com outros sistemas ou dispositivos como, por exemplo, redes locais, dispositivos seriais remotos, etc.]

### 11. Requisitos de Licenciamento
[Esta seção define todos os requisitos de imposição de licenciamento ou outros requisitos de restrição de utilização que devem ser exibidos pelo software.]

### 12. Observações Legais, de Copyright e Outras
[Esta seção descreve todos os avisos legais necessários, garantias, observações sobre direitos autorais, observações sobre patentes, logomarcas, marcas comerciais ou problemas de conformidade com logotipos referentes ao software.]

### 13. Padrões Aplicáveis
[Esta seção descreve, por meio de referências, todos os padrões aplicáveis e as seções específicas desses padrões que se aplicam ao sistema que está sendo descrito. Entre esses padrões estão incluídos, por exemplo, padrões legais, de qualidade e reguladores, padrões de indústria referentes à usabilidade, interoperabilidade, internacionalização, compatibilidade com o sistema operacional, etc.]

----

***

## 1 Introdução

Este documento apresenta os requisitos não funcionais do SmartStock.

### 1.1 Finalidade

Como os requisitos não funcionais não são capturados na descrição de caso de uso, mas ainda são de extrema importância ao projeto, este documento tem como objetivo documentar tais requisitos.

### 1.2 Visão Geral

Este documento apresenta, inicialmente, uma descrição das categorias de requisitos suplementates. Em seguida são descritos os requisitos suplementares relativos ao SmartStock, também conhecidos como FURPS+. Estes estão divididos em categorias como se segue, em usabilidade, confiabilidade, desempenho, suportabilidade, restrições de design, entre outros.

### 1.3 Referências

[http://www.wthreex.com/rup/webtmpl/templates/req/rup_sspec.htm](http://www.wthreex.com/rup/webtmpl/templates/req/rup_sspec.htm)

***

## 2 Usabilidade

### 2.1 Facilidade de Uso

O sistema deve ser de fácil utilização para os usuários, de forma que não seja necessário treinamento, e que as funcionalidades possam ser aprendidas em um período de tempo curto de aproximadamente 20 minutos. Para as funçoes mais complexas, dicas devem orientar o usuário durante a navegação.

### 2.2 Consistência e Padronização

O sistema seguirá padrões já consolidados no desenvolvimento de aplicações Web, para que desta forma o usuário se sinta familiarizado com a navegação. Com a utilização de padrões e associações ao mundo real o usuário sentirá mais facilidade na utilização da ferramenta.

***

## 3 Confiabilidade

### 3.1 Disponibilidade

O sistema estará disponível 24h por dia para que os fornecedores possam solicitar o seu cadastro. Durante a realização de um pregão, caso haja uma falha que impossibilite o uso do sistema, ele deverá voltar a operação em no máximo 4h.

### 3.2 Recuperabilidade

Qualquer informação preenchida pelos usuários será armazenada localmente, para que caso haja alguma falha no sistema, os usuários possam recuperar estas informações e continuar a utilização do sistema.

***

## 4 Desempenho

### 4.1 Tempo de Resposta

O sistema será capaz de atender às requisições em um intervalo de tempo médio de 3-7 segundos.

### 4.2 Capacidade

O sistema suportará o acesso de pelo menos 15 usuários simultaneamente, para que seja possível realizar um pregão com um número satisfatório de fornecedores.

***

## 5 Suportabilidade

### 5.1 Padrão de Codificação

O sistema será implementado seguindo os padrões de codificação definidos pela equipe, baseado nos padrões utilizados pela comunidade Java e pela Oracle.

### 5.2 Facilidade de Manutenção

A linguagem de programação utilizada deve ser portátil.

***

## 6 Restrições de Design

### 6.1 Linguagem de Programação

O sistema será desenvolvido utilizando a linguagem de programação Java, versão 1.8.0

### 6.2 Persistência de Dados

O sistema utilizará o SGBD MySQL, versão 5.5.44, para a persistência de dados

***

## 7 Padrões Aplicáveis

O sistema será desenvolvido utilizando o padrão MVC, que é um padrão de projeto arquitetural onde as classes são divididas em 3 camadas:

> **Model:** é a camada que representa os seus dados, provendo meios de acesso (leitura e escrita) à esses dados. Tudo que diz respeito à escrita, validação e leitura dos dados está dentro da camada model, não necessariamente dentro do model em si, mas dentro da camada model.

> **View:** é na view que o sistema interage com o usuário. Tudo que ele ver (HTML / XML / RSS / CSV) deve ser gerado e exibido através dessa camada. A view, por sua vez, tem como responsabilidade manipular os dados para - e apenas para - exibição; exibir os dados.

> **Controller:** No controller é onde temos os métodos públicos que são chamados de actions, cada action é responsável por uma página do sistema. É a controller quem decide qual model usar; quais pedidos fazer para a model; qual combinação de views será usada para exibir os dados retornados pelo model.
