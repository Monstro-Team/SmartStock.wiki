#### Histórico de Atualização

| Data | Versão | Descrição | Responsável |
|:----:|:------:|-----------|:-----------:|
|13/03/2016|1.0|Criação do Documento|Jonathan Rufino|

----

### 1. Names

- Every variable must have their names in english;

- Every branch, commit and issue must be written in english;

- The variable names must be written on “camelCase” rule, with significant names:

````java
float thisIsAVariable;
````

- The function names must be written on “camelCase” rule, with significant names:

````java
void methodOne;
````

- The class names must follow the CamelCase rule:

````java
class MyClass;
````

- The constant names must be written with capital letters, separating the words with ‘_’:

````java
const int NUMBER_PEOPLE;
````

### 2. Strings

- It must be used double quotation mark ("") instead of single quotation mark ('') in all possible cases:

````java
askClientName = "Escreva o nome do cliente: ";
````

### 3. Parenthesis

- It must be used on the following cases:

#### 3.1. Conditionals

````java
if(valueTotal == valueMonth && valueMonth == valueDa)
````

#### 3.2. Functions

````java
void rankingEnade(int value)
````

### 4. Braces

- It must open the keys on the below line:

#### 4.1. Conditionals

````java
if(valueTotal == valueMonth && valueMonth == valueDay) {   
    // Do Something   
}
````

#### 4.2. In Functions

````java
float calculatesProfit(int days) {   
    // Do Something Else   
}
````

#### 4.3. In Classes

````java
class SchoolEnade {   
    // To Do   
}   
````

### 5. Spacing
- It must be put a blank (' ') on the following cases:   

**5.1. Conditionals (after if and between the variables):**

````java
if(schoolBase > schoolCompare)
````

#### 5.2. Functions (between the parameters)

````java
cleanFields(allFields, personEnterprise)
````

#### 5.3. When you use the character ‘&’ to indicate parameter passing by reference, it must be put ‘&’ along with the variable name

````java
void schoolDepartmentRanking(int &referenceVariable)
````

### 6. Comment
  
### 6.1. One line comment

````java
// This method is responsible to calculate ENADE's grades   
````

#### 6.2. More than one line comment

````java
/* This method is responsible to show ENADE's grades   
* with University's Name, University's City and    
* University's State */
````

### 7. Math Operations

````java
(valueMonth * amountMonth) / (quantityEmployees)
(“The month value is” + valueMonth);
````

- It must not exist a blank character after parenthesis or double quotation mark:  

````java 
strWarning = (“Type Again:”);
````

### 8. Line break

- There should not be an extra line break between a function declaration and the begining of the code:   

````java
if(quantityProduct == quantityStorage) {
    // ToDo
}
````

- There should be an extra line break between programming blocks:   

````java
for(estado = 0; estado < numeroEstadosPais; estado = estado + 1) {   
    // ToDo   
}    

for(escola = 0; escola < numeroEscolaEstado; escola = escola + 1) {   
    // ToDo   
}
````

- There should be a line break between the parameters of the builders:  

````java
public Client(String name,   
    String cpf,
    String telephone,    
    String age,     
    Address address) { 
    // Constructor
}
````

- There should be a line break after the header of a class

````java
/**********************************************************     
* File: GestaoEmpresa.java   
* Purpose: Main menu of the program.    
**********************************************************/      
           
public class GestaoEmpresa {
    // Class declaration
}
````

### 9. Documentation
- Every function must have an explanatory comment block in english starting with ‘/*’ and ending with ‘*/’:   

````java
/* This function calculates the profit
* of the month in the sales department */
````

- Every block has an explanatory comment

````java
// This sum calculates the amount of money spent on a given time period
````

### 10. Header
- Every file must have a header containing one line with the name of the file and another with the purpose of the file:     

````java
/************************************************
* File: JuridicalClient.java    
* Purpose: JuridicalClient class implementation.   
*************************************************/
````