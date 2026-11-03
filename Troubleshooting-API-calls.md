## Overview

While setting up breakpoints in your code is usually the first place to check, it often can be useful to see the network traffic exchanged between your iOS device and a server.  There are often things you want to check:

* Am I using the correct API key?
* Am I passing in the correct HTTP GET or POST parameters?
* Do I have the right URL pattern?
* What is the server error code?
* What is the server response?
* If an authenticated request is needed, is a valid access token being used?

You should first try to verify whether your API calls are correct using a standalone HTTP client. [Postman](https://www.postman.com/) is the most widely used option and runs on macOS/Windows/Linux; [Insomnia](https://insomnia.rest/) and the [Talend API Tester Chrome extension](https://chromewebstore.google.com/detail/talend-api-tester-free-ed/aejoelaoggembcahagimdiliamlcdmfm) (formerly "DHC Rest Client") are common alternatives.

<img src="https://imgur.com/GfVK80o.png" width="600"/>

## Logging with Alamofire

If you use [Alamofire](https://github.com/Alamofire/Alamofire) as your networking library, attach an [`EventMonitor`](https://github.com/Alamofire/Alamofire/blob/master/Documentation/AdvancedUsage.md#eventmonitor-protocol) to your `Session` to log every request and response:

```swift
import Alamofire

final class RequestLogger: EventMonitor {
    let queue = DispatchQueue(label: "com.yourapp.request-logger")

    func requestDidResume(_ request: Request) {
        print("Resuming: \(request)")
    }

    func request<Value>(_ request: DataRequest, didParseResponse response: DataResponse<Value, AFError>) {
        debugPrint("Finished: \(response)")
    }
}

let session = Session(eventMonitors: [RequestLogger()])
```

Route your requests through this `session` instance (instead of the default `AF` session) and each request's method, URL, and parsed response are printed to the console.

## Debugging with AFNetworking (legacy)

> **Note:** [AFNetworking](https://github.com/AFNetworking/AFNetworking) and [AFNetworkActivityLogger](https://github.com/AFNetworking/AFNetworkActivityLogger) were both archived by their maintainers on January 17, 2023 and receive no further releases. For new projects, use Alamofire (the recommended migration target) with an `EventMonitor` as shown above. The AFNetworking recipe below is preserved for teams still maintaining legacy code.

If you are using AFNetworking for your main networking library, add the [AFNetworkActivityLogger](https://github.com/AFNetworking/AFNetworkActivityLogger) to your `Podfile`:

```ruby
pod 'AFNetworkActivityLogger', :git => 'https://github.com/AFNetworking/AFNetworkActivityLogger.git', :branch => '3_0_0'
```

You can then add logging in your `AppDelegate.swift` code:

```swift
import AFNetworkActivityLogger

func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {

  AFNetworkActivityLogger.shared().startLogging()

  return true
}
```

By default, the log level shows the request and response in subsequent lines: 

```
2017-09-28 22:47:25.489551-0700 03 Tweeter[10993:9087136] GET 'https://api.twitter.com/oauth/request_token?'
2017-09-28 22:47:25.742744-0700 03 Tweeter[10993:9087136] 200 'https://api.twitter.com/oauth/request_token?' [0.2600 s]
```

If you want more verbose logging, you can adjust the log level:

```swift
if let logger = AFNetworkActivityLogger.shared().loggers.first as? AFNetworkActivityLoggerProtocol {
  logger.level = .AFLoggerLevelDebug
}

AFNetworkActivityLogger.shared().startLogging()
```

Here are how the different log levels compare.  Mostly debug levels will include the headers and request/response bodies.

| Debug level        |  Description  |
|--------------------|---------------|
| AFLoggerLevelDebug | Logs HTTP method, URL, header fields, & request body for requests, and status code, URL, header fields, response string, & elapsed time for responses. |
| AFLoggerLevelInfo  | Logs HTTP method & URL for requests, and status code, URL, & elapsed time for responses. |
| AFLoggerLevelError | Logs HTTP method & URL for requests, and status code, URL, & elapsed time for responses, but only for failed requests. |

## Setting up a Proxy

It is also often useful to monitor the network traffic to help diagnose these issues.  One way to do so is to setup an HTTP proxy that can intercept the network requests.  The process requires two parts: one on the PC that will act as the proxy, and the other on the iOS device.  

**Note**: one drawback of this approach is that if you are using a network where the IP address of your PC changes, you will need to re-update the proxy settings on the device each time.

***On your PC***:

1. Download a 30-day trial of [Charles Proxy](https://www.charlesproxy.com/download/).  There are versions available for Windows, macOS, and Linux.

2. You will need to insert a special root certificate in order to inspect SSL traffic. 
    a. If you are running an iOS simulator, run Charles Proxy and navigate to `Help` -> `SSL Proxying` -> `Install Charles Root Certificate in iOS Simulators`.    You will need to restart your app/simulator for this certificate to take effect.
    b. If you are not running an iOS simulator, skip this step for now.  You will be asked to install the SSL cert on the phone later.

     <img src="https://imgur.com/Ac5QR0x.png"/>

3. SSL sites that must be inspected must be explicitly declared by going to `Proxy` -> `SSL Proxying Settings`.  Type the domain name and port 443 assuming the site is connecting to a standard SSL port.  You can also use wildcards (i.e. `*.twitter.com`, port 443)

     <img src="https://imgur.com/YXTqq93.png"/>

4. **Skip this step if you are using a simulator to test.**  If you are using a device to test, disable the proxy from being used on your desktop web browser by simply going to `Proxy` -> `Proxy Settings` and uncheck the `Enable macOS proxy` option:

     <img src="https://imgur.com/zzWkuEX.png"/>

5. Make sure to ascertain your IP address of the machine with the proxy installed.  You can go to the `Help` -> `Local IP Address` to find it:

<img src="https://imgur.com/AwbbEwA.png"/>

6. If you see SSL errors while browsing, such as the following error:

<img src="https://imgur.com/n4TdVuG.png" width="600"/>

You can either uncheck the `Enable macOS proxy` as shown in step 4 or follow the steps outlined [here](https://www.charlesproxy.com/documentation/using-charles/ssl-certificates/) to avoid the browser warning. 

***On your phone:***

1. Go to the Settings app, tap Wi-Fi, find the network you are connected to and then tap it to configure the network. 

   <img src="https://imgur.com/8KUEzr1.png"/>

   Scroll down to the HTTP Proxy setting, tap Manual. 

   Enter the IP address of your computer running Charles in the Server field, and the port Charles is running on in the Port field (usually 8888). Leave Authentication set to Off.

2. If you are on an iOS device, open Safari and go to [https://chls.pro/ssl](https://chls.pro/ssl); Safari will prompt you to install the Charles SSL certificate.  If you are using the simulator, the certificate should already be installed if you followed the previous steps.
  
3. Connect to any web site.  You need to go back to the PC to grant authorization for the device to connect:

   <img src="https://imgur.com/yuRmGRC.png">

4. Go to Settings and navigate to General > About > Certificate Trust Settings, and find the Charles Proxy certificate, and switch it on to enable full trust for it.  If you forget this step, all SSL connections will likely fail.

   <img src="https://imgur.com/k62CUwH.png"/>

5. You can start recording network traffic:

   <img src="https://imgur.com/c0q6j2j.png"/>

## References

* <https://www.charlesproxy.com/documentation/configuration/browser-and-system-configuration/>
* <https://www.charlesproxy.com/documentation/using-charles/ssl-certificates/>
