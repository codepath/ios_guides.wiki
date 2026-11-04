You can choose whether to display as an alert or action sheet style. 

## Using Alert style

The alert style presents modally in the center of their presenting view controllers. 

![Alert|250](https://i.imgur.com/cMAZh9H.gif)

### Step 1: Create the UIAlertController

Create the alert controller as below, setting `preferredStyle` to `.alert`:

```swift
let alertController = UIAlertController(title: "Title", message: "Message", preferredStyle: .alert)
```

```objc
UIAlertController *alert = [UIAlertController alertControllerWithTitle:@"Title"
                                                                           message:@"Message"
                                                                    preferredStyle:(UIAlertControllerStyleAlert)];
```

### Step 2: Add buttons

Create a UIAlertAction for each button to display and respond to.

```swift
// create a cancel action
let cancelAction = UIAlertAction(title: "Cancel", style: .cancel) { (action) in
    // handle cancel response here. Doing nothing will dismiss the view.
}
// add the cancel action to the alertController
alertController.addAction(cancelAction)

// create an OK action
let OKAction = UIAlertAction(title: "OK", style: .default) { (action) in
    // handle response here.
}
// add the OK action to the alert controller
alertController.addAction(OKAction)
```
```objc
// create a cancel action
UIAlertAction *cancelAction = [UIAlertAction actionWithTitle:@"Cancel"
                                                    style:UIAlertActionStyleCancel
                                                  handler:^(UIAlertAction * _Nonnull action) {
                                                         // handle cancel response here. Doing nothing will dismiss the view.
                                                  }];
// add the cancel action to the alertController
[alert addAction:cancelAction];

// create an OK action
UIAlertAction *okAction = [UIAlertAction actionWithTitle:@"OK"
                                                   style:UIAlertActionStyleDefault
                                                 handler:^(UIAlertAction * _Nonnull action) {
                                                         // handle response here.
                                                 }];
// add the OK action to the alert controller
[alert addAction:okAction];
```

Adding two buttons will place them side by side in the alert. Adding more than two buttons stacks them in the view similar to the ActionSheet style.


### Step 3: Show the UIAlertController

```swift
present(alertController, animated: true) {
    // optional code for what happens after the alert controller has finished presenting
}
```
```objc
[self presentViewController:alert animated:YES completion:^{
    // optional code for what happens after the alert controller has finished presenting
}];
```
If you wish to call `present()` outside a view controller, you would do:

```swift
// UIApplication.shared.keyWindow is deprecated in iOS 13+. Since iOS 13, windows belong to a
// UIWindowScene, so find the foreground-active scene and use its key window (UIWindowScene.keyWindow
// requires iOS 15+; for iOS 13/14, replace `?.keyWindow` with `?.windows.first(where: { $0.isKeyWindow })`).
UIApplication.shared.connectedScenes
    .compactMap { $0 as? UIWindowScene }
    .first { $0.activationState == .foregroundActive }?
    .keyWindow?.rootViewController?.present(alertController, animated: true) {
        // optional code for what happens after the alert controller has finished presenting
    }
```
```objc
// UIApplication.sharedApplication.keyWindow is deprecated in iOS 13+. connectedScenes is a
// NSSet with no guaranteed ordering, so filter for the foreground-active scene explicitly.
UIWindowScene *windowScene = nil;
for (UIScene *scene in [UIApplication sharedApplication].connectedScenes) {
    if ([scene isKindOfClass:[UIWindowScene class]] &&
        scene.activationState == UISceneActivationStateForegroundActive) {
        windowScene = (UIWindowScene *)scene;
        break;
    }
}
[windowScene.keyWindow.rootViewController presentViewController:alert
                                                       animated:YES
                                                     completion:^{
                                                         // optional code for what happens after the alert controller has finished presenting
                                                     }];
```

## Using Action Sheet style

The action sheet style anchors the view to the bottom of the presenting view controller.

![Action|250](https://i.imgur.com/8JfoPh3.gif)

### Step 1: Create the UIAlertController

Create the alert controller as below, setting `preferredStyle` to `.actionSheet`:

```swift
let alertController = UIAlertController(title: "Title", message: "Message", preferredStyle: .actionSheet)
```

### Step 2: Add buttons

Create a UIAlertAction for each button to display and respond to. The destructive style shows the button text in red.

```swift
let logoutAction = UIAlertAction(title: "Log Out", style: .destructive) { (action) in
    // handle case of user logging out
}
// add the logout action to the alert controller
alertController.addAction(logoutAction)     

let cancelAction = UIAlertAction(title: "Cancel", style: .cancel) { (action) in
    // handle case of user canceling. Doing nothing will dismiss the view.
}
// add the cancel action to the alert controller
alertController.addAction(cancelAction)
```

### Step 3: Show the UIAlertController

```swift
present(alertController, animated: true) {
    // optional code for what happens after the alert controller has finished presenting
}
```
