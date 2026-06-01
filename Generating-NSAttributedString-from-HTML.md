# Generating NSAttributedString from HTML

`NSAttributedString` can be initialized directly from an HTML string, which is a quick way to render basic rich text — links, bold/italic, lists, headings — in a `UILabel` or `UITextView` without writing a custom renderer. Foundation ships two API surfaces for this: the long-standing synchronous `init(data:options:documentAttributes:)` and the iOS 13+ asynchronous `loadFromHTML(...)` family declared in WebKit.

Before reaching for either, consider the alternatives below — Apple's own guidance is that this API is intended for "implementing something like markdown" and not as a general-purpose HTML renderer.

### Threading: the synchronous initializer must run on the main thread

Apple's documentation for the synchronous initializer is explicit: when `options` contains the HTML document type, **do not call it from a background thread**. The HTML import path tries to synchronize with the main thread, and when invoked off-main it will fail or time out, with crashes that reproduce intermittently in production. Apple Developer Technical Support has acknowledged this as a known issue (radar 23592459) with no reliable workaround other than staying on the main thread, and the same advice still applies on current iOS releases.

If you have HTML you need to convert from a background context — for example, formatting a long string fetched from the network — either hop to the main queue before calling the initializer, or use the asynchronous `loadFromHTML` API described below.

### Synchronous conversion with a String extension

A common pattern is a `String` extension that UTF-8 encodes the input, passes it to `NSAttributedString` with the HTML document type, and returns `nil` on parse failure:

```swift
extension String {
    func htmlToAttributedString() -> NSAttributedString? {
        guard let data = data(using: .utf8) else { return nil }
        let options: [NSAttributedString.DocumentReadingOptionKey: Any] = [
            .documentType: NSAttributedString.DocumentType.html,
            .characterEncoding: String.Encoding.utf8.rawValue
        ]
        return try? NSAttributedString(
            data: data,
            options: options,
            documentAttributes: nil
        )
    }
}
```

Call it from a main-thread context — a view controller method, an `IBAction`, a SwiftUI `onAppear`, etc. — and assign the result to `attributedText`:

```swift
let html = "<p>Hello <b>world</b>! Visit <a href=\"https://example.com\">example</a>.</p>"
label.attributedText = html.htmlToAttributedString()
```

The initializer is `throws`. The example uses `try?` to keep the call site terse; if you need to surface parse errors, use a `do { try ... } catch { ... }` block instead.

### Asynchronous conversion on iOS 13 and later

`NSAttributedString.loadFromHTML(string:options:completionHandler:)` (iOS 13+ / macOS 10.15+) performs the WebKit-backed parse asynchronously. It is declared in WebKit, so the call site must `import WebKit`. The completion handler receives the resulting attributed string, a document-attributes dictionary, and an optional error:

```swift
import WebKit

let html = "<p>Hello <b>world</b>!</p>"

NSAttributedString.loadFromHTML(string: html, options: [:]) { attributedString, _, error in
    guard let attributedString = attributedString, error == nil else { return }
    label.attributedText = attributedString
}
```

There is also a Swift `async`/`await` form:

```swift
Task {
    let (attributedString, _) = try await NSAttributedString.fromHTML(string: html, options: [:])
    label.attributedText = attributedString
}
```

`loadFromHTML` also has overloads that take a `URLRequest`, a file `URL`, or raw `Data` — useful when the HTML lives at a URL or in a downloaded blob rather than an in-memory `String`.

### Caveats and limits

- **Performance.** The HTML importer is significantly slower than rendering the same markup in a `WKWebView`. Reach for it only for short snippets or one-off conversions, not in tight loops or table-cell layout.
- **Limited HTML subset.** The parser honors a useful subset of inline CSS — wrapping the input in a `<style>` block or a `<span style="...">` is the practical way to set the font family, size, or color before parsing — but it does not implement modern HTML/CSS in full.
- **Avoid external resources.** Apple's guidance is to keep referenced resources (remote stylesheets, images, fonts) out of the HTML you pass in. The importer may try to fetch them synchronously and time out.
- **Default font.** There is no API option to set a default font on the resulting attributed string; the parser uses the styles attached to the document's `<body>`. To enforce a specific font, set it via a leading `<style>` block, or post-process the result by walking `enumerateAttribute(.font, ...)` and replacing the attribute on every run.

### Modern alternatives

Apple's recommendation, surfaced repeatedly in Developer Forums by DTS, is to avoid `NSAttributedString`'s HTML import when you have another option:

- **`AttributedString(markdown:)`** (iOS 15+ / macOS 12+). Foundation's `AttributedString` accepts a Markdown-formatted string via `init(markdown:options:baseURL:)`, which covers the same "bold, italic, link, list" needs as most HTML snippets without the threading and performance constraints of the HTML importer. SwiftUI's `Text` accepts Markdown strings directly. If you control the source content, switching to Markdown is usually the simplest fix.
- **`WKWebView`**. For arbitrary HTML — anything with embedded stylesheets, images, scripts, or a full document structure — render it in a `WKWebView` rather than trying to flatten it into an attributed string.

### References

- [`init(data:options:documentAttributes:)`](https://developer.apple.com/documentation/foundation/nsattributedstring/init(data:options:documentattributes:)) — Apple Developer Documentation for the synchronous HTML initializer.
- [`loadFromHTML(string:options:completionHandler:)`](https://developer.apple.com/documentation/foundation/nsattributedstring/3335218-loadfromhtml) — Apple Developer Documentation for the iOS 13+ asynchronous API.
- [WebKit `NSAttributedString.h`](https://github.com/WebKit/webkit/blob/main/Source/WebKit/UIProcess/API/Cocoa/NSAttributedString.h) — header file showing the `WK_API_AVAILABLE(macos(10.15), ios(13.0))` annotation and the full set of `loadFromHTML` overloads.
- [Apple Developer Forums thread on NSMutableAttributedString HTML initialization](https://developer.apple.com/forums/thread/115405?page=2) — DTS guidance that the HTML importer must run on the main thread and the recommendation to prefer Markdown or `WKWebView`.
- [`init(markdown:options:baseURL:)`](https://developer.apple.com/documentation/foundation/attributedstring/3796160-init) — Apple Developer Documentation for the iOS 15+ Markdown initializer on `AttributedString`.
