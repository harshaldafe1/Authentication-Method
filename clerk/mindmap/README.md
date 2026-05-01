# React + Vite + Clerk

This project is a React app built with Vite, using [Clerk](https://clerk.com) for authentication.

---

## Getting Started

### 1. create react app

```bash
npm create vite@latest mindmap
```

### 2. Create a Clerk account and application

1. Go to [https://clerk.com](https://clerk.com) and sign up
2. Create a new application from the Clerk dashboard
3. Choose your preferred sign-in methods (email, Google, GitHub, etc.)
4. Once created, go to **API Keys** in the dashboard

### 3. Set up environment variables

Create a `.env.local` file in the project root and add your Clerk publishable key:

```
VITE_CLERK_PUBLISHABLE_KEY=pk_test_your_publishable_key_here
```

> Never commit `.env.local` to version control. It's already in `.gitignore`.

### 4. Install Clerk

```bash
npm install @clerk/clerk-react
```

### 5. Run the dev server

```bash
npm run dev
```

---

## How Clerk is Implemented in This Project

### `main.jsx` — Wrap the app with `ClerkProvider`

The publishable key is read from the environment and passed to `ClerkProvider`, which must wrap your entire app.

```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './index.css'
import App from './App.jsx'
import { ClerkProvider } from '@clerk/clerk-react'

const PUBLISHABLE_KEY = import.meta.env.VITE_CLERK_PUBLISHABLE_KEY

if (!PUBLISHABLE_KEY) {
  throw new Error('Missing Publishable Key')
}

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <ClerkProvider publishableKey={PUBLISHABLE_KEY}>
      <App />
    </ClerkProvider>
  </StrictMode>
)
```

---

### `App.jsx` — Use Clerk components for auth UI

Clerk provides ready-made components to show/hide content based on auth state.

```jsx
import { SignedIn, SignedOut, SignInButton, UserButton } from "@clerk/clerk-react"

function App() {
  return (
    <>
      {/* Authentication header */}
      <header style={{ display: 'flex', justifyContent: 'flex-end', padding: '1rem' }}>

        {/* Show sign-in button when logged out */}
        <SignedOut>
          <SignInButton mode="modal">
            <button>Sign In</button>
          </SignInButton>
        </SignedOut>

        {/* Show user avatar/menu when logged in */}
        <SignedIn>
          <UserButton signOutUrl="/" />
        </SignedIn>

      </header>

      {/* Protect content — only visible when signed in */}
      <SignedIn>
        <p>Welcome! You are logged in.</p>
      </SignedIn>

      {/* Fallback — only visible when signed out */}
      <SignedOut>
        <p>Please sign in to continue.</p>
      </SignedOut>
    </>
  )
}
```

---

## Clerk Components Used

| Component | Description |
|---|---|
| `<ClerkProvider>` | Wraps the app, provides auth context to all components |
| `<SignedIn>` | Renders children only when the user is authenticated |
| `<SignedOut>` | Renders children only when the user is not authenticated |
| `<SignInButton>` | Triggers the sign-in flow (modal or redirect) |
| `<UserButton>` | Displays the user's avatar with a dropdown to manage account and sign out |

---

## Project Structure

```
src/
├── main.jsx      # Entry point — ClerkProvider wraps the app
├── App.jsx       # Main component — uses Clerk auth components
├── App.css       # Component styles
└── index.css     # Global styles and CSS variables
```

---

## Useful Links

- [Clerk Docs](https://clerk.com/docs)
- [Clerk + React Quickstart](https://clerk.com/docs/quickstarts/react)
- [Vite Docs](https://vite.dev)
- [React Docs](https://react.dev)
