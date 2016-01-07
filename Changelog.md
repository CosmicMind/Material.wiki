The MaterialKit framework is a fast growing project and will encounter changes throughout its development. It is recommended that the changelog be reviewed prior to updating versions.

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