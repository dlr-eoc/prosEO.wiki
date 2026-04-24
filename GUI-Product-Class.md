## Product Class

The product classes are listed here:

![product-class](https://github.com/dlr-eoc/prosEO/raw/master/src/images/GUI-product-class-2.0.0.png)

There are some possibilities to select a subset of products:
* _Product Class_: A multiple selection list to mark the product classes to show.
* _Processor Class_: A multiple selection list to mark the processor classes used to create products of a product class.
* _Level_: Show product classes of a level selected in this list.
* _File Class_: Select one of the defined file classes. The 'empty' selection means all.
* _Visibility_: Select the visibility of product classes to show.

Pressing the `Show Product Class` button activates the selection.

**ID**: List of product class ids. The '+' sign open the product class details, '-' close it.

[Product Classes, Selection Rules and Products](https://github.com/dlr-eoc/prosEO/wiki/Data-Model-Reference#product-classes-selection-rules-and-products) describes most of the columns. Additional there are:

**Enclosing Class**: Link to the enclosing product class if this is a component of it.

**Component Classes**: Links to the component product classes.

**Selection Rules**: The selection rules to find input products. They are grouped by mode and configured processor. 
