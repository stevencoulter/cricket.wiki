An _action_ request is the facility that directs a user action to a method on the component or page that is rendering the template.

```html
&lt;button onclick="&lt;?= $cricket->call('save') ?>"&gt;Save&lt;/button&gt;
```