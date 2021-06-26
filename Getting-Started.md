Download the latest version of the framework and save/extract the files to the working directory of your project in a folder that is not accessable over the internet.

## Initialisation

In a private folder, that does not need to be the same as the one you put the framework files in, as long as you remember where they both are. This will serve as an initialisation file, so let's call it `init.php` but you can call it whatever you want.

Type in (or copy and paste) the following code.

```php
<?php

require_once __DIR__ . "/autoload.php";

use Softwayr\MVCFramework\App;

$app = new App();
```

What does the above code do?

Firstly, require_once the autoload file that came with the framework. Change the path to match where you put the `autoload.php` file.

Secondly for convenience, we use the App class from the framework then create an instance of the App class.

## Running the App

In order for the app to run, a publicly accessible file needs to be created called `index.php`.

Add the following code into that file. Remember to change the path to match where your file is located.

```php
<?php

require_once "../private/init.php";
```

At this stage, if you were to go to the web address of the app, there won't be anything appearing on the screen. We will add something later.