RAMZY MØÑËY SMART LEARNING — starter package

FILES
- index.html: responsive starter web app using your Firebase web configuration.
- firestore.rules: restrictive starter Firestore security rules.

WHAT WORKS AFTER HOSTING AND CONFIGURATION
- Email/password student registration and sign-in through Firebase Authentication.
- Student profile document creation in Firestore.
- Primary/JSS/SSS class selection.
- English, Yoruba, Hausa and Igbo preference selection.
- Sample lesson dashboard and sample CBT question.
- Premium-course placeholder (no payments are collected).

IMPORTANT SETUP
1. In Firebase Console > Authentication > Sign-in method, enable Email/Password.
2. In Firestore Database > Rules, publish firestore.rules.
3. Host index.html on Firebase Hosting or another HTTPS host.
4. Before public launch, restrict the Firebase API key to your app's authorized domains and required APIs.
5. Add authorized domains in Firebase Authentication settings.
6. Admin and teacher roles must be assigned securely using a trusted server/Admin SDK and custom claims. Never let a browser user choose their own admin role.
7. Premium payments are intentionally not active. Add a trusted payment provider/server-side verification before accepting money.
8. Add real reviewed curriculum content and properly translated Yoruba, Hausa and Igbo materials before launch.

NOT INCLUDED YET
- Native Android APK.
- Teacher/admin dashboard.
- Full curriculum content and question bank.
- Payment processing.
- Push notifications, certificates, analytics.
- Production-grade moderation, privacy policy, parental/guardian and child-safety workflows.

The Firebase web config embedded in index.html is intended for client-side use. It is not a service-account secret. Do not put private service-account keys in this file.
