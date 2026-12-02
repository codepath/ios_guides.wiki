## Creating a new project

### Step 1: Generate Xcode Project

In Xcode, select File->New->Project, choose iOS, and then choose the **App** template. (In Xcode 11 and earlier this template was called *Single View Application* / *Single View App*; Apple consolidated several iOS app templates into one **App** template in Xcode 12.) The other templates (Game, Augmented Reality, etc.) are for specialized projects, so for general work you'll choose **App**.

![New Project|600](https://i.imgur.com/cNAyOcp.gif)

### Step 2: Lay Out Views Without Auto Layout

Layout in iOS is very simple: it's based on absolute positioning and nesting views. Unlike HTML, there is no flow (automatic wrapping of views) and no box model (margin and padding). Auto Layout is a set of rules that allows the views to be elastic to small dimension changes and responsive to orientation changes and to phones / tablets.

Until we learn how to use Auto Layout, it can complicate things unnecessarily, so we'll position views by hand for now. Since Xcode 11 you don't have to turn Auto Layout off to do this. Each view has a **Layout** option in the Size inspector, and its default setting, **Automatic**, translates the view's autoresizing mask into constraints whenever the view has no constraints in the storyboard. As long as you don't add constraints, the views you drag onto the canvas keep the position and size you give them. You can also set a view's Layout option to translate its autoresizing mask into constraints explicitly.

If your version of Xcode shows a storyboard-wide Auto Layout checkbox, you can uncheck it instead, as shown below.

![Disable Auto Layout|600](https://i.imgur.com/UPRQRIy.gif)
