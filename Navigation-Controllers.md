There are currently 4 different Navigation Controllers that each offer their own features. The controllers can be used individually, or together. 

**SideNavigationController**

The SideNavigationController offers 3 bodies to display content: mainViewController, leftViewController, and rightViewController.

![MaterialSideNavigationController](http://www.cosmicmind.io/MK/wiki/MaterialSideNavigationController.png)

*MainViewController*

The mainViewController must always exist, and has a facility for transitioning between view controllers using the `transitionFromMainViewController` method. Using this method is as easy as passing a UIViewController in its first parameter. 

```swift
sideNavigationController?.transitionFromMainViewController(InboxViewController())
```

There are further parameters that allow for animations, completions, etc... to be set when transitioning between view controllers. 

*LeftViewController and RightViewController*

The leftViewController and rightViewController can be set only once. To make them dynamic, you would need to use another *Navigation Controller* as its view controller.

**ToolbarController**

The ToolbarController offers a Toolbar along side the ability to manage two UIViewControllers, the *mainViewController* and the *floatingViewController*.

![MaterialToolbarController](http://www.cosmicmind.io/MK/wiki/MaterialToolbarController.png)

*MainViewController*

The mainViewController is like the SideNavigationController's mainViewController, and has a transitionFromMainViewController method that transitions from view controller to view controller in the body portion of the ToolbarController.

*FloatingViewController* 

The floatingViewController is a modalViewController and when set, it pops over MainViewController and Toolbar. Setting that value is like so:

```swift
toolbarController?.floatingViewController = InboxViewController()
```

To close and hide the floatingViewController set it to nil, like so.

```swift
toolbarController?.floatingViewController = nil
```

**SearchBarController**

The SearchBarController offers a single transitioning mainViewController, as well, has a SearchBarView at the top. Transitioning the mainViewController is like so:

![MaterialSearchBarController](http://www.cosmicmind.io/MK/wiki/MaterialSearchBarController.png)

```swift
sideNavigationController?.transitionFromMainViewController(InboxViewController())
```

**MenuViewController**

The MenuViewController is another controller that has a mainViewController, which takes the entire screen. Floating above it, is a MenuView that is used to transition between mainViewControllers.

![MaterialMenuViewController](http://www.cosmicmind.io/MK/wiki/MaterialMenuViewController.png)

```swift
menuViewController?.transitionFromMainViewController(InboxViewController())
```

**Final Notes**

These Navigation Controllers can be used in any combination and any amount of times creating a robust and intricate stack of controllers that act like one. 

