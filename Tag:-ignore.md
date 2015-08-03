The `ignore` tag prevents its contents from being output.

### Example
```HTML
<h1>Title</h1>
{{ignore}}
	{{print thisWillBeIgnored}}
{{/ignore}}
</h2>Subtitle</h2>
```
The previous template would output the following.
```HTML
Title
Subtitle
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