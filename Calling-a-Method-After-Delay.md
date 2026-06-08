When prototyping or orchestrating animations, it is sometimes useful to run a method after some delay.

### Using `DispatchQueue.asyncAfter`

The standard pattern in modern Swift is to call [`DispatchQueue.main.asyncAfter(deadline:execute:)`](https://developer.apple.com/documentation/dispatch/dispatchqueue/asyncafter(deadline:qos:flags:execute:)) directly. Since the code in the braces is a closure, you have to use `self` to refer to your class methods and variables.

```swift
// Delay for 2 seconds, then run the code between the braces.
DispatchQueue.main.asyncAfter(deadline: .now() + 2.0) {
    // This code will run on the main queue after the delay
}
```

For better readability with non-integer units, you can also use `.seconds`, `.milliseconds`, or other `DispatchTimeInterval` cases:

```swift
DispatchQueue.main.asyncAfter(deadline: .now() + .milliseconds(500)) {
    // Runs 500 ms from now
}
```

### Using structured concurrency

If you are already inside an `async` context (iOS 13+), prefer [`Task.sleep`](https://developer.apple.com/documentation/swift/task/sleep(for:tolerance:clock:)). Unlike `Thread.sleep`, it suspends the current task without blocking a thread, and it respects cancellation:

```swift
Task {
    try await Task.sleep(for: .seconds(2))
    // This code runs after the delay on the same actor as the surrounding context
}
```

`Task.sleep(for:)` requires iOS 16+; on earlier OSes use `try await Task.sleep(nanoseconds: 2_000_000_000)`.