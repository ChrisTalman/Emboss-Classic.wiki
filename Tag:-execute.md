The `execute` tag runs a statement.

### Example
```JavaScript
{{execute console.log('Hello World!')}}
```

The above template would output nothing for render, as `execute` does not return anything.

However, it would output the following in the browser's development console.

```JavaScript
Hello World!
```