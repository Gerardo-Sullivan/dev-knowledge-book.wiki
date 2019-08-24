# Firebase Functions

[Firebase Docs](https://firebase.google.com/docs/functions)
[Youtube Tutorials](https://www.youtube.com/watch?v=DYfP-UIKxH0&list=PLl-K7zZEsYLkPZHe41m4jfAxUi0JjLgSM)

## Local Debug

[Docs](https://firebase.google.com/docs/hosting/deploying)

## Firebase Admin SDK

[Docs](https://firebase.google.com/docs/admin/setup/)

Navigate to Project [Settings/Service accounts/Firebase Admin SDK](https://console.firebase.google.com/project/dev-knowledge-book/settings/serviceaccounts/adminsdk) and generate a new private key.

Set the environment variable GOOGLE_APPLICATION_CREDENTIALS to the file path of the JSON file that contains your generated  private key 

```
$env:GOOGLE_APPLICATION_CREDENTIALS="C:\Users\username\Downloads\service-account-file.json"
```

In your firebase functions ```index.ts``` file initialise the admin sdk.

```
admin.initializeApp({
    credential: admin.credential.applicationDefault(),
    databaseURL: "https://dev-knowledge-book.firebaseio.com"
});
```

## Extend Cloud Functions

[Docs](https://firebase.google.com/docs/firestore/extend-with-functions)

## Useful links

* [Cloud firestore REST api](https://firebase.google.com/docs/firestore/use-rest-api)
