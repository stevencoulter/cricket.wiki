A [[Static Component]] is useful whenever the the same structure of information is to be displayed multiple times on the same [[Page]] with different pieces of information.  One example is when several different instances are being displayed on the same [[Page]], with each instance rendering the same template.

# Usage

## Installation

Like a regular [[Component]], a [[Static Component]] is created as an extension of the cricket core class.  The major difference is that instead of the render() method, the [[Static Component]] has a renderStatic() method which takes a single argument (the data being passed into the component at run-time).

```php
use cricket\core\StaticComponent

class MyStaticComponent extends StaticComponent {

  public function renderStatic($inData) {
    /* Process $inData */
    $this->renderTemplate('templates/_StaticComponent.php',array(
      /* Results from processing $inData */
    ));
  }
}
```

## Synchronous Rendering

## Asynchronous Rendering