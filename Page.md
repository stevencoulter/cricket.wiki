Although a Page is capable of receiving messages, processing action requests, and more, I prefer to consider pages primarily as _collections of components_, while occasionally handling permissions and other high-level features that an installed [[Component]] may reference.

```php
<?php

use cricket\core\Page;

class MyPage extends Page {

}
```