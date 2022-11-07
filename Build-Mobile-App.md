# Prerequisites

To build BookCars mobile app, you need to have the following tools installed on your machine:

* [Node.js LTS release](https://nodejs.org/en/)
* [Git](https://git-scm.com/)
* [expo-cli](https://docs.expo.dev/workflow/expo-cli/) 
* [eas-cli](https://expo.dev/eas)

Install expo-cli and eas-cli with the following command:
```
npm i -g expo-cli eas-cli
```

# Configuration

If you don't have an Expo [account](https://expo.dev), you'll need to create one to build BookCars mobile app.

* Follow this [guide](https://docs.expo.dev/push-notifications/using-fcm/) to set up BookCars mobile app to get push notifications using your own FCM credentials.

* Create an Expo Access Token from [expo.dev](https://expo.dev) (Account Settings > Access Tokens) and set api/.env BC_EXPO_ACCESS_TOKEN setting:
```
BC_EXPO_ACCESS_TOKEN = SECRET_TOKEN
```

# Instructions

* Clone the source down to your machine:
```
sudo git clone https://github.com/aelassas/bookcars.git
```

* Go to mobile folder:
```
cd ./mobile
```

## Android

To build BookCars Android app, use the following command and follow the instructions:
```
npm run build-android
```

## iOS

To build BookCars iOS app, use the following command and follow the instructions:
```
npm run build-ios
```