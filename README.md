# [Spaceio](https://spaceio12.web.app/)

**A community catalog of space vehicles. Browse, add, like and discuss rockets, shuttles and spacecraft.**

[Live demo](https://spaceio12.web.app/)

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-9-FFCA28?logo=firebase&logoColor=black)
![React Router](https://img.shields.io/badge/React_Router-6-CA4245?logo=reactrouter&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

---

## About

Spaceio is a single-page web application that stores data about space vehicles and presents it in an organized way. Anyone can browse the catalog and read vehicle details. Registered users can add their own vehicles, edit or delete the ones they created, like posts and leave comments.

The front end is built with React and talks directly to Firebase: **Firebase Authentication** handles sign-in, **Cloud Firestore** stores the data, and **Firebase Hosting** serves the production build.

## Features

**Guests**
- **Home:** the three most-liked vehicles.
- **Catalog:** all vehicles, newest first.
- **Details:** image, type, model, price, description, like count and comments.
- **About** and **Help:** information about the site and a short usage guide.
- **Register** and **Login** with email and password.

**Signed-in users**
- **Create:** add a new vehicle post.
- **Edit and delete:** the buttons are shown only on posts you created.
- **Like and unlike:** one like per user per post.
- **Comment:** on any vehicle.
- **Logout.**

Routes for creating, editing and logging out are protected: unauthenticated visitors are redirected to the login page.

## Tech stack

| Area | Technology |
|---|---|
| UI | React 18, function components and hooks |
| Routing | React Router 6 (nested routes, private route guard) |
| State | Context API (`AuthContext`, `VehicleContext`) with `useReducer` |
| Backend as a service | Firebase 9: Authentication, Cloud Firestore, Hosting |
| Styling | CSS Modules, `classnames` |
| Tooling | Create React App (`react-scripts` 5), Jest and React Testing Library |

## Getting started

### Prerequisites

- Node.js 14 or newer and npm
- A Firebase project (only if you want to run against your own backend)

### Run locally

```bash
git clone https://github.com/MartiHr/Spaceio.git
cd Spaceio/client
npm install
npm start
```

The app opens at http://localhost:3000.

### Available scripts

Run these from the `client` folder.

| Command | Description |
|---|---|
| `npm start` | Start the development server with hot reload |
| `npm test` | Run the test runner in watch mode |
| `npm run build` | Create an optimized production build in `client/build` |

### Use your own Firebase project

By default the app points at the author's Firebase project (`spaceio12`). To use your own:

1. Create a project in the [Firebase console](https://console.firebase.google.com/).
2. Enable **Authentication → Email/Password**.
3. Create a **Cloud Firestore** database. The `vehicles` collection is created automatically on the first post.
4. Register a web app in the project settings and copy its config into `client/src/firebase.js`.
5. Set up Firestore security rules so that only signed-in users can write and only owners can change their own posts (see [Security notes](#security-notes)).

### Deploy

The repo is configured for Firebase Hosting (`client/firebase.json` serves the `build` folder and rewrites all routes to `index.html`):

```bash
cd client
npm run build
npm install -g firebase-tools
firebase login
firebase deploy --only hosting
```

Change the project id in `client/.firebaserc` to deploy to your own project.

## Data model

Vehicles are stored in the `vehicles` collection in Firestore:

| Field | Type | Description |
|---|---|---|
| `type` | string | Kind of vehicle, for example "Rocket" |
| `model` | string | Model name |
| `imgUrl` | string | URL of the vehicle image |
| `price` | number / string | Price in USD |
| `description` | string | Free-text description |
| `likes` | array of strings | IDs of users who liked the post |
| `comments` | array of objects | Comments, each with the author's email and the text |
| `ownerId` | string | ID of the user who created the post |
| `creationDate` | timestamp | When the post was created |
| `updatedOn` | timestamp | Set when the post is edited |

## Form validation

| Field | Rule |
|---|---|
| Email | Longer than 3 characters |
| Password | At least 6 characters; must match the repeat-password field on registration |
| Type, Model | 3 to 20 characters |
| Image URL | At least 10 characters |
| Price | Between 1,000 and 10,000,000 |
| Description | At least 20 characters |
| Comment | At least 5 characters |

## Routes

| Path | Access | Page |
|---|---|---|
| `/` | Public | Home, top three vehicles |
| `/catalog` | Public | All vehicles |
| `/details/:vehicleId` | Public | Vehicle details, likes and comments |
| `/about`, `/help` | Public | Information pages |
| `/login`, `/register` | Public | Authentication |
| `/create` | Signed in | Create a vehicle |
| `/edit/:vehicleId` | Signed in | Edit a vehicle |
| `/logout` | Signed in | Sign out |
| `*` | Public | Not found page |

## Project structure

```
Spaceio/
└── client/
    ├── public/                  # HTML template, global styles, images
    ├── src/
    │   ├── components/          # UI: Header, Footer, Catalog, Home, Details,
    │   │                        #     Create, Edit, Login, Register, About, Help,
    │   │                        #     Logout, NotFound, PrivateRoute
    │   ├── contexts/            # AuthContext, VehicleContext
    │   ├── hooks/               # useAuth, useLocalStorage
    │   ├── services/            # authService, vehicleService (Firebase calls)
    │   ├── utils/               # Validation messages
    │   ├── firebase.js          # Firebase initialization
    │   └── App.js               # Routes and layout
    ├── firebase.json            # Hosting configuration
    └── package.json
```

## Security notes

- The Firebase web config in `client/src/firebase.js` is meant to be public, but it does not protect your data by itself. Access control must come from **Firestore security rules**. Without them, the "only the owner can edit or delete" behavior is enforced in the browser only.
- Likes and comments are saved by rewriting the whole vehicle document, so two users acting at the same moment can overwrite each other's change.

## Contributing

Issues and pull requests are welcome. For larger changes, please open an issue first to discuss what you would like to change.

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE).

## Author

[MartiHr](https://github.com/MartiHr)


## Legacy README
# [Spaceio](https://spaceio12.web.app/)
Spaceio is a web application which stores data about space vehicles and presents them in an orderly manner. It was build by using REACT and FIRESTORE as base technologies.

Available scripts are included in the README inside of the client folder of the application.


**_The base pages contain the following functionality:_**

**Guest pages functionallity:**

- Home - You are able to see the top three posts with the mosts likes

- Cataolog - The place where all posts are shown

- Details - Here you could find more information regarding certain vehicle

- About - See more information regarding the website itself

- Login - The place where already register user authenticate themselves

- Register - The page where a guest should go in order to create user profiles

**Authenticated users functionallity:**
- Create - You are able to create new vehicle posts

- Edit - You are also able to edit the posts you have created

- Like - The place where all posts are shown

- Delete - You are able to delete your own posts

- Comment - You can comment under any vehicle post

