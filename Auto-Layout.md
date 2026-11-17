## Overview

Traditional Cocoa layout is explicit. You set frame values, and how they should resize when the parent view resizes. If you needed something more complicated than simple "Springs and Struts," you would have to write the layout code yourself.

Auto Layout is about setting up rules for your views, such as "20 points between these two views," and "the left view is 200 points wide," and "these views are vertically aligned." Auto Layout's engine figures out how to resolve all *constraints*. This allows you to focus more on intention, instead of view code.

### Benefits

Auto Layout is useful when dealing with varying input. Say you're showing a list of user messages; traditionally, you'd have to calculate the height of the text, plus padding. With auto layout, the calculation is handled for you.

Auto Layout can simplify localization. For instance, it's a common pain to size buttons to fit text in languages like German, where words are significantly larger. With Auto Layout, the button can automatically size itself for its content.

Auto Layout is recommended when supporting multiple platforms. Say you want a view flush against the tab bar in your universal app. Previously, you might have hardcoded the tab bar height at "49" on iPhone and "56" on iPad; alternately, you could have inspected the current platform's tab bar height at runtime, but that adds complexity. With Auto Layout, you just add a constraint to the view's [`safeAreaLayoutGuide`](https://developer.apple.com/documentation/uikit/uiview/safearealayoutguide), which Apple introduced in iOS 11 as a single replacement for the now-deprecated `topLayoutGuide` and `bottomLayoutGuide` properties on `UIViewController`.

### Drawbacks

The biggest hurdle with Auto Layout is complexity. A rule based system can be overkill for really simple things; just ask anyone who has tried to center a DIV in CSS.

In a complex layout with many constraints, performance can be a consideration. The old advice to avoid Auto Layout in table views with many cells is obsolete, though: Apple's [Creating self-sizing table view cells](https://developer.apple.com/documentation/uikit/creating-self-sizing-table-view-cells) article builds its cells on Auto Layout constraints, which is what lets rows resize themselves automatically for Dynamic Type.

## Constraints

A constraint is a rule. It could involve alignment, width, spacing, and more. A view's constraints must define both its size and its position without ambiguity, so as a rule of thumb expect two constraints per dimension, or four per view. A view with an [intrinsic size](#intrinsic-size), such as a label or button, supplies its own width and height, so it needs fewer. Constraints cannot contradict each other.

### Constant and Multiplier

Often constraints rely on the "constant" property. Say you want two views 20 points apart; you will connect a constraint to the two views, and adjust the constant to "20".

There is also the multiplier property. Each constraint is a linear equation of the form `item1.attribute1 = multiplier × item2.attribute2 + constant`, so the multiplier scales the second item's attribute, not the constant. A spacing constraint like the one above uses a multiplier of 1; to change the distance to 40 points, change the constant to "40". The multiplier is for proportional relationships, such as making one view's width half of another view's width with a multiplier of "0.5".

### Priorities

If multiple constraints compete with each other, the winner is determined by priority.

### Intrinsic Size

Certain views, like text labels, have a preferred size. Labels want to encompass the text within them. You could say the inner text defines its "Intrinsic Size." You can rely on this size to define the width of the view.

This is especially useful when localizing buttons with long text. You can specify where it should sit, and it will expand to fit its content.

### Compression Resistance and Content Hugging

Especially when dealing with text, views can have a certain elasticity. You may want a button to shrink as less space is available, until it is flush against the button text. Or you may want the button to expand when more space is available, adding more padding to the left and right of the text.

*Compression Resistance* is how much a view doesn't want to shrink. *Content Hugging* determines how much a view prefers to be flush with its content, e.g. a button preferring to be flush with its text.

### Layout Margins

Often, you'll want space between a parent view and its subview. Rather than hard code these margins into the subview's constraints, specify them in the parent's layout margins. In Interface Builder, Control-dragging a constraint between a view and its superview uses the superview's margins by default, and the pin tool's **Constrain to margins** checkbox chooses between the superview's margins (checked) and its edges (unchecked). In code, a constraint to a view's edge anchors, such as `leadingAnchor`, is flush with the edge; to pin to the margins instead, use the anchors of the parent's [`layoutMarginsGuide`](https://developer.apple.com/documentation/uikit/uiview/layoutmarginsguide).

> **Note:** As of iOS 27.1, the default layout margins for a plain `UIView` are zero, so a margin-pinned subview sits flush against such a parent unless you set the margins yourself. A view controller's root view still gets nonzero margins from [`systemMinimumLayoutMargins`](https://developer.apple.com/documentation/uikit/uiviewcontroller/systemminimumlayoutmargins), and a subview of that root view can inherit them by setting [`preservesSuperviewLayoutMargins`](https://developer.apple.com/documentation/uikit/uiview/preservessuperviewlayoutmargins) to `true`. See the [iOS & iPadOS 27.2 release notes](https://developer.apple.com/documentation/ios-ipados-release-notes/ios-ipados-27_2-release-notes) (UIKit section).

## Implementation

### Interface Builder

The most straightforward way to add constraints is through Interface Builder. In addition to providing a quick glance as to available constraints, and what constraints are installed on each view, it will provide warnings when constraints are ambiguous or contradictory.

### Programmatic

You can attach constraints in code by constructing `NSLayoutConstraint` objects. Before adding programmatic constraints to a view, set `translatesAutoresizingMaskIntoConstraints` to `false` on that view, otherwise UIKit will translate the view's autoresizing mask into constraints that conflict with yours.

Since iOS 9, the recommended API is [`NSLayoutAnchor`](https://developer.apple.com/documentation/uikit/nslayoutanchor) — a fluent factory exposed as properties on `UIView` and `UILayoutGuide` (and on `NSView` in AppKit). Apple's own documentation notes that the anchor API "provides several advantages over using the `NSLayoutConstraint` API directly."

```swift
titleLabel.translatesAutoresizingMaskIntoConstraints = false
NSLayoutConstraint.activate([
    titleLabel.leadingAnchor.constraint(equalTo: view.safeAreaLayoutGuide.leadingAnchor, constant: 16),
    titleLabel.trailingAnchor.constraint(equalTo: view.safeAreaLayoutGuide.trailingAnchor, constant: -16),
    titleLabel.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor, constant: 8),
])
```

An older alternative — [Visual Format Language](https://developer.apple.com/documentation/uikit/nslayoutconstraint/constraints(withvisualformat:options:metrics:views:)) — lets you describe multiple constraints with an ASCII-art-like string such as `|-[findButton]-[findNextButton]-[findField(>=20)]-|`. It still works, but anchors are the more common style in current Apple sample code and tutorials.

## Resources

* [Achieving Zen with Auto Layout](https://vimeopro.com/360conferences/360idev-2013/video/75232527)
* [Apple's Auto Layout Guide (archived)](https://developer.apple.com/library/archive/documentation/UserExperience/Conceptual/AutolayoutPG/index.html)
* [UIScrollView and Auto Layout (Technical Note TN2154, archived)](https://developer.apple.com/library/archive/technotes/tn2154/_index.html)

