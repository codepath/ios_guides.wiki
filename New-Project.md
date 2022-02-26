# Starting a New Project in Xcode

## 1. Create the Project

1. Launch Xcode and choose "Create a new Xcode project" or from within Xcode, Click on File -> New -> Project</br>

   <img src="https://i.imgur.com/kJcVvo4.png" width="300" /></br>

1. Create an iOS App, and click *Next*.</br>

   <img src="https://i.imgur.com/OrG1gGm.png" width="400" /></br>

1. You'll be presented with a number of options.
   - **Product Name** - The product name is just the name of your app, e.g., "MyProject"
   - **Team** - This is tied to your Apple ID. To add your Apple ID, go to Xcode -> Preferences -> Accounts, and click on the + sign on the bottom left.
   - **Organization Identifier** -  By convention, iOS uses [reverse domain name notation](http://en.wikipedia.org/wiki/Reverse_domain_name_notation) for identifiers. Type a Unique name -> *com.myuniquename*
   - **Interface** - This is how you will be graphically building your user interfaces. Select Storyboard, as it is currently more robust and stable than Swift UI.
   - **Language** - Use Swift or Objective-C, depending on which course you are enrolled in or on your app requirements.
   - **Use Core Data** - It will add the boilerplate Core Data setup code for you. Leave it unchecked.
   - **Include Tests** - This is optional. Read more about Unit Tests from [Apple](https://developer.apple.com/documentation/xcode/testing-your-apps-in-xcode). </br></br>


   <img src="https://i.imgur.com/cEcwadF.png" width="400" />

1. When you click *Next*, you'll be prompted for a location to save it. Enable "Create a Git repository."</br>

   <img src="https://i.imgur.com/HM7FDKK.png" width="500" /></br>

## 2. Add .gitignore

The .gitignore file will tell git which files to ignore. Here are a few useful .gitignore templates to start with, depending on if you're using Objective-C or Swift.

- [Objective-C .gitignore](https://raw.githubusercontent.com/github/gitignore/master/Objective-C.gitignore)
- [Swift .gitignore](https://raw.githubusercontent.com/github/gitignore/master/Swift.gitignore)
