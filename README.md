# Nova Bank

Bank website with sign in, clients, users and permissions, transfers, currencies and reports. Made with HTML, CSS, JavaScript and Firebase.

Live: https://radwa1233.github.io/Nova/

## Files

- The pages are in the main folder. `index.html` is the login page.
- `assets/`: css, js and the logo
- `firestore.rules`: the Firestore rules, published from the Firebase console
- `old/`: first version of the backend (Python and text files). The site doesn't use it anymore.

The console version in C++ is here: [OOP-Bank-System-Project](https://github.com/radwa1233/OOP-Bank-System-Project)

## Staff permissions

Saved as one number. Add the numbers to give more than one permission.

-1 everything, 1 view, 2 create, 4 edit, 8 delete, 16 reports, 32 settings, 64 manage users

## Run locally

    python -m http.server 8000

Then open http://localhost:8000
