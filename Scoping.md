Every Emboss template enjoys its own scope. The scope is populated by the data object provided to the template during render.

Tags have access to both the **template scope** and the **global scope**. Having access to the global scope means that tags can make use of [JavaScript's standard library](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects), in addition to anything else declared in the global scope, such as variables or functions.

By default, Emboss enables **strict scoping**. Strict scoping makes it such that variables created by tags such as [`for`](./Tag:-for) and [`import`](./Tag:-import) are only accessible by other tags within their **block scope**.

```HTML
<h1>Template Scope</h1>
{{for item in items}}
	<h2>For Tag Block Scope</h2>
	{{print item}}
{{/for}}
<h1>Returned to Global Scope</h1>
{{print item}}
```

With strict scoping enabled, the above template would fail to render, as `item`, on the final line, would be undefined.

With strict scoping disabled, the above template would render successfully. This is because, to quote the Mozilla JavaScript [documentation concerning `var`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/var):

> The scope of a variable declared with var is its current execution context, which is either the enclosing function or, for variables declared outside any function, global.

With strict scoping enabled, Emboss organises compiled templates in such a way that this behaviour of `var` is avoided. Instead, variables created by tags such as [`for`](./Tag:-for) and [`import`](./Tag:-import) can only be accessed from within their block scope.

Strict scoping can be enabled or disabled by setting the `strictScoping` property of Emboss.

```JavaScript
// Enable Strict Scoping
Emboss.strictScoping = true;

// Disable Strict Scoping
Emboss.strictScoping = false;
```

As previously stated, strict scoping is enabled by default.

Concerning precompiled templates, once a template is precompiled, altering `Emboss.strictScoping` will have no effect upon it. If you wish the strict scoping of a precompiled template to change, you will need to precompile it again, having set `Emboss.strictScoping` to the desired state.