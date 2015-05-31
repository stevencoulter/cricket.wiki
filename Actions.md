An _action_ request is the facility that directs a user action to a method on the [[Component]] or [[Page]] that is rendering the template.

```html
<button onclick="<?= $cricket->call('save') ?>">Save</button>
```