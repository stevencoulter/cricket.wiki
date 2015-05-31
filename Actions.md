Actions are how user interaction maps to a method on the [[Component]] or [[Page]] that is rendering the template.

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