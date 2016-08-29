The `for` tag allows use of any kind of JavaScript `for` statement.

While the [`each` tag](./Tag:-Each) is appropriate in most cases, the `for` tag allows greater autonomy in cases where greater complexity is required.

### Syntax
```HTML
{{for expression}}
	contents
{{/for}}
```

### Example: For Statement
```HTML
{{for i = 0; i < 3; i++}}
	{{print i}}
{{/for}}
```
This would output the following.
```HTML
0
1
2
```

### Example: For Of Statement
```HTML
{{for i of array}}
	{{print i}}
{{/for}}
```
This would output the following given data object `{array: ['a', 'b', 'c']}`.
```HTML
a
b
c
```