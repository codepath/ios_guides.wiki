## 1. Overview

Parse provides a cloud-based backend service to build data-driven mobile apps quickly.  Facebook, which [acquired the company](https://en.wikipedia.org/wiki/Parse_(company)) in 2013, shut down service on January 28, 2017. An [open source version](https://github.com/ParsePlatform/parse-server) enables developers to continue using their apps was published, along with a [migration guide](https://github.com/ParsePlatform/parse-server#migrating-an-existing-parse-app).

While there are many [alternate options to Parse](https://github.com/relatedcode/ParseAlternatives), most of them lack either the functionality, documentation, or sample code to enable quick prototyping.  For this reason, the open source Parse version is a good option to use with minimal deployment/configuration needed.

### 1.1 Differences with Open Source Parse

You can review this [Wiki](https://github.com/ParsePlatform/parse-server/wiki) to understand the current development progress of this app.  There are a few notable differences in the open source version:

* **Authentication**: By default, only an application ID is needed to authenticate with open source Parse.  The [base configuration](https://github.com/ParsePlatform/parse-server-example/blob/master/index.js#L13-L18) that comes with the one-click deploy options does not require authenticating with any other types of keys.   Therefore, specifying client keys on Android or iOS is not needed.

* **Push notifications**: Because of the implicit [security issues](https://github.com/ParsePlatform/parse-server/issues/396#issuecomment-183792657) with allowing push notifications to be sent through Android or iOS directly to other devices, this feature is disabled.  Normally in Parse.com you can toggle an option to override this security restriction.  For open source Parse, you must implement pre-defined code written in JavaScript that can be called by the clients to execute, otherwise known as [Parse Cloud]( http://blog.parse.com/announcements/pushing-from-the-javascript-sdk-and-cloud-code/).

* **Single app aware**: The current version only supports single app instances.  There is ongoing work to make this version multi-app aware.  However, if you intend to run many different apps with different datastores, you currently would need to instantiate separate instances.

* **File upload limitations**: The backend for open source is backed by MongoDB, and the default storage layer relies on Mongo's GridFS layer.  The current limit is set for 20 MB but you depend on storing large files, you should really configure the server to use Amazon's Simple Storage Service (S3).

Many of the options need to be configured by tweaking your own configuration.  You may wish to fork the [code](https://github.com/ParsePlatform/parse-server-example/) that helps instantiate a Parse server and change them based on your own needs.   

## 2. Setting up a new Parse Server

We will be using back4app.com to host our Parse dashboard. Below are the steps for deploying your Parse server on back4app.

If you are interested in hosting your Parse dashboard in another platform (i.e. AWS, Azure, Google'S GCP, etc.), check out [this guide](https://github.com/parse-community/parse-server). **NOTE:** Most other hosts require a credit card to get started with a Parse dashboard.

### Sign up to back4app

Back4app is a platform that helps minimizing the workload of setting up the backend. Basically, they set up all the backend for you. Due to the nature of our course, we will mainly focus on how to connect an iOS app to your own backend server rather than teach the nitty gritties of creating a backend from scratch. 

1. Sign Up for [Back4app](https://www.back4app.com)
2. Create a new Parse App

![](https://i.imgur.com/tgZEmUa.png)
 
## 3. Browsing Parse Data

What's also good about Back4app.com is that it provides the dashboard for you so you can view the Parse data. Here is a screenshot of where your Parse data is stored:

![](https://i.imgur.com/sxy8KQH.png)


## 4. Add Parse client to Xcode project

1. Create a Podfile file:

    ```
    pod init
    ```
2. Add dependencies in your Podfile (Don't forget to save your Podfile):

    ```ruby
    # Uncomment the next line to define a global platform for your project
    # platform :ios, '9.0'

    target 'YOUR_APP' do
      # Comment the next line if you're not using Swift and don't want to use dynamic frameworks
      use_frameworks!

      # Pods for YOUR_APP
      pod 'Parse'

      ...
    ```

3. Install the new pods:

    ```bash
    pod install
    ```

   - (As mentioned in terminal after `pod install` completes) Close the existing Xcode project (if open) and open the newly created `.xcworkspace` file; This is the file you'll always open when working on your project from here on out.

## 5. Configure Parse SDK in Xcode Project

1. From the <a href="https://dashboard.back4app.com/apps" target=blank> Back4App dashboard </a>, get your **config variables** of your parse server (`App ID`, `Client Key`) located on Core settings:

	![](https://i.imgur.com/1nZPBBy.gif)

- Copy down your `App Id` and your `ClientKey`. They should look something like this:

	![](https://i.imgur.com/sE7BNTS.png)
	![](https://i.imgur.com/7a0gsDS.png)
		
2. 👆 Using the `App Id` and `ClientKey` variables, [connect your app](https://dashboard.back4app.com/apidocs?swift#initializing-parse-sdk) by adding the parse configuration in your `AppDelegate.swift` file under the function `didFinishLaunchingWithOptions` like this:
	
	```swift
	// AppDelegate.swift

	// Don't forget to install Parse pods!
	import Parse

	func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
		// Override point for customization after application launch.

		// --- Copy this only
		
		let parseConfig = ParseClientConfiguration {
				$0.applicationId = "YOUR_APP_ID" // <- UPDATE 
				$0.clientKey = "YOUR_CLIENT_KEY" // <- UPDATE
				$0.server = "https://parseapi.back4app.com"
		}
		Parse.initialize(with: parseConfig)
		
		// --- end copy


		return true
	}

	```  
	```objc
	#import "AppDelegate.h"
	#import "Parse/Parse.h"

	@interface AppDelegate ()

	@end

	@implementation AppDelegate


	- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(  NSDictionary *)launchOptions {

		ParseClientConfiguration *config = [ParseClientConfiguration  configurationWithBlock:^(id<ParseMutableClientConfiguration> configuration) {

			configuration.applicationId = @"YOUR_APP_ID"; // <- UPDATE 
			configuration.clientKey = @"YOUR_CLIENT_KEY"; // <- UPDATE
			configuration.server = @"https://parseapi.back4app.com";
		}];

		[Parse initializeWithConfiguration:config];

		return YES;
	}
	```

🎊 **Congrats!** You have successfully finished setting up your own parse server and connected it to your iOS App! The rest of the tutorials are optional.


## 6. (Optional) Adding Support for Live Queries

One of the newer features of Parse is that you can monitor for live changes made to objects in your database (i.e. creation, updates, and deletes)  To get started, make sure you have defined the ParseObjects that you want in your NodeJS server.  Make sure to define a list of all the objects by declaring it in the `liveQuery` and `classNames listing`:

```javascript
let api = new ParseServer({
  ...,
  // Make sure to define liveQuery AND classNames
  liveQuery: {
    // define your ParseObject names here
    classNames: ['Post', 'Comment']
  }
});
```

See [this guide](http://parseplatform.org/docs/parse-server/guide/#live-queries) and [this spec](https://github.com/parse-community/parse-server/wiki/Parse-LiveQuery-Protocol-Specification) for more details.  Parse Live Queries rely on the websocket protocol, which creates a bidirectional channel between the client and server and periodically exchange ping/pong frames to validate the connection is still alive.

Websocket URLs are usually prefixed with ws:// or wss:// (secure) URLs.  Heroku instances already provide websocket support, but if you are deploying to a different server (Amazon), you may need to make sure that TCP port 80 or TCP port 443 are available.

## 7. (Optional) Troubleshooting

* If you see `Application Error` or `An error occurred in the application and your page could not be served. Please try again in a few moments.`, double-check that you set a `MASTER_KEY` in the environment settings for that app.

* Check out the [**Help section**](https://dashboard.back4app.com/apidocs?swift#introduction) to troubleshoot your Back4App parse server


	![Back4App Help](https://i.imgur.com/ZUZz7AF.png)


## 8. (Optional) Enabling Push Notifications

Check out [**Back4App's push notifications guide**](https://www.back4app.com/docs/ios/push-notifications/ios-send-push-notification-from-server) to enable notifications on your App!


Some things to keep in mind when enabling push notifications: 

* Make sure your bundle ID matches what you specified in your `index.js`.  If you get `Invalid Token` responses, it means that you may have a mismatch issue.
* If you are using a development certificate, make sure it is marked as `production: false` in your Parse server configuration.
* Verify you can connect to Apple's APNS service by following [these instructions](https://github.com/argon/node-apn/wiki/Preparing-Certificates).
* Enable network logging on your IOS client by reviewing [this Parse guide](https://github.com/ParsePlatform/Parse-SDK-iOS-OSX/wiki/Network-Debug-Tool).
