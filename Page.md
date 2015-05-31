Although a Page is capable of receiving messages, processing action requests, and more, I prefer to consider pages primarily as _collections of components_, while occasionally handling permissions and other high-level features that an installed [[Component]] may reference.

## Basic Pages

Like [[Component]], Page is an extension of [[Container]] and requires that the render() method be implemented by the user.  If we believe that the Page represents a collection of components, it is then duty of the page to determine the graphical layout of those components.  Although renderJSON, renderToString, and renderFunction are allowable, Page classes most commonly render templates that are extensions of the [[Application]]'s base template.  See [[Templating]] for more information.  To construct a simple page, we can write the following extension to Page

```php
<?php

use cricket\core\Page;

class MyPage extends Page {

    public function renderTemplate() {
        $this->renderTemplates('templates/_MyPage.php',array(
        ));
    }
}
```

along with the following base template, let's call it Base.php

```html
<html>
    <head>
        ...
    </head>
    <body>
        <? $tpl->block('content') ?>
    </body>
</html>
```