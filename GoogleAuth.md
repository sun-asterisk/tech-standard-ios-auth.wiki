GoogleAuth is a convenient and secure way to sign in to your iOS application using Google credentials. This library is built on top of FirebaseAuth and the Google Sign-In SDK for iOS.

## Features

- Restores the previous sign-in session
- Signs the user in with Google and Firebase Auth
- Signs the user in with Google
- Sign out Google and Firebase Auth

## Installation

### Requirement

- iOS 13 and above
- Swift 5.7 and above

### Swift Package Manager

You can install GoogleAuth using Swift Package Manager by adding the following dependency to your `Package.swift` file:

```Swift
.package(url: "https://github.com/{username}/GoogleAuth.git", from: "1.0.0")
```

In case of using RxSwift:

```Swift
.package(url: "https://github.com/{username}/GoogleAuthRx.git", from: "1.0.0")
```

## Usage

### Prerequisites

- [Configure your Firebase project](https://firebase.google.com/docs/ios/setup)
- [Get started with Google Sign-In for iOS](https://developers.google.com/identity/sign-in/ios/start-integrating)

### Example

```Swift
import GoogleAuth

// Initiate the sign-in process
GoogleAuth.shared.signIn(presentingViewController: self) { result in
    switch result {
    case .success(let user):
        // The user is signed in successfully. The user object contains information about the signed-in user.
    case .failure(let error):
        // An error occurred during the sign-in process.
    }
}

// Restores the previous sign-in session
GoogleAuth.shared.restorePreviousSignIn { result in
    switch result {
    case .success(let user):
        // User has already signed in before
        // You can use the user object to get their details
        print("Welcome back, \(user.profile?.name ?? "User")!")
        // Perform any necessary actions with the signed-in user
    case .failure(let error):
        // User has not signed in before
        print("Please sign in.")
    }
}
```

## Documentation

### Class diagram

---

### Restores the previous sign-in session

---

### Signs the user in with Google and Firebase Auth

---

### Signs the user in with Google

---

### Sign out Google and Firebase Auth