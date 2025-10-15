# Day 28 — Context API

**Focus:** Sharing data between components without passing props

**Concept:** Context API lets you share data with any component in your app without passing props through every level.

**Task:** Build a theme system that can change colors throughout your entire app.

**Reflection:** When should you use Context instead of props?

---

## Table of Contents

1. [What is the Context API?](#what-is-the-context-api)
2. [The Problem: Prop Drilling](#the-problem-prop-drilling)
3. [Creating Context - Step by Step](#creating-context---step-by-step)
4. [Providing Context - Step by Step](#providing-context---step-by-step)
5. [Consuming Context - Step by Step](#consuming-context---step-by-step)
6. [Simple Theme Example - Complete Walkthrough](#simple-theme-example---complete-walkthrough)
7. [Common Beginner Mistakes](#common-beginner-mistakes)
8. [User Authentication Context](#user-authentication-context)
9. [Language/Settings Context](#languagesettings-context)
10. [Multiple Contexts](#multiple-contexts)
11. [Project: Theme Switcher App](#project-theme-switcher-app)
12. [Troubleshooting Guide](#troubleshooting-guide)
13. [Best Practices](#best-practices)
14. [Exercises](#exercises)

---

## What is the Context API?

### 🎯 **Simple Explanation**

Imagine you have a big family dinner, and you want to tell everyone that dessert is ready. Instead of going to each person individually, you could just shout "Dessert is ready!" and everyone hears it at once.

That's exactly what the Context API does for React components! Instead of passing data from parent to child to grandchild (like a game of telephone), you can "shout" the data to all components that need it.

### 🔍 **What is Context API?**

The Context API is React's built-in way to share data between components without passing props through every level. Think of it as a "global storage" that any component can access.

### 📚 **Key Concepts (Don't Worry - We'll Learn Each One!)**

- **Context** - The "storage box" that holds your data
- **Provider** - The "delivery service" that gives data to components
- **Consumer** - Components that "receive" the data
- **useContext Hook** - The easy way to get data from context

### 🎯 **When Should You Use Context?**

Use Context when you have data that:

- **Many components need** (like theme colors, user info)
- **Changes frequently** (like login status)
- **Is used across different parts of your app** (like language settings)

**Good examples:**

- 🌙 Theme data (dark/light mode, colors)
- 👤 User information (login status, profile)
- ⚙️ App settings (language, notifications)
- 🛒 Shopping cart (in e-commerce apps)

**Don't use Context for:**

- Data only one component needs
- Data that changes very frequently (like mouse position)
- Simple parent-child communication

---

## The Problem: Prop Drilling

### 🚨 **What is Prop Drilling?**

Prop drilling is when you have to pass data through many component levels, even when intermediate components don't actually use that data. It's like playing a game of telephone - the message gets passed through many people before reaching the person who actually needs it.

### 📊 **Visual Example**

```
App (has theme data)
  ↓ passes theme to
Header (doesn't use theme, just passes it along)
  ↓ passes theme to
Navigation (doesn't use theme, just passes it along)
  ↓ passes theme to
UserMenu (doesn't use theme, just passes it along)
  ↓ passes theme to
ThemeButton (FINALLY uses the theme!)
```

### 💻 **Code Example - The Problem**

```tsx
// ❌ BAD: Prop drilling - passing data through every level
// This is what we want to avoid!

// Step 1: App component has the theme data
const App = () => {
  const [theme, setTheme] = useState("light"); // Theme lives here

  // We have to pass theme to Header, even though Header doesn't use it
  return <Header theme={theme} setTheme={setTheme} />;
};

// Step 2: Header doesn't use theme, but must pass it to Navigation
const Header = ({ theme, setTheme }) => {
  // Header doesn't care about theme, but has to accept and pass it
  return <Navigation theme={theme} setTheme={setTheme} />;
};

// Step 3: Navigation doesn't use theme, but must pass it to UserMenu
const Navigation = ({ theme, setTheme }) => {
  // Navigation doesn't care about theme, but has to accept and pass it
  return <UserMenu theme={theme} setTheme={setTheme} />;
};

// Step 4: UserMenu doesn't use theme, but must pass it to ThemeButton
const UserMenu = ({ theme, setTheme }) => {
  // UserMenu doesn't care about theme, but has to accept and pass it
  return <ThemeButton theme={theme} setTheme={setTheme} />;
};

// Step 5: FINALLY! ThemeButton actually uses the theme
const ThemeButton = ({ theme, setTheme }) => {
  return (
    <button
      onClick={() => setTheme(theme === "light" ? "dark" : "light")}
      className={`px-4 py-2 ${theme === "light" ? "bg-white" : "bg-gray-800"}`}
    >
      Toggle Theme
    </button>
  );
};
```

### 😰 **Why Prop Drilling is Bad**

1. **Hard to maintain** - If you change the data structure, you have to update every component in the chain
2. **Cluttered components** - Components get props they don't actually use
3. **Tight coupling** - Components become dependent on each other
4. **Error prone** - Easy to forget to pass props through one level
5. **Performance issues** - All components re-render when data changes, even if they don't use it

### 🎯 **The Solution: Context API**

Instead of passing data through every level, we can use Context to "broadcast" the data to any component that needs it:

```
App (provides theme data via Context)
  ↓
Header (can access theme directly if needed)
  ↓
Navigation (can access theme directly if needed)
  ↓
UserMenu (can access theme directly if needed)
  ↓
ThemeButton (gets theme directly from Context - no prop drilling!)
```

---

## Creating Context - Step by Step

### 🎯 **What is Creating Context?**

Creating a context is like creating a "radio station" that can broadcast data to any component that "tunes in" to it. It's the first step in setting up your data sharing system.

### 📝 **Step 1: Import createContext**

```tsx
// First, we need to import createContext from React
import { createContext } from "react";
```

### 📝 **Step 2: Create Your Context**

```tsx
// Create the context - this is like creating a "radio station"
const ThemeContext = createContext();

// That's it! You now have a context called ThemeContext
```

### 🎯 **What Just Happened?**

- `createContext()` creates a new context object
- `ThemeContext` is now your "radio station" for theme data
- Any component can now "tune in" to this context to get theme data

### 📝 **Step 3: Add a Default Value (Optional but Recommended)**

```tsx
import { createContext } from "react";

// Create context with a default value
const ThemeContext = createContext("light");

// Now 'light' is the default value if no provider is found
// This prevents errors if someone tries to use the context outside of a provider
```

### 🎯 **Why Use Default Values?**

- **Prevents errors** - If someone tries to use context outside of a provider
- **Provides fallback** - Gives a sensible default when no provider exists
- **Better debugging** - Makes it clear what the default should be

### 📝 **Step 4: With TypeScript (For Better Code Safety)**

```tsx
import { createContext } from "react";

// Step 4a: Define what data your context will hold
interface ThemeContextType {
  theme: string; // The current theme
  setTheme: (theme: string) => void; // Function to change theme
}

// Step 4b: Create context with type information
const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

// The 'undefined' means "no provider found yet"
// TypeScript will help catch errors if you forget to provide the context
```

### 🎯 **TypeScript Benefits**

- **Catches errors early** - TypeScript will warn you if you use context wrong
- **Better autocomplete** - Your editor will suggest available properties
- **Self-documenting** - The interface shows exactly what data is available

### 📋 **Complete Example - Creating Context**

```tsx
// File: ThemeContext.js (or ThemeContext.ts for TypeScript)

import { createContext } from "react";

// For JavaScript - simple version
const ThemeContext = createContext("light");

// For TypeScript - with type safety
interface ThemeContextType {
  theme: string;
  setTheme: (theme: string) => void;
}

const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

// Export it so other files can use it
export { ThemeContext };
export type { ThemeContextType }; // Only needed for TypeScript
```

### ✅ **Checklist - Did You Create Context Correctly?**

- [ ] Imported `createContext` from React
- [ ] Created a context with a descriptive name
- [ ] Added a default value (recommended)
- [ ] Exported the context so other files can use it
- [ ] Added TypeScript types (if using TypeScript)

---

## Providing Context - Step by Step

### 🎯 **What is Providing Context?**

Providing context is like turning on your radio station and broadcasting data to all components that are "listening". The Provider component wraps your app and makes the context data available to all child components.

### 📝 **Step 1: Create State to Share**

```tsx
import { createContext, useState } from "react";

const ThemeContext = createContext();

const App = () => {
  // Step 1: Create the state you want to share
  const [theme, setTheme] = useState("light");

  // This state will be shared with all child components
};
```

### 📝 **Step 2: Create the Value Object**

```tsx
const App = () => {
  const [theme, setTheme] = useState("light");

  // Step 2: Create an object with all the data you want to share
  const value = {
    theme, // The current theme
    setTheme, // Function to change theme
    isDark: theme === "dark", // Helper: is it dark mode?
    isLight: theme === "light", // Helper: is it light mode?
  };
};
```

### 📝 **Step 3: Wrap Components with Provider**

```tsx
const App = () => {
  const [theme, setTheme] = useState("light");

  const value = {
    theme,
    setTheme,
    isDark: theme === "dark",
    isLight: theme === "light",
  };

  // Step 3: Wrap your components with ThemeContext.Provider
  return (
    <ThemeContext.Provider value={value}>
      <div className="min-h-screen bg-gray-100">
        <Header />
        <Main />
        <Footer />
      </div>
    </ThemeContext.Provider>
  );
};
```

### 🎯 **What Just Happened?**

- `ThemeContext.Provider` is like a "broadcasting tower"
- `value={value}` is the data being broadcast
- All components inside the Provider can now access this data
- Components outside the Provider cannot access this data

### 📝 **Step 4: Create a Custom Hook (Recommended)**

```tsx
import { createContext, useState, useContext } from "react";

const ThemeContext = createContext();

// Step 4: Create a custom hook for easier access
const useTheme = () => {
  const context = useContext(ThemeContext);

  // Error checking - make sure we're inside a provider
  if (!context) {
    throw new Error("useTheme must be used within a ThemeProvider");
  }

  return context;
};
```

### 🎯 **Why Create a Custom Hook?**

- **Easier to use** - Just call `useTheme()` instead of `useContext(ThemeContext)`
- **Error checking** - Automatically checks if you're inside a provider
- **Better debugging** - Clear error messages if something goes wrong
- **Cleaner code** - Components don't need to know about the context directly

### 📝 **Step 5: Create a Provider Component (Best Practice)**

```tsx
// Step 5: Create a separate provider component
const ThemeProvider = ({ children }) => {
  const [theme, setTheme] = useState("light");

  const value = {
    theme,
    setTheme,
    isDark: theme === "dark",
    isLight: theme === "light",
  };

  return (
    <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>
  );
};

// Now your App component is much cleaner
const App = () => {
  return (
    <ThemeProvider>
      <div className="min-h-screen bg-gray-100">
        <Header />
        <Main />
        <Footer />
      </div>
    </ThemeProvider>
  );
};
```

### 🎯 **Benefits of Separate Provider Component**

- **Reusable** - Can use the same provider in different parts of your app
- **Cleaner App** - App component focuses on layout, not context logic
- **Easier testing** - Can test the provider separately
- **Better organization** - Context logic is in one place

### 📋 **Complete Example - Providing Context**

```tsx
// File: ThemeProvider.js

import { createContext, useState, useContext } from "react";

// 1. Create the context
const ThemeContext = createContext();

// 2. Create custom hook
const useTheme = () => {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error("useTheme must be used within a ThemeProvider");
  }
  return context;
};

// 3. Create provider component
const ThemeProvider = ({ children }) => {
  // State that will be shared
  const [theme, setTheme] = useState("light");

  // Value object with all shared data
  const value = {
    theme,
    setTheme,
    isDark: theme === "dark",
    isLight: theme === "light",
  };

  // Provide the context to all children
  return (
    <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>
  );
};

// Export both the hook and provider
export { ThemeProvider, useTheme };
```

### ✅ **Checklist - Did You Provide Context Correctly?**

- [ ] Created state to share
- [ ] Created a value object with all shared data
- [ ] Wrapped components with `Context.Provider`
- [ ] Passed the value object to the provider
- [ ] Created a custom hook for easier access
- [ ] Added error checking in the custom hook
- [ ] Exported the provider and hook

---

## Consuming Context - Step by Step

### 🎯 **What is Consuming Context?**

Consuming context is like "tuning in" to a radio station to listen to the broadcast. It's how components get access to the data that was provided by the Context Provider.

### 📝 **Step 1: Import the Custom Hook**

```tsx
// Step 1: Import the custom hook you created
import { useTheme } from "./ThemeProvider";
// OR if you're using useContext directly:
import { useContext } from "react";
import { ThemeContext } from "./ThemeContext";
```

### 📝 **Step 2: Use the Hook in Your Component**

```tsx
// Step 2: Call the hook to get the context data
const ThemeButton = () => {
  // Get all the data from the context
  const { theme, setTheme, isDark, isLight } = useTheme();

  // Now you can use theme, setTheme, isDark, isLight in your component
};
```

### 📝 **Step 3: Use the Data in Your Component**

```tsx
const ThemeButton = () => {
  // Get the context data
  const { theme, setTheme } = useTheme();

  // Step 3: Use the data in your component
  return (
    <button
      onClick={() => setTheme(theme === "light" ? "dark" : "light")}
      className={`px-4 py-2 rounded ${
        theme === "light"
          ? "bg-white text-black border"
          : "bg-gray-800 text-white"
      }`}
    >
      {theme === "light" ? "🌙 Dark" : "☀️ Light"}
    </button>
  );
};
```

### 🎯 **What Just Happened?**

- `useTheme()` "tunes in" to the ThemeContext
- It returns all the data that was provided by the ThemeProvider
- The component can now use `theme` and `setTheme` directly
- No need to pass props through multiple levels!

### 📝 **Method 1: Using Custom Hook (Recommended)**

```tsx
import { useTheme } from "./ThemeProvider";

const ThemeButton = () => {
  // Clean and simple - just call the hook
  const { theme, setTheme } = useTheme();

  return (
    <button
      onClick={() => setTheme(theme === "light" ? "dark" : "light")}
      className={`px-4 py-2 rounded ${
        theme === "light"
          ? "bg-white text-black border"
          : "bg-gray-800 text-white"
      }`}
    >
      {theme === "light" ? "🌙 Dark" : "☀️ Light"}
    </button>
  );
};
```

### 📝 **Method 2: Using useContext Directly**

```tsx
import { useContext } from "react";
import { ThemeContext } from "./ThemeContext";

const ThemeButton = () => {
  // More verbose - need to use useContext directly
  const { theme, setTheme } = useContext(ThemeContext);

  return (
    <button
      onClick={() => setTheme(theme === "light" ? "dark" : "light")}
      className={`px-4 py-2 rounded ${
        theme === "light"
          ? "bg-white text-black border"
          : "bg-gray-800 text-white"
      }`}
    >
      {theme === "light" ? "🌙 Dark" : "☀️ Light"}
    </button>
  );
};
```

### 📝 **Method 3: Context.Consumer (Old Way - Don't Use This)**

```tsx
// ❌ OLD WAY - Don't use this anymore
const ThemeButton = () => {
  return (
    <ThemeContext.Consumer>
      {({ theme, setTheme }) => (
        <button
          onClick={() => setTheme(theme === "light" ? "dark" : "light")}
          className={`px-4 py-2 rounded ${
            theme === "light"
              ? "bg-white text-black border"
              : "bg-gray-800 text-white"
          }`}
        >
          {theme === "light" ? "🌙 Dark" : "☀️ Light"}
        </button>
      )}
    </ThemeContext.Consumer>
  );
};
```

### 🎯 **Why Use Custom Hooks Instead of useContext?**

| Custom Hook (`useTheme()`)  | useContext Direct                |
| --------------------------- | -------------------------------- |
| ✅ Clean and simple         | ❌ More verbose                  |
| ✅ Automatic error checking | ❌ No error checking             |
| ✅ Better debugging         | ❌ Harder to debug               |
| ✅ Consistent API           | ❌ Need to remember context name |

### 📋 **Complete Example - Consuming Context**

```tsx
// File: ThemeButton.js

import { useTheme } from "./ThemeProvider";

const ThemeButton = () => {
  // Step 1: Get the context data
  const { theme, setTheme, isDark } = useTheme();

  // Step 2: Create a function to toggle theme
  const toggleTheme = () => {
    setTheme(theme === "light" ? "dark" : "light");
  };

  // Step 3: Use the data in your JSX
  return (
    <button
      onClick={toggleTheme}
      className={`px-4 py-2 rounded transition-colors ${
        isDark
          ? "bg-gray-800 text-white hover:bg-gray-700"
          : "bg-white text-black border hover:bg-gray-50"
      }`}
    >
      {isDark ? "☀️ Light Mode" : "🌙 Dark Mode"}
    </button>
  );
};

export default ThemeButton;
```

### ✅ **Checklist - Did You Consume Context Correctly?**

- [ ] Imported the custom hook or useContext
- [ ] Called the hook at the top of your component
- [ ] Destructured the data you need from the context
- [ ] Used the data in your component's JSX
- [ ] Used the setter function to update the context data
- [ ] Component is inside a Provider (or you'll get an error)

---

## Simple Theme Example - Complete Walkthrough

### 🎯 **What We're Building**

A complete theme system where:

- Users can switch between light and dark themes
- All components automatically update their colors
- No prop drilling needed!

### 📁 **File Structure**

```
src/
  ├── ThemeProvider.js    (Context setup)
  ├── Header.js          (Uses theme)
  ├── Main.js            (Uses theme)
  └── App.js             (Wraps everything)
```

### 📝 **Step 1: Create the Context Provider**

```tsx
// File: ThemeProvider.js

import { createContext, useContext, useState } from "react";

// Step 1a: Create the context (our "radio station")
const ThemeContext = createContext();

// Step 1b: Create a custom hook for easy access
const useTheme = () => {
  const context = useContext(ThemeContext);

  // Error checking - make sure we're inside a provider
  if (!context) {
    throw new Error("useTheme must be used within ThemeProvider");
  }

  return context;
};

// Step 1c: Create the provider component
const ThemeProvider = ({ children }) => {
  // State to track the current theme
  const [theme, setTheme] = useState("light");

  // Function to toggle between light and dark
  const toggleTheme = () => {
    setTheme((prev) => (prev === "light" ? "dark" : "light"));
  };

  // Object containing all the data we want to share
  const value = {
    theme, // Current theme ("light" or "dark")
    toggleTheme, // Function to switch themes
    isDark: theme === "dark", // Helper: is it dark mode?
    isLight: theme === "light", // Helper: is it light mode?
  };

  // Provide the context to all child components
  return (
    <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>
  );
};

// Export the provider and hook
export { ThemeProvider, useTheme };
```

### 📝 **Step 2: Create the Header Component**

```tsx
// File: Header.js

import { useTheme } from "./ThemeProvider";

const Header = () => {
  // Get theme data from context
  const { theme, toggleTheme } = useTheme();

  return (
    <header className={`p-4 ${theme === "light" ? "bg-white" : "bg-gray-800"}`}>
      <div className="flex justify-between items-center">
        {/* App title */}
        <h1
          className={`text-xl font-bold ${
            theme === "light" ? "text-gray-800" : "text-white"
          }`}
        >
          My App
        </h1>

        {/* Theme toggle button */}
        <button
          onClick={toggleTheme}
          className={`px-4 py-2 rounded ${
            theme === "light"
              ? "bg-gray-200 text-gray-800"
              : "bg-gray-700 text-white"
          }`}
        >
          {theme === "light" ? "🌙" : "☀️"}
        </button>
      </div>
    </header>
  );
};

export default Header;
```

### 📝 **Step 3: Create the Main Component**

```tsx
// File: Main.js

import { useTheme } from "./ThemeProvider";

const Main = () => {
  // Get theme data from context
  const { theme } = useTheme();

  return (
    <main
      className={`p-6 min-h-screen ${
        theme === "light" ? "bg-gray-50" : "bg-gray-900"
      }`}
    >
      <div
        className={`p-6 rounded-lg ${
          theme === "light" ? "bg-white" : "bg-gray-800"
        }`}
      >
        <h2
          className={`text-2xl font-bold mb-4 ${
            theme === "light" ? "text-gray-800" : "text-white"
          }`}
        >
          Welcome to My App
        </h2>
        <p
          className={`${theme === "light" ? "text-gray-600" : "text-gray-300"}`}
        >
          This content changes color based on the theme!
        </p>
      </div>
    </main>
  );
};

export default Main;
```

### 📝 **Step 4: Create the App Component**

```tsx
// File: App.js

import { ThemeProvider } from "./ThemeProvider";
import Header from "./Header";
import Main from "./Main";

const App = () => {
  return (
    // Wrap everything with ThemeProvider
    <ThemeProvider>
      <Header />
      <Main />
    </ThemeProvider>
  );
};

export default App;
```

### 🎯 **How It All Works Together**

1. **ThemeProvider** creates the context and manages the theme state
2. **Header** and **Main** components use `useTheme()` to get theme data
3. When user clicks the toggle button, `toggleTheme()` updates the state
4. All components automatically re-render with new colors
5. No props need to be passed between components!

### 🎨 **Visual Flow**

```
ThemeProvider (manages theme state)
    ↓ provides theme data
Header (gets theme via useTheme())
    ↓
Main (gets theme via useTheme())
    ↓
When toggle button clicked:
    ↓
toggleTheme() updates state
    ↓
All components re-render with new theme
```

### ✅ **What You Learned**

- How to create a context provider
- How to use custom hooks for context
- How components can access shared data
- How to update shared state from any component
- How to avoid prop drilling

### 🚀 **Try It Yourself**

1. Create the files above
2. Run your app
3. Click the theme toggle button
4. Watch all components change colors instantly!

---

## Common Beginner Mistakes

### 🚨 **Mistake 1: Using Context Outside of Provider**

```tsx
// ❌ WRONG: Using context outside of provider
const ThemeButton = () => {
  const { theme } = useTheme(); // This will throw an error!
  return <button>{theme}</button>;
};

const App = () => {
  return <ThemeButton />; // No ThemeProvider wrapper!
};

// ✅ CORRECT: Wrap with provider
const App = () => {
  return (
    <ThemeProvider>
      <ThemeButton />
    </ThemeProvider>
  );
};
```

### 🚨 **Mistake 2: Forgetting to Export Context**

```tsx
// ❌ WRONG: Context not exported
const ThemeContext = createContext(); // Not exported!

// ✅ CORRECT: Export the context
export const ThemeContext = createContext();
```

### 🚨 **Mistake 3: Not Providing a Value**

```tsx
// ❌ WRONG: Provider without value
<ThemeContext.Provider>
  <App />
</ThemeContext.Provider>

// ✅ CORRECT: Provide a value
<ThemeContext.Provider value={{ theme, setTheme }}>
  <App />
</ThemeContext.Provider>
```

### 🚨 **Mistake 4: Creating Context Inside Component**

```tsx
// ❌ WRONG: Creating context inside component
const App = () => {
  const ThemeContext = createContext(); // This creates a new context every render!

  return (
    <ThemeContext.Provider value={{ theme: "light" }}>
      <Header />
    </ThemeContext.Provider>
  );
};

// ✅ CORRECT: Create context outside component
const ThemeContext = createContext(); // Created once, outside component

const App = () => {
  return (
    <ThemeContext.Provider value={{ theme: "light" }}>
      <Header />
    </ThemeContext.Provider>
  );
};
```

### 🚨 **Mistake 5: Not Using Custom Hooks**

```tsx
// ❌ WRONG: Using useContext directly everywhere
const Header = () => {
  const context = useContext(ThemeContext); // No error checking!
  return <div>{context.theme}</div>;
};

// ✅ CORRECT: Use custom hook with error checking
const Header = () => {
  const { theme } = useTheme(); // Has error checking built-in
  return <div>{theme}</div>;
};
```

### 🚨 **Mistake 6: Overusing Context**

```tsx
// ❌ WRONG: Context for everything
const ButtonContext = createContext(); // Only used by one component
const InputContext = createContext(); // Only used by one component

// ✅ CORRECT: Use context for truly global data
const ThemeContext = createContext(); // Used by many components
const UserContext = createContext(); // Used by many components
```

### 🚨 **Mistake 7: Not Memoizing Context Value**

```tsx
// ❌ WRONG: New object every render
const ThemeProvider = ({ children }) => {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
};

// ✅ CORRECT: Memoize the value
const ThemeProvider = ({ children }) => {
  const [theme, setTheme] = useState("light");

  const value = useMemo(() => ({ theme, setTheme }), [theme]);

  return (
    <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>
  );
};
```

### 🚨 **Mistake 8: Forgetting to Import useContext**

```tsx
// ❌ WRONG: Forgot to import useContext
import { createContext } from "react";

const useTheme = () => {
  const context = useContext(ThemeContext); // Error: useContext is not defined!
  return context;
};

// ✅ CORRECT: Import useContext
import { createContext, useContext } from "react";

const useTheme = () => {
  const context = useContext(ThemeContext);
  return context;
};
```

### 🎯 **Quick Checklist to Avoid Mistakes**

- [ ] Context created outside of components
- [ ] Context exported from the file
- [ ] Provider wraps all components that need the context
- [ ] Provider has a value prop
- [ ] Custom hook has error checking
- [ ] Context value is memoized (if needed)
- [ ] All necessary imports are included
- [ ] Context is only used for truly global data

---

## User Authentication Context

Context is perfect for user authentication:

```tsx
import { createContext, useContext, useState, useEffect } from "react";

const AuthContext = createContext();

const useAuth = () => {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error("useAuth must be used within AuthProvider");
  }
  return context;
};

const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  // Simulate checking if user is logged in
  useEffect(() => {
    const checkAuth = async () => {
      // Simulate API call
      await new Promise((resolve) => setTimeout(resolve, 1000));

      // Check localStorage for user data
      const savedUser = localStorage.getItem("user");
      if (savedUser) {
        setUser(JSON.parse(savedUser));
      }
      setLoading(false);
    };

    checkAuth();
  }, []);

  const login = async (email, password) => {
    setLoading(true);

    // Simulate API call
    await new Promise((resolve) => setTimeout(resolve, 1000));

    const userData = {
      id: 1,
      name: "John Doe",
      email: email,
    };

    setUser(userData);
    localStorage.setItem("user", JSON.stringify(userData));
    setLoading(false);
  };

  const logout = () => {
    setUser(null);
    localStorage.removeItem("user");
  };

  const value = {
    user,
    login,
    logout,
    loading,
    isAuthenticated: !!user,
  };

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
};

// Components that use auth
const LoginForm = () => {
  const { login, loading } = useAuth();
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault();
    login(email, password);
  };

  return (
    <form
      onSubmit={handleSubmit}
      className="max-w-md mx-auto p-6 bg-white rounded-lg shadow"
    >
      <h2 className="text-2xl font-bold mb-4">Login</h2>

      <div className="space-y-4">
        <input
          type="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          placeholder="Email"
          className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
          required
        />

        <input
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          placeholder="Password"
          className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
          required
        />

        <button
          type="submit"
          disabled={loading}
          className="w-full px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700 disabled:bg-gray-400"
        >
          {loading ? "Logging in..." : "Login"}
        </button>
      </div>
    </form>
  );
};

const UserProfile = () => {
  const { user, logout } = useAuth();

  return (
    <div className="max-w-md mx-auto p-6 bg-white rounded-lg shadow">
      <h2 className="text-2xl font-bold mb-4">Profile</h2>

      <div className="space-y-2 mb-4">
        <p>
          <strong>Name:</strong> {user.name}
        </p>
        <p>
          <strong>Email:</strong> {user.email}
        </p>
      </div>

      <button
        onClick={logout}
        className="w-full px-4 py-2 bg-red-600 text-white rounded hover:bg-red-700"
      >
        Logout
      </button>
    </div>
  );
};

const App = () => {
  const { isAuthenticated, loading } = useAuth();

  if (loading) {
    return (
      <div className="min-h-screen flex items-center justify-center">
        <div className="text-xl">Loading...</div>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-gray-100 py-8">
      {isAuthenticated ? <UserProfile /> : <LoginForm />}
    </div>
  );
};

// Wrap App with AuthProvider
const AppWithAuth = () => {
  return (
    <AuthProvider>
      <App />
    </AuthProvider>
  );
};

export default AppWithAuth;
```

---

## Language/Settings Context

Context is great for app settings:

```tsx
import { createContext, useContext, useState } from "react";

const SettingsContext = createContext();

const useSettings = () => {
  const context = useContext(SettingsContext);
  if (!context) {
    throw new Error("useSettings must be used within SettingsProvider");
  }
  return context;
};

const SettingsProvider = ({ children }) => {
  const [language, setLanguage] = useState("en");
  const [notifications, setNotifications] = useState(true);
  const [sound, setSound] = useState(false);

  const translations = {
    en: {
      title: "Settings",
      language: "Language",
      notifications: "Notifications",
      sound: "Sound",
      save: "Save",
    },
    es: {
      title: "Configuración",
      language: "Idioma",
      notifications: "Notificaciones",
      sound: "Sonido",
      save: "Guardar",
    },
  };

  const t = (key) => translations[language][key] || key;

  const value = {
    language,
    setLanguage,
    notifications,
    setNotifications,
    sound,
    setSound,
    t,
  };

  return (
    <SettingsContext.Provider value={value}>
      {children}
    </SettingsContext.Provider>
  );
};

const SettingsPage = () => {
  const {
    language,
    setLanguage,
    notifications,
    setNotifications,
    sound,
    setSound,
    t,
  } = useSettings();

  return (
    <div className="max-w-md mx-auto p-6 bg-white rounded-lg shadow">
      <h1 className="text-2xl font-bold mb-6">{t("title")}</h1>

      <div className="space-y-6">
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-2">
            {t("language")}
          </label>
          <select
            value={language}
            onChange={(e) => setLanguage(e.target.value)}
            className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
          >
            <option value="en">English</option>
            <option value="es">Español</option>
          </select>
        </div>

        <div className="flex items-center justify-between">
          <label className="text-sm font-medium text-gray-700">
            {t("notifications")}
          </label>
          <input
            type="checkbox"
            checked={notifications}
            onChange={(e) => setNotifications(e.target.checked)}
            className="h-4 w-4 text-blue-600 focus:ring-blue-500 border-gray-300 rounded"
          />
        </div>

        <div className="flex items-center justify-between">
          <label className="text-sm font-medium text-gray-700">
            {t("sound")}
          </label>
          <input
            type="checkbox"
            checked={sound}
            onChange={(e) => setSound(e.target.checked)}
            className="h-4 w-4 text-blue-600 focus:ring-blue-500 border-gray-300 rounded"
          />
        </div>

        <button className="w-full px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700">
          {t("save")}
        </button>
      </div>
    </div>
  );
};

const App = () => {
  return (
    <SettingsProvider>
      <div className="min-h-screen bg-gray-100 py-8">
        <SettingsPage />
      </div>
    </SettingsProvider>
  );
};

export default App;
```

---

## Multiple Contexts

You can use multiple contexts in the same app:

```tsx
import { createContext, useContext, useState } from "react";

// Theme Context
const ThemeContext = createContext();
const useTheme = () => {
  const context = useContext(ThemeContext);
  if (!context) throw new Error("useTheme must be used within ThemeProvider");
  return context;
};

// User Context
const UserContext = createContext();
const useUser = () => {
  const context = useContext(UserContext);
  if (!context) throw new Error("useUser must be used within UserProvider");
  return context;
};

// Theme Provider
const ThemeProvider = ({ children }) => {
  const [theme, setTheme] = useState("light");

  const value = {
    theme,
    setTheme,
    isDark: theme === "dark",
  };

  return (
    <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>
  );
};

// User Provider
const UserProvider = ({ children }) => {
  const [user, setUser] = useState({
    name: "John Doe",
    email: "john@example.com",
  });

  const value = {
    user,
    setUser,
  };

  return <UserContext.Provider value={value}>{children}</UserContext.Provider>;
};

// Component that uses both contexts
const Header = () => {
  const { theme, setTheme } = useTheme();
  const { user } = useUser();

  return (
    <header className={`p-4 ${theme === "light" ? "bg-white" : "bg-gray-800"}`}>
      <div className="flex justify-between items-center">
        <h1
          className={`text-xl font-bold ${
            theme === "light" ? "text-gray-800" : "text-white"
          }`}
        >
          Welcome, {user.name}!
        </h1>
        <button
          onClick={() => setTheme(theme === "light" ? "dark" : "light")}
          className={`px-4 py-2 rounded ${
            theme === "light"
              ? "bg-gray-200 text-gray-800"
              : "bg-gray-700 text-white"
          }`}
        >
          {theme === "light" ? "🌙" : "☀️"}
        </button>
      </div>
    </header>
  );
};

const App = () => {
  return (
    <ThemeProvider>
      <UserProvider>
        <div className="min-h-screen bg-gray-100">
          <Header />
        </div>
      </UserProvider>
    </ThemeProvider>
  );
};

export default App;
```

---

## Project: Theme Switcher App

Let's build a complete app with theme switching:

```tsx
import { createContext, useContext, useState } from "react";

// Theme Context
const ThemeContext = createContext();

const useTheme = () => {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error("useTheme must be used within ThemeProvider");
  }
  return context;
};

const ThemeProvider = ({ children }) => {
  const [theme, setTheme] = useState("light");

  const themes = {
    light: {
      name: "Light",
      bg: "bg-gray-50",
      card: "bg-white",
      text: "text-gray-800",
      textSecondary: "text-gray-600",
      border: "border-gray-200",
      button: "bg-blue-600 hover:bg-blue-700 text-white",
      buttonSecondary: "bg-gray-200 hover:bg-gray-300 text-gray-800",
    },
    dark: {
      name: "Dark",
      bg: "bg-gray-900",
      card: "bg-gray-800",
      text: "text-white",
      textSecondary: "text-gray-300",
      border: "border-gray-700",
      button: "bg-blue-500 hover:bg-blue-600 text-white",
      buttonSecondary: "bg-gray-700 hover:bg-gray-600 text-white",
    },
    blue: {
      name: "Blue",
      bg: "bg-blue-50",
      card: "bg-blue-100",
      text: "text-blue-900",
      textSecondary: "text-blue-700",
      border: "border-blue-200",
      button: "bg-blue-600 hover:bg-blue-700 text-white",
      buttonSecondary: "bg-blue-200 hover:bg-blue-300 text-blue-800",
    },
  };

  const currentTheme = themes[theme];

  const value = {
    theme,
    setTheme,
    themes: Object.keys(themes),
    currentTheme,
  };

  return (
    <ThemeContext.Provider value={value}>
      <div className={`min-h-screen ${currentTheme.bg}`}>{children}</div>
    </ThemeContext.Provider>
  );
};

const Header = () => {
  const { theme, setTheme, themes, currentTheme } = useTheme();

  return (
    <header
      className={`p-4 border-b ${currentTheme.border} ${currentTheme.card}`}
    >
      <div className="max-w-4xl mx-auto flex justify-between items-center">
        <h1 className={`text-2xl font-bold ${currentTheme.text}`}>
          Theme Switcher App
        </h1>

        <div className="flex space-x-2">
          {themes.map((themeName) => (
            <button
              key={themeName}
              onClick={() => setTheme(themeName)}
              className={`px-3 py-1 rounded text-sm ${
                theme === themeName
                  ? currentTheme.button
                  : currentTheme.buttonSecondary
              }`}
            >
              {themes[themeName].name}
            </button>
          ))}
        </div>
      </div>
    </header>
  );
};

const Card = ({ title, content }) => {
  const { currentTheme } = useTheme();

  return (
    <div
      className={`p-6 rounded-lg border ${currentTheme.card} ${currentTheme.border}`}
    >
      <h3 className={`text-lg font-semibold mb-2 ${currentTheme.text}`}>
        {title}
      </h3>
      <p className={`${currentTheme.textSecondary}`}>{content}</p>
    </div>
  );
};

const Main = () => {
  const { currentTheme } = useTheme();

  return (
    <main className="max-w-4xl mx-auto p-6">
      <div className="mb-8">
        <h2 className={`text-3xl font-bold mb-4 ${currentTheme.text}`}>
          Welcome to Our App
        </h2>
        <p className={`text-lg ${currentTheme.textSecondary}`}>
          This app demonstrates how to use React Context API for theme
          management. Try switching themes using the buttons in the header!
        </p>
      </div>

      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <Card
          title="Feature 1"
          content="This card changes color based on the selected theme. The Context API makes it easy to share theme data across all components."
        />
        <Card
          title="Feature 2"
          content="No need to pass theme props through every component. Just use the useTheme hook anywhere in your app!"
        />
        <Card
          title="Feature 3"
          content="The theme state is managed in one place and automatically updates all components that use it."
        />
      </div>

      <div className="mt-8 p-6 rounded-lg border border-dashed border-gray-400">
        <h3 className={`text-xl font-semibold mb-4 ${currentTheme.text}`}>
          How it works:
        </h3>
        <ol className={`space-y-2 ${currentTheme.textSecondary}`}>
          <li>1. Create a Context with createContext()</li>
          <li>2. Create a Provider component that manages the state</li>
          <li>3. Wrap your app with the Provider</li>
          <li>4. Use useContext() or a custom hook to access the data</li>
        </ol>
      </div>
    </main>
  );
};

const App = () => {
  return (
    <ThemeProvider>
      <Header />
      <Main />
    </ThemeProvider>
  );
};

export default App;
```

---

## Troubleshooting Guide

### 🚨 **Error: "useTheme must be used within a ThemeProvider"**

**What it means:** You're trying to use a context hook outside of its provider.

**How to fix:**

```tsx
// ❌ WRONG: Component outside provider
const App = () => {
  return <ThemeButton />; // ThemeButton uses useTheme() but no provider!
};

// ✅ CORRECT: Wrap with provider
const App = () => {
  return (
    <ThemeProvider>
      <ThemeButton />
    </ThemeProvider>
  );
};
```

### 🚨 **Error: "Cannot read property 'theme' of undefined"**

**What it means:** The context value is undefined, usually because no value was provided.

**How to fix:**

```tsx
// ❌ WRONG: No value provided
<ThemeContext.Provider>
  <App />
</ThemeContext.Provider>

// ✅ CORRECT: Provide a value
<ThemeContext.Provider value={{ theme, setTheme }}>
  <App />
</ThemeContext.Provider>
```

### 🚨 **Error: "useContext is not defined"**

**What it means:** You forgot to import `useContext` from React.

**How to fix:**

```tsx
// ❌ WRONG: Missing import
import { createContext } from "react";

// ✅ CORRECT: Import useContext
import { createContext, useContext } from "react";
```

### 🚨 **Problem: Context not updating components**

**What it means:** Components aren't re-rendering when context changes.

**Possible causes:**

1. **New object every render** - Context value is recreated each time
2. **Missing dependency** - useMemo/useCallback missing dependencies

**How to fix:**

```tsx
// ❌ WRONG: New object every render
const ThemeProvider = ({ children }) => {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
};

// ✅ CORRECT: Memoize the value
const ThemeProvider = ({ children }) => {
  const [theme, setTheme] = useState("light");

  const value = useMemo(() => ({ theme, setTheme }), [theme]);

  return (
    <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>
  );
};
```

### 🚨 **Problem: Multiple contexts with same name**

**What it means:** You have multiple contexts with the same name, causing conflicts.

**How to fix:**

```tsx
// ❌ WRONG: Same name in different files
// File1.js
const ThemeContext = createContext();

// File2.js
const ThemeContext = createContext(); // Conflict!

// ✅ CORRECT: Use unique names
// File1.js
const AppThemeContext = createContext();

// File2.js
const UserThemeContext = createContext();
```

### 🚨 **Problem: Context value is always the default**

**What it means:** The provider isn't updating the context value properly.

**How to fix:**

```tsx
// ❌ WRONG: Not updating state
const ThemeProvider = ({ children }) => {
  const [theme, setTheme] = useState("light");

  // setTheme is never called, so theme never changes
  const value = { theme, setTheme };

  return (
    <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>
  );
};

// ✅ CORRECT: Actually use setTheme
const ThemeProvider = ({ children }) => {
  const [theme, setTheme] = useState("light");

  const toggleTheme = () => {
    setTheme((prev) => (prev === "light" ? "dark" : "light"));
  };

  const value = { theme, setTheme: toggleTheme };

  return (
    <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>
  );
};
```

### 🚨 **Problem: "Maximum update depth exceeded"**

**What it means:** You have an infinite loop in your context updates.

**How to fix:**

```tsx
// ❌ WRONG: Infinite loop
const ThemeProvider = ({ children }) => {
  const [theme, setTheme] = useState("light");

  // This runs every render and changes theme!
  useEffect(() => {
    setTheme("dark");
  });

  const value = { theme, setTheme };

  return (
    <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>
  );
};

// ✅ CORRECT: Only run effect when needed
const ThemeProvider = ({ children }) => {
  const [theme, setTheme] = useState("light");

  // Only run once on mount
  useEffect(() => {
    const savedTheme = localStorage.getItem("theme");
    if (savedTheme) {
      setTheme(savedTheme);
    }
  }, []); // Empty dependency array

  const value = { theme, setTheme };

  return (
    <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>
  );
};
```

### 🔧 **Debugging Tips**

1. **Check the browser console** - Most context errors show clear error messages
2. **Use React DevTools** - See the context value in the component tree
3. **Add console.log** - Log the context value to see what's being provided
4. **Check imports** - Make sure all necessary imports are included
5. **Verify provider placement** - Make sure the provider wraps all components that need the context

### 📋 **Quick Debug Checklist**

- [ ] Context is created outside of components
- [ ] Provider wraps all components that use the context
- [ ] Provider has a value prop
- [ ] All necessary imports are included
- [ ] Custom hook has error checking
- [ ] Context value is memoized (if needed)
- [ ] No infinite loops in useEffect
- [ ] Context names are unique across your app

---

## Best Practices

### 1. Create Custom Hooks

```tsx
// ✅ GOOD: Custom hook with error checking
const useTheme = () => {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error("useTheme must be used within ThemeProvider");
  }
  return context;
};

// ❌ BAD: Using useContext directly everywhere
const Component = () => {
  const context = useContext(ThemeContext); // No error checking!
  return <div>{context.theme}</div>;
};
```

### 2. Split Contexts by Domain

```tsx
// ✅ GOOD: Separate contexts for different concerns
const ThemeContext = createContext();
const UserContext = createContext();
const SettingsContext = createContext();

// ❌ BAD: One giant context with everything
const AppContext = createContext(); // Contains theme, user, settings, etc.
```

### 3. Provide Meaningful Default Values

```tsx
// ✅ GOOD: Meaningful default
const ThemeContext = createContext("light");

// ❌ BAD: No default or confusing default
const ThemeContext = createContext();
```

### 4. Don't Overuse Context

```tsx
// ✅ GOOD: Use Context for truly global data
const ThemeContext = createContext(); // Used by many components

// ❌ BAD: Context for local component state
const ButtonContext = createContext(); // Only used by one component
```

### 5. Memoize Context Values

```tsx
// ✅ GOOD: Memoize to prevent unnecessary re-renders
const ThemeProvider = ({ children }) => {
  const [theme, setTheme] = useState("light");

  const value = useMemo(
    () => ({
      theme,
      setTheme,
    }),
    [theme]
  );

  return (
    <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>
  );
};
```

---

## Exercises

### 🎯 **Exercise 1: Language Switcher (Beginner)**

**Goal:** Create a language context that switches between English and Spanish.

**What you'll learn:**

- How to create a context for translations
- How to switch languages dynamically
- How to use context in multiple components

**Step-by-step instructions:**

1. **Create the Language Context**

   ```tsx
   // File: LanguageProvider.js
   import { createContext, useContext, useState } from "react";

   const LanguageContext = createContext();

   const useLanguage = () => {
     const context = useContext(LanguageContext);
     if (!context) {
       throw new Error("useLanguage must be used within LanguageProvider");
     }
     return context;
   };
   ```

2. **Add translations and state**

   ```tsx
   const LanguageProvider = ({ children }) => {
     const [language, setLanguage] = useState("en");

     const translations = {
       en: {
         welcome: "Welcome",
         hello: "Hello",
         goodbye: "Goodbye",
       },
       es: {
         welcome: "Bienvenido",
         hello: "Hola",
         goodbye: "Adiós",
       },
     };

     const t = (key) => translations[language][key];

     const value = { language, setLanguage, t };

     return (
       <LanguageContext.Provider value={value}>
         {children}
       </LanguageContext.Provider>
     );
   };
   ```

3. **Create a language switcher component**

   ```tsx
   const LanguageSwitcher = () => {
     const { language, setLanguage } = useLanguage();

     return (
       <select value={language} onChange={(e) => setLanguage(e.target.value)}>
         <option value="en">English</option>
         <option value="es">Español</option>
       </select>
     );
   };
   ```

4. **Use translations in components**
   ```tsx
   const WelcomeMessage = () => {
     const { t } = useLanguage();

     return (
       <div>
         <h1>{t("welcome")}</h1>
         <p>{t("hello")}</p>
       </div>
     );
   };
   ```

**✅ Test it:** Change the language and see all text update!

---

### 🎯 **Exercise 2: User Preferences (Intermediate)**

**Goal:** Build a context for user preferences (theme, notifications, sound).

**What you'll learn:**

- How to manage multiple settings in one context
- How to persist data in localStorage
- How to create a settings page

**Step-by-step instructions:**

1. **Create the Settings Context**

   ```tsx
   // File: SettingsProvider.js
   import { createContext, useContext, useState, useEffect } from "react";

   const SettingsContext = createContext();

   const useSettings = () => {
     const context = useContext(SettingsContext);
     if (!context) {
       throw new Error("useSettings must be used within SettingsProvider");
     }
     return context;
   };
   ```

2. **Add multiple settings and localStorage**

   ```tsx
   const SettingsProvider = ({ children }) => {
     const [settings, setSettings] = useState({
       theme: "light",
       notifications: true,
       sound: false,
     });

     // Load settings from localStorage on mount
     useEffect(() => {
       const savedSettings = localStorage.getItem("userSettings");
       if (savedSettings) {
         setSettings(JSON.parse(savedSettings));
       }
     }, []);

     // Save settings to localStorage when they change
     useEffect(() => {
       localStorage.setItem("userSettings", JSON.stringify(settings));
     }, [settings]);

     const updateSetting = (key, value) => {
       setSettings((prev) => ({ ...prev, [key]: value }));
     };

     const value = { settings, updateSetting };

     return (
       <SettingsContext.Provider value={value}>
         {children}
       </SettingsContext.Provider>
     );
   };
   ```

3. **Create a settings page**
   ```tsx
   const SettingsPage = () => {
     const { settings, updateSetting } = useSettings();

     return (
       <div>
         <h2>Settings</h2>

         <div>
           <label>Theme:</label>
           <select
             value={settings.theme}
             onChange={(e) => updateSetting("theme", e.target.value)}
           >
             <option value="light">Light</option>
             <option value="dark">Dark</option>
           </select>
         </div>

         <div>
           <label>
             <input
               type="checkbox"
               checked={settings.notifications}
               onChange={(e) =>
                 updateSetting("notifications", e.target.checked)
               }
             />
             Notifications
           </label>
         </div>

         <div>
           <label>
             <input
               type="checkbox"
               checked={settings.sound}
               onChange={(e) => updateSetting("sound", e.target.checked)}
             />
             Sound
           </label>
         </div>
       </div>
     );
   };
   ```

**✅ Test it:** Change settings and refresh the page - they should persist!

---

### 🎯 **Exercise 3: Shopping Cart Context (Intermediate)**

**Goal:** Create a shopping cart context for an e-commerce app.

**What you'll learn:**

- How to manage complex state (array of items)
- How to calculate totals
- How to update state from multiple components

**Step-by-step instructions:**

1. **Create the Cart Context**

   ```tsx
   // File: CartProvider.js
   import { createContext, useContext, useState } from "react";

   const CartContext = createContext();

   const useCart = () => {
     const context = useContext(CartContext);
     if (!context) {
       throw new Error("useCart must be used within CartProvider");
     }
     return context;
   };
   ```

2. **Add cart state and functions**

   ```tsx
   const CartProvider = ({ children }) => {
     const [items, setItems] = useState([]);

     const addItem = (product) => {
       setItems((prev) => {
         const existingItem = prev.find((item) => item.id === product.id);
         if (existingItem) {
           return prev.map((item) =>
             item.id === product.id
               ? { ...item, quantity: item.quantity + 1 }
               : item
           );
         }
         return [...prev, { ...product, quantity: 1 }];
       });
     };

     const removeItem = (productId) => {
       setItems((prev) => prev.filter((item) => item.id !== productId));
     };

     const updateQuantity = (productId, quantity) => {
       if (quantity <= 0) {
         removeItem(productId);
         return;
       }
       setItems((prev) =>
         prev.map((item) =>
           item.id === productId ? { ...item, quantity } : item
         )
       );
     };

     const totalPrice = items.reduce(
       (sum, item) => sum + item.price * item.quantity,
       0
     );
     const itemCount = items.reduce((sum, item) => sum + item.quantity, 0);

     const value = {
       items,
       addItem,
       removeItem,
       updateQuantity,
       totalPrice,
       itemCount,
     };

     return (
       <CartContext.Provider value={value}>{children}</CartContext.Provider>
     );
   };
   ```

3. **Create a product component**

   ```tsx
   const Product = ({ product }) => {
     const { addItem } = useCart();

     return (
       <div>
         <h3>{product.name}</h3>
         <p>${product.price}</p>
         <button onClick={() => addItem(product)}>Add to Cart</button>
       </div>
     );
   };
   ```

4. **Create a cart component**
   ```tsx
   const Cart = () => {
     const { items, removeItem, updateQuantity, totalPrice } = useCart();

     return (
       <div>
         <h2>Shopping Cart</h2>
         {items.map((item) => (
           <div key={item.id}>
             <span>{item.name}</span>
             <input
               type="number"
               value={item.quantity}
               onChange={(e) =>
                 updateQuantity(item.id, parseInt(e.target.value))
               }
             />
             <button onClick={() => removeItem(item.id)}>Remove</button>
           </div>
         ))}
         <p>Total: ${totalPrice}</p>
       </div>
     );
   };
   ```

**✅ Test it:** Add items to cart, change quantities, and see the total update!

---

### 🎯 **Exercise 4: Notification System (Advanced)**

**Goal:** Build a notification context for showing alerts.

**What you'll learn:**

- How to manage temporary state
- How to use timers with context
- How to create a toast notification system

**Step-by-step instructions:**

1. **Create the Notification Context**

   ```tsx
   // File: NotificationProvider.js
   import { createContext, useContext, useState } from "react";

   const NotificationContext = createContext();

   const useNotification = () => {
     const context = useContext(NotificationContext);
     if (!context) {
       throw new Error(
         "useNotification must be used within NotificationProvider"
       );
     }
     return context;
   };
   ```

2. **Add notification state and functions**

   ```tsx
   const NotificationProvider = ({ children }) => {
     const [notifications, setNotifications] = useState([]);

     const addNotification = (message, type = "info") => {
       const id = Date.now();
       const notification = { id, message, type };

       setNotifications((prev) => [...prev, notification]);

       // Auto-remove after 3 seconds
       setTimeout(() => {
         removeNotification(id);
       }, 3000);
     };

     const removeNotification = (id) => {
       setNotifications((prev) => prev.filter((n) => n.id !== id));
     };

     const value = { notifications, addNotification, removeNotification };

     return (
       <NotificationContext.Provider value={value}>
         {children}
       </NotificationContext.Provider>
     );
   };
   ```

3. **Create a notification toast component**

   ```tsx
   const NotificationToast = () => {
     const { notifications, removeNotification } = useNotification();

     return (
       <div className="fixed top-4 right-4 z-50">
         {notifications.map((notification) => (
           <div
             key={notification.id}
             className={`p-4 mb-2 rounded shadow ${
               notification.type === "error"
                 ? "bg-red-500"
                 : notification.type === "success"
                 ? "bg-green-500"
                 : "bg-blue-500"
             } text-white`}
           >
             {notification.message}
             <button
               onClick={() => removeNotification(notification.id)}
               className="ml-2 text-white"
             >
               ×
             </button>
           </div>
         ))}
       </div>
     );
   };
   ```

4. **Use notifications in components**
   ```tsx
   const MyComponent = () => {
     const { addNotification } = useNotification();

     const handleSuccess = () => {
       addNotification("Operation successful!", "success");
     };

     const handleError = () => {
       addNotification("Something went wrong!", "error");
     };

     return (
       <div>
         <button onClick={handleSuccess}>Success</button>
         <button onClick={handleError}>Error</button>
       </div>
     );
   };
   ```

**✅ Test it:** Click buttons and see notifications appear and disappear!

---

### 🎯 **Exercise 5: Multi-Theme App (Advanced)**

**Goal:** Create an app with multiple theme contexts (color, font, layout).

**What you'll learn:**

- How to use multiple contexts together
- How to combine different theme aspects
- How to create a comprehensive theming system

**Step-by-step instructions:**

1. **Create separate contexts for each theme aspect**

   ```tsx
   // File: ColorThemeProvider.js
   const ColorThemeContext = createContext();

   const ColorThemeProvider = ({ children }) => {
     const [colorTheme, setColorTheme] = useState("blue");

     const colorThemes = {
       blue: { primary: "blue", secondary: "lightblue" },
       red: { primary: "red", secondary: "lightcoral" },
       green: { primary: "green", secondary: "lightgreen" },
     };

     const value = {
       colorTheme,
       setColorTheme,
       colors: colorThemes[colorTheme],
     };

     return (
       <ColorThemeContext.Provider value={value}>
         {children}
       </ColorThemeContext.Provider>
     );
   };
   ```

2. **Create font theme context**

   ```tsx
   // File: FontThemeProvider.js
   const FontThemeContext = createContext();

   const FontThemeProvider = ({ children }) => {
     const [fontTheme, setFontTheme] = useState("sans");

     const fontThemes = {
       sans: { family: "Arial, sans-serif", size: "16px" },
       serif: { family: "Times, serif", size: "18px" },
       mono: { family: "Courier, monospace", size: "14px" },
     };

     const value = { fontTheme, setFontTheme, fonts: fontThemes[fontTheme] };

     return (
       <FontThemeContext.Provider value={value}>
         {children}
       </FontThemeContext.Provider>
     );
   };
   ```

3. **Create a component that uses both contexts**

   ```tsx
   const ThemedComponent = () => {
     const { colors } = useColorTheme();
     const { fonts } = useFontTheme();

     return (
       <div
         style={{
           backgroundColor: colors.secondary,
           color: colors.primary,
           fontFamily: fonts.family,
           fontSize: fonts.size,
         }}
       >
         This component uses both color and font themes!
       </div>
     );
   };
   ```

4. **Wrap your app with both providers**
   ```tsx
   const App = () => {
     return (
       <ColorThemeProvider>
         <FontThemeProvider>
           <ThemedComponent />
         </FontThemeProvider>
       </ColorThemeProvider>
     );
   };
   ```

**✅ Test it:** Change both color and font themes and see them combine!

---

### 🎯 **Bonus Exercise: Complete App**

**Goal:** Combine all the contexts you've learned into one app.

**What you'll build:**

- A language switcher
- User preferences with localStorage
- A shopping cart
- Notifications
- Multiple themes

**Challenge yourself:** Can you create an app that uses all these contexts together without conflicts?

**Tips:**

- Start with one context at a time
- Test each context individually before combining
- Use different provider names to avoid conflicts
- Remember to wrap your app with all the providers you need

---

## Key Takeaways

1. **Context API** solves the prop drilling problem
2. **Provider pattern** wraps components to give them access
3. **Custom hooks** make context easier to use
4. **Split contexts** by domain, not by component
5. **Default values** provide fallbacks
6. **Don't overuse** - only for truly global data
7. **Memoize values** to prevent unnecessary re-renders
8. **Error boundaries** help catch context errors
9. **TypeScript** makes context safer and more predictable
10. **Local storage** can persist context data

The Context API is a powerful tool for sharing data across your React app. It eliminates prop drilling and makes your components cleaner and more maintainable.

---

**Next Steps:** In the next chapter, we'll explore component optimization techniques to make your React apps faster and more efficient.
