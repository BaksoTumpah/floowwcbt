# Flooww CBT Test
Website CBT ketat (`public/index.html`), deploy otomatis ke Firebase Hosting (web.app) lewat GitHub Actions.

## Pemantauan admin lintas perangkat (wajib)
1. Firebase Console > Build > Firestore Database > Create database.
2. Tab Rules, isi lalu Publish:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{d}/documents {
    match /sess/{id} { allow read, write: if true; }
  }
}
```
3. Isi `public/config.js` dengan Project ID dan Web API Key, lalu commit/push.
