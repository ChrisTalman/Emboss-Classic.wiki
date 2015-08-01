The `for` tag iterates over an array.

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