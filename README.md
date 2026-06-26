# Makerdock
A platform for developer so share and discuss their projects

## Setting up the Project

- Fork the repo and clone it to your local machine.
- For the project to work you have to setup a firebase project.
  Create a Project from the [firebase console](https://console.firebase.google.com/).

- Enable firestore in your project and firebase auth (google and sign-in password) in your firebase console.
- Once that is done, duplicate the .env.example file and rename it to just .env. Grab the keys from firebase console and paste it in the .env file.
- Run `npm install` to install the dependencies and `npm run dev` to start the project. More details are available in the guide section.
- To check your local deployment, login to [vercel](https://vercel.app) and link your github repo that you forked to it.
- Whitelist vercel domains on your firebase auth Authorized Domains as well.


## How to start contributing?
Help is welcome! We are communicating on [Discord](https://discord.gg/6C6Hv6s)

## 👉 Get Started

<!-- ALL-CONTRIBUTORS-BADGE:START - Do not remove or modify this section -->
[![All Contributors](https://img.shields.io/badge/all_contributors-9-orange.svg?style=flat-square)](#contributors-)
<!-- ALL-CONTRIBUTORS-BADGE:END -->

Install dependencies

```
npm install
```

Create a file `.env`, copy the contents from `.env.example`.

```
cp .env.example .env
```
Create a firebase project, check [this](https://www.notion.so/Divjoy-Firebase-Guide-3c64683bcf7b4b0693b80e06d67c9ee0) for more info. 
You would have to enable firestore, firebase google auth and create a service account and copy the values to the `.env` file.

Run the development server

```
npm run dev
```

When the above command completes you'll be able to view your website at `http://localhost:3000`

## 🥞 Stack

This project uses the following libraries and services:

- Framework - [Next.js](https://nextjs.org)
- UI Kit - [Bulma](https://bulma.io)
- Authentication - [Firebase Auth](https://firebase.google.com/products/auth)
- Newsletter - [Mailchimp](https://mailchimp.com)
- Analytics - [Google Analytics](https://googleanalytics.com)
- Hosting - [Vercel](https://vercel.com)

## 📚 Guide

  <details>
    <summary><b>Styles</b></summary>
    <p>
      You can edit Bulma SASS variables in the global stylesheet located at <code><a href="src/styles/global.scss">src/styles/global.scss</a></code>. Variables allow you to control global styles (like colors and fonts), as well as element specific styles (like button padding). Before overriding Bulma elements with custom style check the <a href="https://bulma.io/documentation">Bulma docs</a> to see if you can do what need by tweaking a SASS variable.
    </p>
    <p>
      Custom styles are located in their related component's directory. For example, if any custom style is applied to the Navbar component you'll find it in <code>src/components/Navbar.scss</code>. We ensure custom styles are scoped to their component by prepending the classname with the component name (such as <code>.Navbar__brand</code>). This ensures styles never affect elements in other components. If styles need to be re-used in multiple components consider creating a new component that encapsulates that style and structure and using that component in multiple places.
    </p>
  </details>

  <details>
    <summary><b>Routing</b></summary>
    <p>
      This project uses the built-in Next.js router and its convenient <code>useRouter</code> hook. Learn more in the <a target="_blank" href="https://github.com/zeit/next.js/#routing">Next.js docs</a>.

```jsx
import Link from "next/link";
import { useRouter } from "next/router";

function MyComponent() {
  // Get the router object
  const router = useRouter();

  // Get value from query string (?postId=123) or route param (/:postId)
  console.log(router.query.postId);

  // Get current pathname
  console.log(router.pathname);

  // Navigate with the <Link> component or with router.push()
  return (
    <div>
      <Link href="/about">
        <a>About</a>
      </Link>
      <button onClick={(e) => router.push("/about")}>About</button>
    </div>
  );
}
```

</p>

  </details>

  <details>
<summary><b>Authentication</b></summary>
<p>
  This project uses <a href="https://firebase.google.com">Firebase Auth</a> and includes a convenient <code>useAuth</code> hook (located in <code><a href="src/util/auth.js">src/util/auth.js</a></code>) that wraps Firebase and gives you common authentication methods. Depending on your needs you may want to edit this file and expose more Firebase functionality.

```jsx
import { useAuth } from "./../util/auth.js";

function MyComponent() {
  // Get the auth object in any component
  const auth = useAuth();

  // Depending on auth state show signin or signout button
  // auth.user will either be an object, null when loading, or false if signed out
  return (
    <div>
      {auth.user ? (
        <button onClick={(e) => auth.signout()}>Signout</button>
      ) : (
        <button onClick={(e) => auth.signin("hello@divjoy.com", "yolo")}>
          Signin
        </button>
      )}
    </div>
  );
}
```

</p>
</details>

  <details>
<summary><b>Database</b></summary>

<p>
  This project uses <a href="https://firebase.google.com/products/firestore">Cloud Firestore</a> and includes some data fetching hooks to get you started (located in <code><a href="src/util/db.js">src/util/db.js</a></code>). You'll want to edit that file and add any additional query hooks you need for your project.

```jsx
import { useAuth } from './../util/auth.js';
import { useItemsByOwner } from './../util/db.js';
import ItemsList from './ItemsList.js';

function ItemsPage(){
  const auth = useAuth();

  // Fetch items by owner
  // It's okay if uid is undefined while auth is still loading
  // The hook will return a "loading" status until it has a uid
  const uid = auth.user ? auth.user.uid : undefined;
  const { data: items, status } = useItemsByOwner(uid);

  // Once we items data then render ItemsList component
  return (
    <div>
      {status === "loading" ? (
        <span>One moment please</span>
      ) : (
        <ItemsList data={items}>
      )}
    </div>
  );
}
```

</p>
</details>

  <details>
    <summary><b>Deployment</b></summary>
    <p>
    Install the Vercel CLI

```
npm install -g vercel
```

Add each variable from `.env` to your Vercel project with the following command. You'll be prompted to enter its value and then choose one or more environments (development, preview, or production).
<a target="_blank" href="https://vercel.com/docs/v2/build-step#environment-variables">Learn more here</a>.

```
vercel env add VARIABLE_NAME
```

Run this command to deploy a preview (for testing a live deployment)

```
vercel
```

Run this command to deploy to production

```
vercel --prod
```

See the <a target="_blank" href="https://vercel.com/docs/v2/platform/deployments">Vercel docs</a> for more details.

</p>

  </details>

  <details>
    <summary><b>Other</b></summary>
    <p>
      The <a href="https://github.com/zeit/next.js">Next.js documentation</a> covers many other topics.
      This project was initially created using <a href="https://divjoy.com?ref=readme_other">Divjoy</a>, a React codebase generator. Feel free to ask questions in the <a href="https://spectrum.chat/divjoy">Divjoy forum</a> and we'll do our best to help you out.
    </p>
  </details>
  
## Styleguide for adding new components

When adding new components, please follow these guidelines:

-   **Component Structure**: Each component should reside in its own directory within `src/components`. The directory name should be the component's name (e.g., `src/components/MyComponent`).
-   **File Naming**:
    -   The main component file should be named `MyComponent.jsx` (or `.js` if not using JSX).
    -   Associated styles should be in `MyComponent.scss`.
-   **Styling**:
    -   Use SCSS for styling.
    -   Scope custom styles to their component by prepending the classname with the component name (e.g., `.MyComponent__container`).
    -   Prefer using Bulma SASS variables where possible for global styles.
-   **Props**: Clearly define and document props using JSDoc comments or TypeScript interfaces.
-   **State Management**: Use React's built-in state management (useState, useReducer) or a context API for component-local state.
-   **Reusability**: Design components to be as reusable as possible. If a style or structure needs to be used in multiple places, consider creating a new, smaller component to encapsulate it.
-   **Accessibility**: Ensure components are accessible by following WAI-ARIA guidelines.
-   **Testing**: Include unit tests for new components using a testing library like React Testing Library and Jest.

## Wireframes
https://whimsical.com/XpTV7oZ7vXzXPuLj6q8mFc

## Contributors ✨

Thanks goes to these wonderful people ([emoji key](https://allcontributors.org/docs/en/emoji-key)):

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
[![All Contributors](https://img.shields.io/badge/all_contributors-9-orange.svg?style=flat-square)](#contributors-)
<!-- ALL-CONTRIBUTORS-LIST:END -->

This project follows the [all-contributors](https://github.com/all-contributors/all-contributors) specification. Contributions of any kind welcome!
