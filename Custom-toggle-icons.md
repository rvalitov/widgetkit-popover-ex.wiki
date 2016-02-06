# Global Custom Icon
## Overview
The original [Popover widget](http://yootheme.com/demo/widgetkit/joomla/index.php/home/popover) has only a predefined list of icons that you can use in your widget. In this tutorial I will explain how to choose such icon from the list and how to use your own custom image as the toggle icon - this is a unique feature of this PopoverEx widget. 

The final PopoverEx widget will look like this:

![Halloween Popover](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-popover-ex/images/halloween.jpeg)

Here we use a custom _Eye_ icon that is semi-transparent. If the user moves the mouse cursor over the _Eye_ icon (or touches it if the website is accessed on tablet), then a related dropdown appears:

![Halloween Popover Dropdown](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-popover-ex/images/halloween-dropdown.jpeg)

## Settings Interface
You can define a toggle icon that will be used globally, i.e. as an icon for every popover item. This is done using the _Toggle Icon_ option on the _Popover_ tab:

![Popover background](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-popover-ex/images/halloween-settings.jpeg)

You can choose one of the predefined icons or you can use your own custom icon. In the last case you should choose _Custom_ as the _Toggle Icon_ (see the previous screenshot). If you do that, then you can customize the icon using the _Custom Toggle Icon Settings_ block where you can specify the size (in pixels or percents) of the icon and rules applied to the size (like minimum and maximum dimensions), so that you can make the icon look perfect on various devices with different screen size. 

If you select _Custom_ as the _Toggle Icon_, then you can also specify the image that will be used as the icon, in our case it's an image of an eye: 

![Eye icon](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-popover-ex/images/eye.png)

**Advice**: it's better to use an image that is not too small, e.g. an image that has a size at least 128 x 128 px, so that it can render with a proper high quality on large screens.

If you don't specify the custom image file, then the following built-in image of a pin will be used:

![Pin icon](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-popover-ex/images/pin.png)

We also specify the opacity here, it's set to value _0.5_ which means that the icon will be semi-transparent (50% of visibility). The opacity is a float number. Setting it to _0_ will make it completely transparent (invisible) and the value of _1_ means the icon is 100% opaque. 

**Animation**: when the icon becomes active (when the dropdown appears) then the icon is automatically animated to become opaque (the opacity is set to _1_).

## Content Interface
To make our example complete, I will show you the screenshot of the _Content_ interface of the widget:

![Popover items content](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-popover-ex/images/halloween-content.jpeg) 

There's nothing special here. You just need to define the location of each item (_LEFT_, _TOP_ positions) and add the related content (media, title, text).

## The Live Example
[Click here](https://dubaidance.com/blog/how-to-prepare-and-celebrate-halloween-in-dubai) to see the example above online on a real website.

# Unique Individual Custom Icons
## Overview
You may want to set a custom unique icon to each item of the PopoverEx widget. The following example shows a case where such approach is useful. We want to create a styled map with information about how the company is represented in different countries. We use a world map with country flags as toggle icons:

![Popover items content](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-popover-ex/images/individual-pins-example.jpeg) 

If the user moves the mouse cursor over the _flag_ icon (or touches it if the website is accessed on tablet), then a related dropdown appears (see the previous screenshot). 

## Settings Interface
First of all, you should set the _Toggle Icon_ option to _Custom_:

![Popover geo map](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-popover-ex/images/geo-map.jpeg)

You should also set the main popover image. We don't need to set the _Image_ field in the _Custom Toggle Icon Settings_ block, because we will define a dedicated icon for each popover item that is done through the _Content_ interface.

## Content Interface
You should define the location of each item (_LEFT_, _TOP_ positions) and add the related content (media, title, text). And the main option here is the _CUSTOM TOGGLE IMAGE_ that defines the image used for the icon of this item:

![Popover individual custom unique icons](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-popover-ex/images/individual-pins.jpeg)

## The Live Example
[Click here](https://pelandmeni.com/en/) to see the example above online on a real website. The widget is located in the middle of the page.
