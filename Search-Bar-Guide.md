## Overview
Providing a way for users to search through a collection of items is a
fairly common task in iOS projects.  A standard interface for
implementing search behaviors is the [search bar][searchbar].

[searchbar]: https://developer.apple.com/documentation/uikit/uisearchbar

There are a few common ways to work with Search Bars:

* **Directly using a [`UISearchBar`][uisearchbar]**.  This is the most
  bare bones way to use `UISearchBars`.  This can be extremely flexible if
you want to design and program your own search interface; however, it does
not provide as many built-in features as the other methods.

* **Using a [`UISearchController`][uisearchcontroller] to help manage a
  search interface.**  The `UISearchController` helps you present a
search interface using any kind of view to display the search results.
(Note: `UISearchDisplayController` was deprecated in iOS 8 and is
unavailable to apps built against iOS 13+ — use `UISearchController`
instead.)

[uisearchbar]: https://developer.apple.com/documentation/uikit/uisearchbar
[uisearchcontroller]: https://developer.apple.com/documentation/uikit/uisearchcontroller

This guide covers the very basics of working with each of these classes.
None of these classes actually implements the "searching" behavior of
finding items that match a given query string, since determining which
objects match will vary with the domain specific use case (e.g. when
searching for "people" you might want to match on just their names,
whereas you may want a full-text pre-indexed search when searching
through e-mails).  You'll have to implement any search/filtering
behavior yourself.

## Working with UISearchBars directly
At its core, a search bar is nothing more than a glorified text field
packaged with a scope control and some animations
and a couple of buttons.  Each search bar has a delegate that gives you
an opportunity to respond to user actions.  The most important delegate
methods are:

* [`textDidChange`][textdidchange] - most of the time you'll respond to
  this event by updating the displayed set of search results as the user
is typing out a query
* [`searchBarSearchButtonClicked`][searchbuttonclicked] - in some cases
if the search operation is slow (e.g. requires making a slow API call)
you'll want to wait until the user taps the search button before
updating the search results.

[textdidchange]: https://developer.apple.com/documentation/uikit/uisearchbardelegate/searchbar(_:textdidchange:)
[searchbuttonclicked]: https://developer.apple.com/documentation/uikit/uisearchbardelegate/searchbarsearchbuttonclicked(_:)

### Example searching a table
We start out with a single view application with [a basic
UITableView](Table-View-Guide#reusing-uitableviewcells).  You can add a
`UISearchBar` as you would with any other control by dragging one to
your view controller in interface builder or by programmatically adding
it.

The delegate property of search bar must be set to an object that 
implements UISearchBarDelegate. Typically you make your view controller
implement UISearchBarDelegate and set `searchBar.delegate = self`
in `viewDidLoad` method.

<a href="https://imgur.com/TbVI3Yv"><img src="https://i.imgur.com/TbVI3Yv.gif" title="source: imgur.com" /></a>

The code to implement the search behavior is as follows.  We maintain an
additional array `filteredData` to represent rows of data that match our
search text.  When the search text changes we update `filteredData` and
reload our table. Notice that we use `filteredData` as the backing array
for the table view's data source. The original `data` array is our source
of truth since `filteredData` will be changing constantly.

```swift
class ViewController: UIViewController, UITableViewDataSource, UISearchBarDelegate {
    @IBOutlet weak var tableView: UITableView!
    @IBOutlet weak var searchBar: UISearchBar!

    let data = ["New York, NY", "Los Angeles, CA", "Chicago, IL", "Houston, TX",
        "Philadelphia, PA", "Phoenix, AZ", "San Diego, CA", "San Antonio, TX",
        "Dallas, TX", "Detroit, MI", "San Jose, CA", "Indianapolis, IN",
        "Jacksonville, FL", "San Francisco, CA", "Columbus, OH", "Austin, TX",
        "Memphis, TN", "Baltimore, MD", "Charlotte, NC", "Fort Worth, TX"]

    var filteredData: [String]!

    override func viewDidLoad() {
        super.viewDidLoad()
        tableView.dataSource = self
        searchBar.delegate = self
        filteredData = data
    }

    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: "TableCell", for: indexPath) as UITableViewCell
        cell.textLabel?.text = filteredData[indexPath.row]
        return cell
    }

    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return filteredData.count
    }

    // This method updates filteredData based on the text in the Search Box
    func searchBar(_ searchBar: UISearchBar, textDidChange searchText: String) {
        // When there is no text, filteredData is the same as the original data
        // When user has entered text into the search box
        // Use the filter method to iterate over all items in the data array
        // For each item, return true if the item should be included and false if the
        // item should NOT be included
        filteredData = searchText.isEmpty ? data : data.filter { (item: String) -> Bool in
            // If dataItem matches the searchText, return true to include it
            return item.range(of: searchText, options: .caseInsensitive, range: nil, locale: nil) != nil
        }
        
        tableView.reloadData()
    }
}
```
```objc
//SearchBarTableViewViewController.h
@interface SearchBarTableViewViewController : UIViewController<UITableViewDelegate, UITableViewDataSource, UISearchBarDelegate>
@end

//SearchBarTableViewViewController.m
@interface SearchBarTableViewViewController ()

@property (strong, nonatomic) IBOutlet UITableView *tableView;
@property (strong, nonatomic) NSArray *data;
@property (strong, nonatomic) NSArray *filteredData;
@property (strong, nonatomic) IBOutlet UISearchBar *searchBar;

@end

@implementation SearchBarTableViewViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    
    self.tableView.delegate = self;
    self.tableView.dataSource = self;
    self.searchBar.delegate = self;
    
    self.data = @[@"New York, NY", @"Los Angeles, CA", @"Chicago, IL", @"Houston, TX",
                  @"Philadelphia, PA", @"Phoenix, AZ", @"San Diego, CA", @"San Antonio, TX",
                  @"Dallas, TX", @"Detroit, MI", @"San Jose, CA", @"Indianapolis, IN",
                  @"Jacksonville, FL", @"San Francisco, CA", @"Columbus, OH", @"Austin, TX",
                  @"Memphis, TN", @"Baltimore, MD", @"Charlotte, NC", @"Fort Worth, TX"];

    self.filteredData = self.data;
}

- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section {
    return self.filteredData.count;
}

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    
    UITableViewCell *cell = [self.tableView dequeueReusableCellWithIdentifier:@"TableCell"
                                                                 forIndexPath:indexPath];
    cell.textLabel.text = self.filteredData[indexPath.row];
    
    return cell;
}

- (void)searchBar:(UISearchBar *)searchBar textDidChange:(NSString *)searchText {
    
    if (searchText.length != 0) {
        
        NSPredicate *predicate = [NSPredicate predicateWithBlock:^BOOL(NSString *evaluatedObject, NSDictionary *bindings) {
            // Case-insensitive match, like the Swift example above
            return [evaluatedObject rangeOfString:searchText options:NSCaseInsensitiveSearch].location != NSNotFound;
        }];
        self.filteredData = [self.data filteredArrayUsingPredicate:predicate];
        
        NSLog(@"%@", self.filteredData);
        
    }
    else {
        self.filteredData = self.data;
    }
    
    [self.tableView reloadData];
 
}

@end
```

> **Note:** As of the iOS 27 SDK, `UITableViewCell`'s built-in
> [`textLabel`](https://developer.apple.com/documentation/uikit/uitableviewcell/textlabel)
> property (along with `detailTextLabel` and `imageView`) is deprecated. On
> iOS 14 and later, the replacement is a
> [list content configuration](https://developer.apple.com/documentation/uikit/uilistcontentconfiguration-swift.struct):
>
> ```swift
> var content = cell.defaultContentConfiguration()
> content.text = filteredData[indexPath.row]
> cell.contentConfiguration = content
> ```
>
> ```objc
> UIListContentConfiguration *content = [cell defaultContentConfiguration];
> content.text = self.filteredData[indexPath.row];
> cell.contentConfiguration = content;
> ```

Here's what this looks like when running.  Notice that the search
results are displayed in the same table, and there is no presentation of
a separate search interface.

<a href="https://imgur.com/xDqRQEJ"><img src="https://i.imgur.com/xDqRQEJ.gif" title="source: imgur.com" /></a>

### Example searching a collection view

Since the `UISearchBar` is quite simple, it can be combined with any
arbitrary view to build your own search interface.  Here's what it might
look like paired with a collection view.

<a href="https://imgur.com/PKY6m7O"><img src="https://i.imgur.com/PKY6m7O.gif" title="source: imgur.com" /></a>

The code for this is essentially the same as in the case with table views.

### Cancelling out of Search and hiding keyboard

Once user taps on search bar, the keyboard will appear, and you will notice
that it won't go away when you tap on X.
You can show Cancel button when user taps on search bar, and when user taps
on Cancel, hide the keyboard.

There is a nifty `searchBarTextDidBeginEditing` method for UISearchBarDelegate
that gets called when user starts editing search text. You can show Cancel
button in that method:
```swift
func searchBarTextDidBeginEditing(_ searchBar: UISearchBar) {
        self.searchBar.showsCancelButton = true
}
```
```objc
- (void)searchBarTextDidBeginEditing:(UISearchBar *)searchBar {
    self.searchBar.showsCancelButton = YES;
}
```

When user taps on cancel button, delegate's `searchBarCancelButtonClicked`
method gets called. At this point, you can hide the Cancel button,
clear existing text in search bar and hide the keyboard like this:

```swift
func searchBarCancelButtonClicked(_ searchBar: UISearchBar) {
        searchBar.showsCancelButton = false
        searchBar.text = ""
        searchBar.resignFirstResponder()
}
```
```objc
- (void)searchBarCancelButtonClicked:(UISearchBar *)searchBar {
    self.searchBar.showsCancelButton = NO;
    self.searchBar.text = @"";
    [self.searchBar resignFirstResponder];
}
```

## Using UISearchControllers (iOS 8+)
A newer way to manage the presentation of a search interface (only
available in iOS 8 and above) is via the `UISearchController`.  This
controller handles some of the logic and animation of presenting a
separate search interface for you while still allowing you to specify
how your search results are displayed.

### Example searching a table

There is currently no built-in object in the Interface Builder Object
Library for a `UISearchController`.  The easiest way to create one is to
do it programmatically.  This also creates a `UISearchBar` and sets the
search controller's
[`searchBar`](https://developer.apple.com/documentation/uikit/uisearchcontroller/searchbar)
property to it.  You can add this search bar to your view hierarchy
programmatically.

In order to update your search results you'll have to implement the
[`UISearchResultsUpdating`](https://developer.apple.com/documentation/uikit/uisearchresultsupdating)
protocol and set the search controller's [`searchResultsUpdater`](https://developer.apple.com/documentation/uikit/uisearchcontroller/searchresultsupdater) property.

You don't need to implement the
[`UISearchControllerDelegate`](https://developer.apple.com/documentation/uikit/uisearchcontrollerdelegate)
unless you need to hook into the events around the presentation of the
search interface.

Putting it all together the code looks like this.  Notice that we have
to read the search text from the search bar in
`updateSearchResults`. Another thing to note is
that we set this view controller's `definesPresentationContext` property
to true. Per Apple's documentation, this tells UIKit that when a
context-based presentation (such as the one performed by
`UISearchController`) walks up the view controller hierarchy, this view
controller is the one that should present the search interface — rather
than falling all the way through to the window's root view controller.
The practical effect is that the search interface stays within this
view controller's bounds (for example, remaining below the navigation
bar rather than covering it).

```swift
class ViewController: UIViewController, UITableViewDataSource, UISearchResultsUpdating {
    @IBOutlet weak var tableView: UITableView!

    let data = ["New York, NY", "Los Angeles, CA", "Chicago, IL", "Houston, TX",
        "Philadelphia, PA", "Phoenix, AZ", "San Diego, CA", "San Antonio, TX",
        "Dallas, TX", "Detroit, MI", "San Jose, CA", "Indianapolis, IN",
        "Jacksonville, FL", "San Francisco, CA", "Columbus, OH", "Austin, TX",
        "Memphis, TN", "Baltimore, MD", "Charlotte, NC", "Fort Worth, TX"]

    var filteredData: [String]!

    var searchController: UISearchController!

    override func viewDidLoad() {
        super.viewDidLoad()

        tableView.dataSource = self
        filteredData = data

        // Initializing with searchResultsController set to nil means that
        // searchController will use this view controller to display the search results
        searchController = UISearchController(searchResultsController: nil)
        searchController.searchResultsUpdater = self

        // If we are using this same view controller to present the results
        // dimming it out wouldn't make sense. Should probably only set
        // this to true if using another controller to display the search results.
        // `dimsBackgroundDuringPresentation` was deprecated in iOS 12 — use
        // `obscuresBackgroundDuringPresentation` instead.
        searchController.obscuresBackgroundDuringPresentation = false

        searchController.searchBar.sizeToFit()
        tableView.tableHeaderView = searchController.searchBar

        // Sets this view controller as presenting view controller for the search interface
        definesPresentationContext = true
    }

    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: "TableCell")!
        cell.textLabel?.text = filteredData[indexPath.row]
        return cell
    }

    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return filteredData.count
    }

    func updateSearchResults(for searchController: UISearchController) {
        if let searchText = searchController.searchBar.text {
            filteredData = searchText.isEmpty ? data : data.filter({(dataString: String) -> Bool in
                return dataString.range(of: searchText, options: .caseInsensitive) != nil
            })

            tableView.reloadData()
        }
    }
}
```
```objc
//SearchControllerTableViewViewController.h
@interface SearchControllerTableViewViewController : UIViewController<UITableViewDelegate, UITableViewDataSource, UISearchResultsUpdating>
@end

//SearchControllerTableViewViewController.m
@interface SearchControllerTableViewViewController ()

@property (strong, nonatomic) IBOutlet UITableView *tableView;
@property (strong, nonatomic) UISearchController *searchController;
@property (strong, nonatomic) NSArray *data;
@property (strong, nonatomic) NSArray *filteredData;

@end

@implementation SearchControllerTableViewViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    
    self.tableView.delegate = self;
    self.tableView.dataSource = self;
    
    self.data = @[@"New York, NY", @"Los Angeles, CA", @"Chicago, IL", @"Houston, TX",
                  @"Philadelphia, PA", @"Phoenix, AZ", @"San Diego, CA", @"San Antonio, TX",
                  @"Dallas, TX", @"Detroit, MI", @"San Jose, CA", @"Indianapolis, IN",
                  @"Jacksonville, FL", @"San Francisco, CA", @"Columbus, OH", @"Austin, TX",
                  @"Memphis, TN", @"Baltimore, MD", @"Charlotte, NC", @"Fort Worth, TX"];
    self.filteredData = self.data;
    
    // Initializing with searchResultsController set to nil means that
    // searchController will use this view controller to display the search results
    self.searchController = [[UISearchController alloc] initWithSearchResultsController:nil];
    self.searchController.searchResultsUpdater = self;
    
    // If we are using this same view controller to present the results
    // dimming it out wouldn't make sense. Should probably only set
    // this to YES if using another controller to display the search results.
    // `dimsBackgroundDuringPresentation` was deprecated in iOS 12 — use
    // `obscuresBackgroundDuringPresentation` instead.
    self.searchController.obscuresBackgroundDuringPresentation = NO;
    
    [self.searchController.searchBar sizeToFit];
    self.tableView.tableHeaderView = self.searchController.searchBar;
    
    // Sets this view controller as presenting view controller for the search interface
    self.definesPresentationContext = YES;
}

- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section {
    return self.filteredData.count;
}

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    UITableViewCell *cell = [self.tableView dequeueReusableCellWithIdentifier:@"TableCell"
                                                                 forIndexPath:indexPath];
    cell.textLabel.text = self.filteredData[indexPath.row];
    return cell;
}

- (void)updateSearchResultsForSearchController:(UISearchController *)searchController {
    
    NSString *searchText = searchController.searchBar.text;
    if (searchText) {
        
        if (searchText.length != 0) {
            NSPredicate *predicate = [NSPredicate predicateWithBlock:^BOOL(NSString *evaluatedObject, NSDictionary *bindings) {
                // Case-insensitive match, like the Swift example above
                return [evaluatedObject rangeOfString:searchText options:NSCaseInsensitiveSearch].location != NSNotFound;
            }];
            self.filteredData = [self.data filteredArrayUsingPredicate:predicate];
        }
        else {
            self.filteredData = self.data;
        }
        
        [self.tableView reloadData];
        
    }

}
@end
```

Here's what this looks like when running.  Notice that we are using the
same table view to display the search results instead of overlaying a
separate table view.  However, unlike when working with just the search
bar, we still have the built in animation when transitioning to the
search interface.

Also, you get the logic to show Cancel button and hide keyboard when
user taps on cancel button for free when you use this.

<a href="https://imgur.com/AgUYVoN"><img src="https://i.imgur.com/AgUYVoN.gif" title="source: imgur.com" /></a>

### Example searching a collection view

We can just as easily use the search controller to search a collection
view in place.   We still have the presentation of a search interface,
and we are not restricted to using a table view to display the search
results.

<a href="https://imgur.com/ZEyaPyz"><img src="https://i.imgur.com/ZEyaPyz.gif" title="source: imgur.com" /></a>

The code for this is almost the same as when searching the table
view above.  The only notable difference is that we had to introduce a
placeholder view in interface builder for the search bar since there are
still some quirks with placing a search controller's search bar inside a
collection view's supplementary view.

```swift
class ViewController: UIViewController, UICollectionViewDataSource, UISearchResultsUpdating {
    @IBOutlet weak var collectionView: UICollectionView!
    @IBOutlet weak var searchBarPlaceholder: UIView!
    ...
    override func viewDidLoad() {
        ...
        searchController.searchBar.sizeToFit()
        searchBarPlaceholder.addSubview(searchController.searchBar)
        collectionView.contentInsetAdjustmentBehavior = .never
        definesPresentationContext = true
    }

    ...
}
```

## Search Bar in Navigation View
A common requirement is to place the search bar inside the navigation
bar.

<a href="https://imgur.com/RDnRxNO"><img src="https://i.imgur.com/RDnRxNO.gif" title="source: imgur.com" /></a>

This can be configured programmatically in your view controller's
`viewDidLoad` as follows.

**When working directly with a search bar:**

```swift
        // create the search bar programmatically since you won't be
        // able to drag one onto the navigation bar
        searchBar = UISearchBar()
        searchBar.sizeToFit()

        // the UIViewController comes with a navigationItem property
        // this will automatically be initialized for you when the
        // view controller is added to a navigation controller's stack
        // you just need to set the titleView to be the search bar
        navigationItem.titleView = searchBar
```
```objc
    // create the search bar programmatically since you won't be
    // able to drag one onto the navigation bar
    self.searchBar = [[UISearchBar alloc] init];
    [self.searchBar sizeToFit];
    
    // the UIViewController comes with a navigationItem property
    // this will automatically be initialized for you when the
    // view controller is added to a navigation controller's stack
    // you just need to set the titleView to be the search bar
    self.navigationItem.titleView = self.searchBar;
```

**Using a search controller:**

```swift
        searchController.searchBar.sizeToFit()
        navigationItem.titleView = searchController.searchBar

        // By default the navigation bar hides when presenting the
        // search interface.  Obviously we don't want this to happen if
        // our search bar is inside the navigation bar.
        searchController.hidesNavigationBarDuringPresentation = false
```
```objc
    [self.searchController.searchBar sizeToFit];
    self.navigationItem.titleView = self.searchController.searchBar;
    
    // By default the navigation bar hides when presenting the
    // search interface.  Obviously we don't want this to happen if
    // our search bar is inside the navigation bar.
    self.searchController.hidesNavigationBarDuringPresentation = NO;
```

> **Note:** On iOS 11 and later, prefer assigning the search controller
> to the navigation item's
> [`searchController`](https://developer.apple.com/documentation/uikit/uinavigationitem/searchcontroller)
> property instead of placing its search bar in `titleView` — the
> navigation controller then integrates the search bar into the
> navigation bar for you, and the navigation item's
> [`hidesSearchBarWhenScrolling`](https://developer.apple.com/documentation/uikit/uinavigationitem/hidessearchbarwhenscrolling)
> property controls whether the search bar collapses into the bar as the
> user scrolls:
>
> ```swift
> navigationItem.searchController = searchController
> ```
>
> ```objc
> self.navigationItem.searchController = self.searchController;
> ```
<!--
Search Bar Scopes
-->
