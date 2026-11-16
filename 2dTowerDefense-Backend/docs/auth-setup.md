# Authentication setup

## Firebase project
- Project: `2dTower`
- iOS app bundle ID: `cs.-DGame`

## Sign-in providers (Authentication > Sign-in method)
- Email/Password: enabled
- Google: enabled
- Apple: enabled in Firebase, but not used in the app (needs a paid Apple Developer account)

## How the app connects
1. The iOS app contains `GoogleService-Info.plist`, downloaded from the Firebase project settings. It links the app to this project.
2. `FirebaseApp.configure()` runs at launch (AppDelegate).
3. Email/password and Google sign-in go through `AuthManager`. Firebase keeps the session, so players stay signed in after restarting the app.
4. Google sign-in returns to the app through a URL scheme set in the app's Info.plist (the `REVERSED_CLIENT_ID` from the plist).

## How to test
1. Create an account with an email and password (6+ characters). You should reach the main menu.
2. Relaunch the app. It should skip the login screen.
3. Sign in with Google.
4. Settings > Sign out returns to the login screen.
5. Check Authentication > Users in the Firebase console for the accounts.

Do not commit `GoogleService-Info.plist` to this repo; it lives in the front end project.
