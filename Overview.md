## About
The purpose of this project is to provide a simple application for digitizing and managing paper documents that we all tend to accumulate.  Got mail lying around that you want to hold on to, but it's just taking up space?  How about those paper contracts you've signed that are piling up in the closet?  Doctopus is for you!

## High-level Overview
Doctopus (in theory) should provide:
* A simple web UI (Angular?)
* A server component (nodeJS, arbitrarily) exposing an API for the web UI to talk to
* Some sort of freestanding database (to keep things simple)

### Initial feature ideas
* Importing of existing PDFs
* Direct scanning in-browser TWAIN scanning (via [scanner-js](https://www.npmjs.com/package/scanner-js)?)
* In-app viewer
* Arbitrary metadata attachment (sender, receive date, etc)
* Arbitrary tagging
* Text recognition for searching, easy access to data, and auto tagging? (via [ocr](https://www.npmjs.com/package/ocr)?)
* Arbitrary organization (custom folders, nested folders, etc)
* Searching by any of the above
* User authentication and simple permissions (Use [blowfish encryption](https://www.npmjs.com/package/bcrypt) for password hashing)

### Future feature ideas
* Neural network for image categorizing (via [darknet](https://pjreddie.com/darknet/)?)
* Duplicate document recognition
* Ability to share documents (And maybe an option to make them self destruct?)
* Ability to encrypt documents using PGP (Could apply to the feature above)
* Use [syncthing](https://syncthing.net/) for decentralized file storage. ([Lightweight node wrapper for syncthing](https://www.npmjs.com/package/node-syncthing))
