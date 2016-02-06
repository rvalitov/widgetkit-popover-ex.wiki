# Installation
## For Joomla!
1. Download the [latest release](https://github.com/rvalitov/widgetkit-popover-ex/releases/latest) of the widget.
2. Extract the folder _popover_ex_ from the downloaded archive to _/administrator/components/com_widgetkit/plugins/widgets_, so that you will have a folder _/administrator/components/com_widgetkit/plugins/widgets/popover_ex_.

## For Wordpress
1. Download the [latest release](https://github.com/rvalitov/widgetkit-popover-ex/releases/latest) of the widget.
2. Extract the folder _popover_ex_ from the downloaded archive to _/wp-content/plugins/widgetkit/plugins/widgets_, so that you will have a folder _/wp-content/plugins/widgetkit/plugins/widgets/popover_ex_.

# Usage
The widget has built-in tooltips for all options, so, that it is quite easy to use it.

First of all you must create a widget by selecting it in the list:

![Popover widget](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-popover-ex/images/widget-popover-ex-list.jpeg)

You should select _Custom_ as a _Content Source_.

Then you should add one or more (content) items:
 
![Popover items content](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-popover-ex/images/halloween-content.jpeg)

For each item you need to specify:

* **Position** (_TOP_, _LEFT_) that defines the location of the toggle icon related to this icon. The values can be specified in percents (e.g. _10%_) or in pixels (e.g. _10px_). If you don't specify the dimensions then percents are used, i.e. value of _10%_ and _10_ are the same.
* **Content** by specifying _Content_, _Media_ or _Title_ fields (one or all of them).

Other fields are optional. Then you should add the main image that will be used as a background (it's the halloween image in the example below):

![Popover background](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-popover-ex/images/halloween-settings.jpeg)

Other settings are optional.

Finally you can add the widget to your web pages using the standard approach by adding the code:

```html
[widgetkit id="XX"]
```

The _XX_ is the ID of the widget you have created. 

# More information
Advanced usage examples and details are explained in the [Wiki section](https://github.com/rvalitov/widgetkit-popover-ex/wiki).