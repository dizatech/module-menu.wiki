This page provides the change log on new version release :

Latest release : 

[version 1.0.6](https://github.com/dizatech/module-menu/wiki/ChangeLog#version-106)

***

previous releases :

[version 1.0.5](https://github.com/dizatech/module-menu/wiki/ChangeLog#version-105)

[version 1.0.4](https://github.com/dizatech/module-menu/wiki/ChangeLog#version-104)

[version 1.0.3](https://github.com/dizatech/module-menu/wiki/ChangeLog#version-103)

[version 1.0.2](https://github.com/dizatech/module-menu/wiki/ChangeLog#version-102)

[version 1.0.1](https://github.com/dizatech/module-menu/wiki/ChangeLog#version-101)

[version 1.0.0](https://github.com/dizatech/module-menu/wiki/ChangeLog#version-100)

## version 1.0.0
Initial release, base structure :
* Create, edit and delete menu
* Add permission or rule to the specific menu
* Handling menu permissions

## version 1.0.1
* Added ModuleMenu alias in composer json (Moved to serviceProvider since v1.0.2)
* x-module-menu tag is now available for menu render

## version 1.0.2
* Added ModuleMenu alias to easily use by `\ModuleMenu::init('ModuleName')` 
* in modules service provider
* Removed ModuleMenu alias from composer json

## version 1.0.3
* Fixed module_menu table not found error (Bug Fix)
* changed module register input to dynamic module name (Bug Fix)

## version 1.0.4
* Separated module menus handler (type 'modules') and menu manager (type 'manager') tags
* Added default type to x-module-menu tag (default is 'manager')

## version 1.0.5
* Added vendor publish blades (now developer can change blades)

## version 1.0.6
* (BUG FIX) Fixed menus expand bug on menus child opening

***