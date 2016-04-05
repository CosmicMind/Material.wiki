An ```enum``` list of values that are used within classes that support the ```contentsGravityPreset``` property. 

```swift
public enum MaterialGravity {
	case Center
	case Top
	case Bottom
	case Left
	case Right
	case TopLeft
	case TopRight
	case BottomLeft
	case BottomRight
	case Resize
	case ResizeAspect
	case ResizeAspectFill
}
```

#### MaterialGravityToValue

A helper function that converts ```MaterialGravity``` values to ```String``` values.

```swift
public func MaterialGravityToValue(gravity: MaterialGravity) -> String
```