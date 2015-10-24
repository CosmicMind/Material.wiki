### sideNavigationViewController

```swift
public var sideNavigationViewController: SideNavigationViewController?
```

### userInteractionEnabled

```swift
public var userInteractionEnabled: Bool
```

### backdropOpacity

```swift
public var backdropOpacity: CGFloat = 0.5
```

### backdropColor

```swift
public var backdropColor: UIColor?
```

### isLeftContainerOpened

```swift
public var isLeftContainerOpened: Bool
```

### init

```swift
public required init?(coder aDecoder: NSCoder)
```

### init

```swift
public override init(nibName nibNameOrNil: String?, bundle nibBundleOrNil: NSBundle?)
```

### init

```swift
public convenience init(mainViewController: UIViewController, leftViewController: UIViewController)
```

### setLeftViewControllerWidth

```swift
public func setLeftViewControllerWidth(width: CGFloat, hidden: Bool, animated: Bool)
```

### toggleLeftViewContainer

```swift
public func toggleLeftViewContainer(velocity: CGFloat = 0)
```

### openLeftViewContainer

```swift
public func openLeftViewContainer(velocity: CGFloat = 0)
```

### closeLeftViewContainer

```swift
public func closeLeftViewContainer(velocity: CGFloat = 0)
```

