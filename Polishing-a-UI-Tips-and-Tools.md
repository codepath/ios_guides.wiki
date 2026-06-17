## Overview

Building beautiful iOS apps starts with understanding how to approach building a delightful UI and each of the components that contributes:


<a href="https://pttrns.com/applications">
  <img src="https://pttrns.com/applications/2#2913" alt="design" width="250" />&nbsp;
  <img src="https://pttrns.com/applications/576#7142" alt="design" width="250" />&nbsp;
  <img src="https://pttrns.com/applications/494?did=1#5279" alt="design" width="250" />
</a>

## Critical Guidelines


Be sure to pay attention to the following elements of beautiful visual design. The devil is in the details. Trust that small improvements can make a big difference on the overall experience. Prefer minimalism over too much noise:

 - **Colors.** Having three colors (One primary, one secondary, and one accent) used consistently through your app.
 - **Typography.** Using the correct sizes for different information to create a consistent visual hierarchy. Be cautious not to have too many different typo on a same page and UI guidelines!
 - **Iconography.** Icons should generally be a muted single-color (gray, faded colors) and not be too eye-catching unless they are actions or meant to draw attention.
 - **Spacing.** Make sure you to tighten up spacing of elements. Spacing on the top and bottom should be consistent. Pay attention to proper spacing between elements as well.
 - **Alignment.** Make sure elements are aligned to a grid. In other words, each view should be aligned to surrounding elements (i.e text to middle of image).
 - **Information.** Having multiple pieces of text that are all near each other in an item that are exactly the same size, color and style is usually not a good practice.
 - **Tabs.** Tabs should be consistent with the background color of the Toolbar above them.

## Links and Resources

Polishing up the user interface of your application starts with the following enhancements:

 1. Benchmarking to **Adhere to Good Designs** - Browse curated iOS app screens on [Pttrns](https://www.pttrns.com/) and [Mobbin](https://mobbin.com/) or the [Apple Design Awards](https://developer.apple.com/design/awards/) gallery to study how popular apps look and feel.
 2. Pick a **Vibrant Color Scheme** - Pick a primary color and a secondary color for coloring your app, relying on the [iOS color guidelines](https://developer.apple.com/design/human-interface-guidelines/color) and using a [sensible color scheme](http://www.colourlovers.com/palettes/new/past-month/meta?page=1). Check out the [coolors generator](https://coolors.co/) or [Adobe Color](https://color.adobe.com/) for other takes on picking colors.
 3. Use **Proper Icons and Colorful Images** - Use images, icons and backgrounds for your UIs leveraging resources like [SF Symbols](https://developer.apple.com/design/human-interface-guidelines/sf-symbols), [TheNounProject](http://thenounproject.com/), [IconFinder](https://www.iconfinder.com/), [iconmonstr](http://iconmonstr.com/), [flickr](https://www.flickr.com/search/), [Google Image Search](http://www.google.com/imghp) or create your own with a vector software like [Figma](https://www.figma.com/), [Sketch](https://www.sketchapp.com/) or [Illustrator](http://www.adobe.com/products/illustrator.html). For app icons, refer to the [iOS app icon guidelines](https://developer.apple.com/design/human-interface-guidelines/app-icons) and the broader [iconography guidelines](https://developer.apple.com/design/human-interface-guidelines/icons).
 4. Review **Typography** - Check out the [iOS typography guide](https://developer.apple.com/design/human-interface-guidelines/typography) to understand the common font type for iOS apps and default type colors and sizes. You can also find custom font libraries: [iOS font](http://iosfonts.com/), [Swift custom font examples](https://gist.github.com/cmoulton/f5640b2e75411d87df9b), [iOS library to programmatically load custom fonts](https://github.com/ArtSabintsev/FontBlaster).
 5. Apply **backgrounds and borders** to views - Use [`CALayer`](https://developer.apple.com/documentation/quartzcore/calayer) properties on any `UIView` — `cornerRadius`, `borderWidth`, `borderColor`, `shadowColor`, `shadowOffset`, `shadowOpacity` — to give your [[buttons|Configure-a-Button]], [[table views|Table-View-Guide]], and other views colorful backgrounds, rounded corners, and shadows. For frosted-glass / translucent effects, use [`UIVisualEffectView`](https://developer.apple.com/documentation/uikit/uivisualeffectview).
 6. Improve **Navigation Bar and Tab Bar Appearance** - Review our style guides for the [[Navigation Controller]] and [[Tab Bar Controller|Tab-Bar-Controller-Guide]] to customize colors, fonts, and icons. The HIG sections on [toolbars](https://developer.apple.com/design/human-interface-guidelines/toolbars) and [tab bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars) describe the expected behavior and styling on iOS.
 7. Follow **iOS UI Standards** - Use the [Designing for iOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-ios) section of the Human Interface Guidelines.
 8. Implement **Intermediate UI Elements** - [[Show a progress indicator|Showing-a-progress-HUD]] (such as `UIActivityIndicatorView` or a HUD) when loading, along with placeholders for images and empty states when there's no content.

## References

* [original gist here](https://gist.github.com/nesquena/6c567083aec13d868017)
