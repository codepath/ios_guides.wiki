## Overview:

This page will help you understand the files and boilerplate structure of a basic iOS app. Some of the files you may never need to modify, while others will occupy much of your development time.

## File Types:

<img src="https://i.imgur.com/L4YIFdq.png" width="300"/>

Depending on which language and interface option you choose when creating your app, you will find different starter files in your Project Navigator panel. 
In newer versions of Xcode, the file extensions are now hidden and replaced with icons. Swift files end in `.swift`. Objective-C uses two files: `.h` for headers, and `.m` for the corresponding implementation.

Note that new Swift projects created with the SwiftUI interface contain neither an AppDelegate nor a storyboard — they declare an [`App`](https://developer.apple.com/documentation/swiftui/app) structure and build their UI from SwiftUI views. The files below appear when you choose the Storyboard interface, which is available for both Swift and Objective-C.

### For Storyboard-based (UIKit) apps the navigator includes: 
* **AppDelegate files:** This handles the application lifecycle and is the entry point for critical events in the life of your app. For instance, in `AppDelegate.swift` (or `AppDelegate.m`), fill in `application(_:didFinishLaunchingWithOptions:)` with any code you want run after your application finishes launching. For more, read about [[App Architecture|Application-Architecture]]

* **SceneDelegate files:** The SceneDelegate is similar to AppDelegate in that it handles lifecycle logic, but focuses on what is displayed in the current screen instead of the whole application.

* **ViewController:** Every screen you display will have a ViewController source file (a single `.swift` file, or an `.h`/`.m` pair in Objective-C). You will spend a large portion of your time editing these files and creating new ones. 

* **Main (Storyboard):** In more recent versions of Xcode, the Storyboard interface builder is called `Main`.

* **LaunchScreen:** Like Storyboard, but used to design the screen that is displayed when the app is first launched, but before your first view is displayed.

* **Assets:** This is where you will add and organize image and media assets such as app icons. For icons, Xcode provides a structure for handling different image sizes for different screens and uses.
* Info: This is a Property list file `.plist`. 

### Assets:
Say you have a home button in your app that is 44x44 points. Displays have different pixel densities, so a bitmap image needs a version for each *scale factor*: @2x has two pixels per point and @3x has three. Apple's [image guidelines](https://developer.apple.com/design/human-interface-guidelines/images) recommend @2x and @3x versions for iOS and @2x for iPadOS, so the button would need an 88x88-pixel image and a 132x132-pixel image.

This can be daunting to track in code, so instead, it's managed by an **[asset catalog](https://developer.apple.com/documentation/xcode/managing-assets-with-asset-catalogs).** You add one image set, "Home", which contains a version of the image for each scale factor. At runtime, you just ask for the "Home" image, and iOS picks the appropriate version for the current device.

The asset catalog is the `Assets` folder (`Assets.xcassets`). If you select this folder in Xcode, it will bring up the *Asset Editor* for managing assets. The screen capture below shows how to add App Icons and how to create new *Image Sets*. Xcode is smart enough to detect the image files you add, if the names are formatted as: `appicon@2x.png` and `appicon@3x.png` and so on. Since Xcode 14, an App Icon set can use a single 1024x1024 image that Xcode resizes automatically (the **Single Size** option in the Attributes inspector). Choose **All Sizes** instead if you want to provide individual sizes yourself.

<img src="https://i.imgur.com/rP1nNxT.gif" />

### Main (Storyboard):

You can lay out your views with a drag and drop GUI to save time and reduce boilerplate code. These designs are saved to a `.storyboard` or `.xib` file, which is loaded at runtime. If you would rather set up your UI programmatically, for reasons covered in the [[Interface Builder|Interface Builder]] guide, remove the storyboard entries from the target's Info tab (or from the `Info.plist` file, in projects that keep a standalone one) — the [`UIMainStoryboardFile`](https://developer.apple.com/documentation/bundleresources/information-property-list/uimainstoryboardfile) ("Main storyboard file base name") key and, in scene-based apps, the [`UISceneStoryboardFile`](https://developer.apple.com/documentation/bundleresources/information-property-list/uiapplicationscenemanifest/uisceneconfigurations/uiwindowscenesessionroleapplication/uiscenestoryboardfile) ("Storyboard Name") entry under the Application Scene Manifest — and create the window and root view controller yourself in the `SceneDelegate`. According to the iOS & iPadOS 27 release notes, apps built with the latest SDK must adopt the scene-based life cycle or they fail to launch, so don't set up the window in the `AppDelegate`.

### Info:
The Info file is a Property List or `.plist` file. The
[plist](http://en.wikipedia.org/wiki/Property_list) is a human-readable format that predates JSON, going all the way back to [NeXTSTEP](http://en.wikipedia.org/wiki/NeXTSTEP). It is the preferred file format of Apple. It is built with key-value pairs, with a type category as well. 

## Core Files:
You can edit core project settings by selecting the top-level project in the left Navigator panel. 
Your project file contains all the details of your project, such as the source files to compile and build settings. You will use the *General* tab to set the versions of iOS and devices to support as well as orientation. You will need to use the *Build Settings* and [*Signing & Capabilities*](https://developer.apple.com/documentation/xcode/adding-capabilities-to-your-app) tabs when you are ready to deploy your app to the store, should you get to that point.<br/>

<img src="https://i.imgur.com/Js9lEgU.gif" />


### Targets:

A basic project just produces an app, so the default project Xcode generates for you will be fine. An advanced project may produce other targets, such as static libraries, system extensions, alternative apps, test suites, and more.

For example, your shipping apps will commonly have two app targets:  the app you will ship to the App Store, and an internal version of the app for testing.  When you click the "Run" button in the [toolbar](https://developer.apple.com/documentation/xcode/configuring-the-xcode-project-window), you want to launch the appropriate build. You can toggle this with the "Scheme Drop Down" to the right of the Run button.

## Organization:

The location of files in the project does not have to correlate with their location on disk. However, it's a good idea to keep things at least rudimentarily organized. It will depend on your team's conventions, but one layout might be:

```
ProjectName.xcodeproj
src/
resources/
config/
```

If you move a file on disk, the filename will turn red within the [Project navigator](https://developer.apple.com/documentation/xcode/managing-files-and-folders-in-your-xcode-project), because Xcode has lost track of it. You'll need to relink the file. Click the filename, and within the [File inspector](https://developer.apple.com/documentation/xcode/managing-files-and-folders-in-your-xcode-project), use the "Location" control to point at the file's new location on disk.


# Further Reading:

* [Configuring the Xcode project window](https://developer.apple.com/documentation/xcode/configuring-the-xcode-project-window): A quick overview of the Xcode UI
* [Xcode Official Documentation](https://developer.apple.com/documentation/xcode): An in-depth look at Xcode features. Note: Most of the documentation is geared towards Swift.
* [About UIKit](https://developer.apple.com/documentation/uikit): UIKit is the framework that all iOS apps use. It includes many libraries and classes that control building UI, handling events and everything in-between.
