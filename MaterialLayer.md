MaterialLayer is a subclass of [CAShapeLayer](https://developer.apple.com/library/ios/documentation/GraphicsImaging/Reference/CAShapeLayer_class/) with additions that simplify the management of images, shadows, borders, shape, radius, and animations. It is composed of a base layer, and an additional layer, called the visualLayer. The composition allows for masking the bounds of the layer while supporting shadows without conflict.

For example, you can clip an image and apply a shadow easily using a MaterialLayer. 

![MaterialMaterialView](http://www.cosmicmind.io/MK/MaterialMaterialView.gif)

```swift
let materialLayer: MaterialLayer = MaterialLayer(frame: CGRectMake(100, 100, 300, 300))
materialLayer.image = UIImage(named: "CosmicMind")
materialLayer.shape = .Circle
materialLayer.depth = .Depth1
```

#### Example Project

* [MaterialLayer](https://github.com/CosmicMind/Material/tree/master/Examples/Programmatic/MaterialLayer)

## Creating a Layer

Create a ```MaterialLayer``` and add it to the view.layer hierarchy: 

```swift
var materialLayer: MaterialLayer = MaterialLayer(frame: CGRectMake(x, y, width, height))
view.layer.addSublayer(materialLayer)
```

## Image

Material Layer supports the ```image``` property. It is a convenience property that sets the visualLayer's ```contents``` property. This is what allows the image to be clipped while allowing for a shadow to be displayed. 

```swift
materialLayer.image = UIImage(named: "CosmicMind")
```

#### contentsGravityPreset

The ```contentsGravityPreset``` property is an ```enum``` of type [MaterialGravity](https://github.com/CosmicMind/Material/wiki/MaterialGravity). It determines how content should be aligned within the visualLayer's bounds.

> Default: .ResizeAspectFill

```swift
materialLayer.contentsGravityPreset = .TopLeft
```

## Borders

MaterialLayer adds a helper method ```borderWidthPreset``` that simplifies the management of border widths throughout your codebase.  

#### borderWidthPreset

The ```borderWidthPreset ``` property is of type [MaterialBorder](https://github.com/CosmicMind/Material/wiki/MaterialBorder), which is an ```enum``` supported property that sets the value of the ```borderWidth``` property.

> Default: .None

```swift
materialLayer.borderWidthPreset = .Border3
```

## Position & Dimension

To help manage the position and dimension of a MaterialLayer, the ```x```, ```y```, ```width```, and ```height``` properties were added. They are wrappers around the ```frame.size``` and ```frame.origin``` properties of a layer.

#### x

The ```x``` property wraps the ```frame.origin.x``` property.

```swift
materialLayer.x = 50
```

#### y

The ```y``` property wraps the ```frame.origin.y``` property.

```swift
materialLayer.y = 50
```

#### width

The ```width``` property wraps the ```frame.size.width``` property.

```swift
materialLayer.width = 200
```

#### height

The ```height``` property wraps the ```frame.size.height``` property.

```swift
materialLayer.height = 200
```

## Shape

MaterialLayer supports the ```shape``` property, which is of type [MaterialShape](https://github.com/CosmicMind/Material/wiki/MaterialShape). When the shape property is set, the MaterialLayer's shape is maintained when the ```width``` or ```height``` properties are updated. 

> Default: .None

```swift
materialLayer.shape = .Circle
materialLayer.width = 400
```

When you apply the example code above, the ```materialLayer``` shape is still a circle, even though the ```width``` (diameter) has changed. 

## Depth

MaterialLayer supports the ```depth``` property, which is of type [MaterialDepth](https://github.com/CosmicMind/Material/wiki/MaterialDepth). When the depth property is set, a shadow is placed along the path that defines the layer. If an image is used, and the the ```alpha``` channel is 0, the shadow takes on the path of the image. By default the shadow path is set using the ```shadowPathAutoSizeEnabled``` property.

> Default: .None

```swift
materialLayer.depth = .Depth3
```

#### shadowPathAutoSizeEnabled

The ```shadowPathAutoSizeEnabled``` property tells the MaterialLayer to automatically adjust the shadow path during animations, transitions, or size changes. By default, the property is set to ```true```. Set the property to ```false``` to not automatically set the path, while maintaining the shadow value set by the ```depth``` property.

> Default: true

## Radius

MaterialLayer supports the ```cornerRadiusPreset``` property, which is of type [MaterialRadius](https://github.com/CosmicMind/Material/wiki/MaterialRadius). The cornerRadiusPreset property is a helper property that sets the ```cornerRadius``` of a layer. Rather than manage ```CGFloat``` values, using the MaterialRadius ```enum``` simplifies the maintenance and readability of code.

> Default: .None

```swift
materialLayer.cornerRadiusPreset = .Radius5
```