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
$env:GOOGLE_APPLICATION_CREDENTIALS="<PathToGeneratedPrivateKey>"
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
* [IBM Cloud Object Storage - Node.js SDK](https://www.npmjs.com/package/ibm-cos-sdk)
* [IBM Cloud Docs - Cloud Object Storage](https://cloud.ibm.com/docs/infrastructure/cloud-object-storage-infrastructure?topic=cloud-object-storage-infrastructure-using-node-js)

