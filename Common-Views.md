## Overview

These are the most common views used on iOS.

### UILabel

Labels display text. A label defaults to a single line, but if you set the line count to 0, it will use multiple lines.

* [UIKit Catalog: Labels](https://developer.apple.com/documentation/uikit/uikit-catalog-creating-and-customizing-views-and-controls)
* [UILabel Class Reference](https://developer.apple.com/documentation/uikit/uilabel)

### UIImageView

Image Views display images. By default, user-interaction is disabled. If you attach gestures to the view, and nothing happens, remember to re-enable it.

* [UIKit Catalog: Image Views](https://developer.apple.com/documentation/uikit/uikit-catalog-creating-and-customizing-views-and-controls)
* [UIImageView Class Reference](https://developer.apple.com/documentation/uikit/uiimageview)

### UIButton

You can assign buttons to trigger code on tap, via the "touch up inside" event. You could also trigger code on other events, like when the user first presses down, but hasn't lifted their finger.

* [UIKit Catalog: Buttons](https://developer.apple.com/documentation/uikit/uikit-catalog-creating-and-customizing-views-and-controls)
* [UIButton Class Reference](https://developer.apple.com/documentation/uikit/uibutton)

### UITextField

Text fields are for single lines of text input, like a form field. They're similar to an HTML `input` tag of type `text`.

* [UIKit Catalog: Text Fields](https://developer.apple.com/documentation/uikit/uikit-catalog-creating-and-customizing-views-and-controls)
* [UITextField Class Reference](https://developer.apple.com/documentation/uikit/uitextfield)

### UITextView

UITextView is for long blocks of (possibly editable) text.

* [UIKit Catalog: Text Views](https://developer.apple.com/documentation/uikit/uikit-catalog-creating-and-customizing-views-and-controls)
* [UITextView Class Reference](https://developer.apple.com/documentation/uikit/uitextview)

### UIScrollView

Unlike a webpage, if your view is too large to fit on screen, it won't automatically become scrollable. If you want to make a large view scrollable, place it inside a scroll view.

* [UIKit Catalog: Scroll Views](https://developer.apple.com/documentation/uikit/uikit-catalog-creating-and-customizing-views-and-controls)
* [UIScrollView Class Reference](https://developer.apple.com/documentation/uikit/uiscrollview)

### UITableView

Table views display long lists of items. It is one of the most common root views on iOS. These are covered in greater detail in [[Table View Guide|Table View Guide]].

* [UIKit Catalog: Table Views](https://developer.apple.com/documentation/uikit/uikit-catalog-creating-and-customizing-views-and-controls)
* [Table View Programming Guide](https://developer.apple.com/documentation/uikit/table-views)
* [UITableView Class Reference](https://developer.apple.com/documentation/uikit/uitableview)