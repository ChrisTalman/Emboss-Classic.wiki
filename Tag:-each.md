The `each` tag iterates over an array.

### Syntax
```HTML
{{each itemIdentifier in arrayExpression}}
	contents
{{/each}}
```
Optionally, the index of the current iteration may be made accessible.
```HTML
{{each itemIdentifier in arrayExpression count countIdentifier}}
	contents
{{/each}}
```

`itemIdentifier` and `countIdentifier` must both be basic identifiers. Basic identifiers must begin with a letter of the alphabet or an underscore. The remaining characters must be alphanumeric or an underscore.

### Example
```HTML
<ul>
{{each item in array}}
	<li>{{print item}}</li>
{{/each}}
</ul>
```

Given data with an `array` variable with the value of `['Item 1', 'Item 2', 'Item 3']`, the following would be output.

```HTML
Item 1
Item 2
Item 3
```

### Count Example
```JavaScript
{{each item in array count count}}
	{{print item}} (Index in array: {{print count}})
{{/each}}
```

Given data with an `array` variable with the value of `['Item 1', 'Item 2', 'Item 3']`, the following would be output.

```HTML
Item 1 (Index in array: 0)
Item 2 (Index in array: 1)
Item 3 (Index in array: 2)
```