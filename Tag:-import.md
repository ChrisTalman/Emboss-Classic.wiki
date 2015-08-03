The `import` tag allows for templates to be imported into templates.

Additionally, a context may be optionally defined, such that expressions may be relative to this context within the imported template.

### Syntax
```HTML
{{import 'templateID'}}
```
Optionally, a context may be defined.

```HTML
{{import 'templateID' context contextExpression}}
```

### Simple Example
As an example, we have a template outputting a series of comments.
```HTML
<ul>
	{{for comment in comments}}
		<li>{{print comment.message}}</li>
	{{/for}}
</ul>
```

We can make this template easier to manage by placing the comment part of the template into its own template.
```HTML
<li>{{print comment.message}}</li>
```

Now that we have our comment template, we can import it into the main template.
```HTML
<ul>
	{{for comment in comments}}
		{{import 'commentTemplate'}}
	{{/for}}
</ul>
```
```JavaScript
{comments: [{message: 'Hello!'}, {message: 'Hey!'}, {message: 'Hi!']}
```

Given the above data object, the main template would output the following.
```HTML
Hello!
Hey!
Hi!
```

### Context Example
Extending the previous example, we might want to use the comment template in several distinct contexts.

For whatever reason, comment data may not always be exposed through the `comment` identifier.

Rather than writing several templates with different identifiers representing comment data, we can simply assign a context to an imported template.

From the perspective of the imported template, it is essentially agnostic as to the source of its comment data.

First, we would alter the main template as follows.
```HTML
<ul id="commentsList">
	{{for comment in comments}}
		{{import 'commentTemplate' context comment}}
	{{/for}}
</ul>
```

Next, we would alter the comment template in the following manner.
```HTML
<li>{{print message}}</li>
```

Given the same data object as used in the previous example, the template would output the following.
```HTML
Hello!
Hey!
Hi!
```

However, we could now add another comment to the list through JavaScript, using the same comment template that the main template uses.

```JavaScript
var commentsList = document.getElementById('commentsList');
var newComment = Emboss.render(document.getElementById('commentTemplate'), {message: 'Yo!'});
commentsList.innerHTML += newComment;
```

The page would now show the following.
```HTML
Hello!
Hey!
Hi!
Yo!
```

### Scope Warning

It is important to note that Emboss incorporates standard JavaScript scoping. In other words, the variables exposed by `contextExpression` will be accessible by other tags in the template after the imported template has completed.

As always in JavaScript, be aware of your scope and make efforts to avoid conflicts.