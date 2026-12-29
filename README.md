# Stahl Post 778 members site

Members-only website for American Legion Stahl Post 778, Trenton, Illinois. Built and run pro bono by GrayBear Studio LLC.

- Live at https://alpost778.com (GitHub Pages; `CNAME`).
- Data and sign-in: Firebase project `post-778` (Auth email/password + Cloud Firestore, free Spark plan). The web config in `index.html` is public by design.
- `firestore.rules` is the copy of the security rules published in the Firebase console. Change both together.
- Single page, no build step: edit `index.html` and push to `main`.
