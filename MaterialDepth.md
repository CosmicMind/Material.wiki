An ```enum``` list of values that are used within classes that support the ```depth``` property. 

```swift
public enum MaterialDepth {
	case None
	case Depth1
	case Depth2
	case Depth3
	case Depth4
	case Depth5
}
```

#### MaterialDepthType

A ```typealias``` that defines the tuple used for setting depth.

```swift
public typealias MaterialDepthType = (offset: CGSize, opacity: Float, radius: CGFloat)
```

#### MaterialDepthToValue

A helper function that converts ```MaterialDepth``` values to ```MaterialDepthType``` values.

```swift
public func MaterialDepthToValue(depth: MaterialDepth) -> MaterialDepthType
```