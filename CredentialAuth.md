CredentialAuth is a Swift package that provides a simple way to handle authentication and token management.

## Features

- [Login using provided credentials](https://github.com/sun-asterisk/tech-standard-ios-auth/wiki/CredentialAuth#login-using-provided-credentials)
- [Logout the user](https://github.com/sun-asterisk/tech-standard-ios-auth/wiki/CredentialAuth#logout-the-user)
- Get the current authentication token (refresh token if it expires)
- Get the current authenticated user

```mermaid
classDiagram
    BaseAuth <|-- CredentialAuth
    
    class BaseAuth {
    +SignInState state
    +SignInMethod method
    +resetSignInState()
    +cleanUp()
    }
    
    class CredentialAuth {
    +CredentialAuthDelegate? delegate
    +login()
    +logout()
    +getToken()
    +getUser()
    }

```

## Installation

To install CredentialAuth using Swift Package Manager, add the following to your `Package.swift` file:

```Swift
dependencies: [
    .package(url: "https://github.com/<username>/CredentialAuth.git", from: "1.0.0")
]
```

In case of using RxSwift:

```Swift
dependencies: [
    .package(url: "https://github.com/<username>/CredentialAuthRx.git", from: "1.0.0")
]
```

## Usage

### Config delegate

Set a delegate for CredentialAuth:

```Swift
final class AppDelegate: NSObject, UIApplicationDelegate {
    
    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]? = nil
    ) -> Bool {
        // Credential
        CredentialAuth.shared.delegate = self
        
        return true
    }
}

extension AppDelegate: CredentialAuthDelegate {
    func login(credential: [String : Any],
               success: @escaping (Token, User?) -> Void,
               failure: @escaping (Error) -> Void) {

    }
    
    func logout(credential: [String : Any]?, success: (() -> Void)?, failure: ((Error) -> Void)?) {

    }
    
    func refreshToken(refreshToken: String, success: @escaping (Token) -> Void, failure: @escaping (Error) -> Void) {

    }
}
```

### Example

Here's an example of how to use the CredentialAuth package:

```Swift
import CredentialAuth

// initialize CredentialAuth
let auth = CredentialAuth()

// Login the user
auth.login(credential: ["username": "user", "password": "pass"]) { (result) in
    switch result {
    case .success:
        print("Login successful")
    case .failure(let error):
        print("Login failed with error: \(error)")
    }
}

// Get the token
if let token = auth.getToken() {
    print("Token: \(token)")
}

// Get the authenticated user
if let user = auth.getUser() {
    print("User: \(user)")
}

// Logout the user
auth.logout() { (result) in
    switch result {
    case .success:
        print("Logout successful")
    case .failure(let error):
        print("Logout failed with error: \(error)")
    }
}
```

## Methods

### Login using provided credentials

#### Diagrams

```mermaid
sequenceDiagram
  participant iOSApp
  participant Server
  iOSApp->>+Server: sends login request
  Server-->>-iOSApp: sends response with token/user
  iOSApp->>iOSApp: saves token/user <br/> updates sign-in state
```

#### Declaration

```swift
func login(credential: [String : Any], completion: ((Result<Void, Error>) -> Void)? = nil)
```

#### Parameters
- `credential`: A dictionary with a `String` key and an `Any` value, which represents the user’s credentials for authentication.
- `completion`: An optional closure is called when the operation is complete.

#### Discussion
The purpose of the function is to perform the login process using the provided credentials. If the authentication is successful, the completion closure will be called with a `Result` that has a `Void` value, indicating that the operation was successful. If the authentication fails, the completion closure will be called with a `Result` that has an `Error` value, indicating that the operation failed and providing information about the failure.

The `completion` closure is optional and can be omitted if the caller does not need to be notified of the result of the authentication request.

#### Overload methods

```swift
func login(credential: [String: Any]) async -> Result<Void, Error>
func login(credential: [String: Any]) -> AnyPublisher<Void, Error>
func login(credential: [String: Any]) -> Observable<Void>
```

---

### Logout the user

#### Diagrams

```mermaid
sequenceDiagram
  participant iOSApp
  participant Server
  iOSApp->>+Server: sends logout request
  Server-->>-iOSApp: sends response
  iOSApp->>iOSApp: removes token/user <br/> updates sign-out state
```

#### Declaration

```swift
func logout(credential: [String : Any]? = nil, completion: ((Result<Void, Error>) -> Void)? = nil)
```

#### Return Value

An `AnyPublisher` object, which emits value that indicates the success or failure of the logout operation.

#### Parameters

`credential`: An optional dictionary with a `String` key and an `Any` value, which represents the user’s credentials for logging out.

#### Discussion

The purpose of the function is to perform the logout process. If the logout is successful, the function will return with a `Result` that has a `Void` value, indicating that the operation was successful. If the logout fails, the function will return with a `Result` that has an `Error` value, indicating that the operation failed and providing information about the failure.

#### Overload methods

```swift
func logout(credential: [String : Any]? = nil) async -> Result<Void, Error>
func logout(credential: [String : Any]? = nil) -> AnyPublisher<Void, Error>
func logout(credential: [String : Any]? = nil) -> Observable<Void>
```