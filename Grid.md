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

### Layout

![MaterialGridSplitViewHorizontal](http://www.cosmicmind.io/MK/wiki/MaterialGridSplitViewHorizontal.png)

To layout a view within a gird, use either the rows or columns property that matches the axis direction set by the parent view.

```swift
let labelA: UILabel = UILabel()
labelA.text = "A"
labelA.textAlignment = .Center
labelA.backgroundColor = MaterialColor.yellow.lighten3
labelA.grid.columns = 6

let labelB: UILabel = UILabel()
labelB.text = "B"
labelB.textAlignment = .Center
labelB.backgroundColor = MaterialColor.green.lighten3
labelB.grid.columns = 6

view.addSubview(labelA)
view.addSubview(labelB)
view.grid.views = [labelA, labelB]
```  

By default, a view's grid has an axis direction of Horizontal. To align vertically, set the view.grid.axis.direction property to Vertical and switch from using a subview's grid.columns property to a grid.rows property.

![MaterialGridSplitViewHorizontal](http://www.cosmicmind.io/MK/wiki/MaterialGridSplitViewVertical.png)

```swift
labelA.grid.rows = 6
labelB.grid.rows = 6
view.grid.axis.direction = .Vertical
``` 

### Inheritance

Every UIView instance starts off with a grid of size 12 rows x 12 columns. A subview that is managed by a parent grid inherits its size based on how many rows or columns it occupies.