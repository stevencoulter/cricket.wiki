An _action_ request is the facility that directs a user action to a method on the component or page that is rendering the template.

```html
<button onclick="&lt;?= $cricket->call('save') ?>"&gt;Save</button>
```