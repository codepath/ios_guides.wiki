## Overview

A quick start guide to setting up a Parse server hosted on [Back4App](https://www.back4app.com)

## Sign up

1. Go to [Back4App](https://www.back4app.com) and choose a "Sign up" option. The following example shows the "Sign up with GitHub" flow. Make sure you're signed in to GitHub with the account you want to use with Back4App.
   <img width="718" alt="1_b4a_sign_up_github" src="https://user-images.githubusercontent.com/117043423/198932649-dce28263-3c41-4c43-8f73-449775044bea.png">
1. Authorize with GitHub<br>
   <img width="447" alt="2_b4a_authorize_github" src="https://user-images.githubusercontent.com/117043423/198933177-4e03e2eb-12c0-47a3-a26a-cd0dbf7b3874.png">
1. "Skip" or "Continue" through the "Welcome" flow.<br>
   <img width="320" alt="3_b4a_welcome_flow" src="https://user-images.githubusercontent.com/117043423/198934809-23f54dff-c72f-4d4f-980c-26da7366c920.png">
1. Name your server app.<br>
   <img width="326" alt="4_b4a_app_name" src="https://user-images.githubusercontent.com/117043423/198934468-39f3f6e9-cdf0-4db4-ac5d-bc153abf207b.png">

## Dashboard

- "Cancel" or "Next" at "Onboarding" flow for a brief dashboard orientation.
   <img width="532" alt="6_b4a_onboard_help" src="https://user-images.githubusercontent.com/117043423/198934995-fbe35add-d196-427f-a8f3-f4503e7fba20.png">

### Database

- There isn't any data to see yet, but this is where all your Parse users and objects will be displayed.
   <img width="1011" alt="7_b4a_database_initial_empty" src="https://user-images.githubusercontent.com/117043423/198935222-5732c143-f868-4503-8e66-f8f8376c961c.png">

### App Settings

#### General

- This is where general info about your app is displayed.
- You'll reference the "Parse API Address" when configuring the Parse SDK in your Xcode project.
   <img width="1011" alt="8_b4a_app_settings_general_api_address" src="https://user-images.githubusercontent.com/117043423/198935509-08b5085d-237d-4ef3-a559-8161da43655c.png">

#### Security & Keys

- You'll reference the "Application ID" and "Client Key" when configuring the Parse SDK in your Xcode project.
   <img width="1014" alt="9_b4a_app_settings_security_keys" src="https://user-images.githubusercontent.com/117043423/198936476-c39c769b-cd85-4032-8ad4-a784307c51fa.png">

## Configure and initialize the Parse SDK in Xcode

1. Visit the [Parse iOS Docs - Getting Started Tab](https://docs.parseplatform.org/ios/guide/#getting-started) and scroll down to the paragraph that begins "_To initialize the Parse client_" and the code snippet below it.
1. In the code snippet, tap the "_Swift_" button to toggle the snippet to show in Swift.
1. As the description mentions, you'll need to configure the Parse SDK in the `application:didFinishLaunchingWithOptions:` method of your app's `AppDelegate.swift` file. (This is a common place for initializing stuff in your app since this method is called very early in the app's lifecycle, right after your app initializes itself).
   - ⚠️ Make sure you `import ParseCore` in any file you want to use Parse. In this case, at the top of the `AppDelegate`.
   - ⚠️ The snippet shown in the Parse docs also includes the `application:didFinishLaunchingWithOptions:` method, however that method is already provided by default in the app delegate. So you only need to reference the part related to the configuration and initialization of Parse. Add that inside the `application:didFinishLaunchingWithOptions:` that already exists in the `AppDelegate`. 

   ```swift
   let parseConfig = ParseClientConfiguration {
       $0.applicationId = "parseAppId"
       $0.clientKey = "parseClientKey"
       $0.server = "parseServerUrlString"
   }
   Parse.initialize(with: parseConfig)
   ```
   - You'll need to replace the `parseAppId`, `parseClientKey` and `parseServerUrlString` strings with the actual values from your Parse server found in the [Dashboard - App Settings](https://guides.codepath.org/ios/Parse-Server-with-Back4App-Quick-Start#app-settings)

## Test and confirm your server and app setup

1. To test if your app is able to communicate with your Parse server, try creating and saving a parse object in your app, and verifying that the object appears in the Dashboard on your Parse server.
1. Visit the [Parse iOS Docs - Saving Objects](https://docs.parseplatform.org/ios/guide/#saving-objects) tab, and check out the example snippet for saving a Parse Object (aka `PFObject`).
1. As the docs mention, creating and setting keys and values on a `PFObject` is quite similar to working with a Swift `Dictionary`.
1. Add the _save object_ snippet right after you initialize the Parse SDK in order to test it.
   - Feel free to switch up any of the keys and values to help prove to yourself that things are really working as expected. It's also helpful to add print statements in the case of success or errors.
   ```swift
   let gameScore = PFObject(className:"GameScore")
   gameScore["score"] = 5000
   gameScore["playerName"] = "Kingsley 🐶"
   gameScore["cheatMode"] = true
   gameScore.saveInBackground { success, error in
       if success {
           print("👩‍🔬✅ SUCCESS! Parse object saved")
       } else if let error = error {
           print("👩‍🔬❌ Error saving Parse object: \(error.localizedDescription)")
       } else {
           print("👩‍🔬❌ Unknown error saving Parse object")
       }
   }
   ```
1. Run your app and check the Xcode console to see if the save was a success.
1. For the final proof, head to your Parse Server Dashboard and verify that your PFObject was successfully saved in the Database section.
   <img width="1125" alt="test_parse_setup" src="https://user-images.githubusercontent.com/117043423/198956399-f877e842-1b29-49f8-9c52-89e18a6257e8.png">

## Success! Your server and app are set up and ready to go! 🚀
