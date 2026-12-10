## Overview
This guide is an introduction to using MapKit to set up a map view, plot locations, and draw overlays on it in your app.

## Map View Set Up
Drag a Map Kit View from the Object Library onto your storyboard:
![Place Map Kit View](https://i.imgur.com/8CAY8rt.gif)

Add MapKit framework to your view controller:
```swift
import MapKit
```

Create an outlet:  
Control-drag the map view in the storyboard inside your view controller definition.
Release and name the outlet: mapView
![Create Map Kit View outlet](https://i.imgur.com/0zspz18.gif)

You should now see a map when you build and run your project!

## Set Up Initial Properties
You probably want to see a particular area of the world in your app rather than the entire world. So let’s set up some initial properties of the map.

For example, let’s center the map in San Francisco (37.7833, -122.4167).
There are two things you need to center the map at a location:
1. The coordinates  
2. A region to display to get the correct zoom level of the map. Create a MKCoordinateSpan that defines the area spanned by the region you want to display. One degree of latitude is approximately 111 km or 69 miles.

```swift
override func viewDidLoad() {
    super.viewDidLoad()

    // set the region to display, this also sets a correct zoom level
    // set starting center location in San Francisco
    let centerLocation = CLLocation(latitude: 37.7833, longitude: -122.4167)
    goToLocation(centerLocation)
}

func goToLocation(_ location: CLLocation) {
    let span = MKCoordinateSpan(latitudeDelta: 0.1, longitudeDelta: 0.1)
    let region = MKCoordinateRegion(center: location.coordinate, span: span)
    mapView.setRegion(region, animated: false)
}
```

Build and run your app again. You should see your map centered in San Francisco (or your desired location).

MKMapView already supports standard interactions like scrolling to a different part of the map and adjusting the zoom level. These interactions are enabled by default, but you can disable them by accessing the properties in the map view: `isZoomEnabled`, `isScrollEnabled`, `isPitchEnabled`, `isRotateEnabled`.

## Display and Navigate to User's location
You can also center the map at the user's current location.
First, request permission to use the user's location:  

![Request permission](https://i.imgur.com/Vgq2ecI.png)

Import CoreLocation framework

```swift
import CoreLocation
```

Add a locationManager:

```swift
class MapViewController: UIViewController, CLLocationManagerDelegate {
  @IBOutlet weak var mapView: MKMapView!
  var locationManager : CLLocationManager!

  override func viewDidLoad() {
    super.viewDidLoad()
    ...
    locationManager = CLLocationManager()
    locationManager.delegate = self
    locationManager.desiredAccuracy = kCLLocationAccuracyNearestTenMeters
    locationManager.distanceFilter = 200
    locationManager.requestWhenInUseAuthorization()
  }
}
```

Edit the Info.plist to tell users why we're requesting their location:   
Click on Info.plist and add a new row with key: NSLocationWhenInUseUsageDescription and value: To show your location on the map
![Info.plist](https://i.imgur.com/2hz5Mok.png)

Projects created from several Xcode 13 and later templates start without an `Info.plist` file. In that case, add the row in the target's **Info** tab instead, and Xcode adds the file to the project once you use additional fields.

Starting in iOS 14, the system permission prompt also exposes a **Precise Location** toggle the user can turn off, granting your app reduced-accuracy results (recomputed roughly a few times per hour) instead of the device's full GPS fix. After authorization, check both `manager.authorizationStatus` and `manager.accuracyAuthorization` — the latter is a [`CLAccuracyAuthorization`](https://developer.apple.com/documentation/corelocation/claccuracyauthorization) value of either `.fullAccuracy` or `.reducedAccuracy`. If a particular workflow needs full accuracy (e.g., turn-by-turn directions), add an `NSLocationTemporaryUsageDescriptionDictionary` entry to Info.plist with a purpose key and call [`requestTemporaryFullAccuracyAuthorization(withPurposeKey:)`](https://developer.apple.com/documentation/corelocation/cllocationmanager/requesttemporaryfullaccuracyauthorization(withpurposekey:)) (iOS 14+) to ask the user to upgrade just that workflow. To default a new app to reduced accuracy on the first prompt (so the user never sees the toggle initially), set the `NSLocationDefaultAccuracyReduced` Boolean to `true` in Info.plist.

To show the user's location on the map:
Click on your map view and then check Shows User Location in the Attributes Inspector  
![Show User Location](https://i.imgur.com/CAChYxf.png)

Once permission has been granted, ask Core Location for the user's location. For "center the map on the user once" the simplest API is [`requestLocation()`](https://developer.apple.com/documentation/corelocation/cllocationmanager/requestlocation()) (iOS 9+), which delivers a single fix via `locationManager(_:didUpdateLocations:)` and then stops. Reach for `startUpdatingLocation()` only when you genuinely need a continuous stream (e.g., real-time tracking) and remember to pair it with `stopUpdatingLocation()`. Either way, the iOS 14+ delegate method [`locationManagerDidChangeAuthorization(_:)`](https://developer.apple.com/documentation/corelocation/cllocationmanagerdelegate/locationmanagerdidchangeauthorization(_:)) is the modern callback for authorization changes — it replaces the deprecated `locationManager(_:didChangeAuthorization:)` and fires on the initial decision as well as any later status or accuracy change.

```swift
@available(iOS 14.0, *)
func locationManagerDidChangeAuthorization(_ manager: CLLocationManager) {
    switch manager.authorizationStatus {
    case .authorizedWhenInUse, .authorizedAlways:
        // manager.accuracyAuthorization is .fullAccuracy or .reducedAccuracy.
        // Branch here if your feature requires full accuracy.
        manager.requestLocation()
    case .denied, .restricted:
        // Surface UI explaining the user needs to enable location in Settings.
        break
    case .notDetermined:
        // Waiting for the user to respond to the prompt.
        break
    @unknown default:
        break
    }
}

func locationManager(_ manager: CLLocationManager, didUpdateLocations locations: [CLLocation]) {
    if let location = locations.first {
        let span = MKCoordinateSpan(latitudeDelta: 0.1, longitudeDelta: 0.1)
        let region = MKCoordinateRegion(center: location.coordinate, span: span)
        mapView.setRegion(region, animated: false)
    }
}

func locationManager(_ manager: CLLocationManager, didFailWithError error: Error) {
    // requestLocation() requires this delegate method — it surfaces failures
    // such as the request timing out before a fix is available.
    print("Location request failed: \(error)")
}
```

If your deployment target still includes iOS 13 or earlier, also implement the deprecated `locationManager(_:didChangeAuthorization:)` for those older releases and read the status from its parameter; the iOS 14+ delegate above is the one the system prefers on current SDKs.

### Set current location in iPhone simulator
A simulated device has no GPS, so you give it a location to report. Core Location classes such as `CLLocationManager` then return that location to your app. There are three ways to set one:

* **From Xcode's debug area (any recent Xcode):** While your app is running, click the **Simulate Location** button in the debug bar and pick a predefined location. To use your own coordinates, choose **Add GPX File to Project** and supply a GPX file of waypoints (`wpt`). Route (`rte`) and track (`trk`) tags aren't supported. Choose **Don't Simulate Location** to stop.
* **From the scheme (a location every run starts with):** Choose **Edit Scheme** from the scheme menu, select the **Run** action, and click **Options**. Make sure **Allow Location Simulation** is on, then pick a city or a GPX file from the **Default Location** pop-up menu.
* **From Device Hub (Xcode 27 and later):** In Xcode 27 and later, simulators run in Device Hub. To open it without running your app, choose **Xcode > Open Developer Tool > Device Hub**. Select the simulator in the sidebar (click **Start** if it isn't running) and open the **Settings** inspector on the right. Location is one of the environment settings you can change there. Apple's WWDC26 Device Hub session shows a city being picked in that inspector to simulate a location.

The older standalone Simulator app's **Debug > Location** menu, which earlier versions of this guide described, comes from Apple's Simulator guide. Apple marked that guide deprecated as of Xcode 9.

## Add Map Annotations
MKAnnotation is the protocol for annotations in a map. It holds an annotation's data, not its look: an adopting object must provide the annotation's `coordinate`, and the `title` and `subtitle` properties are optional. An MKAnnotationView is used to display an annotation.
We'll go over different ways to display an annotation:
### MKPointAnnotation
MKPointAnnotation is a simple annotation and supports a title.

![MKPointAnnotation](https://i.imgur.com/7tskBjZ.png)

```swift
// add an Annotation with a coordinate: CLLocationCoordinate2D
func addAnnotationAtCoordinate(coordinate: CLLocationCoordinate2D) {
    let annotation = MKPointAnnotation()
    annotation.coordinate = coordinate
    annotation.title = "An annotation!"
    mapView.addAnnotation(annotation)
}

// add an annotation with an address: String
@available(iOS 26.0, *)
func addAnnotationAtAddress(address: String, title: String) {
    guard let request = MKGeocodingRequest(addressString: address) else { return }
    request.getMapItems { mapItems, error in
        guard let mapItem = mapItems?.first else { return }
        let annotation = MKPointAnnotation()
        annotation.coordinate = mapItem.location.coordinate
        annotation.title = title
        self.mapView.addAnnotation(annotation)
    }
}
```

> **Note:** `CLGeocoder` is deprecated as of iOS 26 in favor of MapKit's [`MKGeocodingRequest`](https://developer.apple.com/documentation/mapkit/mkgeocodingrequest), which the example above uses. Its completion handler runs on the main actor, and an async `mapItems` property is also available. If your deployment target is earlier than iOS 26, fall back to `CLGeocoder().geocodeAddressString(_:completionHandler:)` on those releases and read the coordinate from the first returned placemark's `location`.

### MKAnnotationView
MKAnnotationView is used to create an annotation with a custom image.
We'll need MKMapViewDelegate
```swift
class MapViewController: UIViewController, MKMapViewDelegate {
  ...
}
```
The map view only calls these methods once the view controller is its delegate, so set `mapView.delegate = self` in `viewDidLoad()` (the overlay example below does the same).

Also implement the following in the view controller. When Shows User Location is on, the map view asks for a view for the user's location too (an `MKUserLocation` annotation), so return `nil` for it to keep the standard user-location view:
```swift
func mapView(_ mapView: MKMapView, viewFor annotation: MKAnnotation) -> MKAnnotationView? {
    if annotation is MKUserLocation {
        return nil
    }

    let identifier = "customAnnotationView"

    // custom image annotation
    var annotationView = mapView.dequeueReusableAnnotationView(withIdentifier: identifier)
    if (annotationView == nil) {
        annotationView = MKAnnotationView(annotation: annotation, reuseIdentifier: identifier)
    }
    else {
        annotationView!.annotation = annotation
    }
    annotationView!.image = UIImage(named: "customAnnotationImage")

    return annotationView
}
```
![MKAnnotationView](https://i.imgur.com/J4MJYFm.png)

### MKPinAnnotationView
> **Note:** `MKPinAnnotationView` is deprecated as of iOS 16. Use [`MKMarkerAnnotationView`](https://developer.apple.com/documentation/mapkit/mkmarkerannotationview) (available since iOS 11) for new code; the marker style is also the current Apple-recommended look.

MKPinAnnotationView is a subclass of MKAnnotationView. It uses the pin graphic as the annotation image, and you can set the pin color and drop animation.
```swift
func mapView(_ mapView: MKMapView, viewFor annotation: MKAnnotation) -> MKAnnotationView? {
    if annotation is MKUserLocation {
        return nil
    }

    let identifier = "customAnnotationView"
    // custom pin annotation
    var annotationView = mapView.dequeueReusableAnnotationView(withIdentifier: identifier) as? MKPinAnnotationView
    if (annotationView == nil) {
        annotationView = MKPinAnnotationView(annotation: annotation, reuseIdentifier: identifier)
    }
    else {
        annotationView!.annotation = annotation
    }
    annotationView!.pinTintColor = UIColor.green

    return annotationView
}
```
![MKPinAnnotationView](https://i.imgur.com/CAaXABK.png)

## Draw Map Overlays
Here's an example of a circular overlay centered at a coordinate.
```swift
override func viewDidLoad() {
    super.viewDidLoad()
    ...
    mapView.delegate = self
    // draw circular overlay centered in San Francisco
    let coordinate = CLLocationCoordinate2D(latitude: 37.7833, longitude: -122.4167)
    let circleOverlay: MKCircle = MKCircle(center: coordinate, radius: 1000)
    mapView.addOverlay(circleOverlay)
}
```
Implement the following in the view controller:
```swift
func mapView(_ mapView: MKMapView, rendererFor overlay: MKOverlay) -> MKOverlayRenderer {
    let circleView = MKCircleRenderer(overlay: overlay)
    circleView.strokeColor = UIColor.red
    circleView.lineWidth = 1
    return circleView
}
```
![Map Overlay](https://i.imgur.com/lZUFlbz.png)

## Alternative Options
In addition to MapKit, you can integrate other map SDKs in your app.
One reason to use alternate maps is for cross platform consistency.

### Google Maps
* [Google Maps SDK for iOS](https://developers.google.com/maps/documentation/ios-sdk/?hl=en)
* The Google Places SDK is also packaged in Google Maps SDK, useful for autocomplete searching.

### Mapbox
* [Mapbox Maps SDK for iOS](https://docs.mapbox.com/ios/maps/guides/)
* Mapbox provides a customizable, vector-tile based map SDK for iOS.

### OpenStreetMap
* [OpenStreetMap API](https://wiki.openstreetmap.org/wiki/API)
* OpenStreetMap is a project that creates and distributes data of the world.
* OpenStreetMap API allows reading and editing raw data, and does not provide a way to embed a map (like in MapKit or Google Maps).
* OpenStreetMap has a lot of [map features](https://wiki.openstreetmap.org/wiki/Map_Features) like buildings, highways, shops...

## References
* [Apple's Location and Maps Programming Guide (archived)](https://developer.apple.com/library/archive/documentation/UserExperience/Conceptual/LocationAwarenessPG/Introduction/Introduction.html)
* [Apple's MapKit documentation](https://developer.apple.com/documentation/mapkit)
