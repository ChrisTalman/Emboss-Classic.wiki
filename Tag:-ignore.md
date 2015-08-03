The `ignore` tag prevents its contents from being output.

### Example
```JavaScript
{{ignore}}
	{{print thisWillBeIgnored}}
{{/ignore}}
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