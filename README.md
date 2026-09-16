# Whisper

Whisper is a dark-themed Flutter app for sharing anonymous confessions. Users can create an account or continue as a guest, post a confession, browse the community feed as swipeable cards, and react with a like or dislike.

## Features

- Email/password authentication and anonymous ("ghost") sign-in
- Create anonymous confessions
- Swipe cards or use buttons to like and dislike confessions
- One reaction per user per confession
- Personal profile to view, edit, and delete your confessions
- Firebase-backed real-time app data with a responsive Flutter UI

## Tech stack

- [Flutter](https://flutter.dev/)
- [Firebase Authentication](https://firebase.google.com/docs/auth)
- [Cloud Firestore](https://firebase.google.com/docs/firestore)
- Firebase Hosting

## Prerequisites

- Flutter SDK compatible with Dart `^3.12.0`
- A Firebase project with Authentication and Cloud Firestore enabled
- Firebase CLI, if deploying Firestore rules or the web build

## Run locally

1. Fetch the project dependencies:

   ```bash
   flutter pub get
   ```

2. Configure Firebase for your own project if needed. The app initializes Firebase from `lib/firebase_options.dart`; regenerate that file with FlutterFire when using a different Firebase project:

   ```bash
   dart pub global activate flutterfire_cli
   flutterfire configure
   ```

3. In Firebase Authentication, enable:

   - Email/Password
   - Anonymous

4. Start the app on a connected device, simulator, or browser:

   ```bash
   flutter run
   ```

## Firestore data model

### `confessions/{confessionId}`

| Field | Type | Description |
| --- | --- | --- |
| `text` | string | The confession content |
| `authorId` | string | Firebase Authentication UID of the author |
| `likes` | number | Total positive reactions |
| `dislikes` | number | Total negative reactions |
| `createdAt` | timestamp | Server-generated creation time |

### `users/{userId}/interactions/{confessionId}`

This per-user subcollection records a user's reaction so the feed can exclude confessions they have already seen and prevent duplicate reactions.

## Deploy

Build the Flutter web app, then deploy it with Firebase:

```bash
flutter build web
firebase deploy --only firestore:rules,firestore:indexes
firebase deploy --only hosting
```

`firebase.json` deploys the `public/` directory. If you want to deploy Flutter's default build output (`build/web`), update the `hosting.public` setting before deploying.

## Security note

The current `firestore.rules` file contains Firebase's temporary development rule, which permits all reads and writes only until **2026-06-26**. Replace it with production rules that validate authenticated access and ownership before deploying a live app.

## Project structure

```text
lib/
  app.dart                 # Auth-aware application shell
  main.dart                # Firebase initialization and entry point
  models/confession.dart   # Firestore confession model
  screens/                 # Login, feed, compose, and profile screens
  theme/                   # App colors and Material theme
firestore.rules            # Firestore security rules
firebase.json              # Firebase Hosting and Firestore configuration
```
