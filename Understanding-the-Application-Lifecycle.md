<!-- TODO:
* Awaking from Push Notifications
* Awaking from Location Changes
-->

# State Changes in an iOS app
An iOS application can transition between the following states:

1. Not running
2. Inactive (e.g. there is a phone call)
3. Active
4. Background
5. Suspended

![State Changes in an iOS App](https://i.imgur.com/aeOPsHh.png)

# The application delegate

App-level lifecycle events — launch and termination of the entire app — flow through the application delegate. On iOS 13 and later, scene-level state changes (and the window / root view controller setup) moved to the [scene delegate](#the-scene-delegate) covered below; the snippet that follows shows the pre-scene pattern for setting up the window in `application(_:didFinishLaunchingWithOptions:)` without a storyboard.

For example:

```swift
    func application(_ application: UIApplication,
            didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        
        self.window = UIWindow(frame: UIScreen.main.bounds)
        let rootViewController = ViewController()
        self.window?.rootViewController = rootViewController
        self.window?.makeKeyAndVisible()
        
        return true
    }
```

> **Note:** `UIScreen.main`, used above to size the window, is deprecated as of iOS 26 — Apple recommends reading the screen from context (for example `view.window?.windowScene?.screen`) instead. It appears here because the classic `AppDelegate`-only lifecycle has no scene at launch; the scene-delegate setup below creates the window with [`UIWindow(windowScene:)`](https://developer.apple.com/documentation/uikit/uiwindow/init(windowscene:)) and needs no screen bounds.

# The scene delegate 

Since iOS 13, in apps that opt into scene support, the AppDelegate is primarily responsible for the application lifecycle and setup.
The SceneDelegate is responsible for what is shown on the screen (windows or scenes) — it handles and manages the way your app is shown.

> **Note:** Scene support is no longer just an opt-in modernization — as of the iOS 27 SDK it is required. Apple's [iOS & iPadOS 27 release notes](https://developer.apple.com/documentation/ios-ipados-release-notes/ios-ipados-27-release-notes) state that apps built with the latest SDK must adopt the scene-based life cycle or they fail to launch. Apple's [TN3187: Migrating to the UIKit scene-based life cycle](https://developer.apple.com/documentation/technotes/tn3187-migrating-to-the-uikit-scene-based-life-cycle) walks through migrating an app that still uses the pre-scene pattern shown above (adding the `UIApplicationSceneManifest` key to `Info.plist` and moving window setup into the scene delegate).

So, if you are not using storyboards you will need to set up the window and root view controller of your application in `scene(_:willConnectTo:options:)`

For example:

```swift
  func scene(_ scene: UIScene, 
             willConnectTo session: UISceneSession, 
             options connectionOptions: UIScene.ConnectionOptions) {

        guard let windowScene = (scene as? UIWindowScene) else { return }
        window = UIWindow(windowScene: windowScene)
        
        let rootViewController = ViewController()

        window?.rootViewController = rootViewController
        window?.makeKeyAndVisible()
    }

```

If you are using a storyboard, put the storyboard's name in the scene configuration instead: the `UISceneStoryboardFile` key inside `UISceneConfigurations` in the `Info.plist` scene manifest (for example, `Main` for `Main.storyboard`). UIKit then creates the window and its root view controller for you, so `scene(_:willConnectTo:options:)` doesn't need to. (Remember to also set the initial view controller on the storyboard.)
