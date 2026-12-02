## Overview
This guide covers 1) setting up CocoaPods, and 2) adding and installing Pods into your Xcode project. By the end of it you'll be ready for guides on *actually using* the Pods you need. 

> **New project?** Consider [Swift Package Manager (SPM)](https://developer.apple.com/documentation/xcode/adding-package-dependencies-to-your-app) first — it ships with Xcode (supported for iOS since Xcode 11), needs no external install, and is Apple's recommended dependency manager for new projects. The CocoaPods Trunk [permanently stops accepting new pods and versions on December 2, 2026](https://blog.cocoapods.org/CocoaPods-Specs-Repo/); existing builds keep working, but pods published through Trunk will receive no further updates. The [[CocoaPods]] guide compares SPM with CocoaPods.

### Necessary knowledge

* Basic level in Xcode
* Novice level in Terminal 

## One-time Setup  

### Install CocoaPods

* Install CocoaPods by typing the following commands into Terminal

```bash
sudo gem install cocoapods    # Install CocoaPods gem
```

   * ☝️ **NOTE** This matches the [official CocoaPods install guide](https://guides.cocoapods.org/using/getting-started.html#installation), which uses `sudo` together with the default macOS Ruby. If you would rather avoid `sudo` (recommended), install Ruby via a version manager such as `rbenv` or `rvm`, switch to that Ruby, and run `gem install cocoapods` without `sudo`. On Apple Silicon Macs you can also install via Homebrew with `brew install cocoapods` — Homebrew's prefix is `/opt/homebrew` on arm64, not `/usr/local`, so do not pass `-n /usr/local/bin` (an Intel-Mac path) to `gem install`.

* Just close your Terminal window and re-open it to complete setup!

**Note:** Older versions of this guide ran `pod setup` after the gem install to clone the master specs repo. As of CocoaPods 1.8 the [CDN trunk source](https://blog.cocoapods.org/CocoaPods-1.8.0-beta/) is the default, so `pod setup` is no longer required and `pod install` will fetch only the specs it needs on demand.

## Adding Cocoapods to your project

### Step 1 - Set your Terminal's directory 

First you need to set your Terminal's Present Working Directory to the folder containing your Xcode Project.

* Type the characters "`cd`" + *space*
* Drag the folder containing your `.xcodeproj` file to your terminal, then hit your return key

![Watch the cd gif here](https://i.imgur.com/SJ6tkPv.gif)

### Step 2 - Add your Podfile 

CocoaPods uses a text file named `Podfile` to define your project's Pods. To add your Podfile:

* Type `pod init` into your terminal 
* Type `open -a Xcode Podfile` and edit your `Podfile` in Xcode

![Watch the add your Podfile gif here](https://i.imgur.com/Tlx88ZN.gif)

### Step 3 - Add your Pods and install

* `pod init` generates a `target 'YourAppName' do` … `end` block named after your app's Xcode target (with `use_frameworks!` already inside it). **Keep that block**: since CocoaPods 1.0, each Xcode target that uses Pods must be declared explicitly in the Podfile with a `target` block whose name matches the target in Xcode. (Pods shared by several targets can also be declared once in an [`abstract_target`](https://guides.cocoapods.org/syntax/podfile.html#tab_abstract_target) and inherited by the targets nested inside it.)
* Inside the target block, add a row for each Pod you're installing, then save

```ruby
target 'YourAppName' do
  use_frameworks!

  pod 'MBProgressHUD'
  pod 'Alamofire', '~> 5.0'
end
```

**Note: Your Pods and target name will be different.** These are two examples.

* Next, have CocoaPods install your Pods by typing the following into Terminal

```bash
pod install
```

**Note: If `pod install` is taking more than 60 seconds, see FAQ**

![Watch the add Pods and install gif here](https://i.imgur.com/3nKJkHB.gif)

### Step 4 - Open your new Workspace file

After your first `pod install`, CocoaPods will create a new `.xcworkspace` file for you, which includes your CocoaPods as well. **Only use your `.xcworkspace` from now on.**

* Close your `.xcodeproj` file
* Open your new `.xcworkspace` file, which you can find in your project's folder

If you later need to change your `Podfile` to bring in new Pods, simply run `pod install` again.

### Step 5 - Importing your pod

In any Swift file where you want to use the library, you need to import it.

```swift
import UIKit
import MBProgressHUD
```

### Step 6 - Done! Use your CocoaPods! 

**We're done!** Now you can use your Pods– just follow the Pod maker's tutorials.

For example, now you can use your Pod in a ViewController. 

```swift
class ViewController: UIViewController {
    var progressHUD : MBProgressHUD!
    ...
}
```

**Note: Your Pods will be different.** This is one example.

## FAQ

### My terminal froze during `pod install`! What do I do?

If `pod install` hangs for several minutes on `Updating spec repo "master"`, the most likely cause is a leftover git-based master specs repo on disk from a CocoaPods < 1.8 install. Drop it and let the CDN trunk source take over:

* Close your Terminal window, and open a new one
* Type the following command

```bash
pod repo remove master
```

* Now you can go back to step one and try again — `pod install` will fetch specs from the CDN on demand.

### How do I know what to type in the Bridging Header or in the Podfile?

Answer: The Pod's developers will usually tell you what to write on their website.  

## Further Reading

* See Codepath's in-depth on [[CocoaPods]], which includes links to major CocoaPods directories. 
