## 1. Overview

This page covers a range of topics to serve as a primer for building data-driven iOS applications with **Parse**. Some of the topics covered here are:

- Parse registration
- User Registration/Authentication
- Parse Querying
- Parse Relationships
- File Upload to Parse

### 1.1 What is Parse?

[Parse](https://parseplatform.org/) is an open-source backend platform (Parse Server) that allows app developers to add a database, RESTful API, user management, file storage, and push notifications to their apps without building a backend from scratch. Parse began as a hosted commercial service at parse.com, but that service shut down on January 28, 2017; today Parse lives on as the community-maintained [Parse Platform](https://parseplatform.org/), which you host yourself or run through a provider such as [Back4App](https://www.back4app.com/). See the [Parse Platform documentation](https://docs.parseplatform.org/) for the full feature set.

## 2. Instagram App

In covering Parse SDK functionality, we will be using the example of building an Instagram-like application from the ground up (i.e. with your own backend). The following sections use these use cases to build a basic version of the application:

* User account creation, user login and session persistence
* User can take a photo, add a caption, and post it to "Instagram"
* User can view the last 20 posts submitted to "Instagram"

The final application should look something like the following:

<img src="https://i.imgur.com/EjhojU6.gif" alt="Instagram app demo"/>

### 2.1 Architecture Overview:

Below is a quick overview of the app architecture:

<img src="https://i.imgur.com/Xo47jSc.gif" alt="Parse" width="750" />

1. To fetch the data from the cloud (Parse server) you will be using `PFQuery` ([More details](https://guides.codepath.org/ios/Building-Data-driven-Apps-with-Parse#fetching-data-from-parse-via-pfquery))
1. To add data to the cloud you will be using `PFObject` and its methods. ([More details](https://guides.codepath.org/ios/Building-Data-driven-Apps-with-Parse#8-parse-data-objects-pfobject--parse-files-pffileobject))

### 2.2 Data Schema Design

An important aspect of any data-driven application is to be able to design the data schema. This helps in data organization so that related data is stored into a single table or class (in `Parse` terminology) and non-related data is stored into different tables or classes.

For this app, we will be using just 1 additional data class (represented by `PFObject`) apart from the `_User` class that the Parse SDK creates when the first user is registered. `_User` is specifically reserved for `PFUser` and we cannot change the class name for `PFUser`. However, we do get to name other classes that store the data. This class will be called `Post` and will have the following fields:

```
1. objectId: unique id for the user post (default field)
2. author: image author
3. image: image that user posts
4. caption: image caption by author
5. commentsCount: number of comments that has been posted to an image
6. likesCount: number of likes for the post
7. createdAt: date when post is created (default field)
8. updatedAt: date when post is last updated (default field)
9. ACL: object permissions (default field) (out of the scope for this tutorial)
```
*default field - created automatically by parse SDK, no need to explicitly specify in `PFObject` for the class

Here is what the data model looks like: (`field_name`: `field_type`)

<img src="https://i.imgur.com/ekvdstz.gif" alt="Data Model"/>



`Post` and `_User` data classes should be enough to store data based on use cases mentioned above.

## 3. Getting started with Parse

This tutorial assumes you already have a Parse Server running — none of the snippets below will work without one. There are two common ways to get a server:

* Deploy a managed instance in a few minutes using the [Parse Server with Back4App Quick Start](https://guides.codepath.org/ios/Parse-Server-with-Back4App-Quick-Start).
* [Host and configure your own Parse Server](https://guides.codepath.org/ios/Configuring-a-Parse-Server) if you want full control over the deployment.

Once the server is up, connect your app by following the [Add Parse client to an Xcode project](https://guides.codepath.org/ios/Configuring-a-Parse-Server#4-add-parse-client-to-an-xcode-project) section of that guide.

All snippets on this page use the classic [Parse Apple SDK](https://github.com/parse-community/Parse-SDK-iOS-OSX) (`PFUser`, `PFObject`, `PFQuery`), which remains actively maintained. The recommended way to install it is Swift Package Manager: in Xcode choose File > Add Package Dependencies..., enter the repository URL above, and select the submodules you need (at minimum `ParseObjC`, imported in code as `ParseCore`). The Parse community also publishes [ParseSwift](https://github.com/parse-community/Parse-Swift), a separate protocol-oriented, pure-Swift SDK — note that it is not a port of the Apple SDK and is not backwards compatible with the `PF*` classes used here.

### 3.1 Parse User (`PFUser`)

Parse provides a specialized user class called `PFUser` that automatically handles much of the functionality required for user account management. With this class, you'll be able to add user account functionality in your app.

##### 3.1.1 Properties

`PFUser` has several properties but following are the most important ones:

* **username**: The username for the user (required).
* **password**: The password for the user (required on signup).
* **email**: The email address for the user (optional).

## 4. User Registration

One of the basic use cases for user management is to have them sign up. Once you have set up a view (in storyboard) and created a corresponding view controller, the following code snippet shows how to sign up a user:

```swift
func registerUser() {
    // initialize a user object
    let newUser = PFUser()
    
    // set user properties
    newUser.username = usernameField.text
    newUser.email = emailField.text
    newUser.password = passwordField.text
    
    // call sign up function on the object
    newUser.signUpInBackground { (success: Bool, error: Error?) in
        if let error = error {
            print(error.localizedDescription)
        } else {
            print("User Registered successfully")
            // manually segue to logged in view
        }
    }
}
```
```objc
- (void)registerUser {
    // initialize a user object
    PFUser *newUser = [PFUser user];
    
    // set user properties
    newUser.username = self.usernameField.text;
    newUser.email = self.emailField.text;
    newUser.password = self.passwordField.text;
    
    // call sign up function on the object
    [newUser signUpInBackgroundWithBlock:^(BOOL succeeded, NSError * error) {
        if (error != nil) {
            NSLog(@"Error: %@", error.localizedDescription);
        } else {
            NSLog(@"User registered successfully");
            
            // manually segue to logged in view
        }
    }];
}
```

###### Notes:
1. `signUpInBackgroundWithBlock` signs up the user *asynchronously*. This will also enforce that the username isn't already taken. (Warning: Make sure that password and username are set before calling this method.)

   Parameters:
   `block` - The block to execute. 

[Parse User Sign-Up documentation](https://docs.parseplatform.org/ios/guide/#signing-up).

## 5. User Login

Once the user has signed up, the next step is to have them log in to your app. The code snippet below shows how to log in a user (note that the username you enter is case sensitive).

```swift
func loginUser() {

   let username = usernameField.text ?? ""
   let password = passwordField.text ?? ""

   PFUser.logInWithUsername(inBackground: username, password: password) { (user: PFUser?, error: Error?) in
        if let error = error {
          print("User log in failed: \(error.localizedDescription)")
        } else {
          print("User logged in successfully")
          // display view controller that needs to be shown after successful login
        }
     }   
}
```
```objc
- (void)loginUser {
    NSString *username = self.usernameField.text;
    NSString *password = self.passwordField.text;
    
    [PFUser logInWithUsernameInBackground:username password:password block:^(PFUser * user, NSError *  error) {
        if (error != nil) {
            NSLog(@"User log in failed: %@", error.localizedDescription);
        } else {
            NSLog(@"User logged in successfully");
            
            // display view controller that needs to be shown after successful login
        }
    }];
}
```

###### Notes:
1. `??` used in above code snippet is a <a href="https://guides.codepath.org/ios/Understanding-Swift#understanding-the-question-mark" target="_blank">*nil coalescing operator*</a>
2. `logInWithUsernameInBackground` - Makes an *asynchronous* request to log in a user with specified credentials.
Returns an instance of the successfully logged in `PFUser`. This also caches the user locally so that calls to `PFUser.current()` (in Objective-C, `[PFUser currentUser]`) will use the latest logged in user.

 - Parameters:
    - username: The username of the user.
    - password: The password of the user.
    - block: The block to execute. 

[Parse User Login documentation](https://docs.parseplatform.org/ios/guide/#logging-in).

## 6. Persisting user session

Once a user successfully logs into your application, Parse caches the logged in user object for convenient access throughout your application. `PFUser.current()` can be used to get the current user. You can use this functionality in your `SceneDelegate` to check if there is a current user in Parse cache or not. If there is a cached user already present then you can directly load the Home view controller (without asking the user to login again).

The check goes in the scene delegate's [`scene(_:willConnectTo:options:)`](https://developer.apple.com/documentation/uikit/uiscenedelegate/scene(_:willconnectto:options:)) method. With a storyboard-based app, the system automatically configures the window scene and its root view controller before this method runs (see [TN3187: Migrating to the UIKit scene-based life cycle](https://developer.apple.com/documentation/technotes/tn3187-migrating-to-the-uikit-scene-based-life-cycle)), so overriding `window?.rootViewController` here replaces the storyboard's initial view controller when a cached user exists:

```swift
    func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {

        // Parse itself is initialized in the app delegate's application(_:didFinishLaunchingWithOptions:)
        // (See the 'Add Parse client to an Xcode project' section of the Configuring a Parse Server guide, if you have not already set it up)

        // check if user is logged in.
        if PFUser.current() != nil {
            let storyboard = UIStoryboard(name: "Main", bundle: nil)
            // view controller currently being set in Storyboard as default will be overridden
            window?.rootViewController = storyboard.instantiateViewController(withIdentifier: "AuthenticatedViewController")
        }
    }
```
```objc
- (void)scene:(UIScene *)scene willConnectToSession:(UISceneSession *)session options:(UISceneConnectionOptions *)connectionOptions {
    
    // Parse itself is initialized in the app delegate's application:didFinishLaunchingWithOptions:
    // (See the 'Add Parse client to an Xcode project' section of the Configuring a Parse Server guide, if you have not already set it up)
    
    if (PFUser.currentUser) {        
        UIStoryboard *storyboard = [UIStoryboard storyboardWithName:@"Main" bundle:nil];
        
        self.window.rootViewController = [storyboard instantiateViewControllerWithIdentifier:@"AuthenticatedViewController"];
    }
}
```

> **Note:** Older versions of this guide placed this check in the app delegate's `application(_:didFinishLaunchingWithOptions:)` and set `window?.rootViewController` there. That only works with the legacy app-delegate life cycle: in a scene-based app the app delegate has no window (in Objective-C you get `-[AppDelegate window]: unrecognized selector sent to instance`), and the scene-based life cycle is now required — per the [iOS & iPadOS 27 release notes](https://developer.apple.com/documentation/ios-ipados-release-notes/ios-ipados-27-release-notes), apps built with the latest SDK must adopt it or they fail to launch.


## 7. User Logout

You can clear the current user by calling the following class function on `PFUser`:

```swift
PFUser.logOutInBackground { (error: Error?) in
// PFUser.current() will now be nil     
}
```
```objc
[PFUser logOutInBackgroundWithBlock:^(NSError * _Nullable error) {
    // [PFUser currentUser] will now be nil
}];
```
The above code should be added to the action associated with the logout button (or any other event that needs to log out the current user).

## 8. Parse Data Objects (`PFObject`) & Parse Files (`PFFileObject`)

### 8.1 `PFObject`
Storing data on Parse is built around the `PFObject`. Each `PFObject` contains key-value pairs of JSON-compatible data. This data is schemaless, which means that you don't need to specify ahead of time what keys exist on each `PFObject`. You simply set whatever key-value pairs you want, and Parse backend will store it.

#### 8.1.1 Creating Parse Objects

Each `PFObject` has a class name that you can use to distinguish different sorts of data. In our application, the class storing uploaded posts is named `Post` — the Objective-C snippet below creates one, while the Swift snippet uses an `Armor` class borrowed from the Parse documentation:

```swift
import ParseCore

var shield = PFObject(className: "Armor")
shield["displayName"] = "Wooden Shield"
shield["fireProof"] = false
shield["rupees"] = 50
```
```objc
PFObject *post = [[PFObject alloc] initWithClassName:@"Post"];
post[@"postID"] = @"PostID";
post[@"userID"] = @"userID";
PFFileObject *imageFile = [PFFileObject fileObjectWithName:@"photo.png" data:UIImagePNGRepresentation(editedImage)]; //editedImage is UIImage *
post[@"image"] = imageFile;
```

#### 8.1.2. Subclassing PFObject

You can also declare models that subclass PFObject to make it more convenient to set and get properties. In order to subclass PFObject, create a new CocoaTouch class with a subclass of PFObject in the wizard, and manually declare that the class implements the PFSubclassing protocol. More details in the official documentation on subclassing [here](https://docs.parseplatform.org/ios/guide/#subclasses). See the snippet below for an example:

```swift
// needs to be imported 
import ParseCore

// subclassing PFObject will automatically register with Parse SDK now
// See https://github.com/parse-community/Parse-SDK-iOS-OSX/pull/967
class Armor: PFObject, PFSubclassing {
    // properties/fields must be declared here
    // @NSManaged to tell compiler these are dynamic properties
    // See https://stackoverflow.com/questions/31357564/what-does-nsmanaged-do
    @NSManaged var displayName: String?
    // Objective C has no concept of optionals 
    @NSManaged var fireProof: Bool
    @NSManaged var rupees: Int

    // returns the Parse name that should be used
    class func parseClassName() -> String {
        return "Armor"
    }
}
```
```objc
//Post.h
@import ParseCore;
@interface Post : PFObject<PFSubclassing>

    @property (nonatomic, strong) NSString *postID;
    @property (nonatomic, strong) NSString *userID;
    @property (nonatomic, strong) NSString *caption;
    
    @property (nonatomic, strong) PFFileObject *image;
    
@end

//Post.m
#import "Post.h"
@implementation Post
    
    @dynamic postID;
    @dynamic userID;
    @dynamic caption;
    @dynamic image;

    + (nonnull NSString *)parseClassName {
        return @"Post";
    }
    
@end
```

Instantiating an Armor class then looks like:

```swift
let shield = Armor()
shield.displayName = "Wooden Shield"
shield.fireProof = false
shield.rupees = 50
```
```objc
    Post *post = [Post new];
    post.postID = @"PostID";
    post.userID = @"userID";
```
#### Saving

We can save simply by calling `saveInBackground()`:
```swift
shield.saveInBackground()
```
```objc
[post saveInBackground];
```
We can also pass a completion block handler to check the success/failure of the save operation:
```swift
shield.saveInBackground(block: { (success, error) in
   if (success) {
    // The object has been saved.
  } else {
    // There was a problem, check error.description
  }
})
```
```objc
[post saveInBackgroundWithBlock:^(BOOL succeeded, NSError *error) {
    if (succeeded) {
        // The object has been saved.
    }
    else {
        NSLog(@"%@", error.localizedDescription);
    }
}];
```
### Live Queries

Live queries allow your client to be informed about events when the results of a given Parse query change.  There are currently 5 types of events supported: creation, update, delete, enter (an existing object now fulfills the conditions of the Parse query), leave (when an existing object no longer fulfills the condition).  See [this documentation](https://github.com/parse-community/parse-server/wiki/Parse-LiveQuery-Protocol-Specification) for more context of the Parse LiveQuery spec.

LiveQuery now ships as a module of the main [Parse Apple SDK](https://github.com/parse-community/Parse-SDK-iOS-OSX) — the standalone [ParseLiveQuery-iOS-OSX](https://github.com/parse-community/ParseLiveQuery-iOS-OSX) repository is archived and no longer receives updates. When adding the SDK via Swift Package Manager, select the `ParseLiveQuery` product in addition to `ParseObjC`.

Next, we need to instantiate a websocket client using the `ParseLiveQuery.Client`.  We also need to create a subscription to events that may be triggered by the backend.   Both the client and subscription should be declared outside lifecycle methods so they are not [auto released](https://github.com/parse-community/ParseLiveQuery-iOS-OSX/issues/105#issuecomment-304708482).  Otherwise, no subscription events will be triggered.

```swift
// make sure to import module at the top
import ParseLiveQuery

class ViewController: UIViewController {

   // make sure to declare both client and subscriptions variables outside lifecycle methods
   // otherwise, websocket delegate methods won't fire
    var client : ParseLiveQuery.Client!
    var subscription : Subscription<Armor>!
 
    override func viewDidLoad() {
      var armorQuery: PFQuery<Armor> {
        return (Armor.query()!
                     .whereKeyExists("displayName")
                     .order(byAscending: "createdAt")) as! PFQuery<Armor>
      }
      client = ParseLiveQuery.Client()
      subscription = client.subscribe(armorQuery)
                    // handle creation events, we can also listen for update, leave, enter events
                           .handle(Event.created) { _, armor in
                              print("\(armor.displayName)")
                           }
   }
}
```

Note that the `Armor` class must be designated by the Parse back-end to support live queries.  See [this section](https://guides.codepath.org/ios/Configuring-a-Parse-Server#5-optional-adding-support-for-live-queries) on how to do so.

#### Handling Results from the Subscription
When you are pushed results in your subscription handler, the callback function will not be running on the main thread.  If you want to do any UI operations (including something like reloading the table view), you must instruct the runtime to run the contents of your callback on the main thread.
The inside of the callback might look like this:

```swift
// ...
subscription = client.subscribe(armorQuery)
                         .handle(Event.created) { _, armor in
                             DispatchQueue.main.async {
                                 self.tableView.reloadData()
                             }
                         }
```


### `PFFileObject`
`PFFileObject` lets you store application files in the cloud that would otherwise be too large or cumbersome to fit into a regular `PFObject`. The most common use case is storing images but you can also use it for documents, videos, music, and any other binary data. Parse Server limits upload size with its `maxUploadSize` option, which defaults to 20 MB.

[Parse Documentation on handling Images using `PFFileObject`](https://docs.parseplatform.org/ios/guide/#images)

### (Use Case) Post photos to Instagram (Parse)

In this example, we will create and save an object to Parse for an image that the user wants to upload along with some other details. Let's create a `model` class for `Post` object. If you haven't already, first make sure to review the section above on [subclassing PFObject](https://guides.codepath.org/ios/Building-Data-driven-Apps-with-Parse#812-subclassing-pfobject).

```swift
    class Post: PFObject, PFSubclassing {
        @NSManaged var media : PFFileObject?
        @NSManaged var author: PFUser?
        @NSManaged var caption: String?
        @NSManaged var likesCount: Int
        @NSManaged var commentsCount: Int
 
        /* Needed to implement PFSubclassing interface */
        class func parseClassName() -> String {
          return "Post"
        }

        /**
         * Other methods
         */

        /**
        Method to add a user post to Parse (uploading image file)
     
        - parameter image: Image that the user wants upload to parse
        - parameter caption: Caption text input by the user
        - parameter completion: Block to be executed after save operation is complete
         */
        class func postUserImage(image: UIImage?, withCaption caption: String?, withCompletion completion: PFBooleanResultBlock?) {
            // use subclass approach
            let post = Post()

            // Add relevant fields to the object
            post.media = getPFFileFromImage(image: image) // PFFileObject column type
            post.author = PFUser.current() // Pointer column type that points to PFUser
            post.caption = caption
            post.likesCount = 0
            post.commentsCount = 0

            // Save object (following function will save the object in Parse asynchronously)
            post.saveInBackground(block: completion)
        }

        /**
        Method to convert UIImage to PFFileObject
     
        - parameter image: Image that the user wants to upload to parse

        - returns: PFFileObject for the data in the image
         */
        class func getPFFileFromImage(image: UIImage?) -> PFFileObject? {
            // check if image is not nil
            if let image = image {
                // get image data and check if that is not nil
                if let imageData = image.pngData() {
                      return PFFileObject(name: "image.png", data: imageData)
                }
            }
            return nil
        }
    }
```
```objc
//  Post.h
#import <Foundation/Foundation.h>
@import ParseCore;
@interface Post : PFObject<PFSubclassing>

@property (nonatomic, strong) NSString *postID;
@property (nonatomic, strong) NSString *userID;
@property (nonatomic, strong) PFUser *author;

@property (nonatomic, strong) NSString *caption;
@property (nonatomic, strong) PFFileObject *image;
@property (nonatomic, strong) NSNumber *likeCount;
@property (nonatomic, strong) NSNumber *commentCount;

+ (void) postUserImage: ( UIImage * _Nullable )image withCaption: ( NSString * _Nullable )caption withCompletion: (PFBooleanResultBlock  _Nullable)completion;

@end

//  Post.m
#import "Post.h"
@implementation Post
    
@dynamic postID;
@dynamic userID;
@dynamic author;
@dynamic caption;
@dynamic image;
@dynamic likeCount;
@dynamic commentCount;

+ (nonnull NSString *)parseClassName {
    return @"Post";
}

+ (void) postUserImage: ( UIImage * _Nullable )image withCaption: ( NSString * _Nullable )caption withCompletion: (PFBooleanResultBlock  _Nullable)completion {
    
    Post *newPost = [Post new];
    newPost.image = [self getPFFileFromImage:image];
    newPost.author = [PFUser currentUser];
    newPost.caption = caption;
    newPost.likeCount = @(0);
    newPost.commentCount = @(0);
    
    [newPost saveInBackgroundWithBlock: completion];
}

+ (PFFileObject *)getPFFileFromImage: (UIImage * _Nullable)image {
 
    // check if image is not nil
    if (!image) {
        return nil;
    }
    
    NSData *imageData = UIImagePNGRepresentation(image);
    // get image data and check if that is not nil
    if (!imageData) {
        return nil;
    }
    
    return [PFFileObject fileObjectWithName:@"image.png" data:imageData];
}

@end
```
###### Notes:
1. To upload the user image to Parse, get the user input from the view controller and then call the `postUserImage` method from the view controller by passing all the required arguments into it (Please see method's comments for more details on arguments).
2. Please refer to <a href="https://github.com/codepath/ios_guides/wiki/Camera-Quickstart" target="_blank">Camera Quickstart</a> to find more details on how to get images using your device's Camera or Photo Library.

## Fetching data from Parse (via `PFQuery`)

`PFQuery` is used to retrieve data that is stored in Parse. Adding conditions to `PFQuery` can be done by using methods provided by `PFQuery` or by specifying an `NSPredicate`. 

### Using `PFQuery Methods`
There are several other methods that `PFQuery` provides to support SQL-like querying of objects. For example, you can get 20 instagram posts that have more than 100 likes on the post with following code:

```swift
// construct query
let query = Post.query()!
query.whereKey("likesCount", greaterThan: 100)
query.limit = 20

// fetch data asynchronously
query.findObjectsInBackground { (posts: [PFObject]?, error: Error?) in
    if let posts = posts as? [Post] {
        // do something with the array of object returned by the call
    } else {
        print(error?.localizedDescription ?? "unknown error")
    }
}

```
```objc
// construct query
PFQuery *query = [PFQuery queryWithClassName:@"Post"];
[query whereKey:@"likesCount" greaterThan:@100];
query.limit = 20;

// fetch data asynchronously
[query findObjectsInBackgroundWithBlock:^(NSArray *posts, NSError *error) {
    if (posts != nil) {
        // do something with the array of object returned by the call
    } else {
        NSLog(@"%@", error.localizedDescription);
    }
}];

```

More examples and a list of other methods supported by `PFQuery` for specifying constraints can be found [here](https://docs.parseplatform.org/ios/guide/#query-constraints).

### Using `NSPredicate`

An `NSPredicate` can be passed to `PFQuery` constructor to specify query constraints. Below example shows how to construct a query to fetch all instagram posts with more than 100 likes on them.

```swift
// construct query
let predicate = NSPredicate(format: "likesCount > 100")
let query = Post.query(with: predicate)!

// fetch data asynchronously
query.findObjectsInBackground { (posts: [PFObject]?, error: Error?) in
    if let posts = posts as? [Post] {
        // do something with the array of object returned by the call
        for post in posts {
            // access the typed properties declared on the subclass
            let likeCount = post.likesCount     
        }
    } else {
        print(error?.localizedDescription ?? "unknown error")
    }
}

```
```objc
// construct query
NSPredicate *predicate = [NSPredicate predicateWithFormat:@"likesCount > 100"];
PFQuery *query = [PFQuery queryWithClassName:@"Post" predicate:predicate];

// fetch data asynchronously
[query findObjectsInBackgroundWithBlock:^(NSArray *posts, NSError *error) {
    if (posts != nil) {
        // do something with the array of object returned by the call
    } else {
        NSLog(@"%@", error.localizedDescription);
    }
}];

```

A complete list of features supported by Parse for `NSPredicate` can be found [here](https://docs.parseplatform.org/ios/guide/#specifying-constraints-with-nspredicate).

#### `Pointer` type fields and fetching their value (getting value of the object)

If one of the keys in your `PFObject` refers to another `PFObject` (note that `PFUser` is a sub-class of `PFObject`) then that field is of `Pointer` type. For example, in `Post` object which represents an Instagram post, one field that you would want to store is the author of the post. You can do this by assigning the current user to the `author` key when saving the post.

```swift
let post = Post()

// get the current user and assign it to "author" field. "author" field is now of Pointer type
post.author = PFUser.current() 
```
```objc
Post *newPost = [Post new];

// get the current user and assign it to "author" field. "author" field is now of Pointer type
newPost.author = [PFUser currentUser];
```

By default, when you fetch a `Post` object it won't have the author information. In order to get the information for the "author" you will have to use `PFQuery` method `includeKey`.

```swift
query.includeKey("author")
```
```objc
[postQuery includeKey:@"author"];
```

Please see below example for more context.

### (Use Case) View the last 20 posts submitted to "Instagram"

Based on above discussion, we can easily construct a `PFQuery` to fetch most recent posts from Parse as follows:

```swift
// construct PFQuery
let query = Post.query()!
query.order(byDescending: "createdAt")
query.includeKey("author")
query.limit = 20

// fetch data asynchronously
query.findObjectsInBackground { (posts: [PFObject]?, error: Error?) in
    if let posts = posts as? [Post] {
        // do something with the data fetched
    } else {
        // handle error
    }
}
```
```objc
// construct PFQuery
PFQuery *postQuery = [Post query];
[postQuery orderByDescending:@"createdAt"];
[postQuery includeKey:@"author"];
postQuery.limit = 20;

// fetch data asynchronously
[postQuery findObjectsInBackgroundWithBlock:^(NSArray<Post *> * _Nullable posts, NSError * _Nullable error) {
    if (posts) {
        // do something with the data fetched
    }
    else {
        // handle error
    }
}];
```

## `Parse/UI`

`Parse/UI` (ParseUI) was a collection of handy user interface components for the Parse iOS SDK, which streamlined logging in/signing up `PFUser`s and displaying lists of `PFObject`s.

> **Note:** ParseUI was removed from the Parse Apple SDK in release 4.0.0 (April 2024), and the standalone [ParseUI-iOS](https://github.com/parse-community/ParseUI-iOS) repository is archived. On current SDK versions, load a `PFFileObject`'s image data directly instead:

```swift
if let imageFile = post["image"] as? PFFileObject {
    imageFile.getDataInBackground { (data: Data?, error: Error?) in
        if let data = data {
            imageView.image = UIImage(data: data)
        }
    }
}
```

The `PFImageView` instructions below only apply if your project is pinned to Parse Apple SDK 3.x or earlier. Releases from 2.0.0 onward ship through Swift Package Manager, and the last release published to CocoaPods (where ParseUI was the `pod 'Parse/UI'` subspec) is 1.19.4. On SDK 2.x and 3.x, add the `ParseUI` package product alongside `ParseObjC`, and import the `ParseUI` module next to `ParseCore` as shown below. On 1.19.4 and earlier, replace both imports with the single `Parse` module (`import Parse` in Swift, `@import Parse;` in Objective-C).

### Displaying images via `PFImageView` (SDK 3.x and earlier)

Many apps need to display images stored in the Parse Cloud as `PFFileObject`s. However, to load remote images with the built-in `UIImageView` involves writing many lines of boilerplate code. `PFImageView` simplifies this task by abstracting away these parts.

The following code snippet shows how to use a `PFImageView` to display images stored as `PFFileObject`

```swift
import UIKit
import ParseCore
import ParseUI

class InstagramPostTableViewCell: UITableViewCell {

    @IBOutlet weak var photoView: PFImageView!

    var instagramPost: PFObject! {
        didSet {
            self.photoView.file = instagramPost["image"] as? PFFileObject
            self.photoView.loadInBackground()
        }
    }
}
```
```objc
//  InstagramPostTableViewCell.h
#import <UIKit/UIKit.h>
#import "Post.h"
@import ParseCore;
@import ParseUI;

@interface InstagramPostTableViewCell : UITableViewCell
@property (strong, nonatomic) IBOutlet PFImageView *photoImageView;
@property (strong, nonatomic) Post *post;

@end

//  InstagramPostTableViewCell.m
#import "InstagramPostTableViewCell.h"
@implementation InstagramPostTableViewCell

- (void)setPost:(Post *)post {
    _post = post;
    self.photoImageView.file = post[@"image"];
    [self.photoImageView loadInBackground];
}

@end
```

##### Notes
1. Make sure that you have set the `UIImageView` class to `PFImageView` in Interface Builder
<img src="https://i.imgur.com/ZV0BMn6.gif" alt="Parse Quickstart" width="750"/>

## Push Notifications

Push notifications let your application notify a user of new messages or events even when the user is not actively using your application.

#### How does push notification work?
Apple's [UserNotifications documentation](https://developer.apple.com/documentation/usernotifications) provides a good introduction on how push notification works.

#### Enabling push notification 
**Note**: This section is only applicable if you have deployed your own Parse server.

Please refer to [this section](https://guides.codepath.org/ios/Configuring-a-Parse-Server#7-optional-enabling-push-notifications) in `Configuring a Parse Server` guide for detailed steps on enabling push notifications on your server.

## Debugging

If you need to troubleshoot network calls to the Parse server, you can monitor the requests and responses. The Parse SDK's `PFConstants.h` header already declares the `PFNetworkWillSendURLRequestNotification` and `PFNetworkDidReceiveURLResponseNotification` notification names and the `userInfo` keys used below, so Objective-C code can use them directly. In Swift, first wrap the two notification names in `Notification.Name` values:

```swift
extension Notification.Name {
    static let ParseWillSendURLRequestNotification = Notification.Name(rawValue: "PFNetworkWillSendURLRequestNotification")
    static let ParseDidReceiveURLResponseNotification = Notification.Name(rawValue: "PFNetworkDidReceiveURLResponseNotification")
}
```

Enable Parse debugging logs and add notification observers in your application delegate:

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {

  // set init log level
  Parse.setLogLevel(PFLogLevel.debug)

  NotificationCenter.default.addObserver(self, selector: #selector(receiveWillSendURLRequestNotification), name: Notification.Name.ParseWillSendURLRequestNotification, object: nil)
  NotificationCenter.default.addObserver(self, selector: #selector(receiveDidReceiveURLResponseNotification), name: Notification.Name.ParseDidReceiveURLResponseNotification, object: nil)
```
```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    
    // set init log level
    [Parse setLogLevel:PFLogLevelDebug];
    
    [NSNotificationCenter.defaultCenter addObserver:self selector:@selector(receiveWillSendURLRequestNotification:) name:PFNetworkWillSendURLRequestNotification object:nil];
    [NSNotificationCenter.defaultCenter addObserver:self selector:@selector(receiveDidReceiveURLResponseNotification:) name:PFNetworkDidReceiveURLResponseNotification object:nil];
```
Add these functions to listen to notifications:

```swift
@objc func receiveWillSendURLRequestNotification(notification: Notification) {
   let request = notification.userInfo?[PFNetworkNotificationURLRequestUserInfoKey];

   if let urlRequest = request as? URLRequest {
      print("URL: \(urlRequest.url?.absoluteString ?? "")")
   }
}

@objc func receiveDidReceiveURLResponseNotification(notification: Notification) {
   let response = notification.userInfo?[PFNetworkNotificationURLResponseUserInfoKey];
   let responseBody = notification.userInfo?[PFNetworkNotificationURLResponseBodyUserInfoKey]

   if let response = response as? HTTPURLResponse {
       print ("Status Code: \(response.statusCode)")
   } else {
       return
   }

  if let responseBody = responseBody as? String {
     print ("Response Body: \(responseBody)")
  }
}
```
```objc
- (void)receiveWillSendURLRequestNotification:(NSNotification *) notification {
    
    id request = notification.userInfo[PFNetworkNotificationURLRequestUserInfoKey];
    
    if ([request isKindOfClass:[NSURLRequest class]]) {
        NSURLRequest *urlRequest = (NSURLRequest *)request;
        NSLog(@"URL: %@", urlRequest.URL.absoluteString);
    }
}

- (void)receiveDidReceiveURLResponseNotification:(NSNotification *) notification {
    
    id response = notification.userInfo[PFNetworkNotificationURLResponseUserInfoKey];
    id responseBody = notification.userInfo[PFNetworkNotificationURLResponseBodyUserInfoKey];
    
    if ( [response isKindOfClass:[NSHTTPURLResponse class]] ) {
        NSHTTPURLResponse *httpResponse = (NSHTTPURLResponse *)response;
        NSLog(@"Status Code: %ld", (long)httpResponse.statusCode);
        
        if ( [responseBody isKindOfClass:[NSString class]] ) {
            NSLog(@"Response Body: %@", (NSString *)responseBody);
        }
    }
}
```
## FAQ

1)  Is there a way to put some key into an app (binary which is delivered from AppStore) and be completely secure?

Please refer to this comprehensive <a href="https://stackoverflow.com/a/14865695" target="_blank">explanation on Stack Overflow</a>


## Reference

* [Parse Documentation](https://docs.parseplatform.org/ios/guide/#getting-started)
* [Parse Apple SDK repository](https://github.com/parse-community/Parse-SDK-iOS-OSX)
