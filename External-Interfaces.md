We make extensive use of Google's Firebase.
Firebase Auth for authentication, Firestore as the NoSQL database, Cloud Storage to store videos and documents, Cloud Functions for backend functionality and Hosting to host the web application.

To check if a user is logged in we use 
`
firebase.auth().onAuthStateChanged((user) => {
if (user) {
      ...
} else {
    ...
}
});
`

`firebase.auth().signInWithEmailAndPassword(email, password);`