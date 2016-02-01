MaterialLayer is a lightweight CAShapeLayer used throughout Material. It is designed to easily take shape, depth, and animations. Below is an example demonstrating the ease of adding shape and depth to MaterialLayer.

![MaterialMaterialLayer](http://www.cosmicmind.io/MK/MaterialMaterialLayer.gif)

```swift
let materialLayer: MaterialLayer = MaterialLayer(frame: CGRectMake(132, 132, 150, 150))
materialLayer.shape = .Circle
materialLayer.depth = .Depth2
		
UIImage.contentsOfURL(NSURL(string: "http://www.cosmicmind.io/CosmicMind.png")!) { (image: UIImage?, error: NSError?) in
	if let v: UIImage = image {
		materialLayer.image = v
	} else {
		materialLayer.image = UIImage(named: "CosmicMindAppIcon")
	}
}
		
// Add materialLayer to UIViewController.
view.layer.addSublayer(materialLayer)
		
// Add a rotate animation.
materialLayer.animate(MaterialAnimation.rotate(3, duration: 3))
```