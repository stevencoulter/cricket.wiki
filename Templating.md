[[Page]]s and [[Component]]s are capable of rendering templates.  Templates can follow a separate inheritance path than the PHP classes.

[[_TOC_]]

# Basic Concepts

[[Page]]s and [[Component]]s are abstract classes which are required to implement a render() method.  The most common case of this is template rendering.

```php
<?php

use cricket\core\Page;

class MyPage extends Page {

    public function render() {
        $this->renderTemplate('templates/_MyComponent.php',array(
            'title' => 'Some Title',
            'description' => 'Some Description'
        ));
    }
}
```

A template for this page would then look something like

```html
<h2><?= $title ?></h2>
<p><?= $description ?></p>
```
