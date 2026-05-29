# Generating NSAttributedString from HTML

`NSAttributedString` can be initialized directly from an HTML string, which is a quick way to render rich text (links, bold/italic, lists, headings) in a `UILabel` or `UITextView` without writing a custom renderer. Foundation ships two APIs for this: the synchronous `init(data:options:documentAttributes:)` (iOS 7+) and the asynchronous `loadFromHTML(string:options:completionHandler:)` (iOS 13+).

### Step 1: Choose the right initializer

The synchronous initializer is convenient but **must be called from the main thread** — it uses WebKit internally, and WebKit's document loading is not thread-safe. Calling it from a background queue can hang or crash.

If you need to parse HTML off the main thread (for example, formatting a long string fetched from the network), use the iOS 13+ `loadFromHTML` API, which runs the WebKit parse asynchronously and calls back with the result.

### Step 2: Convert an HTML string with the synchronous API

Add this `String` extension. It UTF-8 encodes the string, hands the data to `NSAttributedString` with the HTML document type, and returns `nil` if parsing fails.

```swift
extension String {
    func htmlToAttributedString() -> NSAttributedString? {
        guard let data = data(using: .utf8) else { return nil }
        let options: [NSAttributedString.DocumentReadingOptionKey: Any] = [
            .documentType: NSAttributedString.DocumentType.html,
            .characterEncoding: String.Encoding.utf8.rawValue
        ]
        return try? NSAttributedString(data: data, options: options, documentAttributes: nil)
    }
}
```

Call it from a main-thread context (a view controller method, an `IBAction`, etc.) and assign the result to `attributedText`:

```swift
let html = "<p>Hello <b>world</b>! Visit <a href=\"https://example.com\">example</a>.</p>"
label.attributedText = html.htmlToAttributedString()
```

### Step 3: Parse off the main thread on iOS 13+

`NSAttributedString.loadFromHTML(string:options:completionHandler:)` performs the WebKit parse asynchronously and invokes its completion handler on the main queue. The Swift `async` variant is `fromHTML(string:options:)`.

```swift
let html = "<p>Hello <b>world</b>!</p>"

NSAttributedString.loadFromHTML(string: html, options: [:]) { attributedString, _, error in
    guard let attributedString = attributedString, error == nil else { return }
    label.attributedText = attributedString
}
```

With `async`/`await`:

```swift
Task {
    if let (attributedString, _) = try? await NSAttributedString.fromHTML(string: html, options: [:]) {
        label.attributedText = attributedString
    }
}
```

### Notes

- The HTML parser honors a subset of inline CSS, so wrapping the input in a `<style>` block (or a `<span style="...">`) is a practical way to set the font family, size, and color before parsing. There is no API option to set a default font on the resulting attributed string — the parser uses the document's `<body>` styles.
- The synchronous initializer is marked `throws`. The example above uses `try?` to keep the call site terse; if you need to surface parse errors, use a `do { try ... } catch { ... }` block instead.
- `NSAttributedString.DocumentType.html` is the only document type that requires the main thread. `.plain` and `.rtf` work from any thread.

### References

- [`init(data:options:documentAttributes:)`](https://developer.apple.com/documentation/foundation/nsattributedstring/1524613-init) — Apple Developer Documentation
- [`loadFromHTML(string:options:completionHandler:)`](https://developer.apple.com/documentation/foundation/nsattributedstring/3335218-loadfromhtml) — Apple Developer Documentation (iOS 13+)
- [`NSAttributedString.DocumentReadingOptionKey`](https://developer.apple.com/documentation/foundation/nsattributedstring/documentreadingoptionkey) — option keys reference
