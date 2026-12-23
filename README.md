# Nova Bank

A bank website: sign in, clients, users with permissions, transfers, currencies and reports. It runs on Firebase (Authentication and Firestore).

**Open it:** https://radwa1233.github.io/Nova/

## What is where

| Where | What is in it |
|---|---|
| The `.html` files here | The pages of the site. The login page is `index.html` |
| `assets/css/`, `assets/js/`, `assets/img/` | The style, the shared code (`auth.js`, `firebase-config.js`) and the logo |
| `firestore.rules` | Who can read and write what. Copy it into Firebase Console > Firestore Database > Rules |
| `docs/` | The plan for moving to Firebase and the notes on each fix |
| `old/` | The first version of the back end, a small Python server with text files of made-up sample data. The site does not use it any more |

The console version in C++ has its own repository: [OOP-Bank-System-Project](https://github.com/radwa1233/OOP-Bank-System-Project).

## Run it on your computer

The pages need a web server, so opening the file directly does not work. From this folder:

```sh
python -m http.server 8000
```

Then open http://localhost:8000/
