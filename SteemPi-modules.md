SteemPi modules
======

SteemPi offers a modular system with which it is possible to adapt and extend SteemPi to your own needs.
The module folder is located in the root directory of SteemPi (`/modules/`).

How does the Modulesystem work?
------

The SteemPi module system is, in principle, a HTML iframe. In this frame, the modules are displayed, in addition there are different APIs and interfaces which can be accessed.

The module system reads out all modules and creates the various menu items for this purpose. If a menu item is selected by the user, the appropriate module is displayed in the iframe.

A module is basically a separate website in the SteemPi interface. Any developer who is skilled in web techniques can expand SteemPi.

SteemPi modules
------

To create a new module, simply create a new folder in the `/modules/` folder. In SteemPi the following commands would be necessary:


```
cd /var/www/html/modules

mkdir myNewModule
```

A SteemPi module consists of at least two files.

```
index.php
module.json
```
index.php
------

Is in principle the content of your module. The index.php can contain everything you want. We recommend first to include an HTML basic construction in the index.php.

Since this is a PHP file, PHP can also be used here.


module.json
------

The module.json is the interface where and how your module is integrated. Here you can define various things, in which menu the module should be displayed (left or top), which settings it might bring along and some more.

** Example of a module.json **

```
{
  "title": "Steemit Feed",
  "leftMenu": {
    "icon": "fa fa-home",
    "text": "Feed",
    "color": "#3498db"
  }
}
```

### Possible entries in the SteemPi module.json

- title
- LeftMenu
- topMenu
- settings

**title** = title of the module, will use for the settings

**leftMenu** = Optional, the module is displayed in the left menu

**topMenu** = If optional, the module is displayed in the upper menu

**settings** = Is optional, the settings for the module