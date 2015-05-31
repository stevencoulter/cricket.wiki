Components are the fundamental building blocks of cricket.  They define a self-contained section of content that can be updated independently of any other Components on a [[Page]].  Components only have a single method that the user is required to implement, the render method.  Any amount of data can be rendered.

## Template Rendering

```php
<?php

use cricket\core\Component;

class MyComponent extends Component {

    public function render() {
        $this->renderTemplate('templates/_MyComponent.php',array(
            'title' => 'Some Title',
            'description' => 'Some Description'
        ));
    }
}
```