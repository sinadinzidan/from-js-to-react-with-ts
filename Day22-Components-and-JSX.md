# Day 22 — Components & JSX

**Focus:** Building reusable UI blocks with JSX and Tailwind CSS

**Concept:** JSX lets you write HTML inside JavaScript with component composition.

**Task:** Create a card component library with Tailwind styling.

**Reflection:** How do props differ from variables, and when should you create new components?

---

## Prerequisites

Before starting this lesson, you should have:

- ✅ **Basic JavaScript knowledge** (variables, functions, objects, arrays)
- ✅ **HTML and CSS fundamentals** (tags, classes, styling)
- ✅ **TypeScript basics** (interfaces, types, optional properties)
- ✅ **React project setup** (from Day 21)
- ✅ **Understanding of npm/yarn** (package management)

**If you're missing any of these, please review the previous days before continuing.**

---

## What You'll Learn Today

By the end of this lesson, you'll be able to:

1. **Understand JSX syntax** and how it differs from HTML
2. **Create functional components** with TypeScript
3. **Pass data between components** using props
4. **Render lists and handle conditional content**
5. **Style components** with Tailwind CSS
6. **Build reusable component libraries**

---

## Table of Contents

1. [What is JSX?](#what-is-jsx)
2. [Basic JSX Syntax](#basic-jsx-syntax)
3. [Creating Components](#creating-components)
4. [Props and Component Communication](#props-and-component-communication)
5. [JSX Expressions and Variables](#jsx-expressions-and-variables)
6. [Conditional Rendering in JSX](#conditional-rendering-in-jsx)
7. [Lists and Keys](#lists-and-keys)
8. [Styling with Tailwind CSS](#styling-with-tailwind-css)
9. [Component Composition](#component-composition)
10. [Project: Card Component Library](#project-card-component-library)
11. [Best Practices](#best-practices)
12. [Exercises](#exercises)

---

## Quick Setup Guide

If you don't have a React project set up yet, follow these steps:

### Step 1: Create a New React Project

```bash
# Create a new React project with TypeScript and Tailwind CSS
npx create-react-app my-jsx-project --template typescript

# Navigate to your project
cd my-jsx-project

# Install Tailwind CSS
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

### Step 2: Configure Tailwind CSS

Update your `tailwind.config.js`:

```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ["./src/**/*.{js,jsx,ts,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

Update your `src/index.css`:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

### Step 3: Start the Development Server

```bash
npm start
```

Your app will open at `http://localhost:3000`. You're ready to start coding!

---

## What is JSX?

**Think of JSX like this:** Imagine you're building with LEGO blocks. Each block (component) can be combined to create bigger structures. JSX is like the instruction manual that tells you how to put these blocks together, but it looks like HTML you already know!

JSX (JavaScript XML) is a syntax extension that lets you write HTML-like code inside JavaScript. It's not HTML - it gets compiled to JavaScript function calls.

### Why Use JSX?

**For Beginners:** JSX makes React easier to learn because:

1. **It looks familiar** - If you know HTML, you already understand most of JSX
2. **It's intuitive** - You can see exactly what your UI will look like
3. **It's powerful** - You can use JavaScript inside your HTML-like code
4. **It's safe** - TypeScript helps catch errors before they happen

### Key Differences from HTML

| HTML                 | JSX                      | Why?                                     |
| -------------------- | ------------------------ | ---------------------------------------- |
| `class="my-class"`   | `className="my-class"`   | `class` is a reserved word in JavaScript |
| `<img>`              | `<img />`                | All tags must be closed                  |
| `style="color: red"` | `style={{color: 'red'}}` | JavaScript object, not string            |

### Your First JSX Example

Let's start with something simple:

```tsx
// This is JSX - it looks like HTML but it's actually JavaScript!
const WelcomeMessage = () => {
  return <h1 className="text-2xl font-bold text-blue-600">Hello, World!</h1>;
};

// How to use it in your app:
const App = () => {
  return (
    <div className="p-8">
      <WelcomeMessage />
    </div>
  );
};
```

**What's happening here?**

1. We created a component called `WelcomeMessage`
2. It returns JSX that looks like HTML
3. We use it in our `App` component like an HTML tag
4. The `className` prop adds Tailwind CSS styling

### Behind the Scenes (Optional Reading)

```tsx
// This JSX:
const element = <h1 className="text-2xl font-bold">Hello, World!</h1>;

// Gets compiled to this JavaScript:
const element = React.createElement(
  "h1",
  {
    className: "text-2xl font-bold",
  },
  "Hello, World!"
);
```

**Don't worry about this!** You'll write JSX, and React handles the compilation automatically.

---

## Basic JSX Syntax

### HTML-like Elements

**Remember:** JSX looks like HTML, but it's actually JavaScript!

```tsx
const BasicJSX = () => {
  return (
    <div className="p-4 bg-gray-100 rounded-lg">
      <h1 className="text-3xl font-bold text-blue-600">Welcome</h1>
      <p className="text-gray-700 mt-2">
        This is a paragraph with <strong>bold text</strong> and{" "}
        <em>italic text</em>.
      </p>
      <button className="mt-4 px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
        Click me
      </button>
    </div>
  );
};
```

**Key Points:**

- Always wrap multiple elements in a parent element (like `<div>`)
- Use `className` instead of `class`
- All tags must be properly closed
- The `{" "}` adds a space between words (JSX removes extra spaces)

### Common Beginner Mistakes

**❌ Wrong:**

```tsx
// Missing parent wrapper
const BadComponent = () => {
  return (
    <h1>Title</h1>
    <p>Content</p>  // Error! Multiple elements need a parent
  );
};

// Using 'class' instead of 'className'
const BadComponent2 = () => {
  return <div class="my-class">Content</div>;  // Error!
};

// Not closing self-closing tags
const BadComponent3 = () => {
  return <img src="image.jpg" alt="My image">;  // Error!
};
```

**✅ Correct:**

```tsx
// Proper parent wrapper
const GoodComponent = () => {
  return (
    <div>
      <h1>Title</h1>
      <p>Content</p>
    </div>
  );
};

// Using 'className'
const GoodComponent2 = () => {
  return <div className="my-class">Content</div>;
};

// Properly closed self-closing tags
const GoodComponent3 = () => {
  return <img src="image.jpg" alt="My image" />;
};
```

### Self-Closing Tags

```tsx
const SelfClosing = () => {
  return (
    <div className="flex items-center space-x-4">
      <img
        src="/avatar.jpg"
        alt="User avatar"
        className="w-12 h-12 rounded-full"
      />
      <input
        type="text"
        placeholder="Enter your name"
        className="px-3 py-2 border rounded"
      />
      <hr className="flex-1 border-gray-300" />
    </div>
  );
};
```

---

## Progressive Examples: From Simple to Complex

Let's build your understanding step by step with increasingly complex examples:

### Level 1: Static Component

```tsx
// The simplest possible component
const HelloWorld = () => {
  return <h1>Hello, World!</h1>;
};
```

### Level 2: Component with Styling

```tsx
// Add some basic styling
const StyledHello = () => {
  return (
    <h1 className="text-3xl font-bold text-blue-600 text-center">
      Hello, World!
    </h1>
  );
};
```

### Level 3: Component with Props

```tsx
// Make it dynamic with props
const Greeting = ({ name }: { name: string }) => {
  return (
    <h1 className="text-3xl font-bold text-blue-600 text-center">
      Hello, {name}!
    </h1>
  );
};

// Usage: <Greeting name="Alice" />
```

### Level 4: Component with Multiple Props

```tsx
// Add more customization
const PersonalizedGreeting = ({
  name,
  timeOfDay = "day",
}: {
  name: string;
  timeOfDay?: string;
}) => {
  return (
    <div className="p-4 bg-gray-100 rounded-lg text-center">
      <h1 className="text-3xl font-bold text-blue-600">
        Good {timeOfDay}, {name}!
      </h1>
      <p className="text-gray-600 mt-2">Welcome to our React tutorial!</p>
    </div>
  );
};

// Usage: <PersonalizedGreeting name="Alice" timeOfDay="morning" />
```

### Level 5: Component with Conditional Rendering

```tsx
// Add some logic
const SmartGreeting = ({
  name,
  isLoggedIn,
}: {
  name: string;
  isLoggedIn: boolean;
}) => {
  return (
    <div className="p-4 bg-gray-100 rounded-lg text-center">
      {isLoggedIn ? (
        <h1 className="text-3xl font-bold text-green-600">
          Welcome back, {name}!
        </h1>
      ) : (
        <h1 className="text-3xl font-bold text-blue-600">
          Hello, {name}! Please log in.
        </h1>
      )}
    </div>
  );
};
```

**Notice how each level builds on the previous one!** Start with Level 1 and work your way up.

---

## Creating Components

### Function Components

```tsx
// Simple component
const Greeting = () => {
  return <h1 className="text-2xl font-bold">Hello, World!</h1>;
};

// With TypeScript
const Greeting: React.FC = () => {
  return <h1 className="text-2xl font-bold">Hello, World!</h1>;
};

// Arrow function (most common)
const Greeting = () => <h1 className="text-2xl font-bold">Hello, World!</h1>;
```

### Component with Props

```tsx
interface GreetingProps {
  name: string;
  age?: number;
}

const Greeting = ({ name, age }: GreetingProps) => {
  return (
    <div className="p-4 bg-white rounded-lg shadow">
      <h1 className="text-2xl font-bold text-gray-800">Hello, {name}!</h1>
      {age && <p className="text-gray-600 mt-1">You are {age} years old.</p>}
    </div>
  );
};

// Usage
const App = () => {
  return (
    <div className="p-8">
      <Greeting name="Alice" age={25} />
      <Greeting name="Bob" />
    </div>
  );
};
```

---

## Visual Guide: How Components Work

### Component Structure Diagram

```
┌─────────────────────────────────────┐
│           Parent Component          │
│  ┌─────────────────────────────────┐│
│  │        Child Component          ││
│  │  ┌─────────────────────────────┐││
│  │  │     Grandchild Component    │││
│  │  └─────────────────────────────┘││
│  └─────────────────────────────────┘│
└─────────────────────────────────────┘
```

**Data flows down (props), events flow up (callbacks)**

### JSX vs HTML Comparison

| HTML                  | JSX                     | What's Different      |
| --------------------- | ----------------------- | --------------------- |
| `<div class="box">`   | `<div className="box">` | `class` → `className` |
| `<img src="pic.jpg">` | `<img src="pic.jpg" />` | Must be self-closing  |
| `<br>`                | `<br />`                | Must be self-closing  |
| `<input type="text">` | `<input type="text" />` | Must be self-closing  |

### Component Communication Flow

```
App Component
    ↓ (passes name prop)
Greeting Component
    ↓ (passes onEdit callback)
Button Component
    ↑ (calls onEdit when clicked)
```

**Example:**

```tsx
// App passes data down
const App = () => {
  const handleEdit = () => console.log("Edit clicked!");
  return <Greeting name="Alice" onEdit={handleEdit} />;
};

// Greeting receives props and passes callback down
const Greeting = ({ name, onEdit }: { name: string; onEdit: () => void }) => {
  return (
    <div>
      <h1>Hello, {name}!</h1>
      <Button onClick={onEdit} text="Edit" />
    </div>
  );
};

// Button receives callback and calls it
const Button = ({ onClick, text }: { onClick: () => void; text: string }) => {
  return <button onClick={onClick}>{text}</button>;
};
```

---

## Props and Component Communication

### Passing Different Data Types

```tsx
interface UserCardProps {
  user: {
    name: string;
    email: string;
    avatar: string;
  };
  isOnline: boolean;
  onEdit: () => void;
  tags: string[];
}

const UserCard = ({ user, isOnline, onEdit, tags }: UserCardProps) => {
  return (
    <div className="p-6 bg-white rounded-xl shadow-lg border">
      <div className="flex items-center space-x-4">
        <div className="relative">
          <img
            src={user.avatar}
            alt={user.name}
            className="w-16 h-16 rounded-full"
          />
          <div
            className={`absolute -bottom-1 -right-1 w-5 h-5 rounded-full border-2 border-white ${
              isOnline ? "bg-green-500" : "bg-gray-400"
            }`}
          />
        </div>
        <div className="flex-1">
          <h3 className="text-lg font-semibold text-gray-900">{user.name}</h3>
          <p className="text-gray-600">{user.email}</p>
        </div>
        <button
          onClick={onEdit}
          className="px-4 py-2 text-blue-600 border border-blue-600 rounded hover:bg-blue-50"
        >
          Edit
        </button>
      </div>
      <div className="mt-4 flex flex-wrap gap-2">
        {tags.map((tag) => (
          <span
            key={tag}
            className="px-2 py-1 bg-gray-100 text-gray-700 text-sm rounded"
          >
            {tag}
          </span>
        ))}
      </div>
    </div>
  );
};
```

### Default Props

```tsx
interface ButtonProps {
  variant?: "primary" | "secondary" | "danger";
  size?: "sm" | "md" | "lg";
  children: React.ReactNode;
  onClick?: () => void;
}

const Button = ({
  variant = "primary",
  size = "md",
  children,
  onClick,
}: ButtonProps) => {
  const baseClasses = "font-medium rounded focus:outline-none focus:ring-2";

  const variantClasses = {
    primary: "bg-blue-600 text-white hover:bg-blue-700 focus:ring-blue-500",
    secondary:
      "bg-gray-200 text-gray-900 hover:bg-gray-300 focus:ring-gray-500",
    danger: "bg-red-600 text-white hover:bg-red-700 focus:ring-red-500",
  };

  const sizeClasses = {
    sm: "px-3 py-1.5 text-sm",
    md: "px-4 py-2 text-base",
    lg: "px-6 py-3 text-lg",
  };

  return (
    <button
      className={`${baseClasses} ${variantClasses[variant]} ${sizeClasses[size]}`}
      onClick={onClick}
    >
      {children}
    </button>
  );
};
```

---

## JSX Expressions and Variables

### Embedding JavaScript

```tsx
const Calculator = () => {
  const a = 10;
  const b = 5;
  const sum = a + b;
  const currentTime = new Date().toLocaleTimeString();

  return (
    <div className="p-6 bg-gray-50 rounded-lg">
      <h2 className="text-xl font-bold mb-4">Calculator</h2>
      <div className="space-y-2">
        <p className="text-gray-700">a = {a}</p>
        <p className="text-gray-700">b = {b}</p>
        <p className="text-gray-700">a + b = {sum}</p>
        <p className="text-gray-700">a * b = {a * b}</p>
        <p className="text-gray-700">Current time: {currentTime}</p>
      </div>
    </div>
  );
};
```

### Function Calls in JSX

```tsx
const formatPrice = (price: number) => {
  return new Intl.NumberFormat("en-US", {
    style: "currency",
    currency: "USD",
  }).format(price);
};

const ProductCard = ({
  name,
  price,
  discount,
}: {
  name: string;
  price: number;
  discount?: number;
}) => {
  const finalPrice = discount ? price * (1 - discount) : price;

  return (
    <div className="p-4 border rounded-lg">
      <h3 className="font-semibold">{name}</h3>
      <div className="mt-2">
        {discount && (
          <span className="text-sm text-gray-500 line-through">
            {formatPrice(price)}
          </span>
        )}
        <span
          className={`ml-2 font-bold ${
            discount ? "text-green-600" : "text-gray-900"
          }`}
        >
          {formatPrice(finalPrice)}
        </span>
        {discount && (
          <span className="ml-2 text-xs bg-red-100 text-red-800 px-2 py-1 rounded">
            {Math.round(discount * 100)}% OFF
          </span>
        )}
      </div>
    </div>
  );
};
```

---

## Conditional Rendering in JSX

### Ternary Operator

```tsx
const UserStatus = ({
  isLoggedIn,
  user,
}: {
  isLoggedIn: boolean;
  user?: { name: string; email: string };
}) => {
  return (
    <div className="p-4 bg-white rounded-lg shadow">
      {isLoggedIn ? (
        <div>
          <h2 className="text-lg font-semibold text-green-600">
            Welcome back, {user?.name}!
          </h2>
          <p className="text-gray-600">{user?.email}</p>
        </div>
      ) : (
        <div>
          <h2 className="text-lg font-semibold text-gray-600">Please log in</h2>
          <button className="mt-2 px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700">
            Login
          </button>
        </div>
      )}
    </div>
  );
};
```

### Logical AND Operator

```tsx
const NotificationBanner = ({
  message,
  type,
}: {
  message?: string;
  type?: "success" | "error" | "warning";
}) => {
  const getTypeClasses = () => {
    switch (type) {
      case "success":
        return "bg-green-100 text-green-800 border-green-200";
      case "error":
        return "bg-red-100 text-red-800 border-red-200";
      case "warning":
        return "bg-yellow-100 text-yellow-800 border-yellow-200";
      default:
        return "bg-blue-100 text-blue-800 border-blue-200";
    }
  };

  return (
    <>
      {message && (
        <div className={`p-4 border rounded-lg ${getTypeClasses()}`}>
          <p className="font-medium">{message}</p>
        </div>
      )}
    </>
  );
};
```

### Complex Conditions

```tsx
const TaskList = ({
  tasks,
}: {
  tasks: Array<{ id: string; text: string; completed: boolean }>;
}) => {
  const completedCount = tasks.filter((task) => task.completed).length;
  const totalCount = tasks.length;

  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <div className="flex justify-between items-center mb-4">
        <h2 className="text-xl font-bold">Tasks</h2>
        {totalCount > 0 && (
          <span className="text-sm text-gray-600">
            {completedCount}/{totalCount} completed
          </span>
        )}
      </div>

      {totalCount === 0 ? (
        <div className="text-center py-8 text-gray-500">
          <p>No tasks yet. Add one below!</p>
        </div>
      ) : (
        <ul className="space-y-2">
          {tasks.map((task) => (
            <li
              key={task.id}
              className={`p-3 rounded border ${
                task.completed
                  ? "bg-gray-50 text-gray-500 line-through"
                  : "bg-white"
              }`}
            >
              {task.text}
            </li>
          ))}
        </ul>
      )}
    </div>
  );
};
```

---

## Lists and Keys

### Rendering Arrays

```tsx
const TodoList = () => {
  const todos = [
    { id: 1, text: "Learn React", completed: false },
    { id: 2, text: "Build a project", completed: true },
    { id: 3, text: "Deploy to production", completed: false },
  ];

  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">Todo List</h2>
      <ul className="space-y-2">
        {todos.map((todo) => (
          <li
            key={todo.id}
            className={`p-3 rounded border flex items-center ${
              todo.completed
                ? "bg-green-50 border-green-200"
                : "bg-white border-gray-200"
            }`}
          >
            <input
              type="checkbox"
              checked={todo.completed}
              className="mr-3"
              readOnly
            />
            <span
              className={
                todo.completed ? "line-through text-gray-500" : "text-gray-900"
              }
            >
              {todo.text}
            </span>
          </li>
        ))}
      </ul>
    </div>
  );
};
```

### Dynamic Lists with State

```tsx
const DynamicList = () => {
  const [items, setItems] = useState<string[]>(["Apple", "Banana", "Cherry"]);
  const [newItem, setNewItem] = useState("");

  const addItem = () => {
    if (newItem.trim()) {
      setItems([...items, newItem.trim()]);
      setNewItem("");
    }
  };

  const removeItem = (index: number) => {
    setItems(items.filter((_, i) => i !== index));
  };

  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">Shopping List</h2>

      <div className="flex gap-2 mb-4">
        <input
          type="text"
          value={newItem}
          onChange={(e) => setNewItem(e.target.value)}
          placeholder="Add new item..."
          className="flex-1 px-3 py-2 border rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
          onKeyPress={(e) => e.key === "Enter" && addItem()}
        />
        <button
          onClick={addItem}
          className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
        >
          Add
        </button>
      </div>

      <ul className="space-y-2">
        {items.map((item, index) => (
          <li
            key={`${item}-${index}`}
            className="flex items-center justify-between p-3 bg-gray-50 rounded border"
          >
            <span className="text-gray-900">{item}</span>
            <button
              onClick={() => removeItem(index)}
              className="text-red-600 hover:text-red-800 font-bold"
            >
              ×
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
};
```

---

## Styling with Tailwind CSS

### Utility Classes

```tsx
const StyledCard = () => {
  return (
    <div className="max-w-sm mx-auto bg-white rounded-xl shadow-lg overflow-hidden">
      <div className="h-48 bg-gradient-to-r from-purple-400 to-pink-400"></div>
      <div className="p-6">
        <h3 className="text-xl font-bold text-gray-900 mb-2">Card Title</h3>
        <p className="text-gray-600 mb-4">
          This is a beautiful card with gradient background and clean
          typography.
        </p>
        <div className="flex space-x-2">
          <button className="flex-1 bg-blue-600 text-white py-2 px-4 rounded-lg hover:bg-blue-700 transition-colors">
            Primary
          </button>
          <button className="flex-1 bg-gray-200 text-gray-800 py-2 px-4 rounded-lg hover:bg-gray-300 transition-colors">
            Secondary
          </button>
        </div>
      </div>
    </div>
  );
};
```

### Responsive Design

```tsx
const ResponsiveGrid = () => {
  const cards = [
    { title: "Card 1", content: "Content for card 1" },
    { title: "Card 2", content: "Content for card 2" },
    { title: "Card 3", content: "Content for card 3" },
    { title: "Card 4", content: "Content for card 4" },
  ];

  return (
    <div className="p-6">
      <h2 className="text-2xl font-bold mb-6 text-center">Responsive Grid</h2>
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
        {cards.map((card, index) => (
          <div
            key={index}
            className="bg-white p-6 rounded-lg shadow-md hover:shadow-lg transition-shadow"
          >
            <h3 className="text-lg font-semibold mb-2">{card.title}</h3>
            <p className="text-gray-600">{card.content}</p>
          </div>
        ))}
      </div>
    </div>
  );
};
```

### Dark Mode Support

```tsx
const DarkModeCard = () => {
  return (
    <div className="bg-white dark:bg-gray-800 rounded-lg shadow-lg p-6 transition-colors">
      <h3 className="text-xl font-bold text-gray-900 dark:text-white mb-2">
        Dark Mode Card
      </h3>
      <p className="text-gray-600 dark:text-gray-300 mb-4">
        This card automatically adapts to light and dark themes.
      </p>
      <button className="bg-blue-600 hover:bg-blue-700 dark:bg-blue-500 dark:hover:bg-blue-600 text-white px-4 py-2 rounded transition-colors">
        Action Button
      </button>
    </div>
  );
};
```

---

## Component Composition

### Layout Components

```tsx
// Layout wrapper
const Container = ({ children }: { children: React.ReactNode }) => (
  <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">{children}</div>
);

// Header component
const Header = ({ title }: { title: string }) => (
  <header className="bg-white shadow">
    <Container>
      <div className="py-6">
        <h1 className="text-3xl font-bold text-gray-900">{title}</h1>
      </div>
    </Container>
  </header>
);

// Main content area
const Main = ({ children }: { children: React.ReactNode }) => (
  <main className="py-8">
    <Container>{children}</Container>
  </main>
);

// Footer component
const Footer = () => (
  <footer className="bg-gray-800 text-white">
    <Container>
      <div className="py-8 text-center">
        <p>&copy; 2024 My App. All rights reserved.</p>
      </div>
    </Container>
  </footer>
);

// Complete layout
const Layout = ({
  title,
  children,
}: {
  title: string;
  children: React.ReactNode;
}) => (
  <div className="min-h-screen flex flex-col">
    <Header title={title} />
    <Main>{children}</Main>
    <Footer />
  </div>
);
```

### Compound Components

```tsx
// Card compound component
const Card = ({ children }: { children: React.ReactNode }) => (
  <div className="bg-white rounded-lg shadow-md overflow-hidden">
    {children}
  </div>
);

const CardHeader = ({ children }: { children: React.ReactNode }) => (
  <div className="px-6 py-4 border-b border-gray-200">{children}</div>
);

const CardBody = ({ children }: { children: React.ReactNode }) => (
  <div className="px-6 py-4">{children}</div>
);

const CardFooter = ({ children }: { children: React.ReactNode }) => (
  <div className="px-6 py-4 bg-gray-50 border-t border-gray-200">
    {children}
  </div>
);

// Usage
const UserProfile = () => (
  <Card>
    <CardHeader>
      <h3 className="text-lg font-semibold">User Profile</h3>
    </CardHeader>
    <CardBody>
      <p className="text-gray-600">This is the main content area.</p>
    </CardBody>
    <CardFooter>
      <button className="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700">
        Save Changes
      </button>
    </CardFooter>
  </Card>
);
```

---

## Project: Card Component Library

Let's build a reusable card component library:

```tsx
// types/Card.ts
export interface CardProps {
  children: React.ReactNode;
  className?: string;
  hover?: boolean;
}

export interface CardHeaderProps {
  children: React.ReactNode;
  className?: string;
}

export interface CardBodyProps {
  children: React.ReactNode;
  className?: string;
}

export interface CardFooterProps {
  children: React.ReactNode;
  className?: string;
}

// components/Card.tsx
import {
  CardProps,
  CardHeaderProps,
  CardBodyProps,
  CardFooterProps,
} from "../types/Card";

export const Card = ({
  children,
  className = "",
  hover = false,
}: CardProps) => {
  const baseClasses = "bg-white rounded-lg shadow-md overflow-hidden";
  const hoverClasses = hover
    ? "hover:shadow-lg transition-shadow duration-200"
    : "";

  return (
    <div className={`${baseClasses} ${hoverClasses} ${className}`}>
      {children}
    </div>
  );
};

export const CardHeader = ({ children, className = "" }: CardHeaderProps) => (
  <div className={`px-6 py-4 border-b border-gray-200 ${className}`}>
    {children}
  </div>
);

export const CardBody = ({ children, className = "" }: CardBodyProps) => (
  <div className={`px-6 py-4 ${className}`}>{children}</div>
);

export const CardFooter = ({ children, className = "" }: CardFooterProps) => (
  <div className={`px-6 py-4 bg-gray-50 border-t border-gray-200 ${className}`}>
    {children}
  </div>
);

// components/ProductCard.tsx
interface Product {
  id: string;
  name: string;
  price: number;
  image: string;
  rating: number;
  reviews: number;
}

interface ProductCardProps {
  product: Product;
  onAddToCart: (productId: string) => void;
}

export const ProductCard = ({ product, onAddToCart }: ProductCardProps) => {
  const renderStars = (rating: number) => {
    return Array.from({ length: 5 }, (_, i) => (
      <span
        key={i}
        className={`text-sm ${
          i < rating ? "text-yellow-400" : "text-gray-300"
        }`}
      >
        ★
      </span>
    ));
  };

  return (
    <Card hover className="max-w-sm">
      <div className="h-48 bg-gray-200 flex items-center justify-center">
        <img
          src={product.image}
          alt={product.name}
          className="max-h-full max-w-full object-cover"
        />
      </div>

      <CardBody>
        <h3 className="text-lg font-semibold text-gray-900 mb-2">
          {product.name}
        </h3>

        <div className="flex items-center mb-2">
          <div className="flex">{renderStars(product.rating)}</div>
          <span className="ml-2 text-sm text-gray-600">
            ({product.reviews})
          </span>
        </div>

        <p className="text-xl font-bold text-gray-900">
          ${product.price.toFixed(2)}
        </p>
      </CardBody>

      <CardFooter>
        <button
          onClick={() => onAddToCart(product.id)}
          className="w-full bg-blue-600 text-white py-2 px-4 rounded hover:bg-blue-700 transition-colors"
        >
          Add to Cart
        </button>
      </CardFooter>
    </Card>
  );
};

// components/StatsCard.tsx
interface StatsCardProps {
  title: string;
  value: string | number;
  change?: {
    value: number;
    type: "increase" | "decrease";
  };
  icon?: React.ReactNode;
}

export const StatsCard = ({ title, value, change, icon }: StatsCardProps) => {
  const getChangeColor = () => {
    if (!change) return "";
    return change.type === "increase" ? "text-green-600" : "text-red-600";
  };

  const getChangeIcon = () => {
    if (!change) return "";
    return change.type === "increase" ? "↗" : "↘";
  };

  return (
    <Card>
      <CardBody>
        <div className="flex items-center justify-between">
          <div>
            <p className="text-sm font-medium text-gray-600">{title}</p>
            <p className="text-2xl font-bold text-gray-900">{value}</p>
            {change && (
              <p className={`text-sm ${getChangeColor()}`}>
                {getChangeIcon()} {Math.abs(change.value)}%
              </p>
            )}
          </div>
          {icon && <div className="text-gray-400">{icon}</div>}
        </div>
      </CardBody>
    </Card>
  );
};

// App.tsx - Using the card library
const App = () => {
  const products: Product[] = [
    {
      id: "1",
      name: "Wireless Headphones",
      price: 99.99,
      image: "/headphones.jpg",
      rating: 4.5,
      reviews: 128,
    },
    {
      id: "2",
      name: "Smart Watch",
      price: 199.99,
      image: "/watch.jpg",
      rating: 4.2,
      reviews: 89,
    },
  ];

  const handleAddToCart = (productId: string) => {
    console.log("Added to cart:", productId);
  };

  return (
    <div className="min-h-screen bg-gray-50 py-8">
      <div className="max-w-7xl mx-auto px-4">
        <h1 className="text-3xl font-bold text-gray-900 mb-8">
          Card Component Library
        </h1>

        {/* Stats Cards */}
        <div className="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
          <StatsCard
            title="Total Sales"
            value="$12,345"
            change={{ value: 12, type: "increase" }}
            icon={<span className="text-2xl">💰</span>}
          />
          <StatsCard
            title="New Users"
            value="1,234"
            change={{ value: 5, type: "increase" }}
            icon={<span className="text-2xl">👥</span>}
          />
          <StatsCard
            title="Conversion Rate"
            value="3.2%"
            change={{ value: 2, type: "decrease" }}
            icon={<span className="text-2xl">📈</span>}
          />
        </div>

        {/* Product Cards */}
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
          {products.map((product) => (
            <ProductCard
              key={product.id}
              product={product}
              onAddToCart={handleAddToCart}
            />
          ))}
        </div>
      </div>
    </div>
  );
};
```

---

## Debugging Tips for Beginners

### Common Error Messages and Solutions

**1. "Adjacent JSX elements must be wrapped in an enclosing tag"**

```tsx
// ❌ This causes an error:
return (
  <h1>Title</h1>
  <p>Content</p>
);

// ✅ Fix: Wrap in a parent element:
return (
  <div>
    <h1>Title</h1>
    <p>Content</p>
  </div>
);
```

**2. "Property 'className' does not exist on type"**

```tsx
// ❌ Wrong:
<div class="my-class">

// ✅ Correct:
<div className="my-class">
```

**3. "Expected corresponding JSX closing tag"**

```tsx
// ❌ Missing closing tag:
<div>
  <h1>Title</h1>

// ✅ Properly closed:
<div>
  <h1>Title</h1>
</div>
```

### Debugging Tools

**1. React Developer Tools**

- Install the browser extension
- Inspect components and their props
- See the component tree

**2. Console Logging**

```tsx
const MyComponent = ({ name }: { name: string }) => {
  console.log("Component rendered with name:", name);
  return <h1>Hello, {name}!</h1>;
};
```

**3. TypeScript Errors**

- Red squiggly lines in your editor
- Hover over errors to see details
- Fix type issues before running

### Quick Checklist

Before asking for help, check:

- [ ] All JSX elements are properly closed
- [ ] Using `className` instead of `class`
- [ ] Multiple elements wrapped in parent
- [ ] TypeScript types are correct
- [ ] No console errors in browser

---

## Best Practices

### 1. Component Naming

```tsx
// Good: Descriptive names
const UserProfileCard = () => {
  /* ... */
};
const ProductList = () => {
  /* ... */
};
const NavigationMenu = () => {
  /* ... */
};

// Avoid: Generic names
const Card = () => {
  /* ... */
};
const List = () => {
  /* ... */
};
const Menu = () => {
  /* ... */
};
```

### 2. Props Interface

```tsx
// Good: Clear, specific interface
interface UserCardProps {
  user: {
    id: string;
    name: string;
    email: string;
    avatar: string;
  };
  showActions?: boolean;
  onEdit?: (userId: string) => void;
}

// Avoid: Too generic
interface CardProps {
  data: any;
  config: any;
  callback: any;
}
```

### 3. Component Size

```tsx
// Good: Focused, single responsibility
const UserAvatar = ({ user, size = "md" }: UserAvatarProps) => {
  return (
    <img
      src={user.avatar}
      alt={user.name}
      className={`rounded-full ${size === "sm" ? "w-8 h-8" : "w-12 h-12"}`}
    />
  );
};

// Avoid: Too many responsibilities
const UserDashboard = () => {
  // 200+ lines of mixed concerns
};
```

### 4. Conditional Rendering

```tsx
// Good: Clear conditions
const UserProfile = ({ user, isLoading }: UserProfileProps) => {
  if (isLoading) {
    return <div className="animate-pulse">Loading...</div>;
  }

  if (!user) {
    return <div className="text-gray-500">User not found</div>;
  }

  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </div>
  );
};
```

---

## Exercises

### Exercise 1: Simple Button Component (Beginner)

**Goal:** Create your first reusable component

**Step-by-step instructions:**

1. Create a new file called `Button.tsx`
2. Create a simple button component that accepts text as a prop
3. Add basic styling with Tailwind CSS
4. Use it in your main App component

**Starter code:**

```tsx
// Button.tsx
interface ButtonProps {
  text: string;
}

const Button = ({ text }: ButtonProps) => {
  return (
    <button className="px-4 py-2 bg-blue-500 text-white rounded">{text}</button>
  );
};

export default Button;
```

**Hints:**

- Remember to use `className` instead of `class`
- Make sure to export your component
- Import and use it in your App component

### Exercise 2: Greeting Card Component (Beginner)

**Goal:** Practice using props and basic JSX

**Requirements:**

- Create a `GreetingCard` component
- Accept `name` and `message` as props
- Display a personalized greeting
- Add some nice styling

**Example usage:**

```tsx
<GreetingCard name="Alice" message="Welcome to React!" />
```

### Exercise 3: Product Card (Intermediate)

**Goal:** Work with objects as props

**Requirements:**

- Create a `ProductCard` component
- Accept a product object with: name, price, image
- Display the product information nicely
- Add a "Buy Now" button

**Starter interface:**

```tsx
interface Product {
  name: string;
  price: number;
  image: string;
}
```

### Exercise 4: Todo List Item (Intermediate)

**Goal:** Practice conditional rendering

**Requirements:**

- Create a `TodoItem` component
- Accept: text, completed (boolean), onToggle function
- Show different styles for completed vs incomplete
- Add a checkbox that calls onToggle when clicked

**Hints:**

- Use conditional rendering with `className`
- Use the ternary operator `? :` for styling
- Don't worry about state management yet (we'll cover that later)

### Exercise 5: User Profile Card (Advanced)

**Goal:** Combine multiple concepts

**Requirements:**

- Create a `UserProfile` component
- Accept user object with: name, email, avatar, isOnline
- Show online/offline status with different colors
- Add an "Edit Profile" button
- Make it look professional with good styling

**Bonus challenges:**

- Add hover effects
- Make it responsive
- Add more user information fields

---

## Key Takeaways

1. **JSX** is JavaScript syntax extension that looks like HTML
2. **Components** are reusable pieces of UI that accept props
3. **Props** are how components communicate and receive data
4. **Conditional rendering** uses JavaScript expressions in JSX
5. **Keys** are required when rendering lists for React optimization
6. **Tailwind CSS** provides utility classes for rapid styling
7. **Component composition** allows building complex UIs from simple parts
8. **TypeScript interfaces** provide type safety for component props
9. **Compound components** create flexible, reusable component APIs
10. **Responsive design** is easy with Tailwind's responsive utilities

JSX and components are the foundation of React development. They allow you to build complex, interactive user interfaces by composing simple, reusable pieces.

---

## Quick Reference for Beginners

### Essential JSX Rules

1. **Always close tags:** `<div></div>` or `<img />`
2. **Use className:** `<div className="my-class">`
3. **Wrap multiple elements:** Use `<div>` or `<>...</>`
4. **JavaScript in JSX:** Use `{variable}` or `{expression}`

### Common Patterns

**Basic Component:**

```tsx
const MyComponent = () => {
  return <div>Hello World</div>;
};
```

**Component with Props:**

```tsx
const MyComponent = ({ name }: { name: string }) => {
  return <div>Hello, {name}!</div>;
};
```

**Conditional Rendering:**

```tsx
const MyComponent = ({ show }: { show: boolean }) => {
  return <div>{show ? "Visible" : "Hidden"}</div>;
};
```

**List Rendering:**

```tsx
const MyComponent = ({ items }: { items: string[] }) => {
  return (
    <ul>
      {items.map((item, index) => (
        <li key={index}>{item}</li>
      ))}
    </ul>
  );
};
```

### Tailwind CSS Quick Reference

| Purpose   | Classes                           | Example                            |
| --------- | --------------------------------- | ---------------------------------- |
| Text size | `text-sm`, `text-lg`, `text-xl`   | `<h1 className="text-xl">`         |
| Colors    | `text-blue-500`, `bg-red-100`     | `<div className="bg-blue-500">`    |
| Spacing   | `p-4`, `m-2`, `px-6`, `py-3`      | `<div className="p-4 m-2">`        |
| Layout    | `flex`, `grid`, `block`, `hidden` | `<div className="flex">`           |
| Borders   | `border`, `rounded`, `rounded-lg` | `<div className="border rounded">` |

---

## Glossary

**Component** - A reusable piece of UI that can accept data (props) and return JSX. Think of it like a custom HTML element.

**JSX** - JavaScript XML. A syntax that lets you write HTML-like code inside JavaScript. It gets compiled to regular JavaScript.

**Props** - Short for "properties." Data passed from a parent component to a child component. Like function parameters, but for components.

**className** - The JSX equivalent of HTML's `class` attribute. Used for CSS styling.

**Self-closing tag** - A tag that doesn't have content and must be closed with `/>`. Examples: `<img />`, `<input />`, `<br />`.

**TypeScript Interface** - A way to define the shape of an object or the props a component should receive. Helps catch errors before they happen.

**Tailwind CSS** - A utility-first CSS framework that provides pre-built classes for styling. Instead of writing custom CSS, you use classes like `bg-blue-500` or `text-center`.

**Conditional Rendering** - Showing different content based on certain conditions. Uses JavaScript expressions like `condition ? trueValue : falseValue`.

**Key** - A special prop used when rendering lists. Helps React identify which items have changed, been added, or removed.

**Component Composition** - Building complex UIs by combining simpler components together. Like building with LEGO blocks.

**Fragment** - A way to group multiple elements without adding an extra DOM node. Written as `<>...</>` or `<React.Fragment>...</React.Fragment>`.

---

**Next Steps:** In the next chapter, we'll explore state management with useState and useEffect hooks in more detail.
