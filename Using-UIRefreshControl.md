![Refresh|250](https://i.imgur.com/wRED0TT.gif)

Pull to refresh has been a standard UI convention in iOS since early days of Twitter. It's easy to include the default pull to refresh control into any scroll view, including UIScrollView, UITableView, or UICollectionView.

### Step 1: Create the UIRefreshControl

It's useful to create the UIRefreshControl as an instance variable at the top of the class because you need to access it to stop the loading behavior.

```swift
var refreshControl: UIRefreshControl!
    
...

```

### Step 2: Implement onRefresh Method
We will call this method every time the refresh control is triggered. 

```swift
func onRefresh() {
   
}
```

### Step 3: Attach the UIRefreshControl to the Scroll View

In the `viewDidLoad()` method, create the refresh control and assign it to the scroll view's `refreshControl` property. This property is available on `UIScrollView` and its subclasses (`UITableView`, `UICollectionView`) since iOS 10.

```swift
refreshControl = UIRefreshControl()
refreshControl.addTarget(self, action: #selector(onRefresh), for: .valueChanged)
tableView.refreshControl = refreshControl
```

If you're working with a plain `UIScrollView` (rather than a table or collection view), assign it the same way: `scrollView.refreshControl = refreshControl`.

### Step 4: Use Delay to Simulate Network Loading

For prototyping, you can simulate network loading by canceling refreshing after a couple of seconds.

```swift
// Implement the delay method
func run(after wait: TimeInterval, closure: @escaping () -> Void) {
    let queue = DispatchQueue.main
    queue.asyncAfter(deadline: DispatchTime.now() + wait, execute: closure)
}
```

Make sure to call the `run` method in your onRefresh method:

```swift
// Call the run(after:) method in your onRefresh() method
func onRefresh() {
    run(after: 2) {
       self.refreshControl.endRefreshing()
    }
}
```

For a detailed explanation on how to tie pull to refresh to data from UITableViews, see [[this guide|Table-View-Guide#adding-pull-to-refresh]].
