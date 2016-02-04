MaterialLayer is a lightweight CAShapeLayer used throughout Material. It is designed to easily take shape, depth, and animations. Below is an example demonstrating the ease of adding shape and depth to MaterialLayer.

![MaterialMaterialLayer](http://www.cosmicmind.io/MK/MaterialMaterialLayer.gif)

```swift
let diameter: CGFloat = 150
let point: CGFloat = UIScreen.mainScreen().bounds.width / 2 - diameter / 2
let materialLayer: MaterialLayer = MaterialLayer(frame: CGRectMake(point, point, diameter, diameter))
materialLayer.shape = .Circle
materialLayer.depth = .Depth2
		
UIImage.contentsOfURL(NSURL(string: "http://www.cosmicmind.io/CM/iTunesArtwork.png")!) { (image: UIImage?, error: NSError?) in
	if let v: UIImage = image {
		materialLayer.image = v
	} else {
		materialLayer.image = UIImage(named: "iTunesArtWork")
	}
}
		
// Add materialLayer to UIViewController.
view.layer.addSublayer(materialLayer)

// Add a rotate animation.
MaterialAnimation.delay(3) {
	materialLayer.animate(MaterialAnimation.rotate(3, duration: 3))
}
```