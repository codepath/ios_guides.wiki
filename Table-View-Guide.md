## Overview

[`UITableViews`][uitableview] are one of the most commonly used views in
iOS programming.  They are used to display grouped lists of *cells*.
Here are some examples of `UITableViews`:

<a href="https://imgur.com/sI6L9Bx"><img src="https://i.imgur.com/sI6L9Bx.jpg" title="Table Views" /></a>

`UITableViews` can be highly performant, displaying thousands of rows of
data. They also have built-in facilities for handling common behavior
such as scrolling, selecting rows, editing the table's contents, and
animating the addition or removal of rows.

This guide covers typical use cases and common issues that arise when
using `UITableViews`.  All our examples are provided in Swift, but they
should be easy to adapt for an Objective-C project.  Apple's own
collection of table view documentation can be found
[here][tableviewprogrammingguide].

[tableviewprogrammingguide]: https://developer.apple.com/documentation/uikit/table-views
[uitableview]: https://developer.apple.com/documentation/uikit/uitableview

## Your first `UITableView`
In order to use a `UITableView`, you must first add one to your view
controller's root view.  When working with storyboards, this can be done
in Interface Builder simply by dragging a `UITableView` from the Object
Library onto your view controller and then creating an `@IBOutlet` so
that you have a reference to your `UITableView` in your view
controller's code. Control-dragging in the Assistant Editor from the Storyboard to the ViewController.m `@interface` is a common way to do this.

<a href="https://imgur.com/lJ6cwBj"><img src="https://i.imgur.com/lJ6cwBj.gif" title="Adding A Table View" /></a>

Of course, you can also programmatically instantiate a `UITableView` and
add it as a subview to your view controller's root view.  The remainder of
this guide assumes that you are able to properly instantiate and obtain
a reference to a `UITableView`.

### `UITableView` vs `UITableViewController`
You'll notice that in the Object Library there are two objects: `Table
View` and `Table View Controller`.  You'll almost always want to use
`Table View` object.  A `Table View Controller` or
`UITableViewController` is a built-in view controller class that has its
root view set to be a `UITableView`.  This class does a small amount of
work for you (e.g.  it already implements the `UITableViewDataSource`
and `UITableViewDelegate` protocols), but the requirement that your view
controller's root view be a `UITableView` ends up being too inflexible
if you need to lay out other views in the same screen.

### The `dataSource` and `delegate` properties

As with other views in the UIKit framework, in order to use a
`UITableView` you provide it with [delegates][delegatepattern] that are
able to answer questions about what to show in the table and how the
application should respond to user interactions with the table.

The `UITableView` has two delegates that you must provide by setting the
corresponding properties on your `UITableView` object.

1. The [`dataSource`][datasource] property must be set to an object that
implements the [`UITableViewDataSource`][uitableviewdatasource] protocol.
This object is responsible for the content of the table including providing the
actual [`UITableViewCells`][uitableviewcell] that will be shown.

2. The [`delegate`][delegate] property must be set to an object that implements
the [`UITableViewDelegate`][uitableviewdelegate] protocol.  This object
controls the basic visual appearance of and user interactions with the table.
It is not technically mandatory for you to provide your own `delegate`, but in
practice you will almost always want to do something that requires implementing
your own `UITableViewDelegate`.

[delegatepattern]: http://en.wikipedia.org/wiki/Delegation_pattern
[datasource]: https://developer.apple.com/documentation/uikit/uitableview/datasource
[uitableviewdatasource]: https://developer.apple.com/documentation/uikit/uitableviewdatasource
[uitableviewcell]: https://developer.apple.com/documentation/uikit/uitableviewcell
[delegate]: https://developer.apple.com/documentation/uikit/uitableview/delegate
[uitableviewdelegate]: https://developer.apple.com/documentation/uikit/uitableviewdelegate

The following is the most basic way to set up a UITableView.

```swift
import UIKit

class ViewController: UIViewController, UITableViewDataSource {
    @IBOutlet weak var tableView: UITableView!

    let data = ["New York, NY", "Los Angeles, CA", "Chicago, IL", "Houston, TX",
        "Philadelphia, PA", "Phoenix, AZ", "San Diego, CA", "San Antonio, TX",
        "Dallas, TX", "Detroit, MI", "San Jose, CA", "Indianapolis, IN",
        "Jacksonville, FL", "San Francisco, CA", "Columbus, OH", "Austin, TX",
        "Memphis, TN", "Baltimore, MD", "Charlotte, NC", "Fort Worth, TX"]

    override func viewDidLoad() {
        super.viewDidLoad()
        tableView.dataSource = self
    }

     func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = UITableViewCell(style: .default, reuseIdentifier: nil)
        cell.textLabel?.text = data[indexPath.row]
        return cell
    }
    
    
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return data.count
    }
}
```
```objc
//  ViewController.h
#import <UIKit/UIKit.h>

@interface ViewController : UIViewController <UITableViewDataSource>

@property (weak, nonatomic) IBOutlet UITableView *tableView;

@end

//  ViewController.m
#import "ViewController.h"

@interface ViewController ()

@end

@implementation ViewController

NSArray *data;

- (void)viewDidLoad {
    [super viewDidLoad];
    data = @[@"New York, NY", @"Los Angeles, CA", @"Chicago, IL", @"Houston, TX",
             @"Philadelphia, PA", @"Phoenix, AZ", @"San Diego, CA", @"San Antonio, TX",
             @"Dallas, TX", @"Detroit, MI", @"San Jose, CA", @"Indianapolis, IN",
             @"Jacksonville, FL", @"San Francisco, CA", @"Columbus, OH", @"Austin, TX",
             @"Memphis, TN", @"Baltimore, MD", @"Charlotte, NC", @"Fort Worth, TX"];
    self.tableView.dataSource = self;
}

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath{
    UITableViewCell *cell = [[UITableViewCell alloc] initWithStyle:UITableViewCellStyleDefault reuseIdentifier:nil];
    cell.textLabel.text = data[indexPath.row];
    return  cell;
}

- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section{
    return data.count;
}
@end
```

> **Note:** As of the iOS 27 SDK, `UITableViewCell`'s built-in
> [`textLabel`](https://developer.apple.com/documentation/uikit/uitableviewcell/textlabel)
> property — along with `detailTextLabel` and `imageView` — is deprecated.
> On iOS 14 and later, the replacement is a
> [list content configuration](https://developer.apple.com/documentation/uikit/uilistcontentconfiguration-swift.struct):
> ask the cell for its default configuration with `defaultContentConfiguration()`,
> set your content on it, and assign it back to the cell's `contentConfiguration` property:
>
> ```swift
> var content = cell.defaultContentConfiguration()
> content.text = data[indexPath.row]
> cell.contentConfiguration = content
> ```
>
> The snippets in this guide keep `textLabel` so they run on older
> deployment targets, but new code should prefer content configurations.

Provided that the `@IBOutlet` `tableView` has been connected to a
`UITableView` in your storyboard, you will see something like this when running
the above code:

![Cities Table](https://i.imgur.com/ZOakSLDl.png)

__Notice that we set `self.tableView.dataSource = self`__ in the
`viewDidLoad` method.  A common error that will result in a blank or misbehaving
table is forgetting to set the `dataSource` or `delegate` property on your
`UITableView`.  __If something is not behaving the way you expect with
your `UITableView`, the first thing to check is that you have set your
dataSource and delegate properly__.

In this case, since the only view managed by our `ViewController` is the table, we
also have our `ViewController` implement `UITableViewDataSource` so that all the
code for this screen is in one place.  This is a fairly common pattern when
using UIKit delegates, but you may want to create a separate class to
implement `UITableViewDataSource` or `UITableViewDelegate` in more complex
situations.

We implement the two required methods in the `UITableViewDataSource` protocol:

1. `func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int`
is responsible for telling the `UITableView` how many rows are in each section
of the table.  Since we only have one section, we simply return the length of
our `data` array which corresponds to the number of total cells we want.  To
create tables with multiple sections we would implement the
[`numberOfSections(in:)`][numberofsections] method and possibly return different
values in our [`tableView(_:numberOfRowsInSection:)`][numberofrowsinsection] method depending on
the `section` that was passed in.

2. `func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell` is responsible for
returning a preconfigured cell that will be used to render the row in
the table specified by the `indexPath`.   The [`indexPath`][nsindexpath]
identifies a specific row in a specific section of the table via the
`indexPath.section` and `indexPath.row`.  Since we are only working with
one section, we can ignore `section` for now.

[numberofsections]: https://developer.apple.com/documentation/uikit/uitableviewdatasource/numberofsections(in:)
[numberofrowsinsection]: https://developer.apple.com/documentation/uikit/uitableviewdatasource/tableview(_:numberofrowsinsection:)
[nsindexpath]: https://developer.apple.com/documentation/foundation/indexpath

## Reusing `UITableViewCells`

An implementation of the
[`cellForRowAt`][cellforrowatindexpath] method must return an
instance of [`UITableViewCell`][uitableviewcell] that is configured with
the data for the row specified by the `indexPath`.  In the above code, we
created a new instance of the UIKit-provided `UITableViewCell`
class for each call to `cellForRowAt`.  Since our table had
only a few simple cells you might not have noticed any appreciable
performance drop.  However, in practice, you will almost __never create
a new cell object for each row__ due to performance costs and memory
implications.  This becomes especially important once you start creating
more complex cells or have tables with large numbers of rows.

In order to avoid the expensive costs of creating a new cell object for each
row, we can adopt a strategy of *cell reuse*.  Notice that the table can only
display a small number of rows on the screen at once.  This means we only have
to create *at most* as many `UITableViewCell` objects as there are rows that
appear on the screen at once.  Once a row disappears from view&mdash;say when
the user scrolls the table&mdash;we can reuse the same cell object to render
another row that comes into view.

To implement such a strategy from scratch we would need to know which rows are
currently being displayed and to be able to respond if the set of visible rows
is changed.  Luckily `UITableView` has built-in methods that make cell reuse
quite simple to implement.  We can modify our code example above to read

[cellforrowatindexpath]: https://developer.apple.com/documentation/uikit/uitableviewdatasource/tableview(_:cellforrowat:)

```swift
import UIKit

class ViewController: UIViewController, UITableViewDataSource {
    @IBOutlet weak var tableView: UITableView!

    let CellIdentifier = "com.codepath.MyFirstTableViewCell"

    let data = ["New York, NY", "Los Angeles, CA", "Chicago, IL", "Houston, TX",
        "Philadelphia, PA", "Phoenix, AZ", "San Diego, CA", "San Antonio, TX",
        "Dallas, TX", "Detroit, MI", "San Jose, CA", "Indianapolis, IN",
        "Jacksonville, FL", "San Francisco, CA", "Columbus, OH", "Austin, TX",
        "Memphis, TN", "Baltimore, MD", "Charlotte, NC", "Fort Worth, TX"]

    override func viewDidLoad() {
        super.viewDidLoad()
        tableView.dataSource = self
        tableView.register(UITableViewCell.self, forCellReuseIdentifier: CellIdentifier)
    }

    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        // If there are no cells available for reuse, it will always return a cell so long as the identifier has previously been registered
        let cell = tableView.dequeueReusableCell(withIdentifier: CellIdentifier, for: indexPath)
        cell.textLabel?.text = data[indexPath.row]
        return cell
    }

    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return data.count
    }
}
```
```objc
//  ViewController.h
#import <UIKit/UIKit.h>

@interface ViewController : UIViewController <UITableViewDataSource>

@property (weak, nonatomic) IBOutlet UITableView *tableView;

@end

//  ViewController.m
#import "ViewController.h"

@interface ViewController ()

@end

@implementation ViewController

NSArray *data;
NSString *CellIdentifier = @"com.codepath.MyFirstTableViewCell";

- (void)viewDidLoad {
    [super viewDidLoad];
    data = @[@"New York, NY", @"Los Angeles, CA", @"Chicago, IL", @"Houston, TX",
             @"Philadelphia, PA", @"Phoenix, AZ", @"San Diego, CA", @"San Antonio, TX",
             @"Dallas, TX", @"Detroit, MI", @"San Jose, CA", @"Indianapolis, IN",
             @"Jacksonville, FL", @"San Francisco, CA", @"Columbus, OH", @"Austin, TX",
             @"Memphis, TN", @"Baltimore, MD", @"Charlotte, NC", @"Fort Worth, TX"];
    self.tableView.dataSource = self;
    [self.tableView registerClass:[UITableViewCell class] forCellReuseIdentifier:CellIdentifier];
}

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath{
// If there are no cells available for reuse, it will always return a cell so long as the identifier has previously been registered    
    UITableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:CellIdentifier forIndexPath:indexPath];
    cell.textLabel.text = data[indexPath.row];
    return cell;
}

- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section{
    return data.count;
}
@end
```

In `viewDidLoad` we call our `UITableView`'s
[`register(_:forCellReuseIdentifier:)`][register] to associate the
built-in class `UITableViewCell` with the constant string identifier
`CellIdentifier`.  Notice that we do not explicitly create an instance here.
The `UITableView` will handle the creation of all cell objects for us.

In `tableView(_:cellForRowAt:)`, we call
[`dequeueReusableCell(withIdentifier:for:)`][dequeuecell] to obtain a
pre-created instance of `UITableViewCell` and then we proceed to populate this cell with the data for the given row before returning it.

[register]: https://developer.apple.com/documentation/uikit/uitableview/register(_:forcellreuseidentifier:)-3l3ct
[dequeuecell]: https://developer.apple.com/documentation/uikit/uitableview/dequeuereusablecell(withidentifier:for:)

#### Notes about the cell reuse pattern
* Be sure to provide a unique reuse identifier for each type of cell
  that you use in your table so that you don't end up accidentally getting
an instance of the wrong type of cell.  Also be sure to register
a cell identifier with the `UITableView` before attempting to dequeue
a cell using that identifier.  Attempting to call
`dequeueReusableCell(withIdentifier:for:)` with an unregistered identifier will
cause your app to crash.

* When we explicitly instantiated each cell object in `cellForRowAt` we
  were able to specify the cell `style: .default`.  When we called
`dequeueReusableCell(withIdentifier:for:)` there was no place to specify the style.
When using `dequeueReusableCell(withIdentifier:for:)` you have no control over the
initialization of your cell.  [In practice][cellstyle], you will want to create
your own subclass of `UITableViewCell` and add initialization common to all
cells in the class in the initializer.

* Any configuration of the cell on a per row basis should be done in
  `cellForRowAt`.  When designing a custom cell class be sure
to expose a way to configure properties you need to change on a per row
basis.  In this case, the built-in `UITableViewCell` gives us access to
its `textLabel` so that we are able to set different text for each row.
With more complex cells, however, you may want to provide convenience
methods that wrap the configuration logic within the custom cell class.

* There are no guarantees on the state of the cell that is returned by
  `dequeueReusableCell(withIdentifier:for:)`.  __The cell will not necessarily
be in the newly initialized state.__  In general, it will have
properties that were previously set when configuring it with the data of
another row.  Be sure to reconfigure __all__ properties to match the data of
the current row!


[cellstyle]: http://stackoverflow.com/questions/13174972/setting-style-of-uitableviewcell-when-using-ios-6-uitableview-dequeuereusablecel

## Custom cells

### Built-in cell styles
UIKit provides a number of [cell styles][defaultcellstyles] that can be
used with the built-in `UITableViewCell` class.  Depending on the cell
style you specify when initializing the `UITableViewCell` you can use
the properties `textLabel`, `detailTextLabel`, and `imageView` to
configure the contents of your cell.  As of the iOS 27 SDK, all three of
these properties are deprecated in favor of content configurations (see
the note near the top of this guide).  In practice, you'll almost never
use any of the built-in cell styles except maybe the default one that
contains a single `textLabel`.  However, you should be aware of these
properties when subclassing `UITableViewCell` and avoid using these
names for properties that refer to subviews in your own custom cell
classes.  Doing so may lead to strange bugs when manipulating the sizes
of elements in a cell.

[defaultcellstyles]: https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/TableView_iPhone/TableViewStyles/TableViewCharacteristics.html#//apple_ref/doc/uid/TP40007451-CH3-SW14

### Creating customized cells

You will rarely ever use the built-in standard `UITableViewCell` class.
In almost all cases you will want to create your own types of cells that
have components and layout matching your needs.  As with any other view
in UIKit, there are three ways you can design your custom cell type:
within a storyboard itself via prototype cells, creating a separate NIB
via Interface Builder, or programmatically laying out your cell.

All three methods can be broken down into the following steps:

1.  Design your cell's layout and populate it with UI elements that are
    configurable.  This creates a template that can then be configured later on a
per-row basis with different data.
2.  Create a subclass of `UITableViewCell` and associate it with the
    user interface for the cell.  This includes binding properties in
your class to UI elements.  You will also need to expose a way for users
of the cell class to configure the appearance of the cell based on a
given row's data.
3.  Register your cell type and give it a *reuse identifier*.
4.  Dequeue a cell instance using the reuse identifier and configure it to match
    a row's data.

We'll continue our previous example by creating a custom cell that has
two separate labels with different font sizes for the city name and
state initials.

### Using prototype cells
<!-- TODO: what about interface builder nib for view controller? -->
To use prototype cells you must be in the Storyboard and have already
placed a table view in your view controller.  In order to create a prototype
cell, you simply drag a `Table View Cell` from the Object Library onto your table
view.  You can now lay out and add objects to your prototype cell as you would with
any other view.

<a href="https://i.imgur.com/Mizr8fl.gif"><img src="https://i.imgur.com/Mizr8fl.gif" title="Creating a Prototype Cell" /></a>

Once you are satisfied with the design of your cell, you must create a custom
class and associate it with your UI template.  Select `File -> New -> File... -> Cocoa Touch Class`.  Create your class as a subclass of
`UITableViewCell`.  You must now associate your class with your prototype cell.
In the Storyboard editor, select your prototype cell and then select the
Identity Inspector.  Set the `Custom Class` property of the prototype cell to
the name of the class you just created.

<a href="https://i.imgur.com/Ov90s1P.png"><img src="https://i.imgur.com/Ov90s1P.png" title="Setting Custom Class"/></a>

You will now be able to select your custom cell class in the Assistant Editor and connect Outlets from your prototype cell into your class as you would with any other view.  Note that you must select the "content
view" of your prototype cell in order for your custom cell class to
show up under the Assistant Editor's automatic matching.

<a href="https://i.imgur.com/DhltfJY.png"><img src="https://i.imgur.com/DhltfJY.png" title="Connecting Outlets in a Prototype Cell" /></a>

Once you are satisfied with the design of your cell and the corresponding code in
your custom class, you must register your cell for reuse by providing it with a
reuse identifier.  In the storyboard editor, select your prototype cell and then
select the Attributes Inspector.  Set the Identifier field (Reuse Identifier) to
a unique string that can be used to identify this type of cell.

<a href="https://i.imgur.com/bK2jiMD.png"><img src="https://i.imgur.com/bK2jiMD.png" title="Setting the Reuse Identifier" /></a>

You can now use this identifier when calling `dequeueReusableCell(withIdentifier:for:)`
in your implementation of `cellForRowAt indexPath:`.

```swift
import UIKit

class DemoPrototypeCell: UITableViewCell {
    @IBOutlet weak var cityLabel: UILabel!
    @IBOutlet weak var stateLabel: UILabel!
}
```
```objc
//  DemoPrototypeCell.h

#import <UIKit/UIKit.h>

@interface DemoPrototypeCell : UITableViewCell

@property (weak, nonatomic) IBOutlet UILabel *cityLabel;
@property (weak, nonatomic) IBOutlet UILabel *stateLabel;

@end
```

Notice that the compiler cannot infer the type of your custom cell class from the reuse identifier and
you must explicitly cast the resulting object to the correct class.

```swift
import UIKit

class ViewController: UIViewController, UITableViewDataSource {
    @IBOutlet weak var tableView: UITableView!

    let data = ["New York, NY", "Los Angeles, CA", "Chicago, IL", "Houston, TX",
        "Philadelphia, PA", "Phoenix, AZ", "San Diego, CA", "San Antonio, TX",
        "Dallas, TX", "Detroit, MI", "San Jose, CA", "Indianapolis, IN",
        "Jacksonville, FL", "San Francisco, CA", "Columbus, OH", "Austin, TX",
        "Memphis, TN", "Baltimore, MD", "Charlotte, NC", "Fort Worth, TX"]

    override func viewDidLoad() {
        super.viewDidLoad()
        tableView.dataSource = self
    }

    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: "com.codepath.DemoPrototypeCell", for: indexPath) as! DemoPrototypeCell
        let cityState = data[indexPath.row].components(separatedBy: ", ")
        cell.cityLabel.text = cityState.first
        cell.stateLabel.text = cityState.last
        return cell
    }

    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return data.count
    }    
}
```
```objc
//  ViewController.h

#import <UIKit/UIKit.h>

@interface ViewController : UIViewController <UITableViewDataSource>

@property (weak, nonatomic) IBOutlet UITableView *tableView;

@end

//  ViewController.m

#import "ViewController.h"
#import "DemoPrototypeCell.h"

@interface ViewController ()

@end

@implementation ViewController

NSArray *data;

- (void)viewDidLoad {
    [super viewDidLoad];
    data = @[@"New York, NY", @"Los Angeles, CA", @"Chicago, IL", @"Houston, TX",
             @"Philadelphia, PA", @"Phoenix, AZ", @"San Diego, CA", @"San Antonio, TX",
             @"Dallas, TX", @"Detroit, MI", @"San Jose, CA", @"Indianapolis, IN",
             @"Jacksonville, FL", @"San Francisco, CA", @"Columbus, OH", @"Austin, TX",
             @"Memphis, TN", @"Baltimore, MD", @"Charlotte, NC", @"Fort Worth, TX"];
    self.tableView.dataSource = self;
}

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath{
    DemoPrototypeCell *cell = [tableView dequeueReusableCellWithIdentifier:@"com.codepath.DemoPrototypeCell" forIndexPath:indexPath];
    NSArray *cityState = [data[indexPath.row] componentsSeparatedByString:@", "];
    cell.cityLabel.text = cityState.firstObject;
    cell.stateLabel.text = cityState.lastObject;
    return cell;
}

- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section{
    return data.count;
}
@end
```

Putting everything together we get a table that looks like this:

![Table With Custom Cells](https://i.imgur.com/B2pYrj4l.png)

Make sure to import your `DemoPrototypeCell.h` file so your Table View can access its properties.

### Creating a separate NIB for your cell

There may be times when you do not want to use prototype cells, but
still want to use Interface Builder to lay out the design of your custom
cell.  For example, you may be working on a project without storyboards
or you may want to isolate your custom cell's complexity from the rest
of your storyboard.  In these cases, you will create a separate Interface
Builder file ([NIB][nib]) to contain your custom cell's UI template.

_NB: Technically NIB and XIB are different formats that both store
descriptions of UI templates created with Interface Builder.   The NIB
format is largely deprecated except in the names of classes and methods
in UIKit.  Most files you create with Interface Builder will have the
`.xib` extension.  We'll use the two names interchangeably throughout
this guide._

The procedure for working with a separate NIB is almost the same as
working with prototype cells.  You still design your cell in Interface
Builder and associate it with a custom cell class that inherits from
`UITableViewCell`.  The only difference is that you must now explicitly
load your NIB and register it for reuse.

You can create your NIB as you would any other view by going to `File ->
New -> File... -> iOS -> User Interface -> View` and then later create a
separate class and associate your Interface Builder view with your class
by setting the `Custom Class` property as you did with the prototype
cell.

However, __most of the time you will want to create your NIB and custom
class at once__ by selecting `File -> New -> File... -> iOS -> Source ->
Cocoa Touch Class`.  You should then create your class as a subclass of
`UITableViewCell` and tick the box marked `Also create XIB file`.  This
will create a `.xib` and `.swift` file and automatically sets the `Custom
Class` property of your table view cell to be the class you just
created.

<a href="https://imgur.com/YAUlmoD"><img src="https://i.imgur.com/YAUlmoD.png" title="source: imgur.com" /></a>

You can now open the `.xib` file in Interface Builder, edit your view
and connect IBOutlets to your custom class using the Assistant Editor
as you would any other view.

You do not need to set the reuse identifier attribute in Interface
Builder as we did for our prototype cell.  This is because once you are
ready to use your new cell you must explicitly load the NIB and register
it for reuse in your view controller:

```swift
import UIKit

class ViewController: UIViewController, UITableViewDataSource {
    @IBOutlet weak var tableView: UITableView!

    let data = ["New York, NY", "Los Angeles, CA", "Chicago, IL", "Houston, TX",
        "Philadelphia, PA", "Phoenix, AZ", "San Diego, CA", "San Antonio, TX",
        "Dallas, TX", "Detroit, MI", "San Jose, CA", "Indianapolis, IN",
        "Jacksonville, FL", "San Francisco, CA", "Columbus, OH", "Austin, TX",
        "Memphis, TN", "Baltimore, MD", "Charlotte, NC", "Fort Worth, TX"]

    override func viewDidLoad() {
        super.viewDidLoad()
        tableView.dataSource = self
        let cellNib = UINib(nibName: "DemoNibTableViewCell", bundle: Bundle.main)
        tableView.register(cellNib, forCellReuseIdentifier: "com.codepath.DemoNibTableViewCell")
    }

    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: "com.codepath.DemoNibTableViewCell", for: indexPath) as! DemoNibTableViewCell
        let cityState = data[indexPath.row].components(separatedBy: ", ")
        cell.cityLabel.text = cityState.first
        cell.stateLabel.text = cityState.last
        return cell
    }

    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return data.count
    }
}
```

```objc
//  ViewController.m

#import "ViewController.h"
#import "DemoNibTableViewCell.h"

@implementation ViewController

NSArray *data;

- (void)viewDidLoad {
    [super viewDidLoad];
    data = @[@"New York, NY", @"Los Angeles, CA", @"Chicago, IL", @"Houston, TX",
             @"Philadelphia, PA", @"Phoenix, AZ", @"San Diego, CA", @"San Antonio, TX",
             @"Dallas, TX", @"Detroit, MI", @"San Jose, CA", @"Indianapolis, IN",
             @"Jacksonville, FL", @"San Francisco, CA", @"Columbus, OH", @"Austin, TX",
             @"Memphis, TN", @"Baltimore, MD", @"Charlotte, NC", @"Fort Worth, TX"];
    self.tableView.dataSource = self;
    UINib *cellNib = [UINib nibWithNibName:@"DemoNibTableViewCell" bundle: NSBundle.mainBundle];
    [self.tableView registerNib:cellNib forCellReuseIdentifier:@"com.codepath.DemoNibTableViewCell"];
}

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath{
    DemoNibTableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:@"com.codepath.DemoNibTableViewCell" forIndexPath:indexPath];
    NSArray *cityState = [data[indexPath.row] componentsSeparatedByString:@", "];
    cell.cityLabel.text = cityState.firstObject;
    cell.stateLabel.text = cityState.lastObject;
    return cell;
}

- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section{
    return data.count;
}

@end

```

By default, your NIB will be in the main resource bundle, although you
may change this in larger projects by editing your build steps.  The
code in `viewDidLoad` loads your NIB by creating an instance of
[UINib][uinib] and registers it for reuse with the provided reuse
identifier.

[nib]: https://developer.apple.com/library/mac/documentation/General/Conceptual/DevPedia-CocoaCore/NibFile.html
[uinib]: https://developer.apple.com/documentation/uikit/uinib

### Laying out your cell programmatically

Finally, you may work with projects that do not use Interface Builder at
all.  In this case, you must lay out your custom cell programmatically.
Create a custom cell class that subclasses `UITableViewCell`, but be
sure __not__ to tick the `Also create XIB file` checkbox.

In order to be able to register your custom cell for reuse, you must
implement the [`init(style:reuseIdentifier:)`][initwithstyle] method
since this is the one that will be called by the `UITableView` when
instantiating cells.  As with any other `UIView`, you can also take
advantage of other entry points in the view's lifecycle (e.g.
[`draw(_:)`][drawrect]) when programming your custom cell.

Once you are ready to use the cell, you must then register your custom
cell __class__ for reuse in your view controller similarly to how we
registered the NIB for reuse above:


```swift
import UIKit

class DemoProgrammaticTableViewCell: UITableViewCell {
    let cityLabel = UILabel(), stateLabel = UILabel()

    override init(style: UITableViewCell.CellStyle, reuseIdentifier: String?) {
        super.init(style: style, reuseIdentifier: reuseIdentifier)
        initViews()
    }
    
    required init?(coder aDecoder: NSCoder) {
        super.init(coder: aDecoder)
        initViews()
    }
    
    func initViews() {
        let (stateRect, cityRect) = frame.insetBy(dx: 10, dy: 10).divided(atDistance: 40, from:.maxXEdge)
        cityLabel.frame = cityRect
        stateLabel.frame = stateRect
        addSubview(cityLabel)
        addSubview(stateLabel)
    }
}
```

```objc
//  DemoProgrammaticTableViewCell.h

#import <UIKit/UIKit.h>

@interface DemoProgrammaticTableViewCell : UITableViewCell

@property (nonatomic, strong) UILabel *cityLabel;
@property (nonatomic, strong) UILabel *stateLabel;

@end

//  DemoProgrammaticTableViewCell.m

#import "DemoProgrammaticTableViewCell.h"

@implementation DemoProgrammaticTableViewCell

- (instancetype)initWithStyle:(UITableViewCellStyle)style reuseIdentifier:(NSString *)reuseIdentifier {
    self = [super initWithStyle:style reuseIdentifier:reuseIdentifier];
    if(self){
        [self initViews];
    }
    return self;
}

- (instancetype)initWithCoder:(NSCoder *)aDecoder{
    self = [super initWithCoder:aDecoder];
    if(self){
        [self initViews];
    }
    return self;
}

- (void)initViews {
    CGRect sourceRect = CGRectInset(self.frame, 10, 10);
    CGRect cityRect;
    CGRect stateRect;
    CGRectDivide(sourceRect, &stateRect, &cityRect, 40, CGRectMaxXEdge);
    self.cityLabel = [[UILabel alloc] initWithFrame:cityRect];
    self.stateLabel = [[UILabel alloc] initWithFrame:stateRect];
    [self addSubview:self.cityLabel];
    [self addSubview:self.stateLabel];
}
@end
```

Then you would use this custom table view cell in your view controller:

```swift
import UIKit

class ViewController: UIViewController, UITableViewDataSource {
    @IBOutlet weak var tableView: UITableView!

    let data = ["New York, NY", "Los Angeles, CA", "Chicago, IL", "Houston, TX",
        "Philadelphia, PA", "Phoenix, AZ", "San Diego, CA", "San Antonio, TX",
        "Dallas, TX", "Detroit, MI", "San Jose, CA", "Indianapolis, IN",
        "Jacksonville, FL", "San Francisco, CA", "Columbus, OH", "Austin, TX",
        "Memphis, TN", "Baltimore, MD", "Charlotte, NC", "Fort Worth, TX"]

    override func viewDidLoad() {
        super.viewDidLoad()
        tableView.dataSource = self
        tableView.register(DemoProgrammaticTableViewCell.self, forCellReuseIdentifier: "com.codepath.DemoProgrammaticCell")
    }

    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: "com.codepath.DemoProgrammaticCell", for: indexPath) as! DemoProgrammaticTableViewCell
        let cityState = data[indexPath.row].components(separatedBy: ", ")
        cell.cityLabel.text = cityState.first
        cell.stateLabel.text = cityState.last
        return cell
    }

    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return data.count
    }
}
```

```objc
//  ViewController.m

#import "ViewController.h"
#import "DemoProgrammaticTableViewCell.h"

@implementation ViewController

NSArray *data;

- (void)viewDidLoad {
    [super viewDidLoad];
    data = @[@"New York, NY", @"Los Angeles, CA", @"Chicago, IL", @"Houston, TX",
             @"Philadelphia, PA", @"Phoenix, AZ", @"San Diego, CA", @"San Antonio, TX",
             @"Dallas, TX", @"Detroit, MI", @"San Jose, CA", @"Indianapolis, IN",
             @"Jacksonville, FL", @"San Francisco, CA", @"Columbus, OH", @"Austin, TX",
             @"Memphis, TN", @"Baltimore, MD", @"Charlotte, NC", @"Fort Worth, TX"];
    self.tableView.dataSource = self;
    [self.tableView registerClass:[DemoProgrammaticTableViewCell class] forCellReuseIdentifier:@"com.codepath.DemoProgrammaticCell"];
}

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath{
    DemoProgrammaticTableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:@"com.codepath.DemoProgrammaticCell" forIndexPath:indexPath];
    NSArray *cityState = [data[indexPath.row] componentsSeparatedByString:@", "];
    cell.cityLabel.text = cityState.firstObject;
    cell.stateLabel.text = cityState.lastObject;
    return cell;
}

- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section{
    return data.count;
}

@end
```

[initwithstyle]: https://developer.apple.com/documentation/uikit/uitableviewcell/init(style:reuseidentifier:)
[drawrect]: https://developer.apple.com/documentation/uikit/uiview/draw(_:)

## Setting the height of rows in a table

Depending on design you may want the height of rows in your table to be
fixed across all cells or to vary depending on the content of the cells.
There are a few pitfalls to be aware of when manipulating the height of
rows in a table.

One of the implementation strategies that keeps `UITableViews`
performant is avoiding instantiating and laying out cells that are not
currently on the screen.  However, in order to compute some geometries
(e.g. how long the scrollbar segment is and how quickly it scrolls down
your screen), iOS needs to have at least an estimate of the total size
of your table.  Thus one of the goals when specifying the height of your
rows is to defer if possible performing the layout and configuration
logic for each cell until it needs to appear on the screen.


### Fixed row height
If you want all the cells in your table to be the same height you should
set the [`rowHeight`][rowheight] property on your `UITableView`.  You
should __not__ implement the [`tableView(_:heightForRowAt:)`][heightforrow]
method in your `UITableViewDelegate`.

```swift
class ViewController: UIViewController, UITableViewDataSource {
    @IBOutlet weak var tableView: UITableView!

    override func viewDidLoad() {
        super.viewDidLoad()
        tableView.dataSource = self
        tableView.rowHeight = 100
    }

    ...
}

```

```objc
//  ViewController.m

#import "ViewController.h"

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    self.tableView.dataSource = self;
    self.tableView.rowHeight = 100;
}
   
 ...

@end
```

[rowheight]: https://developer.apple.com/documentation/uikit/uitableview/rowheight
[heightforrow]: https://developer.apple.com/documentation/uikit/uitableviewdelegate/tableview(_:heightforrowat:)

### Variable row height
There are two ways to have different row heights on a per cell basis.
If you lay out your cells with Auto Layout, you can simply have
Auto Layout adjust your row heights as necessary.  (This requires iOS 8
or later, which every deployment target that current Xcode supports
meets.)  In other cases, you
will need to manually compute the height of each row in your
`UITableViewDelegate`.

#### Setting the estimated row height
One way to help iOS defer computing the height of each row until the
user scrolls the table is to set the
[`estimatedRowHeight`][estimatedrowheight] property on your
`UITableView` to the height you expect a typical cell to have.  This is
especially useful if you have a large number of rows and are relying on
Auto Layout to resolve your row heights or if computing the height of
each row is a non-trivial operation.

```swift
class ViewController: UIViewController, UITableViewDataSource {
    @IBOutlet weak var tableView: UITableView!

    override func viewDidLoad() {
        super.viewDidLoad()
        tableView.dataSource = self
        tableView.estimatedRowHeight = 100
    }

    ...
}

```

```objc
//  ViewController.m

#import "ViewController.h"

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    self.tableView.dataSource = self;
    self.tableView.estimatedRowHeight = 100;
}
   
 ...

@end
```
If your estimate is wildly incorrect or if you have extremely variable
row heights, you may find the behavior and sizing of the scroll bar
to be less than satisfactory.  In this case, you may want to implement
the
[`tableView(_:estimatedHeightForRowAt:)`][estimatedrowheightforindexpath]
method in your `UITableViewDelegate`.  This is rare in practice and is
only useful if you have a way of estimating the individual row heights
that is significantly faster than computing the exact height.

[estimatedrowheight]: https://developer.apple.com/documentation/uikit/uitableview/estimatedrowheight
[estimatedrowheightforindexpath]: https://developer.apple.com/documentation/uikit/uitableviewdelegate/tableview(_:estimatedheightforrowat:)

#### Automatically resizing rows with Auto Layout
Using Auto Layout will compute the height of rows for
you.  You should add Auto Layout constraints to your cell's content view
so that the total height of the content view is driven by the _intrinsic
content size_ of your variable height elements (e.g. labels).  You
simply need then to set your `UITableView`'s `rowHeight` property to the
value `UITableView.automaticDimension` (in Swift; `UITableViewAutomaticDimension` in Objective-C) and provide an estimated row
height.

```swift
import UIKit

class ViewController: UIViewController, UITableViewDataSource {
    @IBOutlet weak var tableView: UITableView!

    override func viewDidLoad() {
        super.viewDidLoad()
        tableView.dataSource = self
        tableView.estimatedRowHeight = 100
        tableView.rowHeight = UITableView.automaticDimension
    }
    ...
}
```

```objc
//  ViewController.m

#import "ViewController.h"

@implementation ViewController
...

- (void)viewDidLoad {
    [super viewDidLoad];
    self.tableView.dataSource = self;
    self.tableView.estimatedRowHeight = 100;
    self.tableView.rowHeight = UITableViewAutomaticDimension;
}
   
 ...

@end
```

#### Manually computing row heights

In other situations, you will need to manually compute the height of each row in your table and provide it to `UITableView` by implementing the
[`tableView(_:heightForRowAt:)`][heightforrow] method in your
`UITableViewDelegate`.

If you are using Auto Layout, you may wish to still have Auto Layout
figure out the row height for you.  One way to accomplish this is to
instantiate a reference cell that is not in your view hierarchy and use
it to compute the height of each row after configuring it with the data
for the row.  You can call [`setNeedsLayout()`][setneedslayout] and
[`layoutIfNeeded()`][layoutifneeded] to lay out the cell immediately, and
then [`systemLayoutSizeFitting(_:)`][systemlayoutsize] to obtain the
height that would be produced by Auto Layout.  (Don't call
[`layoutSubviews()`][layoutsubviews] directly — Apple's documentation
says to use `setNeedsLayout()` or `layoutIfNeeded()` instead.)  A more detailed
discussion of this technique can be found
[here][stackoverflowcellheight].

```swift
class ViewController: UIViewController, UITableViewDataSource, UITableViewDelegate {
    @IBOutlet weak var tableView: UITableView!

    var referenceCell: DemoNibTableViewCell!

    override func viewDidLoad() {
        super.viewDidLoad()
        tableView.dataSource = self
        tableView.delegate = self
        tableView.estimatedRowHeight = 50

        let cellNib = UINib(nibName: "DemoNibTableViewCell", bundle: Bundle.main)
        tableView.register(cellNib, forCellReuseIdentifier: "com.codepath.DemoNibTableViewCell")

        referenceCell = (cellNib.instantiate(withOwner: nil, options: nil).first as! DemoNibTableViewCell)
        referenceCell.frame = tableView.frame // makes reference cell have the same width as the table
    }

    func tableView(_ tableView: UITableView, heightForRowAt indexPath: IndexPath) -> CGFloat {
        let cityState = data[indexPath.row].components(separatedBy: ", ")
        referenceCell.cityLabel.text = cityState.first
        referenceCell.stateLabel.text = cityState.last
        referenceCell.setNeedsLayout()
        referenceCell.layoutIfNeeded()
        return referenceCell.systemLayoutSizeFitting(UIView.layoutFittingCompressedSize).height
    }

    ...
}
```

```objc
//  ViewController.m

#import "ViewController.h"

@implementation ViewController
...

DemoNibTableViewCell *referenceCell;

- (void)viewDidLoad {
    [super viewDidLoad];
    self.tableView.dataSource = self;
    self.tableView.delegate = self;
    self.tableView.estimatedRowHeight = 50;

    UINib *cellNib = [UINib nibWithNibName:@"DemoNibTableViewCell" bundle: NSBundle.mainBundle];
    [self.tableView registerNib:cellNib forCellReuseIdentifier:@"com.codepath.DemoNibTableViewCell"];
    
    referenceCell = [cellNib instantiateWithOwner:nil options:nil].firstObject;
    referenceCell.frame = self.tableView.frame;
}

- (CGFloat)tableView:(UITableView *)tableView heightForRowAtIndexPath:(NSIndexPath *)indexPath{
    NSArray *cityState = [data[indexPath.row] componentsSeparatedByString:@", "];
    referenceCell.cityLabel.text = cityState.firstObject;
    referenceCell.stateLabel.text = cityState.lastObject;
    [referenceCell setNeedsLayout];
    [referenceCell layoutIfNeeded];
    return [referenceCell systemLayoutSizeFittingSize:UILayoutFittingCompressedSize].height;
}
   
 ...

@end
```
[layoutsubviews]: https://developer.apple.com/documentation/uikit/uiview/layoutsubviews()
[setneedslayout]: https://developer.apple.com/documentation/uikit/uiview/setneedslayout()
[layoutifneeded]: https://developer.apple.com/documentation/uikit/uiview/layoutifneeded()
[systemlayoutsize]: https://developer.apple.com/documentation/uikit/uiview/systemlayoutsizefitting(_:)
[stackoverflowcellheight]: http://stackoverflow.com/a/18746930

In some cases, the height of your cell may be entirely dominated by one
or more elements so that you are able to figure out the row height by
simply doing some arithmetic and without actually needing to lay out the
subviews.  For example, if the height of your row is determined by an
image thumbnail with some padding around it, you can simply return the
value of the size of the image added to the appropriate padding.  In
many cases, the height of your row will be determined by the height of
the text in one or more labels.  In these cases, you can compute the space a piece of text will occupy without actually rendering it by calling `NSString`'s [`boundingRect(with:options:attributes:context:)`][boundingrectwithsize]
method.  To size multi-line text correctly, pass `.usesLineFragmentOrigin`
in the `options` parameter.  The returned size can be fractional, so round
it up with `ceil` before using it to size a view.

[boundingrectwithsize]: https://developer.apple.com/documentation/foundation/nsstring/boundingrect(with:options:attributes:context:)

## Cell Accessory Views

`UITableViewCell` and every subclass you create comes built-in
with an _accessory view_ that can be useful for displaying a status
indicator or small control to the right of your cell's main _content
view_.  If the accessory view is visible, the content view will be
shrunk to accommodate it.  If you plan on using accessory views, be sure
the elements in your content view are configured to properly resize when
the width available to them changes.

You can use either the built-in accessory views via the
[`accessoryType`][accessorytype] property or use any `UIView` by setting
the [`accessoryView`][accessoryview] property.  You should __not__ set
both properties.

[accessorytype]: https://developer.apple.com/documentation/uikit/uitableviewcell/accessorytype
[accessoryview]: https://developer.apple.com/documentation/uikit/uitableviewcell/accessoryview

### Built-in accessory views
There are a few built-in accessory views that can be activated by
setting the [`accessoryType`][accessorytype] property on your
`UITableViewCell`.  By default this value is `.none`.  Returning to
our prototype cell example, you can see what each accessory type looks
like below.


```swift
import UIKit

class ViewController: UIViewController, UITableViewDataSource {
    ...

    let accessoryTypes: [UITableViewCell.AccessoryType] = [.none, .disclosureIndicator, .detailDisclosureButton, .checkmark, .detailButton]

    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: "com.codepath.DemoPrototypeCell", for: indexPath) as! DemoPrototypeCell
        let cityState = data[indexPath.row].components(separatedBy: ", ")
        cell.cityLabel.text = cityState.first
        cell.stateLabel.text = cityState.last
        cell.accessoryType = accessoryTypes[indexPath.row % accessoryTypes.count]
        return cell
    }

    ...
}
```

```objc
//  ViewController.m

#import "ViewController.h"

@implementation ViewController
...

NSArray *accessoryTypes;

- (void)viewDidLoad {
    [super viewDidLoad];
    self.tableView.dataSource = self;
    
    ...

    accessoryTypes = @[@(UITableViewCellAccessoryNone), @(UITableViewCellAccessoryDisclosureIndicator),
                       @(UITableViewCellAccessoryDetailDisclosureButton), @(UITableViewCellAccessoryCheckmark),
                       @(UITableViewCellAccessoryDetailButton)];
}

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath{
    DemoPrototypeCell *cell = [tableView dequeueReusableCellWithIdentifier:@"com.codepath.DemoPrototypeCell" forIndexPath:indexPath];
  
    NSArray *cityState = [data[indexPath.row] componentsSeparatedByString:@", "];
    cell.cityLabel.text = cityState.firstObject;
    cell.stateLabel.text = cityState.lastObject;
    UITableViewCellAccessoryType accessoryType = [accessoryTypes[indexPath.row % accessoryTypes.count] intValue];
    cell.accessoryType = accessoryType;
    return cell;
}
   
 ...

@end
```

<a href="https://imgur.com/6MDpnCK"><img src="https://i.imgur.com/6MDpnCKl.png" title="Accessory Types" /></a>

If you use the `.detailDisclosureButton` or `.detailButton` accessory
types you can handle the event of a tap on your button by implementing
the [`tableView(_:accessoryButtonTappedForRowWith:)`][accessorytapped] method
in your `UITableViewDelegate`.


[accessorytapped]: https://developer.apple.com/documentation/uikit/uitableviewdelegate/tableview(_:accessorybuttontappedforrowwith:)


### Custom accessory views
You can use any `UIView`&mdash;including custom ones&mdash;as an
accessory view by setting the  [`accessoryView`][accessoryview] property on
your `UITableViewCell`.  You should be aware of the same performance
considerations regarding the creation of `UIViews` per row when using
this feature.  Also, note that if you want to handle any events from a
custom accessory view, you will have to implement your own event
handling logic (see how to propagate events below).  For more complex
situations, you might opt to simply include this custom "accessory view"
as part of your main content view.

Set up your prototype cell as follows:

```swift
class DemoPrototypeCell: UITableViewCell {

    @IBOutlet weak var cityLabel: UILabel!
    @IBOutlet weak var stateLabel: UILabel!

    override func awakeFromNib() {
        super.awakeFromNib()
        accessoryView = UIView(frame: CGRect(x: 0, y: 0, width: 30, height: 30))
    }
}
```

```objc
//  DemoPrototypeCell.m

#import "DemoPrototypeCell.h"

@implementation DemoPrototypeCell

- (void)awakeFromNib {
    [super awakeFromNib];
    self.accessoryView = [[UIView alloc]initWithFrame:CGRectMake(0, 0, 30, 30)];
}

@end
```

Next, modify the accessory view's background color in the view controller:

```swift
import UIKit

class ViewController: UIViewController, UITableViewDataSource {
    ...
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: "com.codepath.DemoPrototypeCell", for: indexPath) as! DemoPrototypeCell
        let cityState = data[indexPath.row].components(separatedBy: ", ")
        cell.cityLabel.text = cityState.first
        cell.stateLabel.text = cityState.last

        let greyLevel = CGFloat(indexPath.row % 5) / 5.0
        cell.accessoryView?.backgroundColor = UIColor(white: greyLevel, alpha: 1)

        return cell
    }
    ...
}
```

```objc
//  ViewController.m

#import "ViewController.h"

@implementation ViewController

...

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath{
    DemoPrototypeCell *cell = [tableView dequeueReusableCellWithIdentifier:@"com.codepath.DemoPrototypeCell" forIndexPath:indexPath];
  
    NSArray *cityState = [data[indexPath.row] componentsSeparatedByString:@", "];
    cell.cityLabel.text = cityState.firstObject;
    cell.stateLabel.text = cityState.lastObject;
    
    CGFloat greyLevel = (indexPath.row % 5)/5.0;
    cell.accessoryView.backgroundColor = [UIColor colorWithWhite:greyLevel alpha:1];

    return cell;
}
   
 ...

@end
```

<a href="https://imgur.com/KGNgM9x"><img src="https://i.imgur.com/KGNgM9xl.png" title="Custom Accessory View" /></a>

## Working with sections
Rows in a `UITableView` can be grouped under section headers.  You can
control how many sections are in the table and how many rows are
in each section by implementing the
[`numberOfSections(in:)`][numberofsections] and the
[`tableView(_:numberOfRowsInSection:)`][numberofrowsinsection] methods respectively in
our `UITableViewDataSource`.  You would then need your
[`tableView(_:cellForRowAt:)`][cellforrowatindexpath] implementation to
support multiple sections and return the correct row under the correct
section specified by the `indexPath`.

### Section header views
You can control the view displayed for a section header by implementing
[`tableView(_:viewForHeaderInSection:)`][viewforheader] and returning a
[`UITableViewHeaderFooterView`][headerfooterview] configured with data
specific to the section.  Although, you might opt to implement the simpler
[`tableView(_:titleForHeaderInSection:)`][headertitle] if you are OK with the default
styling.

[headertitle]: https://developer.apple.com/documentation/uikit/uitableviewdatasource/tableview(_:titleforheaderinsection:)
[viewforheader]: https://developer.apple.com/documentation/uikit/uitableviewdelegate/tableview(_:viewforheaderinsection:)
[headerfooterview]: https://developer.apple.com/documentation/uikit/uitableviewheaderfooterview

Each of the concepts and methods we discussed for using
`UITableViewCells` has an analogue for `UITableViewHeaderFooterViews`.

* [`register(_:forHeaderFooterViewReuseIdentifier:)`][registerheaderclass]
  (which accepts a class, or a [`UINib`][registerheadernib] in its other
overload) can be used to register `UITableViewHeaderFooterViews` for reuse
* [`dequeueReusableHeaderFooterView(withIdentifier:)`][dequeueheader] is
  used to obtain a `UITableViewHeaderFooterView` instance from the
reusable views pool
* We can implement custom header views by creating a NIB and subclassing
  `UITableViewHeaderFooterView`.
* We can customize the height of our header views by implementing
  [`tableView(_:heightForHeaderInSection:)`][heightforheader]


[dequeueheader]: https://developer.apple.com/documentation/uikit/uitableview/dequeuereusableheaderfooterview(withidentifier:)
[registerheadernib]: https://developer.apple.com/documentation/uikit/uitableview/register(_:forheaderfooterviewreuseidentifier:)-1rgvc
[registerheaderclass]: https://developer.apple.com/documentation/uikit/uitableview/register(_:forheaderfooterviewreuseidentifier:)-20ybb
[heightforheader]: https://developer.apple.com/documentation/uikit/uitableviewdelegate/tableview(_:heightforheaderinsection:)

_NB: The above discussion regarding section headers applies equally
to footers by replacing "header" with "footer" throughout._

```swift
import UIKit

class ViewController: UIViewController, UITableViewDataSource, UITableViewDelegate {
    @IBOutlet weak var tableView: UITableView!

    let data = [("Arizona", ["Phoenix"]),
        ("California", ["Los Angeles", "San Francisco", "San Jose", "San Diego"]),
        ("Florida", ["Miami", "Jacksonville"]),
        ("Illinois", ["Chicago"]),
        ("New York", ["Buffalo", "New York"]),
        ("Pennsylvania", ["Pittsburgh", "Philadelphia"]),
        ("Texas", ["Houston", "San Antonio", "Dallas", "Austin", "Fort Worth"])]

    let CellIdentifier = "TableViewCell", HeaderViewIdentifier = "TableViewHeaderView"

    override func viewDidLoad() {
        super.viewDidLoad()
        tableView.dataSource = self
        tableView.delegate = self
        tableView.register(UITableViewCell.self, forCellReuseIdentifier: CellIdentifier)
        tableView.register(UITableViewHeaderFooterView.self, forHeaderFooterViewReuseIdentifier: HeaderViewIdentifier)
    }

    func numberOfSections(in tableView: UITableView) -> Int {
        return data.count
    }

    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return data[section].1.count
    }

    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: CellIdentifier, for: indexPath)
        let citiesInSection = data[indexPath.section].1
        cell.textLabel?.text = citiesInSection[indexPath.row]
        return cell
    }

    func tableView(_ tableView: UITableView, viewForHeaderInSection section: Int) -> UIView? {
        guard let header = tableView.dequeueReusableHeaderFooterView(withIdentifier: HeaderViewIdentifier) else {
            return nil
        }
        header.textLabel?.text = data[section].0
        return header
    }

    func tableView(_ tableView: UITableView, heightForHeaderInSection section: Int) -> CGFloat {
        return 30
    }
}
```

```objc
//  ViewController.h

#import <UIKit/UIKit.h>

@interface ViewController : UIViewController <UITableViewDataSource, UITableViewDelegate>

@property (weak, nonatomic) IBOutlet UITableView *tableView;

@end


//  ViewController.m

#import "ViewController.h"

@implementation ViewController

NSArray *data;
NSString *CellIdentifier = @"TableViewCell";
NSString *HeaderViewIdentifier = @"TableViewHeaderView";

- (void)viewDidLoad {
    [super viewDidLoad];
    self.tableView.dataSource = self;
    self.tableView.delegate = self;

    data = @[@[@"Arizona", @[@"Phoenix"]], @[@"California", @[@"Los Angeles", @"San Francisco", @"San Jose", @"San Diego"]], @[@"Florida", @[@"Miami", @"Jacksonville"]], @[@"Illinois", @[@"Chicago"]], @[@"New York", @[@"Buffalo", @"New York"]], @[@"Pennsylvania", @[@"Pittsburgh", @"Philadelphia"]], @[@"Texas", @[@"Houston", @"San Antonio", @"Dallas", @"Austin", @"Fort Worth"]]];
    
    [self.tableView registerClass:[UITableViewCell class] forCellReuseIdentifier:CellIdentifier];
    [self.tableView registerClass:[UITableViewHeaderFooterView class] forHeaderFooterViewReuseIdentifier:HeaderViewIdentifier];
}
   
- (NSInteger)numberOfSectionsInTableView:(UITableView *)tableView {
    return data.count;
}

- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section {
    return [[data[section] lastObject] count];
}

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    UITableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:CellIdentifier forIndexPath:indexPath];
    NSArray *citiesInSection = [data[indexPath.section] lastObject];
    cell.textLabel.text = citiesInSection[indexPath.row];
    return cell;
}

- (UIView *)tableView:(UITableView *)tableView viewForHeaderInSection:(NSInteger)section {
    UITableViewHeaderFooterView *header = [tableView dequeueReusableHeaderFooterViewWithIdentifier:HeaderViewIdentifier];
    header.textLabel.text = [data[section] firstObject];
    return header;
}

- (CGFloat)tableView:(UITableView *)tableView heightForHeaderInSection:(NSInteger)section {
    return 30;
}

@end
```

### Plain vs Grouped style
The above code can produce two different behaviors depending on whether
our `UITableView` is configured to have the `Plain` style or the
`Grouped` style.  `Plain` is on the left and `Grouped` is on the right
below.  Notice that the section header sticks at the top of the table
while we are still scrolling within the section.

<a href="https://imgur.com/8n5vKwU"><img src="https://i.imgur.com/8n5vKwU.gif" title="Plain Section style" /></a>
<a href="https://imgur.com/vOwvqio"><img src="https://i.imgur.com/vOwvqio.gif" title="source: imgur.com" /></a>

The table view section style can be changed in Interface Builder under
the Attributes Inspector or can be set when the table view is
[initialized][initframestyle] if it is created programmatically.

<a href="https://imgur.com/IZhr8uI"><img src="https://i.imgur.com/IZhr8uI.png" title="source: imgur.com" /></a>

[initframestyle]: https://developer.apple.com/documentation/uikit/uitableview/init(frame:style:)

## Handling row selection
`UITableView` and `UITableViewCell` have several built-in facilities for
responding to a cell being selected and changing a cell's visual
appearance when it is selected.

### Handling cell selection at the table level
To respond to a cell being selected you can implement
[`tableView(_:didSelectRowAt:)`][didselectrow] in your
`UITableViewDelegate`.  Here is one way we can implement a simple
checklist:

[didselectrow]: https://developer.apple.com/documentation/uikit/uitableviewdelegate/tableview(_:didselectrowat:)

```swift
import UIKit

class ViewController: UIViewController, UITableViewDataSource, UITableViewDelegate {
    @IBOutlet weak var tableView: UITableView!

    let CellIdentifier = "TableCellView"

    let data = ["New York, NY", "Los Angeles, CA", "Chicago, IL", "Houston, TX",
        "Philadelphia, PA", "Phoenix, AZ", "San Diego, CA", "San Antonio, TX",
        "Dallas, TX", "Detroit, MI", "San Jose, CA", "Indianapolis, IN",
        "Jacksonville, FL", "San Francisco, CA", "Columbus, OH", "Austin, TX",
        "Memphis, TN", "Baltimore, MD", "Charlotte, NC", "Fort Worth, TX"]

    var checked: [Bool]!

    override func viewDidLoad() {
        super.viewDidLoad()

        checked = [Bool](repeating: false, count: data.count)
        tableView.dataSource = self
        tableView.delegate = self
        tableView.register(UITableViewCell.self, forCellReuseIdentifier: CellIdentifier)
    }

    func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
        tableView.deselectRow(at: indexPath, animated: true)
        checked[indexPath.row] = !checked[indexPath.row]
        tableView.reloadRows(at: [indexPath], with: .automatic)
    }

    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: CellIdentifier, for: indexPath)
        cell.textLabel?.text = data[indexPath.row]
        if checked[indexPath.row] {
            cell.accessoryType = .checkmark
        } else {
            cell.accessoryType = .none
        }
        return cell
    }

    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return data.count
    }
}
```

```objc
//  ViewController.h

#import <UIKit/UIKit.h>

@interface ViewController : UIViewController <UITableViewDataSource, UITableViewDelegate>

@property (weak, nonatomic) IBOutlet UITableView *tableView;

@end

//  ViewController.m

#import "ViewController.h"

@implementation ViewController

NSArray *data;
NSString *CellIdentifier = @"TableCellView";
NSMutableArray<NSNumber *> *checked;

- (void)viewDidLoad {
    [super viewDidLoad];

    data = @[@"New York, NY", @"Los Angeles, CA", @"Chicago, IL", @"Houston, TX",
             @"Philadelphia, PA", @"Phoenix, AZ", @"San Diego, CA", @"San Antonio, TX",
             @"Dallas, TX", @"Detroit, MI", @"San Jose, CA", @"Indianapolis, IN",
             @"Jacksonville, FL", @"San Francisco, CA", @"Columbus, OH", @"Austin, TX",
             @"Memphis, TN", @"Baltimore, MD", @"Charlotte, NC", @"Fort Worth, TX"];

    // One NO per row, matching the Swift [Bool](repeating: false, count: data.count)
    checked = [NSMutableArray arrayWithCapacity:data.count];
    for (NSUInteger i = 0; i < data.count; i++) {
        [checked addObject:@NO];
    }
    self.tableView.dataSource = self;
    self.tableView.delegate = self;
    [self.tableView registerClass:[UITableViewCell class] forCellReuseIdentifier:CellIdentifier];
}

- (void)tableView:(UITableView *)tableView didSelectRowAtIndexPath:(NSIndexPath *)indexPath {
    [tableView deselectRowAtIndexPath:indexPath animated:true];
    checked[indexPath.row] = @(![checked[indexPath.row] boolValue]);
    [tableView reloadRowsAtIndexPaths:[[NSArray alloc] initWithObjects: indexPath, nil] withRowAnimation:UITableViewRowAnimationAutomatic];
}

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    UITableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:CellIdentifier forIndexPath:indexPath];
    cell.textLabel.text = data[indexPath.row];
    if ([checked[indexPath.row] boolValue]){
        cell.accessoryType = UITableViewCellAccessoryCheckmark;
    }
    else{
        cell.accessoryType = UITableViewCellAccessoryNone;
    }
    return cell;
}

- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section {
    return data.count;
}

@end
```

Notice that we deselect the cell immediately after the selection event.
[Selection is not a good way to store or indicate
state][selectionuiguidelines].  Also, notice that we reload the row once
we've modified our `checked` data model.  This is necessary so that the
table knows to reconfigure and rerender the corresponding cell to have a
checkmark.  More info on [handling updates to your
data](#handling-updates-to-your-data) can be found below.

[selectionuiguidelines]: https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/TableView_iPhone/ManageSelections/ManageSelections.html#//apple_ref/doc/uid/TP40007451-CH9-SW10

<a href="https://imgur.com/tqj32qw"><img src="https://i.imgur.com/tqj32qw.gif" title="source: imgur.com" /></a>

### Responding to the selection event at the cell level
There are several ways the `UITableViewCell` itself can respond to a
selection event.  The most basic is setting the
[`selectionStyle`][cellselectionstyle].  In particular, the value
`.none` can be useful here&mdash;though you should set the flag
[allowsSelection][allowsselection] on your `UITableView` if you wish to
disable selection globally.

You can have a cell change its background when selected by setting the
[selectedBackgroundView][selectedbackgroundview] property.  You can also
respond programmatically to the selection event by overriding the
[`setSelected`][setSelected] method in your custom cell class.

[setselected]: https://developer.apple.com/documentation/uikit/uitableviewcell/setselected(_:animated:)

```swift
import UIKit

class DemoProgrammaticTableViewCell: UITableViewCell {

    override init(style: UITableViewCell.CellStyle, reuseIdentifier: String?) {
        super.init(style: style, reuseIdentifier: reuseIdentifier)
        initViews()

    }

    required init?(coder aDecoder: NSCoder) {
        super.init(coder: aDecoder)
        initViews()
    }

    func initViews() {
        selectedBackgroundView = UIView(frame: frame)
        selectedBackgroundView?.backgroundColor = UIColor(red: 0.5, green: 0.7, blue: 0.9, alpha: 0.8)
    }

    override func setSelected(_ selected: Bool, animated: Bool) {
        super.setSelected(selected, animated: animated)
        let fontSize: CGFloat = selected ? 34.0 : 17.0
        self.textLabel?.font = self.textLabel?.font.withSize(fontSize)
    }
}
```

```objc
//  DemoProgrammaticTableViewCell.h

#import <UIKit/UIKit.h>

@interface DemoProgrammaticTableViewCell : UITableViewCell

@property (nonatomic, strong) UILabel *cityLabel;
@property (nonatomic, strong) UILabel *stateLabel;

@end

//  DemoProgrammaticTableViewCell.m

#import "DemoProgrammaticTableViewCell.h"

@implementation DemoProgrammaticTableViewCell

- (instancetype)initWithStyle:(UITableViewCellStyle)style reuseIdentifier:(NSString *)reuseIdentifier {
    self = [super initWithStyle:style reuseIdentifier:reuseIdentifier];
    if(self){
        [self initViews];
    }
    return self;
}

- (instancetype)initWithCoder:(NSCoder *)aDecoder{
    self = [super initWithCoder:aDecoder];
    if(self){
        [self initViews];
    }
    return self;
}

- (void)initViews {
    self.selectedBackgroundView = [[UIView alloc] initWithFrame:self.frame];
    self.selectedBackgroundView.backgroundColor = [UIColor colorWithRed:0.5 green:0.7 blue:0.9 alpha:0.8];
}

- (void)setSelected:(BOOL)selected animated:(BOOL)animated{
    [super setSelected:selected animated:animated];
    CGFloat fontSize = selected ? 34.0 : 17.0;
    self.textLabel.font = [self.textLabel.font fontWithSize:fontSize];
}
@end
```
<a href="https://imgur.com/0RT2qmn"><img src="https://i.imgur.com/0RT2qmn.gif" title="source: imgur.com" /></a>

[allowsselection]: https://developer.apple.com/documentation/uikit/uitableview/allowsselection
[cellselectionstyle]: https://developer.apple.com/documentation/uikit/uitableviewcell/selectionstyle
[selectedbackgroundview]: https://developer.apple.com/documentation/uikit/uitableviewcell/selectedbackgroundview

## Customizing the cell selection effect

When a user taps on one of the cells in your tableView, there are a couple of events that fire:
* **Highlighted** => This happens when the user first touches down on the cell (**touch down**).
* **Selected** => This happens when the user releases his or her finger from the cell (**touch up**).

In iOS, you can customize what happens for both of these events.

To customize what happens for the **Selected** event, you can use one of the following options:

1. Set the cell [selectionStyle](https://developer.apple.com/documentation/uikit/uitableviewcell/selectionstyle) property. This allows you to set the color to [gray or have no color at all](https://developer.apple.com/documentation/uikit/uitableviewcell/selectionstyle-swift.enum).

    ```swift
    // No color when the user selects cell
    cell.selectionStyle = .none
    ```

    ```objc
    cell.selectionStyle = UITableViewCellSelectionStyleNone;
    ```

2. Set a custom [selectedBackgroundView](https://developer.apple.com/documentation/uikit/uitableviewcell/selectedbackgroundview). This gives you full control to create a view and set it as the cell's `selectedBackgroundView`.

    ```swift
    // Use a red color when the user selects the cell
    let backgroundView = UIView()
    backgroundView.backgroundColor = UIColor.red
    cell.selectedBackgroundView = backgroundView
    ```

    ```objc
    UIView *backgroundView = [[UIView alloc] init];
    backgroundView.backgroundColor = UIColor.redColor;
    cell.selectedBackgroundView = backgroundView;
    ```

## Example: load data from a REST API and display it in your table
In order to discuss some topics relating to working with tables that
load data from a network resource we present an example application that
fetches the top stories from the New York Times' news feed and presents
them to the user in a table view.

Our setup is almost the same as in the custom [prototype
cell](#using-prototype-cells) example above.  We've created a prototype
cell and an associated custom class `StoryCell` that can display a
single headline and possibly an associated image.  We've also added a
model class `Story` that also handles our network request and response
parsing logic.  More on making network requests can be found in the
[[basic network programming guide|Network Programming]].

Here is the view controller:

```swift
import UIKit

class ViewController: UIViewController, UITableViewDataSource {
    @IBOutlet weak var tableView: UITableView!

    var stories: [Story] = []

    override func viewDidLoad() {
        super.viewDidLoad()
        tableView.dataSource = self

        Story.fetchStories({ (stories: [Story]) -> Void in
            DispatchQueue.main.async {
                self.stories = stories
                self.tableView.reloadData()
            }
        }, error: nil)
    }

    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: "StoryCell", for: indexPath) as! StoryCell
        cell.story = stories[indexPath.row]
        return cell
    }

    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return stories.count
    }
}
```

```objc
//  ViewController.m
#import "ViewController.h"
#import "Story.h"
#import "StoryCell.h"

@implementation ViewController

NSArray *stories;

- (void)viewDidLoad {
    [super viewDidLoad];
    
    self.tableView.dataSource = self;
    [Story fetchStories:^(NSArray *storiesArray) {
        stories = storiesArray;
        [self.tableView reloadData];
    } error:^(NSError *error) {
        
    }];
}

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath{
    StoryCell *cell = [tableView dequeueReusableCellWithIdentifier:@"StoryCell" forIndexPath:indexPath];
    cell.story = stories[indexPath.row];
    return cell;
}

- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section{
    return stories.count;
}

@end
```

Here is the table view cell defined:

```swift
import UIKit

class StoryCell: UITableViewCell {

    @IBOutlet weak var thumbnailView: UIImageView!
    @IBOutlet weak var headlineLabel: UILabel!

    var story: Story? {
        didSet {
            headlineLabel?.text = story?.headline
            headlineLabel?.sizeToFit()
        }
    }
}
```

```objc
//  StoryCell.h
#import <UIKit/UIKit.h>
#import "Story.h"

@interface StoryCell : UITableViewCell

@property (weak, nonatomic) IBOutlet UIImageView *thumbnailView;
@property (weak, nonatomic) IBOutlet UILabel *headlineLabel;

@property (strong, nonatomic) Story *story;

@end

//  StoryCell.m
#import "StoryCell.h"

@implementation StoryCell

@synthesize story = _story;

-(void)setStory:(Story *)story{
    _story = story;
    
    self.headlineLabel.text = story.headline;
    [self.headlineLabel sizeToFit];
}

@end
```

Here is the model for parsing from the network:

```swift
import UIKit

private let apiKey = "YOUR-API-KEY"
private let resourceUrl = URL(string: "https://api.nytimes.com/svc/topstories/v2/home.json?api-key=\(apiKey)")!

class Story {
    var headline: String?
    var thumbnailUrl: String?

    init(jsonResult: [String: Any]) {
        if let title = jsonResult["title"] as? String {
            headline = title
        }

        if let multimedia = jsonResult["multimedia"] as? [[String: Any]] {
            // 4th element will contain the image of the right size
            if multimedia.count >= 4,
               let type = multimedia[3]["type"] as? String,
               type == "image",
               let url = multimedia[3]["url"] as? String {
                thumbnailUrl = url
            }
        }
    }

    class func fetchStories(_ successCallback: @escaping ([Story]) -> Void, error: ((Error?) -> Void)?) {
        URLSession.shared.dataTask(with: resourceUrl) { (data, response, requestError) in
            if let requestError = requestError {
                error?(requestError)
            } else if let data = data,
                      let json = (try? JSONSerialization.jsonObject(with: data)) as? [String: Any],
                      let results = json["results"] as? [[String: Any]] {
                var stories: [Story] = []
                for result in results {
                    stories.append(Story(jsonResult: result))
                }
                successCallback(stories)
            } else {
                // unexpected error happened
                error?(nil)
            }
        }.resume()
    }
}
```

```objc
//  Story.h
#import <Foundation/Foundation.h>

@interface Story : NSObject

@property (nonatomic, strong) NSString *headline;
@property (nonatomic, strong) NSString *thumbnailUrl;

- (instancetype)initWithDictionary:(NSDictionary *)dictionary;
+ (void)fetchStories:(void(^)(NSArray *))successCallback error:(void(^)(NSError *))error;

@end

//  Story.m
#import "Story.h"

@implementation Story

NSString *apiKey = @"YOUR-API-KEY";

- (instancetype)initWithDictionary:(NSDictionary *)dictionary {
    self = [super init];
    if (self) {
        _headline = dictionary[@"title"];
        NSArray *multimedia = dictionary[@"multimedia"];
        
        if([multimedia isEqual:@""] != YES && multimedia.count >= 4)
        {
            NSDictionary *mediaItem = multimedia[3];
            NSString *type = mediaItem[@"type"];
            if([type isEqualToString:@"image"])
            {
                _thumbnailUrl = mediaItem[@"url"];
            }
        }
    }
    return self;
}

+ (void)fetchStories:(void(^)(NSArray *))successCallback error:(void(^)(NSError *))error{
    
    NSURLSessionConfiguration *configuration = [NSURLSessionConfiguration defaultSessionConfiguration];
    NSString *resourceUrl = [NSString stringWithFormat: @"https://api.nytimes.com/svc/topstories/v2/home.json?api-key=%@",apiKey];
    
    NSURL *URL = [NSURL URLWithString:resourceUrl];
    NSURLRequest *request = [NSURLRequest requestWithURL:URL];
    
    NSURLSession *session  = [NSURLSession sessionWithConfiguration:configuration delegate:nil delegateQueue:[NSOperationQueue mainQueue]];
    
    NSURLSessionDataTask *dataTask = [session dataTaskWithRequest:request completionHandler:^(NSData *data, NSURLResponse *response, NSError *requestError) {
        if (requestError != nil) {
            error(requestError);
        }
        else
        {
            NSDictionary *responseObject = [NSJSONSerialization JSONObjectWithData:data options:0 error:nil];
            NSArray *results = responseObject[@"results"];
            if (results) {
                NSMutableArray *stories = [[NSMutableArray alloc] init];
                for (NSDictionary *result in results) {
                    Story *story = [[Story alloc] initWithDictionary:result];
                    [stories addObject:story];
                }
                successCallback(stories);
            }
        }
    }];
    [dataTask resume];
}

@end

```

<a href="https://imgur.com/ljCaUch"><img src="https://i.imgur.com/ljCaUchl.png" title="source: imgur.com" /></a>

## Handling updates to your data

When your data changes, for example after a network request returns, the table view doesn't notice on its own. You have to change your data first and then tell the table view what changed. Do both on the main thread (see the [Common Gotchas](#common-gotchas) for infinite scroll).

The simplest option is [`reloadData()`][reloaddata]. It reloads everything the table view uses to build itself, including cells, section headers and footers. For efficiency, the table view redisplays only the visible rows. The examples in this section extend the city list from [Your first `UITableView`](#your-first-uitableview). As in the [Editing mode](#editing-mode) examples, `data` must be a `var` (a mutable array in Objective-C).

```swift
func show(_ cities: [String]) {
    // Replace the data first, then reload the table view
    data = cities
    tableView.reloadData()
}
```
```objc
- (void)showCities:(NSArray *)cities {
    // Replace the data first, then reload the table view
    data = [cities mutableCopy];
    [self.tableView reloadData];
}
```

Because `reloadData()` reloads the whole table, it's more than you need when only a few rows changed. Don't call it from the methods that insert or delete rows. If only the contents of some existing rows changed, call [`reconfigureRows(at:)`][reconfigurerows] (iOS 15 and later) with their index paths. It updates the existing cells without replacing them. Apple recommends it over [`reloadRows(at:with:)`][reloadrows] unless you really need a new cell for the row.

[reloaddata]: https://developer.apple.com/documentation/uikit/uitableview/reloaddata()
[reconfigurerows]: https://developer.apple.com/documentation/uikit/uitableview/reconfigurerows(at:)
[reloadrows]: https://developer.apple.com/documentation/uikit/uitableview/reloadrows(at:with:)

### Animating changes

To animate rows in or out, update your data and then call [`insertRows(at:with:)`][insertrows] or [`deleteRows(at:with:)`][deleterows] with the affected index paths. The table view then asks the data source for the new cells.

```swift
func addCity(_ city: String) {
    // Update the data source first, then tell the table view about the new row
    data.append(city)
    let newIndexPath = IndexPath(row: data.count - 1, section: 0)
    tableView.insertRows(at: [newIndexPath], with: .automatic)
}
```
```objc
- (void)addCity:(NSString *)city {
    // Update the data source first, then tell the table view about the new row
    [data addObject:city];
    NSIndexPath *newIndexPath = [NSIndexPath indexPathForRow:data.count - 1 inSection:0];
    [self.tableView insertRowsAtIndexPaths:@[newIndexPath] withRowAnimation:UITableViewRowAnimationAutomatic];
}
```

To combine several inserts, deletes, reloads or moves into one animation, put them in the `updates` block of [`performBatchUpdates(_:completion:)`][performbatchupdates] (iOS 11 and later), and update your data source in the same block. Inside a batch, the table view processes deletions before insertions, whatever order you call them in. Index paths for deletions refer to the rows as they were before the batch. Index paths for insertions refer to the rows after all the deletions.

```swift
func replaceFirstCity(with city: String) {
    // There is no first city to remove in an empty list, so just add the new one
    guard !data.isEmpty else {
        addCity(city)
        return
    }

    tableView.performBatchUpdates({
        // Update the data source inside the updates block, too
        self.data.remove(at: 0)
        self.data.append(city)

        // Row 0 is counted before the update; the inserted row is counted after the deletion
        self.tableView.deleteRows(at: [IndexPath(row: 0, section: 0)], with: .automatic)
        self.tableView.insertRows(at: [IndexPath(row: self.data.count - 1, section: 0)], with: .automatic)
    }, completion: nil)
}
```
```objc
- (void)replaceFirstCityWith:(NSString *)city {
    // There is no first city to remove in an empty list, so just add the new one
    if (data.count == 0) {
        [self addCity:city];
        return;
    }

    [self.tableView performBatchUpdates:^{
        // Update the data source inside the updates block, too
        [data removeObjectAtIndex:0];
        [data addObject:city];

        // Row 0 is counted before the update; the inserted row is counted after the deletion
        [self.tableView deleteRowsAtIndexPaths:@[[NSIndexPath indexPathForRow:0 inSection:0]] withRowAnimation:UITableViewRowAnimationAutomatic];
        [self.tableView insertRowsAtIndexPaths:@[[NSIndexPath indexPathForRow:data.count - 1 inSection:0]] withRowAnimation:UITableViewRowAnimationAutomatic];
    } completion:nil];
}
```

If you'd rather not compute index paths yourself, use a diffable data source on iOS 13 and later. With [`UITableViewDiffableDataSource`][diffabledatasource], you describe the current state of your data in a snapshot and pass it to [`apply(_:animatingDifferences:completion:)`][diffableapply]. The data source works out the difference from the table view's current state and animates it. Once a table view is set up with a diffable data source, don't change its `dataSource` property.

[insertrows]: https://developer.apple.com/documentation/uikit/uitableview/insertrows(at:with:)
[performbatchupdates]: https://developer.apple.com/documentation/uikit/uitableview/performbatchupdates(_:completion:)
[diffabledatasource]: https://developer.apple.com/documentation/uikit/uitableviewdiffabledatasource-2euir
[diffableapply]: https://developer.apple.com/documentation/uikit/uitableviewdiffabledatasource-2euir/apply(_:animatingdifferences:completion:)

## Adding Pull-to-Refresh

Pull-to-refresh is a ubiquitous method to update your list with the latest information. Apple provides developers with [`UIRefreshControl`][uirefreshcontrol], as a standard way to implement this behavior. As `UIRefreshControl` is for lists, it can be used with `UITableView`, `UICollectionView`, and `UIScrollView`.

[uirefreshcontrol]: https://developer.apple.com/documentation/uikit/uirefreshcontrol

<a href="https://imgur.com/nVf3hiL"><img src="https://i.imgur.com/nVf3hiL.gif" title="source: imgur.com" /></a>


### Using a Basic UIRefreshControl
Using a basic `UIRefreshControl` requires the following steps:

1. Initialize an instance of UIRefreshControl
2. Implement an action to handle updating your table view
3. Bind the action to the instance of UIRefreshControl
4. Attach the UIRefreshControl to your table view's `refreshControl` property

#### Initializing a UIRefreshControl
In order to implement a `UIRefreshControl`, we need an instance of `UIRefreshControl`. Update the `viewDidLoad` function to include the following code:

```swift
override func viewDidLoad() {
    super.viewDidLoad()
	
    // Initialize a UIRefreshControl
    let refreshControl = UIRefreshControl()
}
```
```objc
- (void)viewDidLoad {
    [super viewDidLoad];
    UIRefreshControl *refreshControl = [[UIRefreshControl alloc] init];
}
```

#### Implement an action to update the list

We need to implement an action to update our list. It's common to fire a network request to get updated data, so that is shown in the example below. **Note:** Make sure to call `tableView.reloadData` and `refreshControl.endRefreshing` after updating the data source.

```swift
    // Makes a network request to get updated data
    // Updates the tableView with the new data
    // Hides the RefreshControl
    @objc func refreshControlAction(_ refreshControl: UIRefreshControl) {

        // ... Create the URLRequest `myRequest` ...

        // Configure session so that completion handler is executed on main UI thread
        let session = URLSession(configuration: .default, delegate: nil, delegateQueue: OperationQueue.main)
        let task: URLSessionDataTask = session.dataTask(with: myRequest) { (data: Data?, response: URLResponse?, error: Error?) in

            // ... Use the new data to update the data source ...

            // Reload the tableView now that there is new data
            self.tableView.reloadData()

            // Tell the refreshControl to stop spinning
            refreshControl.endRefreshing()
        }
        task.resume()
    }
```
```objc
  // Makes a network request to get updated data
  // Updates the tableView with the new data
  // Hides the RefreshControl
- (void)beginRefresh:(UIRefreshControl *)refreshControl {

        // Create NSURL and NSURLRequest

        // Set the cache policy before creating the session; a session copies its configuration,
        // so changing session.configuration afterwards has no effect
        NSURLSessionConfiguration *configuration = [NSURLSessionConfiguration defaultSessionConfiguration];
        configuration.requestCachePolicy = NSURLRequestReloadIgnoringLocalCacheData;
        NSURLSession *session = [NSURLSession sessionWithConfiguration:configuration
                                                              delegate:nil
                                                         delegateQueue:[NSOperationQueue mainQueue]];
    
        NSURLSessionDataTask *task = [session dataTaskWithRequest:request
                                                completionHandler:^(NSData *data, NSURLResponse *response, NSError *error) {
    
           // ... Use the new data to update the data source ...

           // Reload the tableView now that there is new data
            [self.tableView reloadData];

           // Tell the refreshControl to stop spinning
            [refreshControl endRefreshing];

        }];
    
        [task resume];
}
```
#### Bind the action to the refresh control

With the action implemented, it now needs to be bound to the `UIRefreshControl` so that something will happen when you pull-to-refresh.

```swift
override func viewDidLoad() {
    super.viewDidLoad()
	
    // Initialize a UIRefreshControl
    let refreshControl = UIRefreshControl()
    refreshControl.addTarget(self, action: #selector(refreshControlAction(_:)), for: .valueChanged)
}
```
```objc
- (void)viewDidLoad {
    [super viewDidLoad];

    // Initialize a UIRefreshControl
    UIRefreshControl *refreshControl = [[UIRefreshControl alloc] init];
    [refreshControl addTarget:self action:@selector(beginRefresh:) forControlEvents:UIControlEventValueChanged];
}
```
#### Insert the refresh control into the list
The `UIRefreshControl` now needs to be attached to the table view. Assign it to the table view's [`refreshControl`](https://developer.apple.com/documentation/uikit/uiscrollview/refreshcontrol) property (added to `UIScrollView` in iOS 10 and inherited by `UITableView` and `UICollectionView`) and UIKit will manage its placement and layout for you.

```swift
override func viewDidLoad() {
    super.viewDidLoad()
	
    // Initialize a UIRefreshControl
    let refreshControl = UIRefreshControl()
    refreshControl.addTarget(self, action: #selector(refreshControlAction(_:)), for: .valueChanged)
    // add refresh control to table view
    tableView.refreshControl = refreshControl
}
```
```objc
- (void)viewDidLoad {
    [super viewDidLoad];

    // Initialize a UIRefreshControl
    UIRefreshControl *refreshControl = [[UIRefreshControl alloc] init];
    [refreshControl addTarget:self action:@selector(beginRefresh:) forControlEvents:UIControlEventValueChanged];
    self.tableView.refreshControl = refreshControl;
}
```

### Understanding a UIRefreshControl
The `UIRefreshControl` is a subclass of `UIView`, and consequently a view, so it can be added as a subview to another view. Its behavior and interaction are already built in. `UIRefreshControl` is a subclass of `UIControl`, and pulling down on the parent view will initiate a `UIControlEventValueChanged` event. When the event is triggered, a bound action will be fired. In this action, we update the data source and reset the `UIRefreshControl`. 

### Creating a custom pull-to-refresh
For now, see the following [reference][customRefreshControl].

[customRefreshControl]: https://www.jackrabbitmobile.com/blog/ios-custom-pull-to-refresh-control/

### Gotchas
The following are common mistakes:

* After pulling to refresh, nothing changes? Did you forget `tableView.reloadData`?

- Is the UI changing in a strange sequence or the wrong order? Did you update the UI on the main thread (`DispatchQueue.main.async { ... }`)?

### Further notes
Older versions of Apple's documentation said [`UIRefreshControl`][uirefreshcontrol] was only meant to be used with a `UITableViewController`, and that using it elsewhere could result in undefined behavior. That restriction is gone: since iOS 10, `UIScrollView` (and therefore `UITableView` and `UICollectionView`) has an official [`refreshControl`](https://developer.apple.com/documentation/uikit/uiscrollview/refreshcontrol) property, and the current documentation describes `UIRefreshControl` as "a standard control that you attach to any `UIScrollView` object, including table views and collection views."

## Propagating events from within a custom cell
_to be completed..._

## Adding Infinite Scroll

As a user is going through the table view, they will eventually reach the end. When they reach the end, the service may still have more data for them. There are two ways we can accomplish this:

## 1. Using the `willDisplayCell` method

Add the following `UITableViewDelegate` method and its contents to your view controller. It calls a `loadMoreData` method like the one shown in the next section:
```swift
    func tableView(_ tableView: UITableView, willDisplay cell: UITableViewCell, forRowAt indexPath: IndexPath) {
        if indexPath.row + 1 == self.data.count {
            loadMoreData()
        }
    }
```

```objc
- (void)tableView:(UITableView *)tableView willDisplayCell:(UITableViewCell *)cell forRowAtIndexPath:(NSIndexPath *)indexPath{
    if(indexPath.row + 1 == [self.data count]){
        [self loadMoreData];
    }
}
```
Don’t forget to reload your tableview.
  

## 2. Using a `UIScrollViewDelegate`
Implementing infinite scroll behavior using `UIScrollViewDelegate` involves the following:

1. Detect when to request more data
2. Request more data and update UI accordingly
3. Create a progress indicator for user to know when data is being requested
4. Update progress to indicate with UI when data is being requested and loaded

Here is a sample image of what we're going to make:

<a href="https://imgur.com/KBSolR3"><img src="https://i.imgur.com/KBSolR3.gif" title="Infinite Scroll" /></a>

### Detecting when to request more data

#### How to bind actions to changes in scrolling

In order to detect when to request more data, we need to use the `UIScrollViewDelegate`. `UITableView` is a subclass of `UIScrollView` and therefore can be treated as a `UIScrollView`. For `UIScrollView`, we use the `UIScrollViewDelegate` to perform actions when scrolling events occur. We want to detect when a `UIScrollView` has scrolled, so we use the method [`scrollViewDidScroll`][scrollviewdidscrolllink].

[scrollviewdidscrolllink]:https://developer.apple.com/documentation/uikit/uiscrollviewdelegate/scrollviewdidscroll(_:)

Add `UIScrollViewDelegate` to the protocol list and add the `scrollViewDidScroll` function:

```swift
class ViewController: UIViewController, UITableViewDelegate, UITableViewDataSource, UIScrollViewDelegate {
	
    // ...

    func scrollViewDidScroll(_ scrollView: UIScrollView) {
        // Handle scroll behavior here
    }
}

```

```objc
//  ViewController.h
#import <UIKit/UIKit.h>

@interface ViewController : UIViewController <UITableViewDataSource, UITableViewDelegate, UIScrollViewDelegate>

@property (weak, nonatomic) IBOutlet UITableView *tableView;

@end

//  ViewController.m

#import "ViewController.h"

@implementation ViewController

 // ...

- (void)scrollViewDidScroll:(UIScrollView *)scrollView {
     // Handle scroll behavior here
}

@end
```

#### Understanding [`scrollViewDidScroll`][scrollviewdidscrolllink]

When a user scrolls down, the `UIScrollView` continuously fires `scrollViewDidScroll` after the `UIScrollView` has changed. This means that whatever code is inside `scrollViewDidScroll` will repeatedly fire. In order to avoid 10s or 100s of requests to the server, we need to indicate when the app has already made a request to the server.

Create a flag called `isMoreDataLoading`, and add a check in `scrollViewDidScroll`:

```swift
class ViewController: UIViewController, UITableViewDelegate, UITableViewDataSource, UIScrollViewDelegate {
	
    var isMoreDataLoading = false
	
    func scrollViewDidScroll(_ scrollView: UIScrollView) {
        if (!isMoreDataLoading) {
            isMoreDataLoading = true
		
            // ... Code to load more results ...

        }
    }
}
```

```objc
//  ViewController.m

#import "ViewController.h"

@interface ViewController()

@property (assign, nonatomic) BOOL isMoreDataLoading;

@end

@implementation ViewController

- (void)scrollViewDidScroll:(UIScrollView *)scrollView{
    if(!self.isMoreDataLoading){
       self.isMoreDataLoading = true;

       // ... Code to load more results ...

    }
}

@end
```

#### Define the conditions for requesting more data

Ideally, for infinite scrolling, we want to load more results before the user reaches the end of the existing content, and therefore would start loading at some point past halfway. However, for this specific tutorial, we will load more results when the user reaches near the end of the existing content.

We need to know how far down a user has scrolled in the `UITableView`. The property `contentOffset` of `UIScrollView` tells us how far down or to the right the user has scrolled in a `UIScrollView`. The property `contentSize` tells us how much total content there is in a `UIScrollView`. We will define a variable `scrollOffsetThreshold` for when we want to trigger requesting more data - one screen length before the end of the results.

```swift
func scrollViewDidScroll(_ scrollView: UIScrollView) {
    if (!isMoreDataLoading) {
        // Calculate the position of one screen length before the bottom of the results
        let scrollViewContentHeight = tableView.contentSize.height
        let scrollOffsetThreshold = scrollViewContentHeight - tableView.bounds.size.height
		
        // When the user has scrolled past the threshold, start requesting
        if(scrollView.contentOffset.y > scrollOffsetThreshold && tableView.isDragging) {
            isMoreDataLoading = true
	
            // ... Code to load more results ...
        }
    }
}
```

```objc
//  ViewController.m

#import "ViewController.h"

@implementation ViewController

- (void)scrollViewDidScroll:(UIScrollView *)scrollView{
    if(!self.isMoreDataLoading){
        // Calculate the position of one screen length before the bottom of the results
        int scrollViewContentHeight = self.tableView.contentSize.height;
        int scrollOffsetThreshold = scrollViewContentHeight - self.tableView.bounds.size.height;
        
        // When the user has scrolled past the threshold, start requesting
        if(scrollView.contentOffset.y > scrollOffsetThreshold && self.tableView.isDragging) {
            self.isMoreDataLoading = true;
            
            // ... Code to load more results ...
        }
    }
}

@end

```

### Request more data

Define a separate function to request more data, and call this function in `scrollViewDidScroll`:

```swift
func loadMoreData() {

    // ... Create the URLRequest (myRequest) ...

    // Configure session so that completion handler is executed on main UI thread
    let session = URLSession(configuration: URLSessionConfiguration.default,
                            delegate:nil,
                            delegateQueue:OperationQueue.main
    )
    let task : URLSessionDataTask = session.dataTask(with: myRequest, completionHandler: { (data, response, error) in
    
        // Update flag
        self.isMoreDataLoading = false

        // ... Use the new data to update the data source ...
			
        // Reload the tableView now that there is new data
        self.tableView.reloadData()
    })
    task.resume()
}

func scrollViewDidScroll(_ scrollView: UIScrollView) {
    if (!isMoreDataLoading) {
        // Calculate the position of one screen length before the bottom of the results
        let scrollViewContentHeight = tableView.contentSize.height
        let scrollOffsetThreshold = scrollViewContentHeight - tableView.bounds.size.height
		
        // When the user has scrolled past the threshold, start requesting
        if(scrollView.contentOffset.y > scrollOffsetThreshold && tableView.isDragging) {
	
            isMoreDataLoading = true
			
            // Code to load more results
            loadMoreData()
        }
    }
}
```

```objc
//  ViewController.m

#import "ViewController.h"

@implementation ViewController

-(void)loadMoreData{
    
      // ... Create the NSURLRequest (myRequest) ...
    
    // Configure session so that completion handler is executed on main UI thread
    NSURLSessionConfiguration *configuration = [NSURLSessionConfiguration defaultSessionConfiguration];
    
    NSURLSession *session  = [NSURLSession sessionWithConfiguration:configuration delegate:nil delegateQueue:[NSOperationQueue mainQueue]];
   
    NSURLSessionDataTask *task = [session dataTaskWithRequest:myRequest completionHandler:^(NSData *data, NSURLResponse *response, NSError *requestError) {
        // Update flag, whether or not the request succeeded
        self.isMoreDataLoading = false;

        if (requestError != nil) {
            // ... Handle the error ...
        }
        else
        {
            // ... Use the new data to update the data source ...
            
            // Reload the tableView now that there is new data
            [self.tableView reloadData];
        }
    }];
    [task resume];
}

- (void)scrollViewDidScroll:(UIScrollView *)scrollView{
    if(!self.isMoreDataLoading){
        // Calculate the position of one screen length before the bottom of the results
        int scrollViewContentHeight = self.tableView.contentSize.height;
        int scrollOffsetThreshold = scrollViewContentHeight - self.tableView.bounds.size.height;
        
        // When the user has scrolled past the threshold, start requesting
        if(scrollView.contentOffset.y > scrollOffsetThreshold && self.tableView.isDragging) {
            self.isMoreDataLoading = true;
            [self loadMoreData];
        }
    }
}

@end

```

When you run the app, you should see new data load into the table view, each time you reach the bottom. But there's a problem: there's no indicator to the user that anything is happening.

### Creating a progress indicator

To indicate to the user that something is happening, we need to create a progress indicator.

There are a number of different ways a progress indicator can be added. Many cocoapods are available to provide this. However, for this guide, we'll create a custom view class and add it to the tableView's view hierarchy. Below is the code to create a custom view class that can be used as a progress indicator. 

We make use of Apple's [`UIActivityIndicatorView`][activityindicatorlink] to show a loading spinner, that can be switched on and off.

[activityindicatorlink]:https://developer.apple.com/documentation/uikit/uiactivityindicatorview

<img src="https://i.sstatic.net/9fmTG.png" title="Spinner" />


```swift
class InfiniteScrollActivityView: UIView {
    var activityIndicatorView: UIActivityIndicatorView = UIActivityIndicatorView()
    static let defaultHeight:CGFloat = 60.0
    
    required init?(coder aDecoder: NSCoder) {
        super.init(coder: aDecoder)
        setupActivityIndicator()
    }
    
    override init(frame aRect: CGRect) {
        super.init(frame: aRect)
        setupActivityIndicator()
    }
    
    override func layoutSubviews() {
        super.layoutSubviews()
        activityIndicatorView.center = CGPoint(x: self.bounds.size.width/2, y: self.bounds.size.height/2)
    }
    
    func setupActivityIndicator() {
        activityIndicatorView.style = .medium
        activityIndicatorView.hidesWhenStopped = true
        self.addSubview(activityIndicatorView)
    }
    
    func stopAnimating() {
        self.activityIndicatorView.stopAnimating()
        self.isHidden = true
    }
    
    func startAnimating() {
        self.isHidden = false
        self.activityIndicatorView.startAnimating()
    }
}
```

```objc
//  InfiniteScrollActivityView.h
#import <UIKit/UIKit.h>

@interface InfiniteScrollActivityView : UIView

@property (class, nonatomic, readonly) CGFloat defaultHeight;

- (void)startAnimating;
- (void)stopAnimating;

@end

//  InfiniteScrollActivityView.m
#import "InfiniteScrollActivityView.h"

@implementation InfiniteScrollActivityView

UIActivityIndicatorView* activityIndicatorView;
static CGFloat _defaultHeight = 60.0;

+ (CGFloat)defaultHeight{
    return _defaultHeight;
}

- (instancetype)initWithCoder:(NSCoder *)aDecoder{
    self = [super initWithCoder:aDecoder];
    if(self){
        [self setupActivityIndicator];
    }
    return self;
}

- (instancetype)initWithFrame:(CGRect)frame{
    self = [super initWithFrame:frame];
    if(self){
        [self setupActivityIndicator];
    }
    return self;
}

- (void)layoutSubviews{
    [super layoutSubviews];
    activityIndicatorView.center = CGPointMake(self.bounds.size.width/2, self.bounds.size.height/2);
}

- (void)setupActivityIndicator{
    activityIndicatorView = [[UIActivityIndicatorView alloc] init];
    activityIndicatorView.activityIndicatorViewStyle = UIActivityIndicatorViewStyleMedium;
    activityIndicatorView.hidesWhenStopped = true;
    [self addSubview:activityIndicatorView];
}

-(void)stopAnimating{
    [activityIndicatorView stopAnimating];
    self.hidden = true;
}

-(void)startAnimating{
    self.hidden = false;
    [activityIndicatorView startAnimating];
}

@end

```

### Update progress to indicate with UI when data is being requested

Now that we have a progress indicator, we need to load it when more data is being requested from the server.

#### Add a loading view to your view controller

For this example, use the class `InfiniteScrollActivityView`, and add it to your view controller to use for later.

```swift
class ViewController: UIViewController, UITableViewDelegate, UITableViewDataSource, UIScrollViewDelegate {
	
    var isMoreDataLoading = false
    var loadingMoreView:InfiniteScrollActivityView?

    // ...
}
```

```objc
//  ViewController.m

#import "ViewController.h"
#import "InfiniteScrollActivityView.h"

@interface ViewController()

@property (assign, nonatomic) BOOL isMoreDataLoading;

@end

@implementation ViewController

InfiniteScrollActivityView* loadingMoreView;

// ...

@end
```

In `viewDidLoad`, initialize and add the loading indicator to the tableView's view hierarchy. Then add new insets to allow room for seeing the loading indicator at the bottom of the tableView.

```swift
override func viewDidLoad() {
    super.viewDidLoad()

    // Set up Infinite Scroll loading indicator
    let frame = CGRect(x: 0, y: tableView.contentSize.height, width: tableView.bounds.size.width, height: InfiniteScrollActivityView.defaultHeight)
    loadingMoreView = InfiniteScrollActivityView(frame: frame)
    loadingMoreView!.isHidden = true
    tableView.addSubview(loadingMoreView!)
	
    var insets = tableView.contentInset
    insets.bottom += InfiniteScrollActivityView.defaultHeight
    tableView.contentInset = insets
}

```

```objc
- (void)viewDidLoad {
    [super viewDidLoad];
    
    // Set up Infinite Scroll loading indicator
    CGRect frame = CGRectMake(0, self.tableView.contentSize.height, self.tableView.bounds.size.width, InfiniteScrollActivityView.defaultHeight);
    loadingMoreView = [[InfiniteScrollActivityView alloc] initWithFrame:frame];
    loadingMoreView.hidden = true;
    [self.tableView addSubview:loadingMoreView];
    
    UIEdgeInsets insets = self.tableView.contentInset;
    insets.bottom += InfiniteScrollActivityView.defaultHeight;
    self.tableView.contentInset = insets;
    
}
```

Update the `scrollViewDidScroll` function to load the indicator:

```swift
func scrollViewDidScroll(_ scrollView: UIScrollView) {
    if (!isMoreDataLoading) {
        // Calculate the position of one screen length before the bottom of the results
        let scrollViewContentHeight = tableView.contentSize.height
        let scrollOffsetThreshold = scrollViewContentHeight - tableView.bounds.size.height
		
        // When the user has scrolled past the threshold, start requesting
        if(scrollView.contentOffset.y > scrollOffsetThreshold && tableView.isDragging) {
            isMoreDataLoading = true

            // Update position of loadingMoreView, and start loading indicator
            let frame = CGRect(x: 0, y: tableView.contentSize.height, width: tableView.bounds.size.width, height: InfiniteScrollActivityView.defaultHeight)
            loadingMoreView?.frame = frame
            loadingMoreView!.startAnimating()

            // Code to load more results
            loadMoreData()		
        }
    }
}
```

```objc
- (void)scrollViewDidScroll:(UIScrollView *)scrollView{
    if(!self.isMoreDataLoading){
        // Calculate the position of one screen length before the bottom of the results
        int scrollViewContentHeight = self.tableView.contentSize.height;
        int scrollOffsetThreshold = scrollViewContentHeight - self.tableView.bounds.size.height;
        
        // When the user has scrolled past the threshold, start requesting
        if(scrollView.contentOffset.y > scrollOffsetThreshold && self.tableView.isDragging) {
            self.isMoreDataLoading = true;
            
            // Update position of loadingMoreView, and start loading indicator
            CGRect frame = CGRectMake(0, self.tableView.contentSize.height, self.tableView.bounds.size.width, InfiniteScrollActivityView.defaultHeight);
            loadingMoreView.frame = frame;
            [loadingMoreView startAnimating];
            
            // Code to load more results
            [self loadMoreData];
        }
    }
}
```

Finally, update the `loadMoreData` function to stop the indicator, when the request has finished downloading:

```swift
func loadMoreData() {

    // ... Create the URLRequest (myRequest) ...
    // Configure session so that completion handler is executed on main UI thread
    let session = URLSession(configuration: URLSessionConfiguration.default,
                            delegate:nil,
                            delegateQueue:OperationQueue.main
    )
    
    let task : URLSessionDataTask = session.dataTask(with: myRequest, completionHandler: { (data, response, error) in

        // Update flag
        self.isMoreDataLoading = false

        // Stop the loading indicator
        self.loadingMoreView!.stopAnimating()

        // ... Use the new data to update the data source ...

        // Reload the tableView now that there is new data
        self.tableView.reloadData()
    })
    task.resume()

}
```

```objc
-(void)loadMoreData{
    
      // ... Create the NSURLRequest (myRequest) ...
    
    // Configure session so that completion handler is executed on main UI thread
    NSURLSessionConfiguration *configuration = [NSURLSessionConfiguration defaultSessionConfiguration];
    NSURLSession *session  = [NSURLSession sessionWithConfiguration:configuration delegate:nil delegateQueue:[NSOperationQueue mainQueue]];
   
    NSURLSessionDataTask *task = [session dataTaskWithRequest:myRequest completionHandler:^(NSData *data, NSURLResponse *response, NSError *requestError) {
        // Update flag and stop the loading indicator, whether or not the request succeeded
        self.isMoreDataLoading = false;
        [loadingMoreView stopAnimating];

        if (requestError != nil) {
            // ... Handle the error ...
        }
        else
        {
            // ... Use the new data to update the data source ...
            
            // Reload the tableView now that there is new data
            [self.tableView reloadData];
        }
    }];
    [task resume];
}
```

### Credits

Thanks to [SVPullToRefresh][svpulltorefreshlink] for providing source code and a general flow to follow for this basic version of an infinite scroll.


### Using a cocoapod to implement instead

Infinite Scroll can also be implemented with the following cocoapod: [SVPullToRefresh][svpulltorefreshlink]

[svpulltorefreshlink]: https://github.com/samvermette/SVPullToRefresh

### Common Gotchas

* **More data stops loading after one failed request?** Reset `isMoreDataLoading` (and stop the loading indicator) on every completion path, including errors. While the flag stays `true`, the `if (!isMoreDataLoading)` check in `scrollViewDidScroll` skips the request, so the user can never load another page.

* **Duplicate requests or repeated pages?** UIKit calls [`scrollViewDidScroll`][scrollviewdidscrolllink] whenever the user scrolls the content, not once per drag. Set `isMoreDataLoading = true` before you start the request and leave it set until the response comes back.

* **Table updates appear late or in the wrong order?** Use UIKit classes, including your table view, only from the main thread ([UIKit][uikitmainthread] documents this requirement). The examples above pass `OperationQueue.main` as the session's [`delegateQueue`][urlsessiondelegatequeue], which is the queue that runs the session's completion handlers. If you pass `nil` instead, the session creates its own serial queue, so dispatch back to the main queue (`DispatchQueue.main.async { ... }`) before you update the data source and call `reloadData()`.

* **"Method does not override any method from its superclass" on `tableView(_:willDisplay:forRowAt:)`?** Code copied from a `UITableViewController` subclass marks delegate methods with `override`, and Swift reports this error when the superclass has no matching declaration. In a `UIViewController` that adopts `UITableViewDelegate`, as in the `willDisplay` example above, remove the `override` keyword and make sure `tableView.delegate` is set (see [`UITableView` vs `UITableViewController`](#uitableview-vs-uitableviewcontroller)).

[uikitmainthread]: https://developer.apple.com/documentation/uikit
[urlsessiondelegatequeue]: https://developer.apple.com/documentation/foundation/urlsession/init(configuration:delegate:delegatequeue:)

## Editing mode

In editing mode, each table view cell can show a deletion or insertion control on its left side and a reordering control on its right side. You switch a table view into and out of editing mode by calling [`setEditing(_:animated:)`][tableviewsetediting]. Users can also delete a single row without entering editing mode by swiping across it. The sections below cover the edit button, deleting and reordering rows, and custom swipe actions.

[tableviewsetediting]: https://developer.apple.com/documentation/uikit/uitableview/setediting(_:animated:)

### Turning editing mode on and off

Every view controller has an [`editButtonItem`][editbuttonitem], a bar button that toggles between **Edit** and **Done**. Its default action calls the view controller's [`setEditing(_:animated:)`][viewcontrollersetediting] method.

* A [`UITableViewController`][uitableviewcontroller] already implements `setEditing(_:animated:)` and toggles its table view's editing mode for you, so you only need to put `editButtonItem` in the navigation bar.
* A plain `UIViewController` that contains a table view must override `setEditing(_:animated:)`, call `super` first, and then pass the change to the table view.

The examples in this section extend the city list from [Your first `UITableView`](#your-first-uitableview). Because rows will be removed and moved, `data` must be mutable, and the view controller must also be the table view's `delegate` (add `UITableViewDelegate` to its protocol list). The edit button appears only if the view controller is embedded in a [[navigation controller|Navigation-Controller]].

```swift
class ViewController: UIViewController, UITableViewDataSource, UITableViewDelegate {
    @IBOutlet weak var tableView: UITableView!

    // `var` instead of `let`, so that rows can be deleted and moved
    var data = ["New York, NY", "Los Angeles, CA", "Chicago, IL", "Houston, TX",
        "Philadelphia, PA", "Phoenix, AZ", "San Diego, CA", "San Antonio, TX"]

    override func viewDidLoad() {
        super.viewDidLoad()
        tableView.dataSource = self
        tableView.delegate = self

        // Shows an Edit button that changes to Done when tapped
        navigationItem.rightBarButtonItem = editButtonItem
    }

    // The edit button calls this method, so pass the change on to the table view
    override func setEditing(_ editing: Bool, animated: Bool) {
        super.setEditing(editing, animated: animated)
        tableView.setEditing(editing, animated: animated)
    }

    // ... tableView(_:numberOfRowsInSection:) and tableView(_:cellForRowAt:) as before ...
}
```
```objc
//  ViewController.m
#import "ViewController.h"

@implementation ViewController

// Mutable, so that rows can be deleted and moved
NSMutableArray *data;

- (void)viewDidLoad {
    [super viewDidLoad];
    data = [@[@"New York, NY", @"Los Angeles, CA", @"Chicago, IL", @"Houston, TX",
              @"Philadelphia, PA", @"Phoenix, AZ", @"San Diego, CA", @"San Antonio, TX"] mutableCopy];
    self.tableView.dataSource = self;
    self.tableView.delegate = self;

    // Shows an Edit button that changes to Done when tapped
    self.navigationItem.rightBarButtonItem = self.editButtonItem;
}

// The edit button calls this method, so pass the change on to the table view
- (void)setEditing:(BOOL)editing animated:(BOOL)animated {
    [super setEditing:editing animated:animated];
    [self.tableView setEditing:editing animated:animated];
}

// ... tableView:numberOfRowsInSection: and tableView:cellForRowAtIndexPath: as before ...

@end
```

[editbuttonitem]: https://developer.apple.com/documentation/uikit/uiviewcontroller/editbuttonitem
[viewcontrollersetediting]: https://developer.apple.com/documentation/uikit/uiviewcontroller/setediting(_:animated:)
[uitableviewcontroller]: https://developer.apple.com/documentation/uikit/uitableviewcontroller

### Deleting rows

To support deletion, implement the data source method [`tableView(_:commit:forRowAt:)`][commitforrowat]. The table view calls it when the user taps a row's **Delete** button, either in editing mode or after swiping across the row. Implementing this method is also what turns on swipe-to-delete. In your implementation, remove the item from your data first and then call [`deleteRows(at:with:)`][deleterows] so the table view animates the row away. Apple's own examples follow this order.

```swift
func tableView(_ tableView: UITableView, commit editingStyle: UITableViewCell.EditingStyle, forRowAt indexPath: IndexPath) {
    if editingStyle == .delete {
        // Update the data source first, then the table view
        data.remove(at: indexPath.row)
        tableView.deleteRows(at: [indexPath], with: .automatic)
    }
}
```
```objc
- (void)tableView:(UITableView *)tableView commitEditingStyle:(UITableViewCellEditingStyle)editingStyle forRowAtIndexPath:(NSIndexPath *)indexPath {
    if (editingStyle == UITableViewCellEditingStyleDelete) {
        // Update the data source first, then the table view
        [data removeObjectAtIndex:indexPath.row];
        [tableView deleteRowsAtIndexPaths:@[indexPath] withRowAnimation:UITableViewRowAnimationAutomatic];
    }
}
```

A few related rules:

* If you don't implement [`tableView(_:editingStyleForRowAt:)`][editingstyleforrowat], editable rows get the `.delete` style.
* To keep particular rows from being edited, implement [`tableView(_:canEditRowAt:)`][caneditrowat] and return `false` for them. If you don't implement it, every row is editable.
* Don't call `setEditing(_:animated:)` from inside `tableView(_:commit:forRowAt:)`.

[commitforrowat]: https://developer.apple.com/documentation/uikit/uitableviewdatasource/tableview(_:commit:forrowat:)
[deleterows]: https://developer.apple.com/documentation/uikit/uitableview/deleterows(at:with:)
[editingstyleforrowat]: https://developer.apple.com/documentation/uikit/uitableviewdelegate/tableview(_:editingstyleforrowat:)
[caneditrowat]: https://developer.apple.com/documentation/uikit/uitableviewdatasource/tableview(_:caneditrowat:)

### Reordering rows

The reordering control appears in editing mode only if you set each cell's [`showsReorderControl`][showsreordercontrol] property to `true` (in `tableView(_:cellForRowAt:)`) and implement the data source method [`tableView(_:moveRowAt:to:)`][moverowat]. The table view calls that method after the user drags a row into its new position. Your job there is to move the item to the matching position in your data.

```swift
func tableView(_ tableView: UITableView, moveRowAt sourceIndexPath: IndexPath, to destinationIndexPath: IndexPath) {
    let movedItem = data.remove(at: sourceIndexPath.row)
    data.insert(movedItem, at: destinationIndexPath.row)
}
```
```objc
- (void)tableView:(UITableView *)tableView moveRowAtIndexPath:(NSIndexPath *)sourceIndexPath toIndexPath:(NSIndexPath *)destinationIndexPath {
    NSString *movedItem = data[sourceIndexPath.row];
    [data removeObjectAtIndex:sourceIndexPath.row];
    [data insertObject:movedItem atIndex:destinationIndexPath.row];
}
```

To stop users from dragging specific rows, implement [`tableView(_:canMoveRowAt:)`][canmoverowat] and return `false` for them; those rows don't show the reordering control. This doesn't pin those rows to fixed positions, though: when the user drags another row past one of them, its index still shifts. To control where a dragged row is allowed to land, implement the delegate method [`tableView(_:targetIndexPathForMoveFromRowAt:toProposedIndexPath:)`][targetindexpathformove] and return the index path you want instead of the proposed one.

[canmoverowat]: https://developer.apple.com/documentation/uikit/uitableviewdatasource/tableview(_:canmoverowat:)
[targetindexpathformove]: https://developer.apple.com/documentation/uikit/uitableviewdelegate/tableview(_:targetindexpathformovefromrowat:toproposedindexpath:)

[showsreordercontrol]: https://developer.apple.com/documentation/uikit/uitableviewcell/showsreordercontrol
[moverowat]: https://developer.apple.com/documentation/uikit/uitableviewdatasource/tableview(_:moverowat:to:)

### Custom swipe actions

To show your own buttons when the user swipes a row, implement the delegate method [`tableView(_:trailingSwipeActionsConfigurationForRowAt:)`][trailingswipeactions] (iOS 11 and later) for actions on the trailing edge, or `tableView(_:leadingSwipeActionsConfigurationForRowAt:)` for the leading edge. In a left-to-right language, the trailing edge is the right side of the row. Return a [`UISwipeActionsConfiguration`][uiswipeactionsconfiguration] built from one or more [`UIContextualAction`][uicontextualaction] objects, or return `nil` to show the default actions.

Each action's handler receives a completion handler. Call it with `true` if you performed the action and `false` if you couldn't. Use the `.destructive` style for actions that delete data.

```swift
func tableView(_ tableView: UITableView, trailingSwipeActionsConfigurationForRowAt indexPath: IndexPath) -> UISwipeActionsConfiguration? {
    let deleteAction = UIContextualAction(style: .destructive, title: "Delete") { action, sourceView, completionHandler in
        self.data.remove(at: indexPath.row)
        tableView.deleteRows(at: [indexPath], with: .automatic)
        completionHandler(true)
    }
    return UISwipeActionsConfiguration(actions: [deleteAction])
}
```
```objc
- (UISwipeActionsConfiguration *)tableView:(UITableView *)tableView trailingSwipeActionsConfigurationForRowAtIndexPath:(NSIndexPath *)indexPath {
    UIContextualAction *deleteAction = [UIContextualAction contextualActionWithStyle:UIContextualActionStyleDestructive
                                                                                title:@"Delete"
                                                                              handler:^(UIContextualAction *action, __kindof UIView *sourceView, void (^completionHandler)(BOOL)) {
        [data removeObjectAtIndex:indexPath.row];
        [tableView deleteRowsAtIndexPaths:@[indexPath] withRowAnimation:UITableViewRowAnimationAutomatic];
        completionHandler(YES);
    }];
    return [UISwipeActionsConfiguration configurationWithActions:@[deleteAction]];
}
```

By default, a full swipe across the row performs the first action. Set the configuration's `performsFirstActionWithFullSwipe` property to `false` to turn that off.

> **Note:** Older tutorials use `tableView(_:editActionsForRowAt:)` and `UITableViewRowAction`. Both have been deprecated since iOS 13. Use [`UIContextualAction`][uicontextualaction] and `UISwipeActionsConfiguration` instead.

[trailingswipeactions]: https://developer.apple.com/documentation/uikit/uitableviewdelegate/tableview(_:trailingswipeactionsconfigurationforrowat:)
[uiswipeactionsconfiguration]: https://developer.apple.com/documentation/uikit/uiswipeactionsconfiguration
[uicontextualaction]: https://developer.apple.com/documentation/uikit/uicontextualaction

## Common Questions

### How do you remove the separator inset?

First, set the separator inset to zero on the tableview.

```swift
class MyTableViewController: UITableViewController {
    override func viewDidLoad() {
        super.viewDidLoad()
        self.tableView.separatorInset = .zero
    }
}
```

```objc
@implementation MyTableViewController
- (void)viewDidLoad {
    [super viewDidLoad];
    self.tableView.separatorInset = UIEdgeInsetsZero;
}
@end

```

Then, in your cell, disable the margins, and the margins it may inherit from parent views.

```swift
class MyTableViewCell: UITableViewCell {
    override func awakeFromNib() {
        super.awakeFromNib()
        self.layoutMargins = .zero
        self.preservesSuperviewLayoutMargins = false
    }
}
```

```objc
@implementation MyTableViewCell
- (void)awakeFromNib {
    [super awakeFromNib];
    self.layoutMargins = UIEdgeInsetsZero;
    self.preservesSuperviewLayoutMargins = false;
}
@end
```