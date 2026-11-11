## Overview

MapKit lets you use native maps in your app and overlay custom Annotations, a.k.a. Pins, including the user's location. 

This page covers some of the most common tasks requiring MapKit; by the end of it you should be equipped for the majority of MapKit use cases. 

![Custom MapKit annotations gif](https://i.imgur.com/WIwqNtn.gif)

### Necessary knowledge

* Basic level in Xcode
* Basic level in Storyboards/ Interface Builder

## Setup

Modern Xcode auto-links `MapKit` when the module is referenced, so no manual Build Phases entry is required — just add `import MapKit` to the top of any view controller that uses map types. If you are working in a project that opts out of module auto-linking, see [[Project Frameworks]] for how to add the framework explicitly.

## Using MapKit

### Add a `MKMapView` in Interface Builder 

* You can drag a `MapKit View` from Interface Builder's Object Library onto your Storyboard Scene, and configure it just like a regular view. 

![MapKit View's configuration options](https://i.imgur.com/MjOMcsu.png)

Here are the configuration options for `MKMapView` in the "DJ tab" shown above:

Type lets you choose from Satellite vs Standard vs Hybrid Map types. Allows lets you prevent the Map from moving in different ways.

Shows lets you show buildings and Apple's points of interest on-map, and also lets you toggle displaying the user's location as an Annotation while on-map (See *Show the user their location on-map*, below).

* Roughly *100% of the time* after adding a Map View in interface builder, you'll want to create an outlet for it in your view controller. 

```swift 
import UIKit
import MapKit

class MapViewController: UIViewController{
    @IBOutlet weak var mapView: MKMapView!

    ...
```

* Then *90% of the time* you'll want to set your `mapView.delegate = self`. 

``` swift 
override func viewDidLoad() {
    super.viewDidLoad()
    mapView.delegate = self
}
```

* You'll also need to add `MKMapViewDelegate` to your View Controller's protocols 

```swift 
class MapViewController: UIViewController, MKMapViewDelegate {
    ...
```

### Centering a `MKMapView` at a point, with a displayed region

You can set the Map's region whenever you want. 

```swift 
override func viewDidLoad() {
    super.viewDidLoad()
    ...
    
    // One degree of latitude is approximately 111 kilometers (69 miles) at all times.
    // San Francisco Lat, Long = latitude: 37.783333, longitude: -122.416667
    let mapCenter = CLLocationCoordinate2D(latitude: 37.783333, longitude: -122.416667)
    let mapSpan = MKCoordinateSpan(latitudeDelta: 0.1, longitudeDelta: 0.1)
    let region = MKCoordinateRegion(center: mapCenter, span: mapSpan)
    // Set animated property to true to animate the transition to the region
    mapView.setRegion(region, animated: false)
}
```

One degree of latitude is approximately 111 kilometers (69 miles). 

In general use `animated: false` if the map isn't on screen, and `animated: true` if the map is already displayed. *Want different coordinates? See the FAQ.*

### Drop Pins at locations

When you add a `MKPointAnnotation` to your view, a Pin appears!

```swift 
func addPin() {
    let annotation = MKPointAnnotation()
    let locationCoordinate = CLLocationCoordinate2D(latitude: 37.779560, longitude: -122.393027)
    annotation.coordinate = locationCoordinate
    annotation.title = "Founders Den"
    mapView.addAnnotation(annotation)
}
```

### Detect Annotation/Pin taps

You can trigger any action when a user taps on your Annotation. 

* Set your `mapView.delegate = self`
* Add this function, letting you know that your Annotation was tapped

```swift 
func mapView(_ mapView: MKMapView, didSelect view: MKAnnotationView) {
    if let annotation = view.annotation {
        if let title = annotation.title! {
            print("Tapped \(title) pin")
        }
    }
}
```

### Use custom images for map Annotations

* Set your `mapView.delegate = self`
* Implement the following function in your view controller

```swift
func mapView(_ mapView: MKMapView, viewFor annotation: MKAnnotation) -> MKAnnotationView? {
    let reuseID = "myAnnotationView"
    var annotationView = mapView.dequeueReusableAnnotationView(withIdentifier: reuseID)
    if annotationView == nil {
        annotationView = MKAnnotationView(annotation: annotation, reuseIdentifier: reuseID)
        /// show the callout "bubble" when annotation view is selected
        annotationView?.canShowCallout = true
    }

    /// Set the "pin" image of the annotation view
    let pinImage = UIImage(named: "pin")
    annotationView?.image = pinImage

    /// Add an info button to the callout "bubble" of the annotation view
    let rightCalloutButton = UIButton(type: .detailDisclosure)
    annotationView?.rightCalloutAccessoryView = rightCalloutButton

    /// Add image to the callout "bubble" of the annotation view
    let image = UIImage(named: "founders_den")
    let leftCalloutImageView = UIImageView(image: image)
    annotationView?.leftCalloutAccessoryView = leftCalloutImageView

    return annotationView
}
```

The `annotationView.image`'s image will be displayed at full-size. No resizing is possible on the Map itself. **For image resizing, see the FAQ at the bottom of this page.**

To have a different image for each Annotation, you will need to store which image belongs to which Annotation. **For sample code, see FAQ at the bottom of this page.**

### Send the user to Apple Maps with Annotation

The following example will take a tapped Annotation's coordinate, and use it to open Apple Maps where they can get directions, etc.

```swift
func mapView(_ mapView: MKMapView, didSelect view: MKAnnotationView) {
    guard let coordinate = view.annotation?.coordinate else { return }
    guard let appleMapsURL = URL(string: "https://maps.apple.com/?q=\(coordinate.latitude),\(coordinate.longitude)") else { return }
    UIApplication.shared.open(appleMapsURL, options: [:], completionHandler: nil)
}

```

### Get permission to use the user's location

In order to show the user their location, first we will need to request permission to use their location. 

* Add `import CoreLocation` to the top of the file. Modern Xcode auto-links Core Location; see [[Project Frameworks]] only if your project has opted out of module auto-linking.
* Add a `var locationManager : CLLocationManager!`, then `locationManager.requestWhenInUseAuthorization()`. It's best to do this in `viewDidLoad`. 

Your updated view controller will look something like this:

```swift 
import UIKit
import MapKit
import CoreLocation

class MapViewController: UIViewController{
    @IBOutlet weak var mapView: MKMapView!
    var locationManager : CLLocationManager!
  
    override func viewDidLoad() {
        super.viewDidLoad()
        
        locationManager = CLLocationManager()
        locationManager.requestWhenInUseAuthorization()
        ...
    ...
```

Finally, we'll need to add a line to a file called `Info.plist`

* Open your project's `Info.plist` file. Projects created from several Xcode 13 and later templates start without an `Info.plist` file. In that case, add the row in the target's **Info** tab instead, and Xcode adds the file to the project once you use additional fields. 
* To add a new row, click on the last row, then press the (+) button that appears. 
* Paste-in the string `NSLocationWhenInUseUsageDescription` in the *Key* column. 
* Type-in some message into the *Value* column. E.g., `We'd like to show your location on-map!` 

Now when you run your project, you should see a pop-up to request permission for the user's location!

![Requesting location permission gif](https://i.imgur.com/lTThTzk.gif)

### Show the user their location on-map

* First you'll need to follow the above how-to, *Get permission to use the user's location*. 
* Then you can go into Storyboard or Interface builder and check `Shows: User Location`.

Now when the user is within the map's visible region, they will appear as a blue dot Annotation.

**NOTE: If you are using custom images for Annotations, add the following to the top of your `mapView(_:viewFor:)` to keep the default user location Annotation**

```swift
func mapView(_ mapView: MKMapView, viewFor annotation: MKAnnotation) -> MKAnnotationView? {
    if annotation is MKUserLocation {
        return nil
    }
    ...
}
```

### Center the map at a user's location

* First you'll need to follow the above how-to, *Show the user their location on-map*.
* Set your `mapView.delegate = self`
* Then you can add the following function to your app, which gets called every time your `MapView` updates the user's location

```swift
func mapView(_ mapView: MKMapView, didUpdate userLocation: MKUserLocation) {
    let annotations = [mapView.userLocation]
    mapView.showAnnotations(annotations, animated: true)
}
```

### Fit the map to show both the user's location and an Annotation

* First you'll need to follow the above how-to, *Show the user their location on-map*.
* Then you can add the following function to your app, to show both the user's location Annotation and any annotation tapped

```swift 
func mapView(_ mapView: MKMapView, didSelect view: MKAnnotationView) {
    var annotations: [MKAnnotation] = [mapView.userLocation]
    if let annotation = view.annotation { annotations.append(annotation) }
    mapView.showAnnotations(annotations, animated: true)
}
```

**Note: This example requires you to set `mapView.delegate = self`**

### Get the user's location coordinates

* First you'll need to follow the above how-to, *Get permission to use the user's location*. 
* Next, add `CLLocationManagerDelegate` to supported protocols, and variables for `lastLocation` and the `locationManager`

```swift 
class MapViewController: UIViewController, CLLocationManagerDelegate, ... {
    var locationManager : CLLocationManager!
    var lastLocation : CLLocationCoordinate2D!
    ...
}
```

* Add the following lines in `viewDidLoad`. Set `desiredAccuracy` for how accurate you'd like the user's location to be, and `distanceFilter` for how far you want the user to move before `delegate` receives a new update. 

```swift 
override func viewDidLoad() {
    super.viewDidLoad()

    locationManager = CLLocationManager()
    locationManager.delegate = self
    locationManager.desiredAccuracy = kCLLocationAccuracyNearestTenMeters
    locationManager.distanceFilter = 200
    locationManager.requestWhenInUseAuthorization()
    
    ...
}
```

* Finally, add these functions to start getting the user's location, and to save the user's location into your `lastLocation` variable when the manager updates. 

```swift
// iOS 14+ replacement for locationManager(_:didChangeAuthorization:).
@available(iOS 14.0, *)
func locationManagerDidChangeAuthorization(_ manager: CLLocationManager) {
    if manager.authorizationStatus == .authorizedWhenInUse {
        manager.startUpdatingLocation()
    }
}

func locationManager(_ manager: CLLocationManager, didUpdateLocations locations: [CLLocation]) {
    let location = locations.first
    lastLocation = location?.coordinate
}
```

If your project's deployment target is iOS 13 or earlier, also implement the older delegate method as a fallback — iOS 14+ devices will call `locationManagerDidChangeAuthorization(_:)` instead when both are present:

```swift
func locationManager(_ manager: CLLocationManager, didChangeAuthorization status: CLAuthorizationStatus) {
    if status == .authorizedWhenInUse {
        manager.startUpdatingLocation()
    }
}
```

## FAQ

### How do I know what coordinates to use? 

As with many things, Google is the answer– [Coordinates of San Francisco](https://www.google.com/search?q=coordinates+of+san+francisco)
* If the first number is South, use the negative `Latitude` in  `CLLocationCoordinate2D(latitude: -1.0 * Google's Latitude , longitude: Google's Longitude)`
* If the second number is West, use a negative `Longitude` in  `CLLocationCoordinate2D(latitude: Google's Latitude , longitude: -1.0 * Google's Longitude)`

You can also use this [coordinate conversion service](http://www.latlong.net/convert-address-to-lat-long.html).

### I've got a big image, how do I make a small one for my Annotation's image?

Here's a snippet for resizing a UIImage for MKAnnotationView's image property, using [`UIGraphicsImageRenderer`](https://developer.apple.com/documentation/uikit/uigraphicsimagerenderer) (available since iOS 10; the older `UIGraphicsBeginImageContextWithOptions` function is deprecated as of iOS 27):

```swift
let resizeRenderImageView = UIImageView(frame: CGRect(x: 0, y: 0, width: 45, height: 45))
resizeRenderImageView.layer.borderColor = UIColor.white.cgColor
resizeRenderImageView.layer.borderWidth = 3.0
resizeRenderImageView.contentMode = .scaleAspectFill
resizeRenderImageView.image = fullSizeImage

let renderer = UIGraphicsImageRenderer(size: resizeRenderImageView.frame.size)
let thumbnail = renderer.image { context in
    resizeRenderImageView.layer.render(in: context.cgContext)
}
```

We've also added a 3 pixel white border, in good taste. 

### How can I use a different image for every Annotation?

To supplement *Use custom images for map Annotation*, here's sample code to remember which image belongs to which Annotation.

```swift
var thumbnailImageByAnnotation = [NSValue : UIImage]()

func addAnnotationWithThumbnailImage(thumbnail: UIImage) {
    let annotation = MKPointAnnotation()
    let locationCoordinate = CLLocationCoordinate2D(latitude: 37.783333, longitude: -122.416667)
    annotation.coordinate = locationCoordinate

    thumbnailImageByAnnotation[NSValue(nonretainedObject: annotation)] = thumbnail
    mapView.addAnnotation(annotation)
}

func getOurThumbnailForAnnotation(annotation: MKAnnotation) -> UIImage? {
    return thumbnailImageByAnnotation[NSValue(nonretainedObject: annotation)]
}

func mapView(_ mapView: MKMapView, viewFor annotation: MKAnnotation) -> MKAnnotationView? {
    ...   

    annotationView.image = getOurThumbnailForAnnotation(annotation: annotation)
    return annotationView
}
```
