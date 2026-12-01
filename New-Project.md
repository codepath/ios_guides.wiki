# Starting a New Project in Xcode

## 1. Create the Project

1. Launch Xcode and choose "Create a new Xcode project" or from within Xcode, click on File -> New -> Project<br>

   <img width="300" alt="Xcode_launch" src="https://github.com/codepath/ios_guides/assets/74223402/2cba5b3e-c1e9-4ae3-a91d-5c76cd725930">

1. Create an iOS App, and click *Next*.<br>
   
   <img width="400" alt="Xcode_selection" src="https://github.com/codepath/ios_guides/assets/74223402/de13dfad-6f64-4d1a-a2b0-c327a11161fb">

1. You'll be presented with a number of options.
   - **Product Name** - The product name is just the name of your app, e.g., "MyProject"
   - **Team** - This is tied to your Apple ID. To add your Apple ID, go to Xcode -> Settings -> Accounts (Preferences on macOS 12 and earlier), and click on the + sign on the bottom left.
   - **Organization Identifier** -  By convention, iOS uses [reverse domain name notation](https://en.wikipedia.org/wiki/Reverse_domain_name_notation) for identifiers. Type a Unique name -> *com.myuniquename*
   - **Interface** - This is how you will be graphically building your user interfaces. **SwiftUI** is Apple's recommended choice for new projects. Select **Storyboard** if you are following a course or guide that targets UIKit.
   - **Language** - Use Swift or Objective-C, depending on your preferences, the course you are enrolled in, or your app requirements.
   - **Storage** - Leave it as None. Selecting Core Data will add the boilerplate setup code for you.
   - **Testing System** - This is optional. In Xcode 16 and later, choose a testing system from this pop-up menu (Swift Testing or XCTest for unit tests, with XCTest for UI tests), and Xcode adds a unit test target and a UI test target to the project. Earlier versions of Xcode had an **Include Tests** checkbox here instead. Read more in Apple's [Adding tests to your Xcode project](https://developer.apple.com/documentation/xcode/adding-tests-to-your-xcode-project) and [Testing your apps in Xcode](https://developer.apple.com/documentation/xcode/testing-your-apps-in-xcode).<br>

   <br><img width="400" alt="Xcode_project_details" src="https://github.com/codepath/ios_guides/assets/74223402/5d3bde1b-f2d2-4325-95db-ea61ae2d3d98">

1. When you click *Next*, you'll be prompted for a location to save it. Enable "Create a Git repository."<br>

   <img width="500" alt="Xcode_git_repo" src="https://github.com/codepath/ios_guides/assets/74223402/9facbc7d-5a83-4934-9f54-727899139948">

## 2. Add .gitignore

The .gitignore file will tell git which files to ignore. Here are a few useful .gitignore templates to start with, depending on if you're using Objective-C or Swift.

- [Objective-C .gitignore](https://raw.githubusercontent.com/github/gitignore/main/Objective-C.gitignore)
- [Swift .gitignore](https://raw.githubusercontent.com/github/gitignore/main/Swift.gitignore)
