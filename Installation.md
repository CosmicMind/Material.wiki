## CocoaPods

[CocoaPods](http://cocoapods.org) is a dependency manager for Cocoa projects. You can install it with the following command:

```bash
$ gem install cocoapods
```

> CocoaPods 1.0.0+ is required to build Material 2.0.0+.

To integrate Material's core features into your Xcode project using CocoaPods, specify it in your `Podfile`:

```ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '8.0'
use_frameworks!

pod 'Material', '~> 2.0'
```

Then, run the following command:

```bash
$ pod install
```

To add additional features, such as: Capture and Photos, add the following:

```bash
pod 'Material/Capture', '~> 2.0'
pod 'Material/Photos', '~> 2.0'
```

## Carthage

Carthage is a decentralized dependency manager that builds your dependencies and provides you with binary frameworks.

You can install Carthage with Homebrew using the following command:

```bash
$ brew update
$ brew install carthage
```
To integrate Material into your Xcode project using Carthage, specify it in your Cartfile:

```bash
github "CosmicMind/Material"
```

Run `carthage update` to build the framework and drag the built `Material.framework` into your Xcode project.