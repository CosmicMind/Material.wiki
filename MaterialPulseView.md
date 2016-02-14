MaterialPulseView is at the heart of all pulse animations. Any view that subclasses MaterialPulseView instantly inherits the pulse animation with full customizability. Below is an example of using MaterialPulseView.

![MaterialMaterialPulseView](http://www.cosmicmind.io/MK/MaterialMaterialPulseView.gif)

```swift
let point: CGFloat = (UIScreen.mainScreen().bounds.width - 150) / 2
		
let pulseView: MaterialPulseView = MaterialPulseView(frame: CGRectMake(point, point, 150, 150))
pulseView.image = UIImage(named: "Graph")
pulseView.shape = .Square
pulseView.depth = .Depth1
pulseView.cornerRadiusPreset = .Radius3
		
// Add pulseView to UIViewController.
view.addSubview(pulseView)

// Trigger the pulse animation.
MaterialAnimation.delay(2) {
	pulseView.pulse()
}
```