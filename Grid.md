### Overview

Grid is an extension of UIView that enables any collection of subviews to be managed in a flexible grid system, independent of other subviews that would need to be freely moving.

![MaterialGridSmallCardView](http://www.cosmicmind.io/MK/wiki/MaterialGridSmallCardView.png)
![MaterialGridSmallCardView](http://www.cosmicmind.io/MK/wiki/MaterialGridMediumCardView.png)
![MaterialGridSmallCardView](http://www.cosmicmind.io/MK/wiki/MaterialGridLargeCardView.png)

### Axis, Rows, and Columns

A Grid has a Vertical and Horizontal axis that is used to layout views using rows and columns, respectively. By default, there are 12 rows and 12 columns that make up a grid. Below is an example of accessing a view's grid system.

```swift
let view: UIView = UIView()

print(view.grid.rows) // Output: 12
print(view.grid.columns) // Output: 12
print(view.grid.axis.direction) // Output: Horizontal
```

### Inheritance

Every UIView instance starts off with a grid of size 12 x 12, rows x columns respectively. 
