### Overview

In the past, most iOS apps used custom URL schemes (e.g. `fb://auth`).  The problem is that two apps can claim the same URL scheme and there is no way to protect against which app should launch.  Second, if the app was not installed, the URL doesn't open and there needs to be custom code to handle it.  Universal links try to solve both of these problems, first by requiring verifiable ownership and also by providing a graceful fallback mechanism.

### Setup

First, register your app at `developer.apple.com` and make sure the `Associated Domains` is enabled for the app.

<img src="https://cdn-images-1.medium.com/max/2000/1*1APbM4gmiSnVg84uATVcdg.png"/>

Inside your Xcode project, add the associated link in the format `applinks:my.example.com`:

<img src="https://cdn-images-1.medium.com/max/2000/1*gpKxDQbEYD9QrPutkpsEgw.png"/>

The final step requires hosting an `apple-app-site-association` file over HTTPS (with a valid certificate and no redirects) at `https://<your-domain>/.well-known/apple-app-site-association`, the location Apple's [Supporting associated domains](https://developer.apple.com/documentation/xcode/supporting-associated-domains) specifies. Older guides also mention the site root (`https://<your-domain>/apple-app-site-association`), but Apple's WWDC19 session [What's New in Universal Links](https://developer.apple.com/videos/play/wwdc2019/717/) says other paths are deprecated and that support for them will be removed in a future release. Starting with iOS 14, devices don't request this file from your web server directly; they get it from an Apple-managed content delivery network (CDN), which requests the file from your domain within 24 hours. During development, if your server isn't reachable from the public internet, add an alternate mode to the entitlement (for example `applinks:my.example.com?mode=developer`) to bypass the CDN; developer mode works only for apps signed with a development profile, on devices where the user has opted in. The file must be served with `Content-Type: application/json` and must not have a `.json` extension. The app configuration goes in the `details` array under `applinks`; Apple's [`applinks` reference](https://developer.apple.com/documentation/bundleresources/applinks) lists only `defaults`, `details`, and `substitutionVariables` as its keys. Each entry in `details` lists the apps it applies to and the URL components those apps should handle. Each app identifier is `<Team ID>.<Bundle Identifier>` — visit https://developer.apple.com/account/ → Membership to find your Team ID. In the example below, `9JA89QQLNQ` is the Team ID and `com.apple.wwdc` is the Bundle ID.

```json
{
    "applinks": {
        "details": [
            {
                "appIDs": [ "9JA89QQLNQ.com.apple.wwdc" ],
                "components": [
                    { "/": "/wwdc/news/" },
                    { "/": "/videos/wwdc/2015/*/highlights/" }
                ]
            }
        ]
    }
}
```

The modern syntax shown above — `appIDs` (plural) with a `components` array — was introduced in iOS 13 and is what Apple now recommends. Each `components` entry can match against the path (`/`), query (`?`), or fragment (`#`) and can carry an `exclude: true` flag to subtract patterns. The older syntax with a singular `appID` and a flat `paths` array is still supported if you need to serve devices running iOS 12 or earlier, but new files should prefer `components`. `components` patterns don't support regular expressions, but support `*` and `?` wildcards. Older examples also put an `apps` key under `applinks`: according to [What's New in Universal Links](https://developer.apple.com/videos/play/wwdc2019/717/), apps targeting iOS 13 and later don't need it and can remove it, while a file that still supports iOS 12 or earlier needs `"apps": []` (always an empty array for universal links). See Apple's [Supporting associated domains](https://developer.apple.com/documentation/xcode/supporting-associated-domains) for the full grammar.

How your app receives the link depends on its life cycle. In an app still using the app-delegate-only life cycle, the `application` method in `AppDelegate.swift` that has the `restorationHandler` parameter will get called when the link is triggered. Note that the `restorationHandler` closure takes `[UIUserActivityRestoring]?` (the legacy `[Any]?` form was updated in Swift 4.2). This app delegate method is [deprecated as of iOS 26](https://developer.apple.com/documentation/uikit/uiapplicationdelegate/application(_:continue:restorationhandler:)), and Apple's replacement is the scene-based `scene(_:continue:)` shown below:

```swift
func application(_ application: UIApplication, continue userActivity: NSUserActivity, restorationHandler: @escaping ([UIUserActivityRestoring]?) -> Void) -> Bool {

    // /videos/wwdc/2015/*/highlights/
    if let url = userActivity.webpageURL,
       let regex = try? NSRegularExpression(pattern: "/videos/wwdc/(?<yearId>\\d+)/(.*?)/highlights/?", options: .caseInsensitive) {
        let matches = regex.matches(in: url.absoluteString, options: [], range: NSRange(url.absoluteString.startIndex..., in: url.absoluteString))
        if !matches.isEmpty {
            return true
        }
    }

    return false
}
```

In a scene-based app, the system delivers the universal link to your scene delegate instead, per Apple's [Supporting universal links in your app](https://developer.apple.com/documentation/xcode/supporting-universal-links-in-your-app) — and the scene-based life cycle is no longer optional: apps built with the latest SDK must adopt it or they fail to launch, per the [iOS & iPadOS 27 Release Notes](https://developer.apple.com/documentation/ios-ipados-release-notes/ios-ipados-27-release-notes). While your app is running or suspended in memory, UIKit calls [`scene(_:continue:)`](https://developer.apple.com/documentation/uikit/uiscenedelegate/scene(_:continue:)) (iOS 13+); when the link launches your app cold, the activity instead arrives in the [`userActivities`](https://developer.apple.com/documentation/uikit/uiscene/connectionoptions/useractivities) set of the connection options passed to [`scene(_:willConnectTo:options:)`](https://developer.apple.com/documentation/uikit/uiscenedelegate/scene(_:willconnectto:options:)):

```swift
func scene(_ scene: UIScene, continue userActivity: NSUserActivity) {
    guard userActivity.activityType == NSUserActivityTypeBrowsingWeb,
          let url = userActivity.webpageURL else { return }
    // Inspect `url` and route to the appropriate screen,
    // as in the app delegate example above.
}

func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
    if let userActivity = connectionOptions.userActivities.first(where: { $0.activityType == NSUserActivityTypeBrowsingWeb }),
       let url = userActivity.webpageURL {
        // The app was launched by a universal link — route based on `url`.
    }
}
```

### Wildcard Links

Prefixing a domain in the entitlement with `*.` matches all of its subdomains, per Apple's [Supporting associated domains](https://developer.apple.com/documentation/xcode/supporting-associated-domains). According to [TN3155: Debugging universal links](https://developer.apple.com/documentation/technotes/tn3155-debugging-universal-links), the `apple-app-site-association` file for a wildcard entry is hosted on the root domain, not on each subdomain. For instance:

* `applinks:*.domain.com` (and `applinks:domain.com`) use the file at `https://domain.com/.well-known/apple-app-site-association`, so `server1.domain.com` and `server2.domain.com` don't need to serve their own copies.
* A specific subdomain entry such as `applinks:app.domain.com` isn't covered by that root file. It needs its own file at `https://app.domain.com/.well-known/apple-app-site-association`.

### Troubleshooting

Use the Console app, click on the Devices, and look for `applinks` in the system messages.

### Testing on Simulator

Go to the Home Screen so the app isn't in the foreground. In Device Hub, click the Home button below the device bezel or choose Controls > Home ([Interacting with your app in Device Hub](https://developer.apple.com/documentation/xcode/interacting-with-your-app-in-device-hub)). Then, to open the link in the booted simulator, type this command at the Terminal prompt:

```bash
xcrun simctl openurl booted "https://www.example.com/content?id=2"
```

### Limitations

Keep in mind that Safari will not attempt to launch the app if it is already on the same domain according to [Apple's documentation](https://developer.apple.com/documentation/xcode/allowing-apps-and-websites-to-link-to-your-content):

_When a user browses your website in Safari and taps a universal link in the same domain, the system opens that link in Safari, respecting the user’s most likely intent to continue within the browser. If the user taps a universal link in a different domain, the system opens the link in your app._

You will need to either expose a URL with a different domain (e.g. deeplink.example.com) or use a third-party service like [branch.io](https://www.branch.io/), which supports custom domains.

### References

* <https://medium.com/objective-tidbits/working-with-universal-links-on-ios-simulator-adffb7767801>
* <https://developer.apple.com/documentation/xcode/allowing-apps-and-websites-to-link-to-your-content/>
* <https://developer.apple.com/documentation/xcode/supporting-associated-domains>
* <https://developer.apple.com/documentation/technotes/tn3155-debugging-universal-links>
* <https://medium.com/@abhimuralidharan/universal-links-in-ios-79c4ee038272/>
* <https://developer.apple.com/videos/play/wwdc2019/717/>
