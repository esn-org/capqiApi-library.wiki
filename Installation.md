In order to install this library, first we can clone directly the project in the desired folder of your server (or download locally and upload via SFTP or similar).
Then, we have to run `Composer` in order to get the dependencies of the code.
```
user$ cd path/to/library
user$ composer install 
```

If we don't have Composer installed in our server, we can run this in a local environment and later on upload that folder to the server via SFTP (or the preferred method).

Finally, once the library folder is successfully installed in the server, we have to load it in our code by calling the `autoload.php` file. Then, we can use the classes included in the library. This fragment of PHP code exemplifies how to do it.

```php
include __DIR__ . '/PATH_TO_FOLDER/vendor/autoload.php';

use \Capqi\CapqiApi;
use \Capqi\Auth\CapqiAuth;
```