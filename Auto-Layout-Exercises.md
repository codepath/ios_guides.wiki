These are a few basic and more complicated Auto Layout exercises that demonstrate view hierarchies with an average layout complexity.

### Exercise 1 - Basic Auto Layout

![Basic|200](https://i.imgur.com/rTmdGd4.jpg)&nbsp;&nbsp;![Basic|200](https://i.imgur.com/puyV4F2.jpg)

- [Download the starter project](https://www.dropbox.com/s/b3d93tqpokuxg7s/BasicAutoLayout%20-%20Incomplete.zip?dl=0).
- FirstViewController is created using Interface Builder. Add Auto Layout constraints so that the following conditions are met when switching between an iPhone simulator and an iPad simulator:
   - The gray view has fixed left and right margins (i.e., grows in width), but has a fixed height.
   - The blue view is pinned below the gray view and to the right side of the superview. It has a fixed height and width.
   - The label is pinned to the left side of the superview and the left side of the blue view.
   - The red view is pinned to the bottom of the superview and is horizontally centered.
- SecondViewController is created using programmatic view code. Add the same constraints as above using the Visual Format Language.

### Exercise 2 - Yelp

![Yelp Before|200](https://i.imgur.com/BD38xL6.jpg)&nbsp;&nbsp;![Yelp After|200](https://i.imgur.com/Jp3DP4T.jpg)

1. [Download the starter project](https://www.dropbox.com/s/iqlj4wtt9o23brs/Yelp%20-%20Incomplete.zip?dl=0) which should look like the image on the left in the simulator.
2. Add the appropriate Auto Layout constraints in the custom cell. Here are some hints:
   - Start from the top of the cell and clear the warnings as you move down the cell.
   - You'll need to configure the Content Hugging Priority to resolve the Auto Layout warning between the title label and the distance label.
   - You'll need to configure the Compression Resistance Priority before the title will start wrapping.
   - For each multi-line label, set **Lines** (`numberOfLines`) to `0` and constrain the label's leading and trailing edges so that Auto Layout defines its width. Per Apple's [`UILabel`](https://developer.apple.com/documentation/uikit/uilabel) reference, a label whose width comes from constraints adjusts its intrinsic height to show all of its text, so you don't need to set [`preferredMaxLayoutWidth`](https://developer.apple.com/documentation/uikit/uilabel/preferredmaxlayoutwidth) in `layoutSubviews` or `awakeFromNib` as older tutorials did.
   - Make sure there is an unbroken chain of vertical constraints and views from the top edge of the cell's content view to its bottom edge, so that Auto Layout can calculate the cell's height ([Working with Self-Sizing Table View Cells](https://developer.apple.com/library/archive/documentation/UserExperience/Conceptual/AutolayoutPG/WorkingwithSelf-SizingTableViewCells.html)).
   - Set the table view's [`rowHeight`](https://developer.apple.com/documentation/uikit/uitableview/rowheight) to `UITableView.automaticDimension` (Swift) / `UITableViewAutomaticDimension` (Objective-C) in code, for example in `viewDidLoad`. Because the cell is designed in Interface Builder, the table view otherwise uses the row height from the storyboard instead of self-sizing.
   - Keep [`estimatedRowHeight`](https://developer.apple.com/documentation/uikit/uitableview/estimatedrowheight) nonzero, because self-sizing cells don't work when it is `0`. Its default, `UITableView.automaticDimension`, lets the table view choose an estimate. You can also set it close to your typical row height (for example, `tableView.estimatedRowHeight = 85`), since the table view sizes items such as the scroll indicator from the estimate.
