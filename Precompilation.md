Precompilation is a means by which the use of templates can be made faster. This can be particularly useful for mobile devices.

There are two means by which a template can be precompiled.

### Individual Precompilation
Templates may be individually precompiled using `Emboss.precompile()`.

```JavaScript
var precompiledTemplate = Emboss.precompile(document.getElementById('template'));
```

The method expects one argument, being the source of a template. You can provide a [HTML `<script>` element](https://developer.mozilla.org/en/docs/Web/HTML/Element/script) containing a template source. Alternatively, you can provide a string representing a template source.

```JavaScript
var precompiledTemplate = Emboss.precompile('{{print message}}');
```

The method will return a precompiled template in the form of an anonymous function.

The `Emboss.render()` method accepts a precompiled template as its first argument. Its second argument is data in the form of an object.

```JavaScript
var compiledTemplate = Emboss.render(precompiledTemplate, {message: 'This template was precompiled!'});
```
This would output the following.

```HTML
This template was precompiled!
```

### Bulk Precompilation
It would be quite tedious to individually precompile the many templates which make up your project.

Luckily, Emboss makes it easy to precompile all of your templates in bulk.

All you need do is call `Emboss.bulkPrecompile()`. It does not expect any arguments.

The method will search through `<script>` elements in your page. It will only include elements which have their `type` attribute set to `text/x-html-emboss`, the [MIME type](https://developer.mozilla.org/en-US/docs/Glossary/MIME_type) of Emboss.

```HTML
<script type="text/x-html-emboss" id="template1">
	<h1>This template will be included for bulk precompilation.</h1>
</script>
<script type="text/x-html-emboss" id="template2" data-emboss-ignore="true">
	<h1>This template will be ignored for bulk precompilation.</h1>
</script>
<script type="text/x-html-emboss" id="template3">
	<h1>This template will also be included for bulk precompilation.</h1>
</script>
```
If you wish, you may exempt some templates from the bulk precompilation. This is simply achieved by assigning the `emboss-ignore` [data attribute](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/Using_data_attributes) to the relevant `<script>` elements, with the value of `"true"`.

```JavaScript
Emboss.bulkPrecompile();
```

Once the method has precompiled all of your templates, it will create a `precompiledTemplates.js` file which your browser will ask you to save. You can rename `precompiledTemplates.js` to whatever you wish.

In order to use `precompiledTemplates.js`, simply include it in your webpage as you would any other JavaScript file.

```HTML
<script type="application/javascript" src="./js/precompiledTemplates.js"></script>
```

You can have as many of these precompiled template files included in your page as you wish.

Precompiled template scripts will automatically integrate themselves into Emboss.

In order to retrieve a precompiled template included in a precompiled template script, simply call `Emboss.getPrecompiledTemplate()`. It expects its first argument to be the ID of the template you wish to retrieve.

```JavaScript
document.body.innerHTML = Emboss.render(Emboss.getPrecompiledTemplate('precompiledTemplate'), {message: 'This template was precompiled!'});
```

### How does it work?
In essence, when a template is precompiled, a JavaScript function is generated representing the template. This precompiled template can be provided to Emboss, which will return compiled HTML.