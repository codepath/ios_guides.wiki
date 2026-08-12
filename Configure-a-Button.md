### Step 1: Add Button from Object Library
Open the Library (click the **+** Library button in Xcode's toolbar, use the *View -> Libraries* menu, or press *shift-command-L*). Then, in the search bar type in 'button' to filter the results. Click and drag the Button icon onto your view in the storyboard.  

![Add Button|700](https://i.imgur.com/TtyGj0S.gif)

### Step 2: In Interface Builder, configure image/title/background image
Select the Attributes Inspector in the far right Utilities Panel. Make sure that the button is selected on the storyboard. In the input labeled Title, you can change the title text. In the Background combo box, you can select an image that will show up behind the button text. Finally, in the Image combo box you can select an Image that appears inline with the text.  

![Change Button Properties|700](https://i.imgur.com/1Q2KgJV.gif)

### Step 3: Configure various button states
In the Utilities Panel, you can change the state of the button that you are configuring the properties of. For example, you could set the image for the Default state. Then select the Selected state in the State Config drop down and set the image for that state to be different. Thus, when the button is selected it will show a different image.  

![Change Button States|700](https://i.imgur.com/mFcyb1W.gif)

### Step 4: Adjust content insets and padding
Modern buttons are laid out by [`UIButton.Configuration`](https://developer.apple.com/documentation/uikit/uibutton/configuration-swift.struct) (iOS 15+). Pick a configuration style, then set [`contentInsets`](https://developer.apple.com/documentation/uikit/uibutton/configuration-swift.struct/contentinsets) (the distance from the button's content area to its bounds), [`imagePadding`](https://developer.apple.com/documentation/uikit/uibutton/configuration-swift.struct/imagepadding) (the distance between the button's image and text), and [`titlePadding`](https://developer.apple.com/documentation/uikit/uibutton/configuration-swift.struct/titlepadding) (the distance between the title and subtitle labels):

```swift
var config = UIButton.Configuration.plain()
config.contentInsets = NSDirectionalEdgeInsets(top: 8, leading: 16, bottom: 8, trailing: 16)
config.imagePadding = 8
config.titlePadding = 4
button.configuration = config
```

In Interface Builder, setting the button's **Style** in the Attributes Inspector to Plain, Gray, Tinted, or Filled opts the button into a `UIButton.Configuration`.

> **Legacy:** Buttons whose Style is **Default** still use the Attributes Inspector's adjacent Edge/Inset controls (select title or image in the Edge drop down, then set the top, bottom, left, and right amounts), shown in the animation below. These controls set `titleEdgeInsets` / `imageEdgeInsets`, which Apple deprecated in iOS 15 — configuration-based buttons ignore them.

![Button Insets|700](https://i.imgur.com/72kMTmW.gif)

### Step 5: Call a function when the button is tapped
To run code on button events like *touch down* or *touch up inside*, switch to assistant mode to show the button side by side with the Swift view controller. Ctrl-drag from the button to the Swift file and create an action with the event that you want. You can create multiple actions for different events.

![Assistant|700](https://i.imgur.com/L2bdou3.gif)

### Step 6: Toggle the selected state in the Action
Ctrl-drag from the button to the Swift file. Select Action (not Outlet) and this time change the Type from AnyObject to UIButton. Select the event, which is usually Touch Up Inside. Now the action function in your Swift file will show sender as type UIButton. This means that you can change properties on the button that was tapped.

- For **setting the button state** to selected: 

```swift
sender.isSelected = true
```

- For **toggling back and forth** between selected and normal states: 

```swift
sender.isSelected = !sender.isSelected
```
  
![Assistant|700](https://i.imgur.com/0deF0SS.gif)

### Step 7: Disable a button
Go to the Attributes inspector page on the Utilities Panel. Make sure the button is selected. Scroll down to find the enabled checkbox. Uncheck it. The button will be disabled.  

![Button Disabled|700](https://i.imgur.com/cvL07jj.gif)
