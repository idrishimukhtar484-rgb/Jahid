# FB Clone - Module 1 (Auth + Project Setup)

## Kya bana hai is module me
- Login screen (Firebase Email/Password Auth)
- Signup screen (creates auth user + saves profile to Realtime DB under `users/{uid}`)
- Main/Feed placeholder screen (auto-loads after login, shows welcome message)
- Dark/neon theme (cyan + purple, matches tumhare baaki projects)

## Setup steps (IMPORTANT - pehle ye karo)

### 1. Firebase project banao
1. https://console.firebase.google.com pe jao -> Add Project
2. Project banne ke baad "Add app" -> Android
3. Package name: `com.example.fbclone`
4. `google-services.json` file download karo
5. Us file ko `FBClone/app/` folder me daal do (root of app module, build.gradle ke bagal me)

### 2. Firebase console me enable karo
- Authentication -> Sign-in method -> Email/Password -> Enable
- Realtime Database -> Create Database -> Start in test mode (baad me rules tight karenge)

### 3. Termux me build karo
```bash
pkg update && pkg upgrade
pkg install openjdk-17 gradle git
cd FBClone
chmod +x gradlew    # agar gradlew wrapper nahi hai, "gradle wrapper" chalao pehle
./gradlew assembleDebug
```
APK milega: `app/build/outputs/apk/debug/app-debug.apk`

Agar Termux me gradle wrapper missing error aaye:
```bash
gradle wrapper --gradle-version 8.2
./gradlew assembleDebug
```

## Firebase Realtime DB structure (users)
```
users/
  {uid}/
    uid
    name
    email
    bio
    profileImageUrl
    coverImageUrl
    createdAt
    banned
```

## Next modules (batao kab chahiye)
- Module 2: News Feed (post create, image upload, like, comment)
- Module 3: Friend system (request/accept/unfriend)
- Module 4: Real-time Chat
- Module 5: Stories (24hr expire)
- Module 6: Notifications
- Module 7: Admin app (separate Java project - user management, post moderation, reports)

Har module isi tarah alag files ke saath milega jo tum copy-paste karke existing project me daal sakte ho.
