1. Checkout [noosphere](https://github.com/subconsciousnetwork/noosphere)
2. Download a `LibNoosphere.xcframework` and place in checkout directory
    - From a Github Actions run, e.g. https://github.com/subconsciousnetwork/noosphere/actions/runs/6150808837?pr=623
        - Github Actions produce a `libnoosphere_apple_framework.zip`. Unzip the contents, containing only `libnoosphere-apple-xcframework.zip`. The `LibNoosphere.xcframework` is inside here.
3. In your `noosphere` checkout, update `Package.swift` to change `LibNoosphere`'s binaryTarget
    - remove the `"checksum"` and `"url"` entries.
    - add a `"path"` entry to either the zip containing the xcframework, or the xcframework itself:
        - `"path": "libnoosphere-apple-xcframework.zip"`
        - `"path": "LibNoosphere.xcframework"`
4. Remove the remote source for noosphere
    - edit the `project.pbxproj`
5. Add your local checkout as a local package
    * <img width="416" alt="image" src="https://github.com/subconsciousnetwork/subconscious/assets/5009316/a78f1de7-c30d-42ec-9b07-917ca0124d98">
    * <img width="1134" alt="image" src="https://github.com/subconsciousnetwork/subconscious/assets/5009316/7a45dfc7-aa4a-41c0-aa26-b0f6ddf537de">

6. Go to the Subconscious target -> Build Phases -> Link Binary with Libraries and add SwiftNoosphere to that list
    * <img width="1756" alt="image" src="https://github.com/subconsciousnetwork/subconscious/assets/5009316/0aabed25-28a1-480e-8abd-f7c95f48fab1">
