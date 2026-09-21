# Push Notifications Integration with OneSignal

This guide describes the steps required to integrate push notifications into the Esmorga mobile applications using OneSignal.

## Architecture

```mermaid
flowchart LR
  subgraph backendLayer[Esmorga]
    direction TB
    backend[Mobile Backend]
  end

  oneSignal[OneSignal]

  subgraph providers[Push Providers]
    direction TB
    fcm[Firebase Cloud Messaging]
    apns[Apple Push Notification service]
  end

  subgraph mobileApps[Mobile Apps]
    direction TB
    subgraph androidApp[Android]
      direction TB
      android[Android App] --> androidSdk[OneSignal SDK]
    end
    subgraph iosApp[iOS]
      direction TB
      ios[iOS App] --> iosSdk[OneSignal SDK]
    end
  end

  android <--> |API requests| backend
  ios <--> |API requests| backend
  backend -->|Send notification| oneSignal
  oneSignal --> fcm
  oneSignal --> apns
  fcm -->|Deliver push| androidSdk
  apns -->|Deliver push| iosSdk
  androidSdk -.->|Initialise and register| oneSignal
  iosSdk -.->|Initialise and register| oneSignal
```

## Prerequisites

- A OneSignal account and application
- A Firebase project for Android
- An Apple Developer account for iOS
- The OneSignal SDK integrated into each mobile application
- Access to the OneSignal REST API for backend-triggered notifications

## OneSignal Application

Create or select the OneSignal application that will be used by Esmorga.

The OneSignal App ID must be added to each mobile application. The REST API key must only be used by trusted backend services and must never be embedded in a mobile application.

```env
ONESIGNAL_APP_ID=<one-signal-app-id>
ONESIGNAL_REST_API_KEY=<one-signal-rest-api-key>
```

> ⚠️ **Caution**
> Never commit OneSignal API keys, Firebase service-account files, or APNs authentication keys to Git.

---

# Android Setup

## 1. Create or Select the Firebase Project

Create or select the Firebase project used by Esmorga.

Example:

```text
esmorga-b5002
```

## 2. Register the Android Application

Register the Android application in Firebase using the package name configured in the application.

Example:

```text
com.mobilestudio.esmorga
```

Download `google-services.json` and add it to the Android application as required by its build configuration.

> ℹ️ **Note**
> `google-services.json` is used by the Android application. It is different from the Firebase service-account JSON uploaded to OneSignal.

## 3. Enable Firebase Cloud Messaging

In the Firebase Console, navigate to:

```text
Project settings
└── Cloud Messaging
```

Verify that the Firebase Cloud Messaging API is enabled.

## 4. Generate a Firebase Service-Account Key

In the Firebase Console, navigate to:

```text
Project settings
└── Service accounts
    └── Firebase Admin SDK
        └── Generate new private key
```

Firebase downloads a JSON file similar to:

```text
esmorga-b5002-firebase-adminsdk-xxxxx.json
```

## 5. Configure Android in OneSignal

In OneSignal, navigate to:

```text
Settings
└── Push & In-App
    └── Platforms
        └── Google Android (FCM)
```

Upload the Firebase service-account JSON file and save the configuration.

> ⚠️ **Caution**
> The service-account JSON contains a private key. Do not add it to the application, upload it to a GitHub repository, or share it through an issue.

## 6. Add and Initialise the OneSignal SDK

Add the OneSignal SDK to the Android application following the SDK instructions for the framework in use.

Example initialisation:

```kotlin
OneSignal.initWithContext(this, BuildConfig.ONESIGNAL_APP_ID)
```

Request notification permission where required by the supported Android version.

## 7. Verify Android Registration

1. Install and open the application on a physical Android device.
2. Accept the notification permission request, if shown.
3. Open the OneSignal dashboard.
4. Navigate to **Audience → Subscriptions**.
5. Verify that the Android subscription appears.
6. Send a test notification from the OneSignal dashboard.

---

# iOS Setup

## 1. Enable Push Notifications for the App ID

In the Apple Developer portal, navigate to:

```text
Certificates, Identifiers & Profiles
└── Identifiers
    └── com.mobilestudio.esmorga
```

Enable the following capability:

```text
Push Notifications
```

Save the App ID configuration.

## 2. Create a Dedicated APNs Authentication Key

An Apple Developer Account Holder or Administrator must create a new key.

Navigate to:

```text
Certificates, Identifiers & Profiles
└── Keys
    └── Create a key
```

Configure the key as follows:

```text
Name: Esmorga OneSignal APNs
Capability: Apple Push Notifications service (APNs)
```

Register the key and download the `.p8` file.

Example:

```text
AuthKey_<KEY_ID>.p8
```

> [!IMPORTANT]
> The `.p8` file can only be downloaded when the key is created. Store it securely.

For Esmorga, create a dedicated APNs key rather than reusing an existing key.

## 3. Collect the APNs Configuration

The following values are required:

```text
Bundle ID: com.mobilestudio.esmorga
Key ID: <apple-key-id>
Team ID: <apple-team-id>
APNs authentication key: AuthKey_<KEY_ID>.p8
```

The APNs key, Key ID, Team ID, and Bundle ID must belong to the same Apple Developer team.

## 4. Configure iOS in OneSignal

In OneSignal, navigate to:

```text
Settings
└── Push & In-App
    └── Platforms
        └── Apple iOS (APNs)
```

Select APNs token-based authentication and provide:

- The `.p8` file
- The Key ID
- The Team ID
- The Bundle ID

Use the following Bundle ID:

```text
com.mobilestudio.esmorga
```

Save the configuration.

## 5. Troubleshoot APNs Credential Validation

If OneSignal displays the following error:

```text
We were unable to validate the key with the information provided.
```

Verify that:

- The Bundle ID is exactly `com.mobilestudio.esmorga`.
- The Key ID belongs to the uploaded `.p8` file.
- The Team ID belongs to the Apple Developer team that owns the App ID.
- The APNs key was created under that same Apple Developer team.
- The uploaded file is the original, unmodified `.p8` file.
- The Push Notifications capability is enabled for the App ID.
- No leading or trailing spaces were included in the values.

## 6. Enable Xcode Capabilities

For the iOS application target, navigate to:

```text
Signing & Capabilities
└── + Capability
    └── Push Notifications
```

Also enable:

```text
Background Modes
└── Remote notifications
```

If signing is managed automatically, allow Xcode to update the provisioning configuration after enabling the capabilities.

## 7. Add and Initialise the OneSignal SDK

Add the OneSignal SDK to the iOS application following the SDK instructions for the framework in use.

Initialise OneSignal using the OneSignal App ID and request notification permission from the user.

## 8. Verify iOS Registration

1. Install and run the application on a physical iPhone.
2. Accept the notification permission request.
3. Open the OneSignal dashboard.
4. Navigate to **Audience → Subscriptions**.
5. Verify that the iOS subscription appears.
6. Send a test notification directly from the OneSignal dashboard.

> ℹ️ **Note**
> Sending the first test notification from the OneSignal dashboard avoids introducing the backend as an additional source of errors during initial validation.

---

# Environment Segmentation

For the current prototype, Esmorga can use:

- One Firebase project
- One OneSignal application
- One Apple App ID
- One APNs authentication key
- Environment tags to distinguish QA and production installations

Each application should assign its environment after OneSignal initialisation.

Recommended tags:

```text
environment = qa | prod
platform = android | ios
version = <application-version>
```

## Android Example

Define the environment through product flavours or build configuration.

```kotlin
OneSignal.User.addTags(
    mapOf(
        "environment" to BuildConfig.APP_ENV,
        "platform" to "android",
        "version" to BuildConfig.VERSION_NAME
    )
)
```

## iOS Example

Define the environment using the build configuration or an `.xcconfig` value.

```swift
OneSignal.User.addTags([
    "environment": AppConfiguration.environment,
    "platform": "ios",
    "version": Bundle.main.appVersion
])
```

## Flutter Example

Prefer an explicit build-time environment value instead of deriving QA or production solely from debug or release mode.

```dart
const environment = String.fromEnvironment(
  'APP_ENV',
  defaultValue: 'qa',
);

OneSignal.User.addTags({
  'environment': environment,
  'platform': Platform.isIOS ? 'ios' : 'android',
});
```

Example build commands:

```bash
flutter run --dart-define=APP_ENV=qa
flutter build appbundle --dart-define=APP_ENV=prod
flutter build ipa --dart-define=APP_ENV=prod
```

> [!WARNING]
> Debug and release modes are not necessarily equivalent to QA and production. Use an explicit environment configuration where possible.

---

# Sending Test Notifications

During initial integration, send notifications directly from the OneSignal dashboard:

```text
OneSignal
└── Messages
    └── New Push
```

Recommended validation order:

1. Confirm that the device appears under **Audience → Subscriptions**.
2. Send a notification to a specific test subscription.
3. Send a notification to the `environment = qa` segment.
4. Verify foreground, background, and terminated application behaviour.
5. Verify notification-tap handling.
6. Integrate backend-triggered notifications only after dashboard tests succeed.

---

# Backend Integration

Notifications can be sent from the Node.js backend through the OneSignal REST API.

## Configuration

Store the OneSignal credentials as backend environment variables:

```env
ONESIGNAL_APP_ID=<one-signal-app-id>
ONESIGNAL_REST_API_KEY=<one-signal-rest-api-key>
APP_ENV=qa
```

The REST API key must remain on the backend.

## Example Notification Service

The exact OneSignal API request should follow the current OneSignal REST API documentation. A typical service should:

1. Receive a notification command from the application layer.
2. Build the OneSignal request.
3. Restrict recipients using an environment tag or user alias.
4. Call OneSignal using the REST API key.
5. Log the resulting OneSignal notification identifier.
6. Handle and report API errors without exposing credentials.

Install Axios in the backend service:

```bash
npm install axios
```

Example implementation:

```javascript
const axios = require('axios');

export class NotificationService {
  constructor({ appId, apiKey, environment }) {
    this.appId = appId;
    this.apiKey = apiKey;
    this.environment = environment;
  }

  async sendNewEventNotification(event) {
    const payload = {
      app_id: this.appId,
      headings: {
        en: 'New event',
      },
      contents: {
        en: event.name,
      },
      filters: [
        {
          field: 'tag',
          key: 'environment',
          relation: '=',
          value: this.environment,
        },
      ],
      data: {
        type: 'event-created',
        eventId: event.id,
      },
    };

    const notificationId = await this.send(payload);
    console.info('OneSignal notification sent', { notificationId, eventId: event.id });
    return notificationId;
  }

  async send(payload) {
    try {
      const response = await axios.post(
        'https://api.onesignal.com/notifications',
        payload,
        {
          headers: {
            Authorization: `Key ${this.apiKey}`,
            'Content-Type': 'application/json',
          },
        },
      );

      return response.data.id;
    } catch (error) {
      console.error('Unable to send OneSignal notification', {
        status: error.response?.status,
        response: error.response?.data,
      });
      throw error;
    }
  }
}
```

Create the service using backend configuration. The `APP_ENV` value must match the `environment` tag set by the mobile applications:

```javascript
const notificationService = new NotificationService({
  appId: process.env.ONESIGNAL_APP_ID,
  apiKey: process.env.ONESIGNAL_REST_API_KEY,
  environment: process.env.APP_ENV,
});

await notificationService.sendNewEventNotification(event);
```

## Suggested Application Flow

```mermaid
flowchart TD
  createEvent[Create Event] --> validateRequest[Validate Request]
  validateRequest --> persistEvent[Persist Event]
  persistEvent --> publishCommand[Publish Notification Command]
  publishCommand --> notificationService[Notification Service]
  notificationService --> oneSignal[OneSignal REST API]
  oneSignal --> fcm[FCM]
  oneSignal --> apns[APNs]
```

Potential notification use cases include:

- Event created
- Event updated
- Event cancelled
- Event reminder
- Event-registration confirmation

For non-critical prototype notifications, a failure to send a push should normally not roll back an event that was successfully persisted. The backend should record the failure so that it can be investigated.

---

# User Targeting

Environment tags are suitable for prototype broadcasts and QA segmentation.

For user-specific notifications, associate the authenticated application user with a OneSignal external identifier after login. The backend can then target that identifier instead of relying only on tags.

Example use cases:

- Registration confirmed for a specific user
- Event created by a host the user follows
- Reminder for an event the user joined

Do not use email addresses, access tokens, or other sensitive values as public tags.

---

# Security Considerations

## Secrets

The following files and values are secrets:

```text
Firebase service-account JSON
APNs .p8 authentication key
OneSignal REST API key
```

They must:

- Never be committed to Git
- Never be embedded in a mobile application
- Never be attached to GitHub issues or pull requests
- Be stored in an approved secret-management system
- Be rotated or revoked if exposed

## Recommended `.gitignore` Entries

```gitignore
# Firebase service-account credentials
*firebase-adminsdk*.json
service-account*.json

# Apple APNs authentication keys
AuthKey_*.p8

# Local environment variables
.env
.env.*
!.env.example
```

> ℹ️ **Note**
> Ignore rules reduce accidental commits, but they are not a replacement for secure secret storage.

## Least Privilege

For the current prototype, the default Firebase Admin SDK service account may be acceptable for accelerating the test drive.

Before production use:

- Create a dedicated Firebase or Google Cloud service account for OneSignal.
- Grant only the permissions required for FCM.
- Review the APNs key scope.
- Separate QA and production credentials.
- Define a credential-rotation and revocation process.

---

# Prototype Recommendation

For the current Esmorga test drive, use:

- One OneSignal application
- One Firebase project
- One Apple App ID: `com.mobilestudio.esmorga`
- One dedicated APNs authentication key for Esmorga
- Environment tags: `qa` and `prod`
- Manual dashboard notifications for initial validation
- Backend notifications after mobile delivery is verified

Before onboarding real production users, consider splitting QA and production into separate OneSignal applications, Firebase projects, Apple App IDs, credentials, and secret stores.

---

# Validation Checklist

## Android

- [ ] Android application registered in Firebase
- [ ] Firebase Cloud Messaging enabled
- [ ] Firebase service-account JSON generated
- [ ] Firebase credentials uploaded to OneSignal
- [ ] OneSignal SDK integrated
- [ ] Notification permission handled
- [ ] Device visible in OneSignal
- [ ] Dashboard test notification received

## iOS

- [ ] App ID is `com.mobilestudio.esmorga`
- [ ] Push Notifications enabled for the App ID
- [ ] Dedicated APNs `.p8` key created
- [ ] Key ID collected
- [ ] Team ID collected
- [ ] APNs credentials uploaded to OneSignal
- [ ] Push Notifications capability enabled in Xcode
- [ ] Background remote notifications enabled
- [ ] OneSignal SDK integrated
- [ ] Notification permission handled
- [ ] Physical iPhone visible in OneSignal
- [ ] Dashboard test notification received

## Environment and Backend

- [ ] QA builds assign `environment = qa`
- [ ] Production builds assign `environment = prod`
- [ ] OneSignal REST API key stored only on the backend
- [ ] Backend targets the correct environment
- [ ] Notification payload contains the required navigation data
- [ ] Push failures are logged
- [ ] No credentials are committed to Git