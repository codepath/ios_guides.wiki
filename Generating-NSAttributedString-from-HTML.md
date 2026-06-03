## Overview

`NSAttributedString` can be initialized directly from an HTML fragment, which is convenient when a server returns rich text (basic tags, links, lists, bold/italic) that you want to render in a `UILabel` or `UITextView` without writing a custom parser. Under the hood this path is implemented by WebKit, so it carries a few important constraints — most notably that it must run on the main thread.

## Step 1: Convert HTML to NSAttributedString

The synchronous initializer takes `Data`, a dictionary of options, and an optional out-parameter for document-level attributes. The two options you almost always need are `.documentType` (set to `.html`) and `.characterEncoding`.

```swift
extension NSAttributedString {
    convenience init?(html: String) {
        guard let data = html.data(using: .utf8) else { return nil }
        let options: [NSAttributedString.DocumentReadingOptionKey: Any] = [
            .documentType: NSAttributedString.DocumentType.html,
            .characterEncoding: String.Encoding.utf8.rawValue
        ]
        try? self.init(data: data, options: options, documentAttributes: nil)
    }
}
```

Usage:

```swift
let html = "<p>Hello, <b>world</b>! Visit <a href=\"https://example.com\">example</a>.</p>"
label.attributedText = NSAttributedString(html: html)
```

## Step 2: Run on the main thread

The HTML importer is backed by WebKit (you can see `JavaScriptCore` and `WebThread` show up the first time it runs), and the initializer is not thread-safe. Calling it from a background queue can deadlock or crash. If you receive HTML from a network call on a background queue, hop back to the main queue before parsing:

```swift
URLSession.shared.dataTask(with: url) { data, _, _ in
    guard let data = data, let html = String(data: data, encoding: .utf8) else { return }
    DispatchQueue.main.async {
        self.label.attributedText = NSAttributedString(html: html)
    }
}.resume()
```

## Step 3: Plan for the performance cost

The first HTML parse in your app can take roughly a second while WebKit and JavaScriptCore spin up. Subsequent parses are much cheaper (tens of milliseconds for short fragments), but parsing dozens of strings inside `tableView(_:cellForRowAt:)` will still cause visible scrolling hitches.

Two patterns help:

- **Parse once, store the result.** Convert the HTML to `NSAttributedString` as soon as the data arrives (e.g. in your view model or after a JSON decode) and hand the cached `NSAttributedString` to the cell.
- **Avoid parsing inside cell configuration.** Pre-compute or memoize the attributed strings keyed by the source HTML string.

```swift
struct Article {
    let bodyHTML: String
    lazy var bodyAttributed: NSAttributedString? = NSAttributedString(html: bodyHTML)
}
```

## Step 4: Control the default font

The HTML importer applies its own default font and font size (typically Times-style serif at 12pt on iOS), so the result will not automatically match your label's font. Two practical approaches:

**Apply a CSS rule in the HTML itself**, which is the only way to influence sizing for elements like `<h1>`/`<b>` proportionally:

```swift
let styled = """
<style>
body { font-family: -apple-system; font-size: 17px; color: #1c1c1e; }
</style>
\(html)
"""
label.attributedText = NSAttributedString(html: styled)
```

**Override the font on the result** when you want a single uniform font and only need the structural attributes (bold/italic/links) from the HTML:

```swift
guard let attributed = NSAttributedString(html: html) else { return }
let mutable = NSMutableAttributedString(attributedString: attributed)
let range = NSRange(location: 0, length: mutable.length)
mutable.addAttribute(.font, value: UIFont.preferredFont(forTextStyle: .body), range: range)
label.attributedText = mutable
```

Note that the second form replaces *every* font attribute, so bold/italic emphasis from the HTML will be lost unless you walk the string and merge traits.

## Step 5: Use the async WebKit API when you can

On iOS 13+, WebKit ships an asynchronous family of class methods that runs the conversion off the main thread internally and calls you back on the main queue:

```swift
import WebKit

NSAttributedString.loadFromHTML(string: html, options: [:]) { attributed, _, error in
    if let attributed = attributed {
        self.label.attributedText = attributed
    }
}
```

There are also `loadFromHTML(request:)`, `loadFromHTML(fileURL:)`, and `loadFromHTML(data:)` variants for fetching from a URL request, a local HTML file, or raw `Data`. These are the preferred entry points for newer code: they avoid blocking the main thread for the initial WebKit warm-up and give you an `Error` parameter for failures (timeouts, malformed input, file-access issues).

## When not to use this

The HTML importer is convenient but heavy. Consider alternatives when:

- You only need a handful of inline styles (bold, italic, color) — build the `NSAttributedString` directly with `addAttribute(_:value:range:)`.
- You control the input format — Markdown is cheaper to parse, and `AttributedString(markdown:)` is built into Foundation on iOS 15+.
- You need to render arbitrary HTML with images, layout, or scripts — use `WKWebView` instead.

## References

- [`NSAttributedString.init(data:options:documentAttributes:)`](https://developer.apple.com/documentation/foundation/nsattributedstring/1524613-init) — the synchronous HTML initializer.
- [`NSAttributedString.DocumentType`](https://developer.apple.com/documentation/foundation/nsattributedstring/documenttype) — supported document types, including `html`.
- [WebKit `NSAttributedString.h`](https://github.com/WebKit/webkit/blob/main/Source/WebKit/UIProcess/API/Cocoa/NSAttributedString.h) — declarations for the async `loadFromHTML` family (iOS 13+).
