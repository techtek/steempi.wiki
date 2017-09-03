SteemPi folder structure
======

The folder structure is structured as follows

- app/
- etc/
- ledscript/
- misc/
- modules/
- vendor/

app
------

The app folder includes the GUI of SteemPi. SteemPi is mainly written in web languages. PHP, HTML, CSS and little bit of JavaScript.

etc
------

The etc folder includes the config files. Each module has its own setting file. The main config of SteemPi can be found in config,ini.php.
All config files ends with .php and not with .ini and at every ini file you can find `;<?php exit; ?>` at the top. This is for safety reasons.

ledscript
------

The ledscript folder includs the GPIO LED script. This folder is deprecated, in the near future, we will offer an API to address the individual GPIO.


misc
------
In the misc folder you can find akternative stuff. Like 3D models to print your own SteemPi Case and similar things.

vendor
------

The vendor folder includes the PHP libraries, which SteemPi uses. This folder is variable and  is used by composer. Composer is an PHP dependency manager, for more information, please visit https://getcomposer.org/


