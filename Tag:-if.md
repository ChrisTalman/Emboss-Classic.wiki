The `if` tag evaluates its contents if the provided [expression](./Expressions) is deemed to be true.

### Example
```HTML
{{if valid}}
	<h1>This is valid.</h1>
{{/if}}
```

Given data with `valid` having the value `true`, the following would be output.

```
This is valid.
```

Conversely, given data with `valid` having the value `false`, the following - nothing - would be output.
```

```

### elseif and else Example
If the first expression is not deemed to be true, we can evaluate more expressions, with `elseif`. Further, we can do something if `if` and `elseif` are all deemed to be false, with `else`.
```HTML
{{if valid}}
	<h1>This is valid.</h1>
{{/if}}
{{elseif anotherValid}}
	<h1>Another is valid.</h1>
{{/elseif}}
{{else}}
	<h1>None are valid.</h1>
{{/else}}
```

Given data with `valid` having the value `false`, and `anotherValid` having the value `true`, the following would be output.

```
Another is valid.
```

Alternatively, if `valid` and `anotherValid` both had the value of `false`, the following would be output.

```
None are valid.
```