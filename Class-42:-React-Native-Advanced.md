## React Native Advanced

### Parts of a React App

* Two parts of a react app: 
  * The native code
  * The JavaScript code

* The native code manages, well, the native stuff. It’s written in Objective-C (iOS) or Java (Android), and you’ll rarely have to work with it and even when you do it will likely be minor work.

* Though you as an app developer rarely touch it that doesn’t mean it’s a minor piece of a React Native app — it’s a large piece of the puzzle. What React Native does is take your JavaScript and use that logic to interact with the native code. In short: React Native exposes many native APIs to us.

* The JavaScript code, on the other hand, is where you’ll spend most of your time. You use different APIs (be them core React Native or from a third party package) to interact with the underlying native implementations.

### How to Update

* OTA (over the air) - An OTA update does pretty much what it says. You send an update out, the user downloads it, and the app updates — much like the web. Typically this happens behind the scenes. OTA updates are a strong point of React Native (and other technologies like Cordova). Since we, the developers, usually write our logic in JavaScript (which doesn’t have to be compiled and installed) we can just send out a new JavaScript bundle, and once the user downloads it they have the updated logic! No waiting required.

* App store - If you don’t want to send an update OTA or you’ve made a change that requires it (more on that later), you can update via the app store. Doing so means you use the regular tools (either iTunes Connect or Google Play Developer Console) to upload a new .ipa or .apk.
When you’re doing this, you’re re-compiling the native code and re-bundling the JavaScript. You’re shipping 100% new code and you can do anything at this point. It also means you have to go through the usual review process & waiting period.

### When to Update

* OTA
  * Let’s say you’ve got all of your app logic in a src directory and your latest round of updates has only made changes inside of that directory. That means you most likely can ship that update out over the air!
  * If you’re only modifying your JavaScript or image assets, it means that information can be bundled up and shipped out over the air because all of the underlying APIs are the same as they were before, your interaction with them is the only thing that has changed.
  * A word of caution. Use this extreme flexibility with caution — you really shouldn’t be making significant changes to your app like this. You don’t want to be changing the functionality of your app by changing how things work or by adding features. Doing so can get you in trouble with Apple/Google.
  * I like to think about it in terms of SEMVER. If it’s a patch version (bug fix, minor improvement) it can go out OTA. If it’s a major or minor version change, I’m going to send it via the regular app store approval process.

* App Store
  * I already touched on one instance where you would want to go through the app store and that’s whenever you make a decently significant change in your app; even though it’s a pain to wait it’s best to play it safe and go through the normal process.
  * The other time you’ll want to go through the app store is when you make any changes to the native app (that being the ios and android directories in your project). You may be thinking you never touch those, so you never have to go through the app store…
  * But that’s not true. Just about any time you upgrade React Native you’re modifying the native project; or whenever you add a third party package and have to run react-native link. That’s a change to your native project and will require you to go through the app store to ensure everything works correctly.
  * When in doubt, go through the app store.

### Checklist to Deploy React Native to Production

* iOS
  * Create a development account with apple (this can take some time for verification so do it early — $99/year)
  * Add app icons to your app (I typically use this tool to generate all necessary sizes)
  * Add splash screens to your app (I typically use this tool to generate all necessary sizes)
  * Create a new explicit app id on developer.apple.com (this gives you more flexibility in the future rather than using a wildcard)
  * Select your explicit app id as the bundle identifier in Xcode
  * Create development and production certificates for your app (Fastlane match can help with this)
  * Create development and production provisioning profiles for your app (Fastlane match can help with this)
  * Create app in iTunes Connect
  * Upload

* Android
  * Create Google Play Developer Account ($25)
  * Add app icons to your app (I typically use this tool to generate all necessary sizes)
  * Add splash screens to your app (I typically use this tool to generate all necessary sizes)
  * Update the package name of your application
  * Generate the Signed Production APK
  * Create app in the Google Play Console
  * Upload

### Other Considerations

* Throughly test your app! Uploading a new version of your app isn’t quite as fast as it is on the web so you really want to make sure your app isn’t going to crash 😅

* Add basic offline support. A network connection isn’t guaranteed (especially if you’re targeting emerging markets) so test things on a disconnected device or at least one with a slow connection

* Spend time on your release management. I don’t automate much but I do try to make it as easy and error free as possible. Tools like Fastlane and CodePush help a ton.