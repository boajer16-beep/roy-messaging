ROY MESSAGING — STARTER RELEASE

WHAT IS INCLUDED
- Responsive ROY login / registration screens using your supplied portrait as the main background.
- Private chat interface and public room interface.
- Firebase Authentication (email/password) and Cloud Firestore integration hooks.
- Local demo mode so you can explore the interface without creating a Firebase project.
- Starter public rooms: General, Science & learning, Football, Music corner.

IMPORTANT
The website is ready to configure, but real multi-user messaging is NOT active until you connect your own Firebase project. Demo mode saves messages only in this browser/device and does not send messages to friends.

ENABLE REAL MESSAGING (FREE STARTER SETUP)
1. Visit https://console.firebase.google.com/ and create a project.
2. Add a Web App in Project settings and copy its Firebase web configuration.
3. The supplied Firebase web configuration is already inserted in index.html.
4. In Firebase Console > Authentication > Get started > Sign-in method, enable Email/Password.
5. In Firebase Console > Firestore Database, create a database (choose a region near your users, such as europe-west).
6. In Firestore > Rules, paste the rules in firestore.rules and Publish.
7. Upload the entire `roy_complete` folder to a static host such as GitHub Pages or Firebase Hosting. Use HTTPS for production.

STARTER FIRESTORE RULES
These rules are a basic MVP baseline. User documents are readable by signed-in users for username discovery; do not store sensitive personal data in public profile documents.

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function signedIn() { return request.auth != null; }
    match /users/{uid} {
      allow create: if signedIn() && request.auth.uid == uid
        && request.resource.data.uid == uid
        && request.resource.data.username is string;
      allow read: if signedIn();
      allow update: if signedIn() && request.auth.uid == uid;
      allow delete: if signedIn() && request.auth.uid == uid;
    }
    match /rooms/{roomId}/messages/{messageId} {
      allow read: if signedIn();
      allow create: if signedIn()
        && request.resource.data.uid == request.auth.uid
        && request.resource.data.text is string
        && request.resource.data.text.size() > 0
        && request.resource.data.text.size() <= 2000;
      allow update, delete: if signedIn() && resource.data.uid == request.auth.uid;
    }
    match /chats/{chatId} {
      allow create: if signedIn()
        && request.resource.data.members is list
        && request.resource.data.members.size() == 2
        && request.auth.uid in request.resource.data.members;
      allow read: if signedIn() && request.auth.uid in resource.data.members;
      allow update: if signedIn()
        && request.auth.uid in resource.data.members
        && request.resource.data.members == resource.data.members;
      match /messages/{messageId} {
        allow read: if signedIn()
          && request.auth.uid in get(/databases/$(database)/documents/chats/$(chatId)).data.members;
        allow create: if signedIn()
          && request.auth.uid in get(/databases/$(database)/documents/chats/$(chatId)).data.members
          && request.resource.data.uid == request.auth.uid
          && request.resource.data.text is string
          && request.resource.data.text.size() > 0
          && request.resource.data.text.size() <= 2000;
        allow update, delete: if signedIn()
          && request.auth.uid == resource.data.uid
          && request.auth.uid in get(/databases/$(database)/documents/chats/$(chatId)).data.members;
      }
    }
  }
}

SECURITY NOTE
The included Firestore rules add membership checks for private-chat paths, but are still starter rules rather than a fully audited production service. Add stronger validation, rate limits, reporting and moderation before a public launch.

OPEN LOCALLY
Extract the ZIP and open index.html in a modern browser. Some browsers restrict JavaScript modules on file:// URLs; if that happens, upload to HTTPS hosting or run a local static server. Demo mode is the simplest way to preview the interface.
