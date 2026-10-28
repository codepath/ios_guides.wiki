## Overview

UIKit comes with a set of default transitions for navigation controllers and modal view controllers. For instance, when you push a new view controller onto a navigation controller, it slides in from the right. iOS 7 introduced an API for providing your own custom transitions. In the case of tab bars, you can even add animation where the default implementation provides none.

These transitions do not apply to the container view controllers you write yourself. However, since so many applications are built upon navigation controllers, tab bar controllers, and modals, it's a useful API to understand.

There are two types of transitions. The first is an **animation transition**, which is not interactive. This includes the simple pop animation when you tap "Back" in a navigation controller.

The second type of transition is an **interactive transition**. This is seen when you bezel-swipe to go back in a navigation controller. In this transition, the user can begin the transition, scrub back and forth while they make up their mind, and then either complete the transition or cancel it. As an interactive transition has so many possible states, its API has to be more complex than the simple animation transition.

To start, this guide lists the components that work together to make a transition. Next, this guide will cover a simple, non-interactive animation transition. Finally, it will cover interactive transitions.

## The Components

### The Context Object

The context object, `UIViewControllerContextTransitioning`, is used through transitions to provide details for the code you're going to write. These details include:

* The two view controllers involved
* Their start and end frames
* The container view that contains both view controllers' views.

Finally, it contains a callback you will call when you're done with your transition, to signal that the transition is complete.

### The Transition Delegate

You will fill out a delegate method that returns an "Animation Controller" object, which actually performs the transition animation. The transition delegate method only returns this object.

Different types of view controllers ask for the animation controller using different delegate methods:

* Navigation Controller: `UINavigationControllerDelegate`'s `navigationController(_:animationControllerFor:from:to:)`
* Tab Bar Controller: `UITabBarControllerDelegate`'s `tabBarController(_:animationControllerForTransitionFrom:to:)`
* Modals: `UIViewControllerTransitioningDelegate`
  * Presentation: `animationController(forPresented:presenting:source:)`
  * Dismissal: `animationController(forDismissed:)`

### The Animation Controller

The animation controller is responsible for simple, non-interactive animations. The name "controller" may be confusing, as it is *not* a subclass of `UIViewController`. It is a protocol with two required methods.

* `transitionDuration(using:)`: The duration of your animation
* `animateTransition(using:)`: Your animation logic

Your `animateTransition(using:)` method must do two things: add the new view controller to the container view, and call `completeTransition(_:)` on your transition context object when the transition is complete.

Here is a very simple implementation that just fades between view controllers:

```swift
class SimpleAnimationController: NSObject, UIViewControllerAnimatedTransitioning {
    func transitionDuration(using transitionContext: UIViewControllerContextTransitioning?) -> TimeInterval {
        return 0.35
    }

    func animateTransition(using transitionContext: UIViewControllerContextTransitioning) {
        guard let toViewController = transitionContext.viewController(forKey: .to) else {
            transitionContext.completeTransition(false)
            return
        }
        transitionContext.containerView.addSubview(toViewController.view)
        toViewController.view.alpha = 0.0
        UIView.animate(withDuration: 0.35, animations: {
            toViewController.view.alpha = 1.0
        }, completion: { _ in
            transitionContext.completeTransition(!transitionContext.transitionWasCancelled)
        })
    }
}
```

To wire this up to your view controller, set the navigation controller's delegate in `viewDidLoad()`, as Apple's [CustomTransitions sample](https://developer.apple.com/library/archive/samplecode/CustomTransitions/Listings/CustomTransitions_Checkerboard_AAPLCheckerboardFirstViewController_m.html) does. Avoid `awakeFromNib()`: it is only sent to objects loaded from a nib or storyboard, and it can run before the view controller is embedded in a navigation controller, when [`navigationController`](https://developer.apple.com/documentation/uikit/uiviewcontroller/navigationcontroller) is still `nil`.

```swift
class MyViewController: UIViewController, UINavigationControllerDelegate {

    override func viewDidLoad() {
        super.viewDidLoad()
        self.navigationController?.delegate = self
    }

    func navigationController(_ navigationController: UINavigationController, animationControllerFor operation: UINavigationController.Operation, from fromVC: UIViewController, to toVC: UIViewController) -> UIViewControllerAnimatedTransitioning? {
        return SimpleAnimationController()
    }
}
```

### Interactive Transitions

Before you can write an interactive transition, make sure you have implemented the animation transition, above. UIKit will only check for interactive transition support if it is already using a custom animation controller.

In this example, we'll use a pan gesture to trigger a custom animation for popping off a UINavigationController. To keep everything in one place, we're going to put all the logic in the previous animation controller we've been using. This is a common pattern.

We attach the gesture recognizer, and have it call `didPan(_:)` on our transition controller. When we want the interactive animation to kick off, we call `popViewController(animated:)` as normal.

```swift
class MyFadeTransition: NSObject, UIViewControllerAnimatedTransitioning {
    unowned var transitioningController: UIViewController
    var usingGesture: Bool = false

    init(transitioningController: UIViewController) {
        self.transitioningController = transitioningController
    }

    @objc func didPan(_ gesture: UIPanGestureRecognizer) {
        switch gesture.state {
        case .began:
            self.usingGesture = true
            self.transitioningController.navigationController?.popViewController(animated: true)
        // Other gesture states follow...
        default:
            break
        }
    }
}
```

Now the view controller will ask the transition delegate for an interactive transition controller. If you return nil, it will just run the previous, non-interactive transition.

```swift
func navigationController(_ navigationController: UINavigationController, interactionControllerFor animationController: UIViewControllerAnimatedTransitioning) -> UIViewControllerInteractiveTransitioning? {
    if myInteractiveTransitionAnimation.usingGesture {
        return myInteractiveTransitionAnimation
    } else {
        return nil
    }
}
```

We used the flag `usingGesture` so the interactive transition only kicks off if the user is performing a gesture.

Next, we would implement the `UIViewControllerInteractiveTransitioning` methods. However, Apple has provided a helpful class you can subclass, which makes things easier, and most people use: `UIPercentDrivenInteractiveTransition`. This object runs our simple animation, records the animation, and lets us scrub between points by calling `update(_:)`.

Here is an abridged version of our code, now subclassing this "Percent Driven" transition.

```swift
class MyFadeTransition: UIPercentDrivenInteractiveTransition, UIViewControllerAnimatedTransitioning {

    // Previous code omitted

    @objc func didPan(_ gesture: UIPanGestureRecognizer) {
        let point = gesture.location(in: transitioningController.view)
        let percent = max(min(Float(point.x / 300.0), 0.99), 0.0)
        switch gesture.state {
        case .began:
            self.usingGesture = true
            self.transitioningController.navigationController?.popViewController(animated: true)
        case .changed:
            self.update(CGFloat(percent))
        case .ended, .cancelled:
            if percent > 0.5 {
                self.finish()
            } else {
                self.cancel()
            }
            self.usingGesture = false
        default:
            NSLog("Unhandled state")
        }
    }
}
```

If the user completed more than 50% of the gesture, we call `finish()` to finish the transition. If the user swiped less, we decide they've abandoned the transition, and call `cancel()`.

Notice that the value is clamped so that it never reaches 1. If the transition ends on 1, the framework has been known to show an animation glitch.

### Further Reading
* [View Controller Transitions](https://www.objc.io/issues/5-ios7/view-controller-transitions)
* [Custom Transitions on iOS — example code](https://github.com/ObjectiveToast/CustomTransitions)
* [Custom UIViewController Transitions — example code](https://github.com/TeehanLax/UIViewController-Transitions-Example)
* [Custom transitions on iOS 7](https://coderwall.com/p/njtb0q/custom-transitions-on-ios-7-a-little-bit-about-ux)
