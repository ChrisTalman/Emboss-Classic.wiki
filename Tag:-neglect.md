The `neglect` tag prevents other tags within its block from being evaluated as tags.

Instead, any tags within a `neglect` block would be treated as normal text and output as such.

### Example
```HTML
<h1>Title</h1>
{{neglect}}
	{{print thisWillBeNeglected}}
{{/neglect}}
<h2>Subtitle</h2>
```
The previous template would output the following.
```HTML
Title
{{print thisWillBeNeglected}}
Subtitle
```

### Caution
`neglect` blocks cannot contain other `neglect` tags.

The following template would fail to compile.

```JavaScript
{{neglect}}
	{{neglect}}
		{{print thisWillBeNeglected}}
	{{/neglect}}
{{/neglect}}
```