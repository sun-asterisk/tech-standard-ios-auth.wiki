GoogleAuth is a convenient and secure way to sign in to your iOS application using Google credentials. This library is built on top of FirebaseAuth and the Google Sign-In SDK for iOS.

## Features

- [Restores the previous sign-in session](https://github.com/sun-asterisk/tech-standard-ios-auth/wiki/GoogleAuth#restores-the-previous-sign-in-session)
- [Signs the user in with Google and Firebase Auth](https://github.com/sun-asterisk/tech-standard-ios-auth/wiki/GoogleAuth#signs-the-user-in-with-google-and-firebase-auth)
- [Signs the user in with Google](https://github.com/sun-asterisk/tech-standard-ios-auth/wiki/GoogleAuth#signs-the-user-in-with-google)
- [Sign out Google and Firebase Auth](https://github.com/sun-asterisk/tech-standard-ios-auth/wiki/GoogleAuth#sign-out-google-and-firebase-auth)

## Installation

### Requirement

- iOS 13 and above
- Swift 5.7 and above

### Swift Package Manager

To install GoogleAuth using Swift Package Manager, add the following to your `Package.swift` file:

```swift
dependencies: [
    .package(url: "https://github.com/sun-asterisk/tech-standard-ios-auth", from: "1.0.0")
]
```

Select GoogleAuth package, or GoogleAuthRx package if you use RxSwift.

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

// Sign out
if let error = GoogleAuth.shared.signOut() {
    print("Failed to sign out: \(error)")
} else {
    print("Successfully signed out")
}
```

## Documentation

### Class diagram

```mermaid
    classDiagram
    BaseAuth <|-- GoogleAuth
    
    class BaseAuth {
    +SignInState state
    +SignInMethod method
    +setSignInState()
    +resetSignInState()
    +cleanUp()
    }

    class GoogleAuth {
    +AuthCredential? credential
    +GIDGoogleUser? currentUser
    +restorePreviousSignIn(completion)
    +signIn(presentingViewController, completion)
    +signOut()
    }
```

---

### Restores the previous sign-in session

### Sequence diagram

```mermaid
sequenceDiagram
  participant iOSApp
  participant Google
  iOSApp->>+ Google: Request: restore-previous-sign-in
  break restoring fails
  Google-->>iOSApp: Error(code)
  iOSApp->>iOSApp: throws error
  end
  Google-->>-iOSApp: OK(user)
  iOSApp->>iOSApp: updates sign-in state <br/> returns user
```

#### Declaration

```swift
func restorePreviousSignIn(completion: ((Result<GIDGoogleUser, Error>) -> Void)? = nil)
```

#### Parameters

`completion`: A closure that will be called with the result of the restore attempt. The closure takes in a `Result` type, which can either be a `GIDGoogleUser` on success or an `Error` on failure.

#### Discussion

This function can be used to restore a previous sign-in session for a user, and it provides a mechanism for handling both successful and failed restore attempts using a closure-based API.

#### Overload methods

```swift
// Async/await
func restorePreviousSignIn() async -> Result<GIDGoogleUser, Error>

// Combine
func restorePreviousSignIn() -> AnyPublisher<GIDGoogleUser, Error>

// RxSwift
func restorePreviousSignIn() -> Observable<GIDGoogleUser>
```

---

### Signs the user in with Google and Firebase Auth

### Sequence diagram

```mermaid
sequenceDiagram
  participant iOSApp
  participant Google
  participant Firebase
  iOSApp->>iOSApp: checks if Google has previous sign in
  alt having previous sign in
  iOSApp->>+ Google: Request: restore-previous-sign-in
  break restoring fails
  Google-->>iOSApp: Error(code)
  iOSApp->>iOSApp: throws error
  end
  Google-->>-iOSApp: OK(user)
  else
  iOSApp->>+ Google: Request: sign-in
  break signing in fails
  Google-->>iOSApp: Error(code)
  iOSApp->>iOSApp: throws error
  end
  Google-->>-iOSApp: OK(user)
  end
  iOSApp->>iOSApp: creates credential from user
  iOSApp->>+ Firebase: Request: sign-in(credential)
  break signing in fails
  Firebase-->>iOSApp: Error(code)
  iOSApp->>iOSApp: signs out Google <br/> throws error
  end
  Firebase-->>-iOSApp: OK(result)
  iOSApp->>iOSApp: updates sign-in state <br/> returns result and user
```

#### Declaration

```swift
func signIn(
    presentingViewController: UIViewController? = nil,
    completion: ((Result<(AuthDataResult?, GIDGoogleUser?), Error>) -> Void)? = nil
)
```

#### Parameters

- `presentingViewController`: The view controller to present the sign-in view controller from.

- `completion`: A closure that will be called with the result of the sign-in attempt. The closure takes in a `Result` type, which can either be a tuple of `(AuthDataResult?, GIDGoogleUser?)` on success or an `Error` on failure.

#### Discussion

This function can be used to sign in a user with Google and Firebase Auth, and provides a mechanism for handling both successful and failed sign-in attempts using a closure-based API. Additionally, it also allows for presenting the sign-in view controller if needed.

#### Overload methods

```swift
// Async/await
func signIn(presentingViewController: UIViewController? = nil) async -> Result<(AuthDataResult?, GIDGoogleUser?), Error>

// Combine
func signIn(presentingViewController: UIViewController? = nil) -> AnyPublisher<(AuthDataResult?, GIDGoogleUser?), Error>

// RxSwift
func signIn(presentingViewController: UIViewController? = nil) -> Observable<(AuthDataResult?, GIDGoogleUser?)>
```

---

### Signs the user in with Google

### Sequence diagram

```mermaid
sequenceDiagram
  participant iOSApp
  participant Google
  iOSApp->>iOSApp: checks if Google has previous sign in
  alt having previous sign in
  iOSApp->>+ Google: Request: restore-previous-sign-in
  break restoring fails
  Google-->>iOSApp: Error(code)
  iOSApp->>iOSApp: throws error
  end
  Google-->>-iOSApp: OK(user)
  else
  iOSApp->>+ Google: Request: sign-in
  break sigining fails
  Google-->>iOSApp: Error(code)
  iOSApp->>iOSApp: throws error
  end
  Google-->>-iOSApp: OK(user)
  end
  iOSApp->>iOSApp: updates sign-in state <br/> returns user
```

#### Declaration

```swift
func signIn(
    presentingViewController: UIViewController? = nil,
    completion: ((Result<GIDGoogleUser?, Error>) -> Void)? = nil
)
```

#### Parameters

- `presentingViewController`: The view controller to present the sign-in view controller from.

- `completion`: A closure that will be called with the result of the sign-in attempt. The closure takes in a `Result` type, which can either be a `GIDGoogleUser` on success or an `Error` on failure.

#### Discussion

This function can be used to sign in a user with Google Sign-In, and provides a mechanism for handling both successful and failed sign-in attempts using a closure-based API. Additionally, it also allows for presenting the sign-in view controller if needed.

#### Overload methods

```swift
// Async/await
func signIn(presentingViewController: UIViewController? = nil) async -> Result<GIDGoogleUser?, Error>

// Combine
func signIn(presentingViewController: UIViewController? = nil) -> AnyPublisher<GIDGoogleUser?, Error>

// RxSwift
func signIn(presentingViewController: UIViewController? = nil) -> Observable<GIDGoogleUser?>
```

---

### Sign out Google and Firebase Auth

### Sequence diagram

```mermaid
sequenceDiagram
  participant iOSApp
  alt using Firebase
  iOSApp->>iOSApp: signs out Firebase
  break sign-out fails
  iOSApp->>iOSApp: returns error
  end
  iOSApp->>iOSApp: signs out Google <br/> returns nil
  else 
  iOSApp->>iOSApp: signs out Google <br/> returns nil
  end
```

#### Declaration

```swift
func signOut() -> Error?
```

#### Return Value

An error if there was a problem signing out, or `nil` if the sign-out was successful.

#### Discussion

This function is to provide a simple mechanism for signing out a user from both Google and Firebase Auth. This can be useful in scenarios where a user wants to log out of an application or switch to a different account.