The `ignore` tag prevents its contents from being output.

### Example
```JavaScript
{{ignore}}
	{{print thisWillBeIgnored}}
{{/ignore}}
```
The previous template would output the following - nothing.
```HTML

```

### Caution
`ignore` blocks cannot contain other `ignore` tags.

The following template would fail to compile.

```JavaScript
{{ignore}}
	{{ignore}}
		{{print thisWillBeIgnored}}
	{{/ignore}}
{{/ignore}}
```