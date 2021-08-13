# Beam iOS SDK - Quickstart Guide
## What's Beam?

The Beam SDK enables brands to connect with their customers over shared values, not transactional discounts, to build stronger loyalty. Our carbon offset integration achieves this by allowing customers to (a) choose how the brand will offset the carbon from each purchase, and (b) track the tangible environmental outcomes achieved through the selected method of offsetting towards meaningful goals. Customers love that they have a free way to tangibly make an impact in the fight against climate change and feel a deeper connection to brands who've helped them do so, resulting in higher purchase frequency and average order value.

## Support
* Please feel free to reach out regarding any issues or feedback about the iOS SDK -  <alex@beamimpact.com>

## Getting Started
1. Add the Beam iOS SDK to your project.
```Swift
pod 'BeamKit', :git => 'https://github.com/vivekah/beam-ios-sdk.git'
```

2. Initialize the BeamSDKManager in your AppDelegate or SceneDelegate, this is necessary to set up the SDK as soon as possible.
```Swift
      let  manager = BKManager(with: "publickey.privatekey", // API Key Here
                  environment: .staging, // Environment
                  logLevel: .info,
                  options: options)
```
Note: See [Option Keys](https://github.com/vivekah/beam-ios-sdk-documentation/wiki/Option-Keys)

3. Register your user with Beam, in order to retrieve their Beam UID.
```Swift
      manager?.registerUser(id: nil, info: ["BeamUserEmailKey": "alex@beamimpact.com"]) { userID, error in
              // store Beam UID or handle error
      }
```
4. See our [Use Case Summary](https://github.com/vivekah/beam-ios-sdk-documentation/wiki/Use-Case-Summary) for more

## User Deletion 
If called with a nil userID, Beam will deregister the currently registered user.
```Swift
      manager?.deregisterUser(id: String?, hard: Bool = false) { error in
              // handle error
      }
```