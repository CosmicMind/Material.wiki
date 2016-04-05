An ```enum``` list of values that are used within classes that support the ```cornerRadiusPreset``` property. 

```swift
public enum MaterialRadius {
	case None
	case Radius1
	case Radius2
	case Radius3
	case Radius4
	case Radius5
	case Radius6
	case Radius7
	case Radius8
	case Radius9
}
```

#### MaterialRadiusToValue

A helper function that converts ```MaterialRadius``` values to ```CGFloat``` values.

```swift
public func MaterialRadiusToValue(radius: MaterialRadius) -> CGFloat
```