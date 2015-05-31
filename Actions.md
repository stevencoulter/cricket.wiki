Actions are how user interaction maps to a particular method on the [[Component]] or [[Page]] that is rendering the template.  Actions are hierarchical, meaning that cricket first checks the component that is rendering the template call for the action method.  If the action method is not found, that component's parent are checked in order.  Finally, if none of the component tree contain the action method, the page housing the component is checked for the action method.

```html
<button onclick="<?= $cricket->call('save') ?>">Save</button>
```

```php
<?php

use cricket\core\Component;

class MyComponent extends Component {
    
    public function action_save() {
        /* Do Something */
    }
    ....
}
```