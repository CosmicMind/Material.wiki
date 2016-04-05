An ```enum``` list of values that are used within classes that support the ```borderWidthPreset``` property. 

```swift
public enum MaterialBorder {
	case None
	case Border1
	case Border2
	case Border3
	case Border4
	case Border5
	case Border6
	case Border7
	case Border8
	case Border9
}
```

#### MaterialBorderToValue

A helper function that converts ```MaterialBorder``` values to ```CGFloat``` values.

```swift
public func MaterialBorderToValue(border: MaterialBorder) -> CGFloat
```