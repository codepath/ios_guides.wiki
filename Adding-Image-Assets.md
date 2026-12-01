Asset Catalogs make media asset management easy. To add assets, like images, sounds, etc. to a project, follow the steps below to add app icons to the App Icon set and images to the Assets folder. 

![adding image assets](https://i.imgur.com/eulbLUE.gif)

To set the app icon, simply select "App Icon" in the asset catalog and drag a .png file into the appropriate bucket. Since Xcode 14, you can choose the **Single Size** option in the app icon's Attributes inspector and supply one 1024x1024 image that Xcode automatically resizes for every target (note that single-size icons can fail App Store validation if your deployment target is older than iOS 12); the **All Sizes** option lets you override individual sizes, and slots can be filled only as needed. The launch screen is a separate matter — since April 30, 2020, the App Store requires new apps to provide their launch screen via a `LaunchScreen.storyboard` (see the Launch Screen section below), so the old bitmap "Launch Image" asset set is no longer the modern path.

### Step 1: Select the asset catalog

As in the screenshot above, click Assets in the project navigator to bring up the Asset Catalog for the project.

### Step 2: Add Image Set

To add an image to the project, create a new image set. Drag the png or jpeg asset or assets from the Finder to the 1x, 2x, or 3x slot. In a production app, you should include the standard (1x) as well as both retina (2x and 3x) assets — devices with @3x displays have shipped since the iPhone 6 Plus. During development, you can add only one asset and Xcode will automatically scale the others, although they may look blurry.

### Step 3: Using the image set

#### Example 1: Using the image set in Interface Builder

Any control that has images like UIImageViews or UIButtons can set images in Interface Builder. Any image set in the Asset Catalog will be listed in the image drop down menus.

<img src="https://i.imgur.com/nu6F6MH.gif"  />

#### Example 2: Using the image set programmatically

To access images in the Asset Catalog programmatically, create UIImages using the `imageNamed:` method as shown in the snippet below.

```swift
var chat = UIImage(named: "Chat")
var chatImageView = UIImageView(image: chat)
```
```objc
UIImage *chat = [UIImage imageNamed:@"Chat"];
UIImageView *chatImageView = [[UIImageView alloc] initWithImage:chat];
```

#### Image Literals

Older versions of Xcode let you drop an `#imageLiteral(resourceName:)` token into source by double-clicking an inline image-picker chip. Starting in Xcode 13 this autocomplete affordance was removed — typing `imageLiteral` no longer surfaces the picker, and you have to type the full `#imageLiteral(` opening before Xcode will offer one. Prefer the `UIImage(named:)` approach shown above for new code; it is more explicit and friendlier to source control and code review.

![](https://i.imgur.com/5U0SFYf.gif)

### Launch Screen
For the launch image, you will need to configure the **LaunchScreen** Storyboard file as you would any other ViewController.
- Add your Launch Screen Asset to the **Assets** folder.
- Drag the Launch Screen image from the media library:

![Add Launch Image](https://i.imgur.com/KvYVERz.gif)  

