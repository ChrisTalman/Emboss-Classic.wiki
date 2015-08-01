Expressions are JavaScript expressions. They can refer to a variable, an object property, an object method, a function, or any number of things.

It should be noted that if an expression is incorrect, an error will be thrown and the template will fail to compile. Therefore, ensure that the expressions that you employ are valid JavaScript.

###Examples
Below are just a few ways that expressions can be used in Emboss.
```JavaScript
{{print variable}}
{{print object.property}}
{{print object.method(argument)}}
{{print array[index]}}
```