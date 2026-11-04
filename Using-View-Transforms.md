
There are 3 types of 2 dimensional transforms that you can apply to views: translation, scale, and rotation. The view's `transform` property is a `CGAffineTransform`, so it only covers these 2D transforms — to apply a 3D perspective transform, set a `CATransform3D` on the view's underlying layer instead, as shown in [[Using Perspective Transforms]].

### Applying a Scale Transform

To apply a scale transform, create it as below. In this example, the view will scale up by 1.5 times.

#### Initialize a scale transform

```swift
view.transform = CGAffineTransform(scaleX: 1.5, y: 1.5)
```

#### Update the scale from an existing transform

```swift
view.transform = view.transform.scaledBy(x: 0.5, y: 0.5)
```

### Applying a Rotation Transform

To apply a rotation transform, create it as below. Since the units are in radians, you will need to convert from degrees. In this example, the view will rotate by 45 degrees. You also need to convert it to be of type CGFloat, which is the original Core Graphics type.

#### Initialize a rotation transform

```swift
view.transform = CGAffineTransform(rotationAngle: CGFloat.pi * 45 / 180)
```

#### Update the rotation from an existing transform

```swift
view.transform = view.transform.rotated(by: CGFloat.pi * 45 / 180)
```

### Applying a Translation Transform

To apply a translation transform, create it as below. In this example, the view will be offset by 50 points in both the X and Y axes.

#### Initialize a translation transform

```swift
view.transform = CGAffineTransform(translationX: 50, y: 50)
```

#### Update the translation from an existing transform

```swift
view.transform = view.transform.translatedBy(x: 10, y: 10)
```
### Combining Transforms

In the examples above, we were applying a single transform to a view. Sometimes, you want to be able to apply multiple transforms simultaneously. Each of the transform methods above has another method that will take an existing transform and additively apply a new transform.

For example, to scale and rotate, you can first scale it, then add the rotation transform (or vice versa):

```swift
view.transform = CGAffineTransform(scaleX: 1.5, y: 1.5)
view.transform = view.transform.rotated(by: CGFloat.pi * 45 / 180)

```

### Clearing Transforms with Identity
An easy way to remove any transforms applied is to simply set the transform to the Identity or no transform state.
For example,

```swift
view.transform = CGAffineTransform.identity
```
will remove any previous transformations and the view will appear as it had before.
