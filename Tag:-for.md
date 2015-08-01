The `for` tag iterates over an array.

### Syntax
```HTML
{{for itemIdentifier in arrayExpression}}
	contents
{{/for}}
```
Optionally, the index of the current iteration may be made accessible.
```HTML
{{for itemIdentifier in arrayExpression count countIdentifier}}
	contents
{{/for}}
```

`itemIdentifier` and `countIdentifier` must both be basic identifiers. Basic identifiers must begin with a letter of the alphabet or an underscore. The remaining characters must be alphanumeric or an underscore.

### Example
```HTML
<ul>
{{for item in array}}
	<li>{{print item}}</li>
{{/for}}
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
{{for item in array count count}}
	{{print item}} (Index in array: {{print count}})
{{/for}}
```

Given data with an `array` variable with the value of `['Item 1', 'Item 2', 'Item 3']`, the following would be output.

```HTML
Item 1 (Index in array: 0)
Item 2 (Index in array: 1)
Item 3 (Index in array: 2)
```

### Scope Warning
It is important to note that Emboss incorporates standard JavaScript scoping. In other words, `itemIdentifier` and `countIdentifier` will be accessible by other tags in the template after the `for` tag has completed its iterations.

As always in JavaScript, be aware of your scope and make efforts to avoid conflicts.