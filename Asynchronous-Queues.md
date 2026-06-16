# Asynchronous Queues

For time consuming tasks such as network calls and reading / writing to disk, it is often a good idea to move those tasks off the main thread. This keeps the main thread free to handle UI updates so the app stays responsive.

On modern iOS (iOS 13+), the recommended approach for new code is Swift's structured concurrency — `async` / `await` and `Task`. The Grand Central Dispatch (GCD) APIs below are still supported and useful when you need to interoperate with completion-handler code or target older iOS versions.

## Modern: structured concurrency (`async` / `await`)

```swift
Task {
    // Suspending work runs off the main thread; resume points may hop back as needed.
    let data = try await URLSession.shared.data(from: url).0
    let image = UIImage(data: data)

    // UI updates need to run on the main actor.
    await MainActor.run {
        imageView.image = image
    }
}
```

`Task { ... }` started from a synchronous, non-actor-isolated context runs on the cooperative thread pool. Inside an `@MainActor`-isolated context (the typical view-controller case) it inherits the main actor, so wrap UI work that follows an `await` in `await MainActor.run { ... }` (or call an `@MainActor`-isolated method) to make the hop explicit.

## GCD: execute code on a background queue

When you need GCD, pick an explicit quality-of-service (QoS) class so the system can prioritize the work appropriately. Omitting QoS falls back to `.default`, which is rarely the right choice for a specific piece of background work.

```swift
DispatchQueue.global(qos: .userInitiated).async {
    // Code to be executed asynchronously in the background.
}
```

Common QoS choices for `global(qos:)`:

- `.userInteractive` — work that must complete in the next frame or two (animations, hit-testing follow-ups). Rarely used for long-running tasks.
- `.userInitiated` — work the user is actively waiting for, such as loading a view they just opened.
- `.utility` — longer-running work the user knows about but isn't actively waiting on (downloads, imports).
- `.background` — maintenance work the user doesn't need to see (prefetching, log uploads).

## GCD: execute code back on the main thread

When a task on a background queue produces data you want to display, hop back to the main queue before touching UIKit.

```swift
DispatchQueue.main.async {
    // Code to be executed on the main thread.
}
```

## References

- [`Task` reference](https://developer.apple.com/documentation/swift/task)
- [`DispatchQueue.global(qos:)` reference](https://developer.apple.com/documentation/dispatch/dispatchqueue/global(qos:))
- [`DispatchQoS` reference](https://developer.apple.com/documentation/dispatch/dispatchqos)
