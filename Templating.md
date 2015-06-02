[[Page]]s and [[Component]]s are capable of rendering templates.  Templates can follow a separate inheritance path than the PHP classes.

[[_TOC_]]

# Basic Concepts

## Rendering

[[Page]]s and [[Component]]s are abstract classes which are required to implement a render() method.  The most common case of this is template rendering.

```php
<?php

use cricket\core\Page;

class MyPage extends Page {

    public function render() {
        $this->renderTemplate('templates/_MyPage.php',array(
            'title' => 'Some Title',
            'body' => 'Some Content'
        ));
    }
}
```

renderTemplate takes an associative array of parameters, and the keys of this array become variables that the template can use.

```html
<html>
    <head>
        <title>
            <?= $title ?>
        </title>
    </head>
    <body>
        <p>
            <?= $body ?>
        </p>
    </body>
</html>
```

If your template variable is iterative, it is common practice to use PHP's alternative syntax in the template files

```html
<? foreach ($things as $thing): ?>
    <h2><?= $thing ?></h2>
<? endforeach; ?>
```

## Locality

`a b c`
> MyPage/<br>
>    templates/<br>
>        _MyPage.php<br>
> MyPage.php