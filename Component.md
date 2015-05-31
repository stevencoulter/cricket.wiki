Components are the fundamental building blocks of cricket.  They define a self-contained section of content that can be updated independently of any other Components on a [[Page]].  Components only have a single method that the user is required to implement, render.  Any amount of data can be rendered.

[[_TOC_]]

## Template Rendering

The most common implementation of render is done through templates.  The renderTemplate method requires a template name and optionally an associative array of arguments.  The keys of the array will become the variable names in the template file.  Please refer to the [[Templating]] section to learn about where template files are stored. A component using renderTemplate is shown below.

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

A template for this component could look something like

```html
<h2><?= $title ?></h2>
<p><?= $description ?></p>
```

The user would then see

```
<h2>Some Title</h2>
<p>Some Description</p>
```