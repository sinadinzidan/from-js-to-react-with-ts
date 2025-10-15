# Day 21 — React Setup with TypeScript

**Focus:** Setting up a React project with TypeScript using Vite

**Concept:** Learn how to create a modern React application with TypeScript using Vite as the build tool.

**Task:** Set up a new React + TypeScript project and create your first component.

**Reflection:** How does TypeScript help with React development?

---

## Table of Contents

1. [What is Vite?](#what-is-vite)
2. [Creating a New Project](#creating-a-new-project)
3. [Project Structure](#project-structure)
4. [Understanding the Setup](#understanding-the-setup)
5. [Your First React Component](#your-first-react-component)
6. [Adding TypeScript Types](#adding-typescript-types)
7. [Running the Development Server](#running-the-development-server)
8. [Building for Production](#building-for-production)
9. [Project: Simple Counter App](#project-simple-counter-app)
10. [Common Issues and Solutions](#common-issues-and-solutions)
11. [Next Steps](#next-steps)

---

## What is Vite?

Vite (pronounced "veet") is a modern build tool that provides:

- **Fast development server** - Hot Module Replacement (HMR) that updates instantly
- **Simple setup** - No complex configuration needed
- **TypeScript support** - Built-in TypeScript support
- **Modern tooling** - Uses ES modules and modern JavaScript features
- **Fast builds** - Optimized for both development and production

### Why Vite over Create React App?

- **Faster** - Much faster development server and build times
- **Simpler** - Less configuration and boilerplate
- **Modern** - Built for modern JavaScript and TypeScript
- **Flexible** - Easy to customize and extend

---

## Creating a New Project

Let's create a new React + TypeScript project using Vite:

### Step 1: Create the Project

```bash
# Create a new React + TypeScript project
npm create vite@latest my-react-app -- --template react-ts

# Navigate to the project directory
cd my-react-app

# Install dependencies
npm install
```

### Step 2: Alternative with Yarn

```bash
# If you prefer Yarn
yarn create vite my-react-app --template react-ts
cd my-react-app
yarn install
```

### Step 3: Start Development Server

```bash
# Start the development server
npm run dev
# or
yarn dev
```

You should see output like:

```
  VITE v4.4.5  ready in 500 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

Open `http://localhost:5173/` in your browser to see your React app!

## Project Structure

After creating your project, you'll see this structure:

```
my-react-app/
├── public/
│   └── vite.svg
├── src/
│   ├── assets/
│   │   └── react.svg
│   ├── App.css
│   ├── App.tsx
│   ├── index.css
│   ├── main.tsx
│   └── vite-env.d.ts
├── index.html
├── package.json
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
```

### Key Files Explained:

- **`index.html`** - The main HTML file (Vite's entry point)
- **`src/main.tsx`** - The main TypeScript file that renders the React app
- **`src/App.tsx`** - The main React component
- **`vite.config.ts`** - Vite configuration file
- **`tsconfig.json`** - TypeScript configuration
- **`package.json`** - Project dependencies and scripts

## Understanding the Setup

Let's look at the key files to understand how everything works:

### 1. `index.html` - The Entry Point

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Vite + React + TS</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

### 2. `src/main.tsx` - The Main Entry Point

```tsx
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App.tsx";
import "./index.css";

ReactDOM.createRoot(document.getElementById("root")!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

### 3. `src/App.tsx` - The Main Component

```tsx
import { useState } from "react";
import reactLogo from "./assets/react.svg";
import viteLogo from "/vite.svg";
import "./App.css";

function App() {
  const [count, setCount] = useState(0);

  return (
    <>
      <div>
        <a href="https://vitejs.dev" target="_blank">
          <img src={viteLogo} className="logo" alt="Vite logo" />
        </a>
        <a href="https://react.dev" target="_blank">
          <img src={reactLogo} className="logo react" alt="React logo" />
        </a>
      </div>
      <h1>Vite + React</h1>
      <div className="card">
        <button onClick={() => setCount((count) => count + 1)}>
          count is {count}
        </button>
        <p>
          Edit <code>src/App.tsx</code> and save to test HMR
        </p>
      </div>
      <p className="read-the-docs">
        Click on the Vite and React logos to learn more
      </p>
    </>
  );
}

export default App;
```

### 4. `vite.config.ts` - Vite Configuration

```ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

// https://vitejs.dev/config/
export default defineConfig({
  plugins: [react()],
});
```

### 5. `tsconfig.json` - TypeScript Configuration

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,

    /* Bundler mode */
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",

    /* Linting */
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true
  },
  "include": ["src"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

## Your First React Component

Let's create a simple component to understand the basics:

### 1. Create a New Component

Create a new file `src/components/Hello.tsx`:

```tsx
// src/components/Hello.tsx
import React from "react";

interface HelloProps {
  name: string;
  age?: number; // Optional prop
}

const Hello: React.FC<HelloProps> = ({ name, age }) => {
  return (
    <div>
      <h2>Hello, {name}!</h2>
      {age && <p>You are {age} years old.</p>}
    </div>
  );
};

export default Hello;
```

### 2. Use the Component in App.tsx

Update your `src/App.tsx`:

```tsx
import { useState } from "react";
import Hello from "./components/Hello";
import "./App.css";

function App() {
  const [count, setCount] = useState(0);

  return (
    <div className="App">
      <Hello name="World" age={25} />

      <div className="card">
        <button onClick={() => setCount((count) => count + 1)}>
          count is {count}
        </button>
        <p>
          Edit <code>src/App.tsx</code> and save to test HMR
        </p>
      </div>
    </div>
  );
}

export default App;
```

### 3. Create the Components Directory

```bash
mkdir src/components
```

Now you have a reusable component with TypeScript types!

## Adding TypeScript Types

TypeScript helps catch errors and provides better development experience:

### 1. Basic Types

```tsx
// src/types/User.ts
export interface User {
  id: number;
  name: string;
  email: string;
  age?: number; // Optional
  isActive: boolean;
}

// src/components/UserCard.tsx
import React from "react";
import { User } from "../types/User";

interface UserCardProps {
  user: User;
  onEdit: (user: User) => void;
}

const UserCard: React.FC<UserCardProps> = ({ user, onEdit }) => {
  return (
    <div className="user-card">
      <h3>{user.name}</h3>
      <p>{user.email}</p>
      {user.age && <p>Age: {user.age}</p>}
      <p>Status: {user.isActive ? "Active" : "Inactive"}</p>
      <button onClick={() => onEdit(user)}>Edit</button>
    </div>
  );
};

export default UserCard;
```

### 2. Event Types

```tsx
// src/components/Button.tsx
import React from "react";

interface ButtonProps {
  onClick: (event: React.MouseEvent<HTMLButtonElement>) => void;
  children: React.ReactNode;
  variant?: "primary" | "secondary";
}

const Button: React.FC<ButtonProps> = ({
  onClick,
  children,
  variant = "primary",
}) => {
  return (
    <button className={`btn btn-${variant}`} onClick={onClick}>
      {children}
    </button>
  );
};

export default Button;
```

### 3. Form Types

```tsx
// src/components/ContactForm.tsx
import React, { useState } from "react";

interface FormData {
  name: string;
  email: string;
  message: string;
}

const ContactForm: React.FC = () => {
  const [formData, setFormData] = useState<FormData>({
    name: "",
    email: "",
    message: "",
  });

  const handleChange = (
    e: React.ChangeEvent<HTMLInputElement | HTMLTextAreaElement>
  ) => {
    const { name, value } = e.target;
    setFormData((prev) => ({
      ...prev,
      [name]: value,
    }));
  };

  const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    console.log("Form submitted:", formData);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="name"
        value={formData.name}
        onChange={handleChange}
        placeholder="Your name"
      />
      <input
        name="email"
        type="email"
        value={formData.email}
        onChange={handleChange}
        placeholder="Your email"
      />
      <textarea
        name="message"
        value={formData.message}
        onChange={handleChange}
        placeholder="Your message"
      />
      <button type="submit">Send</button>
    </form>
  );
};

export default ContactForm;
```

## Running the Development Server

### Development Commands

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Run linting
npm run lint
```

### Hot Module Replacement (HMR)

Vite provides instant updates when you save files:

1. **Edit a component** - Changes appear instantly
2. **No page refresh** - State is preserved
3. **Fast updates** - Only changed modules are updated

### Development Server Features

- **Fast startup** - Server starts in milliseconds
- **Instant updates** - Changes reflect immediately
- **Error overlay** - Clear error messages in the browser
- **TypeScript support** - Full TypeScript checking

## Building for Production

### Build Process

```bash
# Create production build
npm run build
```

This creates a `dist` folder with optimized files:

```
dist/
├── assets/
│   ├── index-[hash].js
│   └── index-[hash].css
└── index.html
```

### Preview Production Build

```bash
# Preview the production build locally
npm run preview
```

### Build Optimization

Vite automatically:

- **Minifies** JavaScript and CSS
- **Tree-shakes** unused code
- **Code-splits** for better loading
- **Optimizes** images and assets
- **Generates** source maps for debugging

## Project: Simple Counter App

Let's build a simple counter app to practice what we've learned:

### 1. Create the Counter Component

```tsx
// src/components/Counter.tsx
import React, { useState } from "react";

interface CounterProps {
  initialValue?: number;
  step?: number;
}

const Counter: React.FC<CounterProps> = ({ initialValue = 0, step = 1 }) => {
  const [count, setCount] = useState(initialValue);

  const increment = () => setCount((prev) => prev + step);
  const decrement = () => setCount((prev) => prev - step);
  const reset = () => setCount(initialValue);

  return (
    <div className="counter">
      <h2>Counter: {count}</h2>
      <div className="buttons">
        <button onClick={decrement}>-{step}</button>
        <button onClick={reset}>Reset</button>
        <button onClick={increment}>+{step}</button>
      </div>
    </div>
  );
};

export default Counter;
```

### 2. Update App.tsx

```tsx
// src/App.tsx
import React from "react";
import Counter from "./components/Counter";
import "./App.css";

function App() {
  return (
    <div className="App">
      <header>
        <h1>My React + TypeScript App</h1>
      </header>

      <main>
        <Counter initialValue={0} step={1} />
        <Counter initialValue={10} step={5} />
      </main>
    </div>
  );
}

export default App;
```

### 3. Add Some Styling

```css
/* src/App.css */
.App {
  text-align: center;
  padding: 20px;
}

.counter {
  margin: 20px;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 8px;
  display: inline-block;
}

.buttons {
  margin-top: 10px;
}

.buttons button {
  margin: 0 5px;
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  background: #007bff;
  color: white;
  cursor: pointer;
}

.buttons button:hover {
  background: #0056b3;
}
```

### 4. Test the App

1. Save all files
2. Check your browser - you should see two counters
3. Try clicking the buttons to see them work
4. Notice how TypeScript helps with autocomplete and error checking

## Common Issues and Solutions

### 1. TypeScript Errors

**Problem:** Type errors in components

```tsx
// ❌ Error: Property 'name' does not exist
const User = ({ user }) => {
  return <div>{user.name}</div>;
};
```

**Solution:** Add proper types

```tsx
// ✅ Correct: Define interface
interface UserProps {
  user: {
    name: string;
    email: string;
  };
}

const User: React.FC<UserProps> = ({ user }) => {
  return <div>{user.name}</div>;
};
```

### 2. Import Issues

**Problem:** Module not found

```tsx
// ❌ Error: Cannot find module
import Component from "./Component";
```

**Solution:** Check file extensions and paths

```tsx
// ✅ Correct: Use .tsx extension
import Component from "./Component.tsx";
```

### 3. Build Errors

**Problem:** Build fails with TypeScript errors

```bash
# Check for TypeScript errors
npm run build
```

**Solution:** Fix TypeScript errors before building

```bash
# Run TypeScript check
npx tsc --noEmit
```

### 4. Development Server Issues

**Problem:** Server won't start

```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
npm run dev
```

## Next Steps

Now that you have a working React + TypeScript setup, here's what to explore next:

### 1. Learn React Fundamentals

- **Components and Props** - Building reusable UI pieces
- **State Management** - Managing component state with useState
- **Event Handling** - Responding to user interactions
- **Conditional Rendering** - Showing different content based on conditions

### 2. Advanced TypeScript with React

- **Generic Components** - Creating flexible, reusable components
- **Type Guards** - Runtime type checking
- **Advanced Types** - Union types, intersection types, mapped types
- **TypeScript Configuration** - Customizing TypeScript settings

### 3. React Ecosystem

- **React Router** - Client-side routing
- **State Management** - Redux, Zustand, or Context API
- **Styling** - CSS Modules, Styled Components, or Tailwind CSS
- **Testing** - Jest, React Testing Library

### 4. Build Tools and Deployment

- **Vite Configuration** - Customizing build settings
- **Environment Variables** - Managing different environments
- **Deployment** - Netlify, Vercel, or GitHub Pages

### 5. Best Practices

- **Component Organization** - Folder structure and naming
- **Code Splitting** - Lazy loading components
- **Performance Optimization** - useMemo, useCallback, React.memo
- **Accessibility** - Building inclusive applications

---

## Key Takeaways

1. **Vite** provides a fast, modern development experience
2. **TypeScript** adds type safety and better developer experience
3. **React** components are functions that return JSX
4. **Props** are how data flows between components
5. **State** manages component data that can change
6. **Hot Module Replacement** provides instant updates during development
7. **Build process** optimizes code for production

You now have a solid foundation for building React applications with TypeScript! The setup is modern, fast, and beginner-friendly.

---

**Next Steps:** In the next chapter, we'll explore JSX syntax and how to work with it effectively in React applications.
