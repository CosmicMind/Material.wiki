Material is a growing project and will encounter changes throughout its development. It is recommended that the Changelog be reviewed prior to updating versions.

## 1.34.0 (In Development)

* Added App example project in Examples/Programmatic.
* Added ControlView.
* Added StatusBarView.
* NavigationViewController is now NavigationBarViewController.
* Added StatusBarViewController.
* Added SearchBarViewController.
* MaterialSwitch now supports setting the "on", "selected", "highlighted", and "switchState" properties to toggle the state of the control. 
* MaterialSwitch now supports setOn(on: Bool, animated: Bool) method to switch the state of the control. 
* MaterialSwitch now supports 'on', 'highlighted', 'selected', 'state', and 'switchState' public mutators.
* MaterialSwitchDelegate updated 'materialSwitchStateChanged' delegation method to only pass a reference to the control, rather than control and state value. 
* Added MenuViewController.
* SideNavigationBarViewController is now SideNavigationViewController.
* UIViewController Optional property sideNavigationBarViewController is now sideNavigationViewController.
* Added TextField placeholderTextColor property to set the placeholder text color. 
* TextField detailLabel property hides automatically when typing.
* TextField now supports a custom clear UIButton by setting the clearButton property.
* Removed SideNavigationViewcontroller example project. Refer to the App example project for an updated demo.

## 1.33.2 

* Updated SerchBarView Example.

## 1.33.1

* A rotation issue is fixed when in landscape mode and toggling the SideNavigationViewController, where the statusBar would drop down and go over the NavigationBarView text.

## 1.33.0

* Added MaterialSwitch UIControl component with example projects in the Examples/Programmatic directory.
* MaterialEdgeInsetPreset is now MaterialEdgeInset.
* MaterialRadius preset values are now supported through the cornerRadiusPreset property. The cornerRadius property now supports CGFloat values directly.
* Updated TableCardView example. 
* Added SearchBarView.
* Updated NavigationBarView API.
* Added NavigationViewController.
* Updated TextField and TextView issue, where letters such as "y g p" would not display correctly. 
* MaterialButton has updated contentInsetPreset to contentEdgeInsetsPreset.
* Added MaterialTableViewCell with pulse animation.
* Updated SideNavigationViewController example project.

## 1.32.2

* Fixed an issue with MenuView, where outside views were not detected when touched.
* Updated API to reference views.

## 1.32.1

* MenuView wraps a Menu with a MaterialPulseView to ease the use of laying out menus, as well as, provide a more robust approach to Menus. 
* Menus now hold an array of UIViews, allowing any UIView to be animated with Menu.
* The borderWidth property for Material views no longer uses an enum MaterialBorder type. It now supports the CGFloat type.

## 1.32.0

* CardView and ImageCardView no longer support the detailLabel property. Now, a detailView property has been added to allow any UIView, including UILabel to be added in the detail area. 

## 1.31.6

* Grid now supports management of rows and columns in a single mapping. 
* Updated Grid examples.

## 1.31.5

* Updated README.

## 1.31.4

* Updated Grid Example.
* Updated README.

## 1.31.3

* Updated Material usage description. 

## 1.31.2

* Introducing Material Grid. A flexible grid system to handle complex layouts.
* Default depth is now .Depth1.

## 1.31.1

* Added two more examples using Menu. 

## 1.31.0

* Added a new component, Menu!
* A Menu manages a group of UIButtons that may be animated open in the Up, Down, Left, and Right directions. The animations are fully customizable.

## 1.30.2

* Fixed an issue where toggling the SideNavigationViewController enabled property caused the 'left' and 'right' view to stop responding to pan gestures.

## 1.30.1

* Updated MaterialView example.

## 1.30.0

* Updated pulse animation to be a wave.
* Added `pulse` method to programmatically trigger the pulse animation. 
* Updated examples to reflect pulse changes. 
* Updated README to reflect pulse changes. 
* Removed `pulseFill` and `spotlight` from pulse animatable views as they are no longer needed. 

## 1.29.4

* Some minor updates to the internal references used for animations. 
* Removed Task example to its own repository. 

## 1.29.3

***This update is recommended.***

* Major update to SideNavigationViewController internals and animation. 
* Added an additional duration parameter to setLeftViewWidth with animation and setRightViewWidth with animation. 

## 1.29.2

***This is a recommended update.***

* Updated internal animations to handle UIView animations correctly. 
* Updated SideNavigationViewController to allow quick swipe to close. 
* Updated SideNavigationViewController to not block view touches when tap gesture is triggered. 
* Updated workspace reference to Material project. 

## 1.29.1

* To remove deprecated warnings, and provide an overall better solution, UIImage now utilizes NSURLSession for asynchronous image loading. 
* The MaterialLayer example project demonstrates this feature update. 

## 1.29.0

* SideNavigationViewController now supports the Right position for View Controllers. 
* SideNavigationViewController API updates should be reviewed from the Class file. 

## 1.28.1

* Updated README.

## 1.28.0

* Updated framework name to Material to avoid conflicts with other frameworks.
* Updated default TextField animation distance for titleLabel to 8.
* Updated default TextView animation distance for titleLabel to 8.

## 1.27.14

* The SideNavigationViewController example project has been updated. 
* Updated README. 

## 1.27.13

* An updated SideNavigationViewController example has been added to the Examples Programmatic directory. It includes a fresh new look and a reusable template for your applications.

## 1.27.12

* Updates to the TextView and TextField were made to follow Google's spacing guidelines.
* An issue with setting the TextView or TextField's text property has been fixed, where the title label was not being displayed when setting the text property.
* Additional updates were made to many of the example projects.

## 1.27.11

* Updated License Format.

## 1.27.10

* Updated License Format.

## 1.27.9

* Material is moving to a BSD license.

Copyright (C) 2015 - 2016, Daniel Dahan and CosmicMind, Inc. http://cosmicmind.io. All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

Redistributions of source code must retain the above copyright notice, this

list of conditions and the following disclaimer.

Redistributions in binary form must reproduce the above copyright notice,
this list of conditions and the following disclaimer in the documentation
and/or other materials provided with the distribution.

Neither the name of Material nor the names of its
contributors may be used to endorse or promote products derived from
this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## 1.27.8

* Added @objc to TextView and TextViewDelegate to eliminate conflicts when using swift within an Objective-C project.

## 1.27.7

* Fixed an issue where the optional TextView.text property was being accessed and throwing an error when used in combination with Objective-C.

## 1.27.6

* Updated TextView internals to avoid optimization build issue with Carthage.

## 1.27.5

* Updated icon set in example projects.
* Updated Resources folder with latest graphics.
* Updated README.

## 1.27.4

* Removed the File Class.

## 1.27.3

* Updated README to correct TextField example.

### 1.27.2

#### TextField

* **titleLabelTextColor** is now **titleLabelColor**.
* **titleLabelActiveTextColor** is now **titleLabelActiveColor**.
* **detailLabelActiveTextColor** is now **detailLabelActiveColor**.

#### TextView

* **titleLabelTextColor** is now **titleLabelColor**.
* **titleLabelActiveTextColor** is now **titleLabelActiveColor**.

## 1.27.1

* Updated README to include Changelog link.

## 1.27.0

#### MaterialTheme

* Has been removed completely.

#### MaterialEdgeInsets

* **MaterialEdgeInsets** is now **MaterialEdgeInsetPreset**.

#### CaptureView

* **contentInsets** is now **contentInsetPreset**.
* **contentInsetsRef** is now **contentInset**.

#### CardView

* **dividerInsets** is now **dividerInsetPreset**.
* **dividerInsetRef** is now **dividerInset**.
* **contentInsets** is now **contentInsetPreset**.
* **contentInsetsRef** is now **contentInset**.
* **titleLabelInsets** is now **titleLabelInsetPreset**.
* **titleLabelInsetsRef** is now **titleLabelInset**.
* **detailLabelInsets** is now **detailLabelInsetPreset**.
* **detailLabelInsetsRef** is now **detailLabelInset**.
* **leftButtonsInsets** is now **leftButtonsInsetPreset**.
* **leftButtonsInsetsRef** is now **leftButtonsInset**.
* **rightButtonsInsets** is now **rightButtonsInsetPreset**.
* **rightButtonsInsetsRef** is now **rightButtonsInset**.

#### ImageCardView

* **dividerInsets** is now **dividerInsetPreset**.
* **dividerInsetRef** is now **dividerInset**.
* **contentInsets** is now **contentInsetPreset**.
* **contentInsetsRef** is now **contentInset**.
* **titleLabelInsets** is now **titleLabelInsetPreset**.
* **titleLabelInsetsRef** is now **titleLabelInset**.
* **detailLabelInsets** is now **detailLabelInsetPreset**.
* **detailLabelInsetsRef** is now **detailLabelInset**.
* **leftButtonsInsets** is now **leftButtonsInsetPreset**.
* **leftButtonsInsetsRef** is now **leftButtonsInset**.
* **rightButtonsInsets** is now **rightButtonsInsetPreset**.
* **rightButtonsInsetsRef** is now **rightButtonsInset**.

#### MaterialButton

* **shrink** is now **shrinkAnimation**.

#### MaterialLabel

* **wrapped** is no longer an Optional.
* **contentsScale** is no longer an Optional.

#### MaterialPulseView

* **shrink** is now **shrinkAnimation**.
* **updatedPulseLayer** is now **updatePulseLayer**.

#### NavigationBarView

* **contentInsets** is now **contentInsetPreset**.
* **contentInsetsRef** is now **contentInset**.
* **titleLabelInsets** is now **titleLabelInsetPreset**.
* **titleLabelInsetsRef** is now **titleLabelInset**.
* **detailLabelInsets** is now **detailLabelInsetPreset**.
* **detailLabelInsetsRef** is now **detailLabelInset**.
* **leftButtonsInsets** is now **leftButtonsInsetPreset**.
* **leftButtonsInsetsRef** is now **leftButtonsInset**.
* **rightButtonsInsets** is now **rightButtonsInsetPreset**.
* **rightButtonsInsetsRef** is now **rightButtonsInset**.

#### SideNavigationViewController

* When setting the **enabled** property, gestures are removed and added appropriately.

#### TextField

* **titleLabelNormalColor** is now **titleLabelTextColor**.
* **titleLabelHighlightedColor** is now **titleLabelActiveTextColor**.