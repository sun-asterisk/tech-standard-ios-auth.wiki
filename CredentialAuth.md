CredentialAuth is a Swift package that provides a simple way to handle authentication and token management.

## Features

- [Login using provided credentials](#login-using-provided-credentials)
- [Logout the user](#logout-the-user)
- [Get the current authentication token (refresh token if it expires)](#get-the-current-authentication-token-refresh-token-if-it-expires)
- [Get the current authentication token](#get-the-current-authentication-token)
- [Get the current authenticated user](#get-the-current-authenticated-user)
- [Authenticate a user using biometrics](#authenticate-a-user-using-biometrics)
- [Logs a user in using biometrics](#logs-a-user-in-using-biometrics)

## Installation

### Requirement

- iOS 13 and above
- Swift 5.7 and above

### Swift Package Manager

To install CredentialAuth using Swift Package Manager, add the following to your `Package.swift` file:

```swift
dependencies: [
    .package(url: "https://github.com/sun-asterisk/tech-standard-ios-auth", from: "1.0.0")
]
```

Select CredentialAuth package, or CredentialAuthRx package if you use RxSwift.

## Usage

### Prerequisites

Set a delegate for `CredentialAuth`:

```Swift
import CredentialAuth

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
let auth = CredentialAuth.shared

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

## Documentation

### Class diagram

```mermaid
classDiagram
    BaseAuth <|-- CredentialAuth
    CredentialAuth --> AuthToken
    CredentialAuth o-- CredentialAuthDelegate
    
    class BaseAuth {
    +SignInState state
    +SignInMethod method
    +setSignInState()
    +resetSignInState()
    +cleanUp()
    }
    
    class CredentialAuth {
    +CredentialAuthDelegate? delegate
    +Bool usingBiometrics
    +Bool canLoginWithBiometrics
    +login(credential, completion)
    +logout(credential, completion)
    +getToken(checkTokenExpiration, completion)
    +getToken()
    +getUser()
    +authenticateWithBiometrics(reason, completion)
    +loginWithBiometrics(reason, completion)
    }

    class AuthToken {
    <<interface>>
    +String accessToken
    +String refreshToken
    +Date expiredDate
    }

    class CredentialAuthDelegate {
    <<interface>>
    +login(credential, success, failure)
    +refreshToken(refreshToken, success, failure)
    +logout(credential, success, failure)
    }
```

---

### Login using provided credentials

#### Sequence diagram

```mermaid
sequenceDiagram
  participant iOSApp
  participant Server
  iOSApp->>+Server: Request: login(credential)
  break login fails
  Server-->>iOSApp: Error(code)
  iOSApp->>iOSApp: throws error
  end
  Server-->>-iOSApp: OK(token/user)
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
// Async/await
func login(credential: [String: Any]) async -> Result<Void, Error>

// Combine
func login(credential: [String: Any]) -> AnyPublisher<Void, Error>

// RxSwift
func login(credential: [String: Any]) -> Observable<Void>
```

---

### Logout the user

#### Sequence diagram

```mermaid
sequenceDiagram
  participant iOSApp
  participant Server
  iOSApp->>+Server: Request: logout(credential)
  break logout fails
  Server-->>iOSApp: Error(code)
  iOSApp->>iOSApp: throws error
  end
  Server-->>-iOSApp: OK
  iOSApp->>iOSApp: removes token/user <br/> updates sign-in state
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
// Async/await
func logout(credential: [String : Any]? = nil) async -> Result<Void, Error>

// Combine
func logout(credential: [String : Any]? = nil) -> AnyPublisher<Void, Error>

// RxSwift
func logout(credential: [String : Any]? = nil) -> Observable<Void>
```

---

### Get the current authentication token (refresh token if it expires)

#### Sequence diagram

```mermaid
sequenceDiagram
  participant iOSApp
  participant Server
  iOSApp->>iOSApp: gets the saved token
  break token not existed
  iOSApp->>iOSApp: throws error
  end
  iOSApp->>iOSApp: checks token's expiration
  alt token not expired
    iOSApp->>iOSApp: returns token
  else token expired
    iOSApp->>+Server: Request: refresh-token(refreshToken)
    break refreshing token fails
    Server-->>iOSApp: Error(code)
    iOSApp->>iOSApp: throws error
    end
    Server-->>-iOSApp: OK(token)
    iOSApp->>iOSApp: saves and returns token
  end
```

#### Declaration

```swift
func getToken(
    checkTokenExpiration: Bool = true,
    completion: @escaping (Result<AuthToken, Error>) -> Void
)
```

#### Parameters

- `checkTokenExpiration`: A boolean value that indicates whether to check the expiration of the token. If `checkTokenExpiration` is set to `false`, then the function will always call the refresh token.

- `completion`: A closure is called when the operation is complete.

#### Discussion

The purpose of the function is to retrieve the authentication token and pass the result of the operation to the caller using the completion closure. If the authentication token is available and valid, the function will pass the token to the caller as a `Result` with a value of `AuthToken`. If the authentication token is not available or has expired, the function may delegate the task of refreshing the token to another object, which would be responsible for retrieving a new token.

#### Overload methods

```swift
// Async/await
func getToken(checkTokenExpiration: Bool = true) async -> Result<AuthToken, Error>

// Combine
func getToken(checkTokenExpiration: Bool = true) -> AnyPublisher<AuthToken, Error>

// RxSwift
func getToken(checkTokenExpiration: Bool = true) -> Observable<AuthToken>
```

---

### Get the current authentication token

#### Sequence diagram

```mermaid
sequenceDiagram
  participant iOSApp
  iOSApp->>iOSApp: gets the saved token
  alt token exists
  iOSApp->>iOSApp: returns token
  else token not exists
  iOSApp->>iOSApp: returns nil
  end
```

#### Declaration

```swift
func getToken() -> AuthToken?
```

#### Return Value

An optional object conforming to the `AuthToken` protocol, return `nil` if no authentication token is available.

#### Discussion

The purpose of the function is to retrieve the authentication token, represented by a conforming type to the `AuthToken` protocol. The function returns the authentication token to the caller, which can then be used to make authenticated requests.

--- 

### Get the current authenticated user

#### Sequence diagram

```mermaid
sequenceDiagram
  participant iOSApp
  iOSApp->>iOSApp: gets the saved user
  alt user exists
  iOSApp->>iOSApp: returns user
  else user not exists
  iOSApp->>iOSApp: returns nil
  end
```

#### Declaration

```swift
func getUser() -> Codable?
```

#### Return Value

The saved user that conforms to the `Codable` protocol.

#### Discussion

The purpose of the function is to retrieve the saved user information. If a user has been saved, the function returns the saved user as an optional `Codable` object. If a user has not been saved, the function returns `nil`.

---

### Authenticate a user using biometrics
#### Declaration

```swift
func authenticateWithBiometrics(reason: String, completion: @escaping (Result<Void, Error>) -> Void)
```

#### Parameters

- `reason`: A string parameter that describes the reason for the biometric authentication request.
- `completion`: A closure parameter that takes a `Result` object as an argument. The closure will be called asynchronously with the success or failure of the authentication process.

#### Overload methods

```swift
// Async/await
func authenticateWithBiometrics(reason: String) async -> Result<Void, Error>

// Combine
func authenticateWithBiometrics(reason: String) -> AnyPublisher<Void, Error>

// RxSwift
func authenticateWithBiometrics(reason: String) -> Observable<Void>
```

---

### Logs a user in using biometrics
#### Sequence diagram

```mermaid
sequenceDiagram
  participant iOSApp
  participant Server
  iOSApp->>iOSApp: gets the saved token
  break token not exists
  iOSApp->>iOSApp: thows noAccessToken error
  end
  iOSApp->>iOSApp: authenticate with biometrics
  break authentication<br/> fails
  iOSApp->>iOSApp: throws error
  end
  iOSApp->>+Server: Request: refresh-token(refreshToken)
  break refreshing token fails
  Server-->>iOSApp: Error(code)
  iOSApp->>iOSApp: throws error
  end
  Server-->>-iOSApp: OK(token)
  iOSApp->>iOSApp: saves token <br/> updates sign-in state
```

#### Declaration
```swift
func loginWithBiometrics(
    reason: String,
    completion: ((Result<Void, Error>) -> Void)? = nil
)
```

#### Parameters
- `reason`: A string parameter that describes the reason for the biometric authentication request.
- `completion`: An optional closure that takes a `Result` object as an argument. The closure will be called asynchronously with the success or failure of the login process.

#### Overload methods

```swift
// Async/await
func loginWithBiometrics(reason: String) async -> Result<Void, Error>

// Combine
func loginWithBiometrics(reason: String) -> AnyPublisher<Void, Error>

// RxSwift
func loginWithBiometrics(reason: String) -> Observable<Void>
```