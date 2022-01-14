# Documentation 
***
## Introduction:  

The documentation tool that will be used for the project Write-In is - “swagger-jsdoc “. This library reads JSDoc-annotated source code and generates a documentation specification. 

***

## Installation

For using it, first install it as npm package using command 

_npm install swagger-jsdoc _

***

###  Analytics/ Specification Manual: 
This type of documentation takes place at analysis phase of development. Formal specifications, context diagram, dataflow diagram are few examples of specification manual. 

***

### System requirements: 
Node.js 12.x or higher 

***

### How to use: 
* First install it to the project using installation procedure described before.  

* Then include the package to the file which is needed to be documented like this. 

_ const swaggerJsdoc = require('swagger-jsdoc'); _

* Then comment following JSDoc annotation. 

* Swagger will automatically generate documentation which will be an html file. 

* For the file you can visit: http://localhost:<<port_no>>/api-docs/ * *  

***

### Example: 
Comment following JSDoc annotation in your desired file:

![Source Code](https://github.com/Write-IN/Write-In/blob/2a2dec619317c868279b5f226843629d6cdcf1b7/images/wiki%20images/documentation/swagger.PNG)


For above source code generated documentation will be:


![output documentation](https://github.com/Write-IN/Write-In/blob/2a2dec619317c868279b5f226843629d6cdcf1b7/images/wiki%20images/documentation/swagger_output.png)

***

### Resources: 
To know more about JSDoc annotation visit: https://jsdoc.app/ 

