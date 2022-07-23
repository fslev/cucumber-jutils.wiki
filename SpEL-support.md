Cucumber-JUtils has [SpEL](https://docs.spring.io/spring/docs/4.3.10.RELEASE/spring-framework-reference/html/expressions.html) support.  
Each Gherkin argument is parsed for SpEL expressions. Each expression must be delimited as this: **#{\<spel expression\>}**.  

Example:
```gherkin
Given var random="#{new Integer(T(Math).random()*10+1)}"
```
By executing the step above a scenario variable will be set with a random value between 1 and 10.