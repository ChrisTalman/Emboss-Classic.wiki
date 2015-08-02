Several methods allow you to interface with Emboss.

### Emboss.precompile()
`Emboss.precompile()` precompiles a template. See the [Precompilation page](./Precompilation) for more details.

```JavaScript
var precompiledTemplate = Emboss.precompile(templateSource);
```

### Emboss.bulkPrecompile()
`Emboss.bulkPrecompile` precompiles all templates in a document in bulk. See the [Precompilation page](./Precompilation) for more details.

### Emboss.storePrecompiledTemplate()
`Emboss.storePrecompiledTemplate()` stores a precompiled template. It is used by the precompiled templates script produced by `Emboss.bulkPrecompile()` to store precompiled templates in a neat and accessible manner. **Users should not need to make use of this method themselves.**

### Emboss.getPrecompiledTemplate()
`Emboss.getPrecompiledTemplate()` retrieves a precompiled template. See the [Precompilation page](./Precompilation) for more details.

```JavaScript
var precompiledTemplate = Emboss.getPrecompiledTemplate('templateID');
```

### Emboss.render()
`Emboss.render()` renders a precompiled template. See the [Precompilation page](./Precompilation) for more details.

```JavaScript
var compiledTemplate = Emboss.render(precompiledTemplate, {message: 'Hello World!'});
document.body.innerHTML = compiledTemplate;
```

### Emboss.compile()
`Emboss.compile()` compiles a template.

```JavaScript
var compiledTemplate = Emboss.compile(template, {message: 'Hello World!'});
document.body.innerHTML = compiledTemplate;
```