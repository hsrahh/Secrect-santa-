# Our Christmas Wishes — Harsh & Shrusthi

A festive two-person wish-list page. Each person enters exactly three wishes. Once submitted, the entry is locked; both people can see both lists.

## Important
This project uses Firebase Firestore so the two lists sync across devices. It is not a standalone offline HTML page. Anyone who has the page URL can view both lists, and the simple rules trust people to choose their own name. Do not use this setup for sensitive/private information.

## Setup (about 10 minutes)
1. Go to https://console.firebase.google.com/ and create a Firebase project.
2. Add a Web App in Project settings and copy its Firebase config.
3. In the Firebase console, open **Firestore Database** and create a database.
4. Open **Rules**, replace the rules with the contents of `firestore.rules`, and publish.
5. Open `index.html` and replace the six `PASTE_...` values in `firebaseConfig` with your project's actual values.
6. Host the folder using Firebase Hosting, Netlify, or another static host. Share the published URL with Harsh and Shrusthi.

## Behaviour
- Each named slot accepts exactly three non-empty wishes.
- The first successful submission creates the document.
- Firestore rules block updates and deletes, and block a second create for the same name.
- Both wish lists are visible to anyone with the link.
- If the page is refreshed or opened on another device, the saved wishes load from Firestore.

## Limitation
The starter version does not verify that the person submitting as “Harsh” is actually Harsh (or that “Shrusthi” is actually Shrusthi). For stronger identity protection, add Firebase Authentication and restrict each document to a verified account before sharing publicly.
