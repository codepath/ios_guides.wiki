_Updated with iOS 27, Xcode 27 and Swift 6.4_
## Overview

![Simulator Screen Recording - iPhone 15 Pro - 2023-11-13 at 13 42 27](https://github.com/codepath/ios_guides/assets/74223402/eb6fc26f-459b-43d2-9353-dbf2098e54c5)

Tab bar controllers provide a simple interface for users to switch
between a set of view controllers.  This quickstart covers the basic
procedure for setting up a tab bar controller and setting up the view
controllers for each tab.

## Storyboard setup
### Step 1: Add tab bar controller as initial view controller
In Interface Builder delete the pregenerated view controller and
drag a `Tab Bar Controller` from the Object Library
into your storyboard.  It will come preconfigured with two tabs
corresponding to two view controllers.  Many times you will want your
tab bar controller to be the initial view controller.  You can set this
by selecting the tab bar controller and ticking `Is Initial View
Controller`.

<img src="https://github.com/codepath/ios_guides/assets/74223402/467fbb3d-7a31-4ac8-af07-0e117a31e142">

### Step 2: Add a view controller for each tab
The tab bar controller is configured with two tabs by default.  You can
delete a tab by selecting the corresponding view controller (or segue) and deleting
it from the storyboard.  To add a tab, first drag a new `View Controller`
object to the storyboard.  Next control-drag from the tab bar controller
to the new view controller and select `view controllers` under `Relationship
Segue`.  Your tab bar controller will update with a new tab.

<img src="https://github.com/codepath/ios_guides/assets/74223402/b6f0758d-ae85-46b1-8161-87f854dff8be">

### Step 3: Customize the bar item for each tab
You can customize appearance and title of each button on the tab bar by
selecting the tab bar item **inside the corresponding view controller**.
In particular, you'll likely want to add an image for each tab bar item.

<img src="https://github.com/codepath/ios_guides/assets/74223402/9a14e2e7-cf3f-45d6-be58-976992f5756d">

### Step 4: Create view controller classes for tabs
You'll need to create classes to contain the code for the view
controllers corresponding to each tab.  Select `File -> New -> File -> 'Choose a template for your new file': iOS -> Source -> Cocoa Touch Class` and create a new subclass of
`UIViewController` for each kind of tab you will have.

### Step 5: Set custom class for and finish design of tabs
For each tab in your storyboard select the corresponding view controller
and set its custom class to one of the classes you just created.  You
can now add other components to this tab and connect outlets to your
view controller class as you would with any other view controller.

<img src="https://github.com/codepath/ios_guides/assets/74223402/b8ad379c-8152-4142-8fab-06bcc175779d">

## Programmatic setup

You can instantiate a tab bar controller programmatically and use it as
you would any other view controller.  If you need it to be your root view
controller the best place to do this is in the scene delegate's
[`scene(_:willConnectTo:options:)`](https://developer.apple.com/documentation/uikit/uiscenedelegate/scene(_:willconnectto:options:))
method, which UIKit calls when your app's scene connects. The example below creates a Tab Bar Controller with two simple View Controllers (each with a different background color).

If your project loads `Main.storyboard`, also remove the
[`UISceneStoryboardFile`](https://developer.apple.com/documentation/bundleresources/information-property-list/uiapplicationscenemanifest/uisceneconfigurations/uiwindowscenesessionroleapplication/uiscenestoryboardfile)
("Storyboard Name") entry under the Application Scene Manifest in the
target's Info tab so UIKit doesn't load the storyboard as well.

```swift
// SceneDelegate.swift

class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    
    var window: UIWindow?
    
    func scene(_ scene: UIScene, willConnectTo session: UISceneSession,
        options connectionOptions: UIScene.ConnectionOptions) {
            guard let windowScene = scene as? UIWindowScene else { return }
            window = UIWindow(windowScene: windowScene)
            
            // Set up the first View Controller
            let vc1 = UIViewController()
            vc1.view.backgroundColor = UIColor.orange
            vc1.tabBarItem.title = "Orange"
            vc1.tabBarItem.image = UIImage(named: "heart")
            
            // Set up the second View Controller
            let vc2 = UIViewController()
            vc2.view.backgroundColor = UIColor.purple
            vc2.tabBarItem.title = "Purple"
            vc2.tabBarItem.image = UIImage(named: "star")
            
            // Set up the Tab Bar Controller to have two tabs
            let tabBarController = UITabBarController()
            tabBarController.viewControllers = [vc1, vc2]
            
            // Make the Tab Bar Controller the root view controller
            window?.rootViewController = tabBarController
            window?.makeKeyAndVisible()
    }
    
    // ...
}
```

```objc
// SceneDelegate.m

// ...

- (void)scene:(UIScene *)scene willConnectToSession:(UISceneSession *)session
      options:(UISceneConnectionOptions *)connectionOptions {
    
    if (![scene isKindOfClass:[UIWindowScene class]]) { return; }
    UIWindowScene *windowScene = (UIWindowScene *)scene;
    self.window = [[UIWindow alloc] initWithWindowScene:windowScene];
    
    // Set up the first View Controller
    UIViewController *vc1 = [[UIViewController alloc] init];
    vc1.view.backgroundColor = [UIColor orangeColor];
    vc1.tabBarItem.title = @"Orange";
    vc1.tabBarItem.image = [UIImage imageNamed:@"heart"];
    
    // Set up the second View Controller
    UIViewController *vc2 = [[UIViewController alloc] init];
    vc2.view.backgroundColor = [UIColor purpleColor];
    vc2.tabBarItem.title = @"Purple";
    vc2.tabBarItem.image = [UIImage imageNamed:@"star"];
    
    // Set up the Tab Bar Controller to have two tabs
    UITabBarController *tabBarController = [[UITabBarController alloc] init];
    [tabBarController setViewControllers:@[vc1, vc2]];
    
    // Make the Tab Bar Controller the root view controller
    self.window.rootViewController = tabBarController;
    [self.window makeKeyAndVisible];
}

// ...
```

<a href="https://imgur.com/GhzQOTw"><img src="https://i.imgur.com/GhzQOTw.gif" title="source: imgur.com" /></a>

## Further reading
* [Apple Documentation: UITabBarController](https://developer.apple.com/documentation/uikit/uitabbarcontroller)
* [Apple Human Interface Guidelines: Tab bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars)
* [Apple Documentation Archive: Tab Bar Controllers][appleguide]

[appleguide]: https://developer.apple.com/library/archive/documentation/WindowsViews/Conceptual/ViewControllerCatalog/Chapters/TabBarControllers.html
