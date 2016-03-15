A SearchBar is a fully featured search bar that supports orientation changes, background images, title and detail labels, both left and right UIControl sets, and status bar settings.

![MaterialSearchBarView](http://www.cosmicmind.io/MK/MaterialSearchBar.gif)

```swift
var image = UIImage(named: "ic_close_white")
		
let clearButton: FlatButton = FlatButton()
clearButton.pulseColor = MaterialColor.white
clearButton.pulseScale = false
clearButton.setImage(image, forState: .Normal)
clearButton.setImage(image, forState: .Highlighted)
		
image = UIImage(named: "ic_menu_white")
let menuButton: FlatButton = FlatButton()
menuButton.pulseColor = MaterialColor.white
menuButton.pulseScale = false
menuButton.setImage(image, forState: .Normal)
menuButton.setImage(image, forState: .Highlighted)
	
// Switch control.
let switchControl: MaterialSwitch = MaterialSwitch(state: .Off, style: .LightContent, size: .Small)
switchControl.buttonOnColor = MaterialColor.lightBlue.base

let searchBar: SearchBar = SearchBar()		
searchBar.statusBarStyle = .LightContent	
searchBar.delegate = self
searchBar.backgroundColor = MaterialColor.indigo.base
searchBar.placeholder = "Search"
searchBar.tintColor = MaterialColor.white
searchBar.textColor = MaterialColor.white
searchBar.placeholderTextColor = MaterialColor.white
searchBarView.textField.font = RobotoFont.regularWithSize(17)
		
searchBar.clearButton = clearButton
searchBar.leftControls = [menuButton]
searchBar.rightControls = [switchControl]
		
view.addSubview(searchBar)
```