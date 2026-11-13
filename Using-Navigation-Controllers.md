Push/pop navigation is one of the common types of navigation in iPhone apps, and it is easy to set up. A navigation controller manages a stack of view controllers. It is always initialized with a view controller and view controllers can be pushed onto the stack or removed from the stack.

Follow the steps below to set up a navigation controller in Storyboard. To set one up programmatically, see [[Using navigation controllers without storyboards|Navigation-Controller#using-navigation-controllers-without-storyboards]].

<img src="https://i.imgur.com/JBrxKdh.gif" height="568" width="320" />

## Using Navigation Controllers in Storyboard

### Step 1: Embed a View Controller in a Navigation Controller

In your storyboard, select the view controller that should be the first screen of the navigation stack, then choose **Editor > Embed In > Navigation Controller** from the menu bar.

![Embed in Navigation|600](https://i.imgur.com/PCYxRP9.gif)
<br/>
What changes? Notice there is another View Controller added, including another scene. There is also a gray arrow that indicates that the Nav controller is now the main entry point, or Initial View Controller. A link is also established between the Nav and the original View Controller. 

### Step 2: Create push segues to any view controller

![Creating a push segue|600](https://i.imgur.com/tSTAZj4.gif)
First make sure you have two View Controllers. Control-Drag from the source View Controller to the Destination View Controller. Choosing `show` will implement a standard segue (Pronounced seg-way). Read more about Showing View Controller from the [Apple Developer documentation](https://developer.apple.com/documentation/uikit/showing-and-hiding-view-controllers).

### Step 3: Popping a View Controller

By default, navigation controllers provide a navigation bar with a back button. If you want to go back to the previous view controller using code, then you can call the `popViewController(animated:)` method, as shown below.

```swift
//In Swift
navigationController!.popViewController(animated: true)
```
```objc
//In Objective-C
[self.navigationController popViewControllerAnimated:YES];
```


