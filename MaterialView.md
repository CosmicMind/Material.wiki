MaterialView is the base UIView class used throughout Material. Like MaterialLayer, it is designed to easily take shape, depth, and animations. The major difference is that MaterialView has all the added features of the UIView class. Below is an example of setting a MaterialView's cornerRadius, shape, and depth.

![MaterialMaterialView](http://www.cosmicmind.io/MK/MaterialMaterialView.gif)

```swift
let point: CGFloat = (UIScreen.mainScreen().bounds.width - 150) / 2
		
let materialView: MaterialView = MaterialView(frame: CGRectMake(point, point, 150, 150))
materialView.image = UIImage(named: "CosmicMind")
materialView.shape = .Circle
materialView.depth = .Depth2
		
// Add materialView to UIViewController.
view.addSubview(materialView)
```