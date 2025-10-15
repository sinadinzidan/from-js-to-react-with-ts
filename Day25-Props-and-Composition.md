# Day 25 — Props & Composition

**Focus:** Props, component composition, and data flow patterns

**Concept:** Compose small, reusable components into larger, complex UIs through props and composition.

**Task:** Build a dashboard with reusable card components and data flow.

**Reflection:** How do you design components for maximum reusability and maintainability?

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:

- **Understand what props are** and how they work in React
- **Pass data between components** using props
- **Create reusable components** that accept different data
- **Use TypeScript** to define prop types and catch errors
- **Compose components** to build complex UIs
- **Apply best practices** for component design

## 📋 Prerequisites

Before starting this lesson, make sure you understand:

- ✅ Basic React components (from Day 22)
- ✅ JSX syntax and structure
- ✅ Basic TypeScript types (from Day 12-16)
- ✅ State management with useState (from Day 23)

## 🤔 What Are Props?

Think of props like **ingredients** you pass to a recipe. Just like you can make different dishes by changing the ingredients, you can make different components by changing the props.

**Real-world analogy:**

- A **button component** is like a button template
- **Props** are like the label, color, and size you choose
- The **result** is a customized button for your specific needs

---

## Table of Contents

1. [Understanding Props](#understanding-props)
2. [Basic Props Usage](#basic-props-usage)
3. [Props Types and Validation](#props-types-and-validation)
4. [Default Props](#default-props)
5. [Children Props](#children-props)
6. [Component Composition](#component-composition)
7. [Render Props Pattern](#render-props-pattern)
8. [Higher-Order Components](#higher-order-components)
9. [Compound Components](#compound-components)
10. [Project: Dashboard with Composition](#project-dashboard-with-composition)
11. [Best Practices](#best-practices)
12. [Exercises](#exercises)

---

## Understanding Props

Props (short for "properties") are how you pass data from parent components to child components. They make components reusable and configurable.

### 🏠 The House Analogy

Think of props like **furniture** you give to different rooms in a house:

- **Parent component** = The house owner (decides what furniture goes where)
- **Child component** = A room (receives furniture and arranges it)
- **Props** = The furniture (chairs, tables, decorations)
- **Result** = A furnished room that looks different based on what furniture it received

### Key Principles (Simple Rules)

1. **Props are read-only** 📖

   - Like receiving a gift - you can use it, but you can't change what it is
   - The parent decides what to give, the child just uses it

2. **One-way data flow** ⬇️

   - Data flows DOWN from parent to child (like water flowing downhill)
   - Parents can give data to children, but children can't give data back through props

3. **Props can be anything** 🎁
   - Text, numbers, objects, functions, even other components!

### Props vs State - The Key Difference

**Props** = Data from outside (like ingredients for cooking)
**State** = Data from inside (like your cooking process)

```tsx
// 🍳 COOKING ANALOGY: Props are like ingredients, State is like the cooking process

// Props: Ingredients passed from outside (immutable - you can't change the ingredients)
const UserCard = ({
  user,        // 👈 This is an ingredient (prop) from the parent
  onEdit,      // 👈 This is a recipe (function) from the parent
}: {
  user: { name: string; email: string };  // TypeScript: user must have name and email
  onEdit: () => void;                     // TypeScript: onEdit must be a function
}) => {
  return (
    <div className="p-4 bg-white rounded-lg shadow">
      {/* Using the ingredients (props) */}
      <h3 className="font-semibold">{user.name}</h3>      {/* Display the name */}
      <p className="text-gray-600">{user.email}</p>       {/* Display the email */}
      <button
        onClick={onEdit}  {/* Use the recipe (function) when clicked */}
        className="mt-2 px-3 py-1 bg-blue-600 text-white rounded text-sm hover:bg-blue-700"
      >
        Edit
      </button>
    </div>
  );
};

// State: Cooking process managed inside the component (mutable - you can change it)
const UserList = () => {
  // 🍳 This is the cooking process (state) - we can change this
  const [users, setUsers] = useState([
    { name: "Alice", email: "alice@example.com" },
    { name: "Bob", email: "bob@example.com" },
  ]);

  // 🍳 This is a cooking step (function) that modifies our state
  const handleEdit = (index: number) => {
    console.log("Editing user:", users[index]);
    // We could modify the users array here if we wanted
  };

  return (
    <div className="space-y-4">
      {/* 🍳 For each user, create a UserCard and give it the ingredients (props) */}
      {users.map((user, index) => (
        <UserCard
          key={index}
          user={user}                    // 👈 Give the user data as an ingredient
          onEdit={() => handleEdit(index)} // 👈 Give the edit function as a recipe
        />
      ))}
    </div>
  );
};
```

### 🎯 Quick Summary

- **Props** = Data coming IN (from parent to child)
- **State** = Data staying IN (managed by the component itself)
- **Props** = Read-only (can't be changed by the child)
- **State** = Mutable (can be changed by the component)

---

## Basic Props Usage

Let's start with the simplest possible example and build up from there!

### 🎯 Step 1: Your First Props

```tsx
// 🏷️ This is like a name tag template
const Greeting = ({ name }: { name: string }) => {
  return (
    <div className="p-4 bg-blue-50 rounded-lg">
      <h2 className="text-xl font-bold text-blue-800">Hello, {name}!</h2>
    </div>
  );
};

// 🏠 This is the house that uses the name tag template
const App = () => {
  return (
    <div className="p-6 space-y-4">
      <Greeting name="Alice" /> {/* 👈 Give Alice's name to the template */}
      <Greeting name="Bob" /> {/* 👈 Give Bob's name to the template */}
      <Greeting name="Charlie" /> {/* 👈 Give Charlie's name to the template */}
    </div>
  );
};
```

**What happens:**

1. We create a `Greeting` template that accepts a `name`
2. We use the template 3 times with different names
3. Each time, the template fills in the name and creates a personalized greeting

### 🎯 Step 2: Adding Optional Props

```tsx
// 🏷️ Name tag template that can also show age (if provided)
const Greeting = ({
  name, // 👈 Required: everyone needs a name
  age, // 👈 Optional: age might not always be provided
}: {
  name: string; // TypeScript: name must be a string
  age?: number; // TypeScript: age is optional (the ? means optional)
}) => {
  return (
    <div className="p-4 bg-blue-50 rounded-lg">
      <h2 className="text-xl font-bold text-blue-800">Hello, {name}!</h2>
      {/* 👇 Only show age if it was provided */}
      {age && <p className="text-blue-600">You are {age} years old.</p>}
    </div>
  );
};

// 🏠 Using the template with different combinations
const App = () => {
  return (
    <div className="p-6 space-y-4">
      <Greeting name="Alice" age={25} /> {/* 👈 Name + Age */}
      <Greeting name="Bob" /> {/* 👈 Just name (no age) */}
      <Greeting name="Charlie" age={30} /> {/* 👈 Name + Age */}
    </div>
  );
};
```

**Key Points:**

- `age?` means age is optional (the `?` is important!)
- `{age && <p>...}` means "only show this if age exists"
- You can mix required and optional props

### 🎯 Step 3: Understanding the Syntax

```tsx
// 📝 Breaking down the prop syntax:
const Greeting = ({ name, age }: { name: string; age?: number }) => {
//     ↑        ↑    ↑              ↑    ↑        ↑
//   Component  |    |              |    |        |
//   Name       |    |              |    |        └─ Type: optional number
//              |    |              |    └─ Type: required string
//              |    |              └─ TypeScript type definition
//              |    └─ Prop names (what you receive)
//              └─ Destructuring (extracting from props object)
```

**Think of it like this:**

- `{ name, age }` = "Give me the name and age from the props"
- `: { name: string; age?: number }` = "Make sure name is a string and age is optional number"

### 🎯 Step 4: Object Props (Passing Complex Data)

Sometimes you need to pass more than just simple values. You can pass entire objects!

```tsx
// 📋 First, define what a User looks like (like a blueprint)
interface User {
  id: number;        // 👈 Every user has an ID
  name: string;      // 👈 Every user has a name
  email: string;     // 👈 Every user has an email
  avatar?: string;   // 👈 Avatar is optional (might not have a photo)
  isOnline: boolean; // 👈 Every user has an online status
}

// 🏷️ User profile template that accepts a whole user object
const UserProfile = ({ user }: { user: User }) => {
  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <div className="flex items-center space-x-4">
        {/* 👇 Avatar section */}
        <div className="relative">
          <img
            src={user.avatar || "/default-avatar.png"}  {/* Use avatar or default */}
            alt={user.name}
            className="w-16 h-16 rounded-full"
          />
          {/* 👇 Online status indicator */}
          <div
            className={`absolute -bottom-1 -right-1 w-5 h-5 rounded-full border-2 border-white ${
              user.isOnline ? "bg-green-500" : "bg-gray-400"  // Green if online, gray if offline
            }`}
          />
        </div>

        {/* 👇 User info section */}
        <div>
          <h3 className="text-lg font-semibold">{user.name}</h3>
          <p className="text-gray-600">{user.email}</p>
          {/* 👇 Status badge */}
          <span
            className={`inline-block px-2 py-1 text-xs rounded ${
              user.isOnline
                ? "bg-green-100 text-green-800"    // Green badge if online
                : "bg-gray-100 text-gray-800"      // Gray badge if offline
            }`}
          >
            {user.isOnline ? "Online" : "Offline"}
          </span>
        </div>
      </div>
    </div>
  );
};

// 🏠 The house that creates multiple user profiles
const UserList = () => {
  // 📊 Our user data (like a database)
  const users: User[] = [
    { id: 1, name: "Alice", email: "alice@example.com", isOnline: true },
    { id: 2, name: "Bob", email: "bob@example.com", isOnline: false },
    { id: 3, name: "Charlie", email: "charlie@example.com", isOnline: true },
  ];

  return (
    <div className="p-6 space-y-4">
      <h1 className="text-2xl font-bold">User Directory</h1>
      {/* 👇 For each user, create a UserProfile and give it the user data */}
      {users.map((user) => (
        <UserProfile key={user.id} user={user} />
      ))}
    </div>
  );
};
```

**What's happening:**

1. We define what a `User` looks like (the blueprint)
2. We create a `UserProfile` template that accepts a `User` object
3. We pass entire user objects to the template
4. The template uses different parts of the user object to display information

**Key concepts:**

- `interface User` = "This is what a user must have"
- `user.avatar || "/default-avatar.png"` = "Use the avatar if it exists, otherwise use default"
- `user.isOnline ? "Online" : "Offline"` = "Show 'Online' if true, 'Offline' if false"

### 🎯 Step 5: Function Props (Passing Actions)

You can also pass functions as props! This lets child components "call back" to their parents.

```tsx
// 📋 Define what a Button needs
interface ButtonProps {
  children: React.ReactNode; // 👈 What text to show inside the button
  onClick: () => void; // 👈 What function to call when clicked
  variant?: "primary" | "secondary" | "danger"; // 👈 What color/style to use
  disabled?: boolean; // 👈 Whether the button is disabled
}

// 🔘 Button template that can do different things when clicked
const Button = ({
  children, // 👈 The text inside the button
  onClick, // 👈 The function to call when clicked
  variant = "primary", // 👈 Default to primary style
  disabled = false, // 👈 Default to not disabled
}: ButtonProps) => {
  // 🎨 Different button styles
  const baseClasses = "px-4 py-2 rounded font-medium transition-colors";

  const variantClasses = {
    primary: "bg-blue-600 text-white hover:bg-blue-700", // Blue button
    secondary: "bg-gray-200 text-gray-900 hover:bg-gray-300", // Gray button
    danger: "bg-red-600 text-white hover:bg-red-700", // Red button
  };

  const disabledClasses = disabled
    ? "opacity-50 cursor-not-allowed" // 👈 If disabled, make it look disabled
    : "cursor-pointer"; // 👈 If not disabled, make it clickable

  return (
    <button
      onClick={onClick} // 👈 When clicked, call the function passed from parent
      disabled={disabled} // 👈 Use the disabled state
      className={`${baseClasses} ${variantClasses[variant]} ${disabledClasses}`}
    >
      {children} {/* 👈 Show the text passed from parent */}
    </button>
  );
};

// 🏠 The house that creates buttons with different actions
const ActionPanel = () => {
  // 🎯 Define what each button should do when clicked
  const handleSave = () => {
    console.log("Saving..."); // 👈 This runs when Save button is clicked
  };

  const handleDelete = () => {
    console.log("Deleting..."); // 👈 This runs when Delete button is clicked
  };

  const handleCancel = () => {
    console.log("Cancelling..."); // 👈 This runs when Cancel button is clicked
  };

  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">Actions</h2>
      <div className="flex space-x-3">
        {/* 👇 Create buttons and tell them what to do when clicked */}
        <Button onClick={handleSave} variant="primary">
          Save
        </Button>
        <Button onClick={handleCancel} variant="secondary">
          Cancel
        </Button>
        <Button onClick={handleDelete} variant="danger">
          Delete
        </Button>
      </div>
    </div>
  );
};
```

**What's happening:**

1. We create a `Button` template that accepts a function (`onClick`)
2. When the button is clicked, it calls whatever function was passed to it
3. The parent component (`ActionPanel`) defines what each button should do
4. Each button gets a different function and different styling

**Key concepts:**

- `onClick: () => void` = "This prop must be a function that takes no arguments and returns nothing"
- `onClick={handleSave}` = "When clicked, call the handleSave function"
- The child component (Button) doesn't know what the function does - it just calls it!

---

## 🚨 Common Beginner Mistakes & How to Fix Them

### ❌ Mistake 1: Forgetting the `?` for Optional Props

```tsx
// ❌ WRONG: This will cause TypeScript errors
const Greeting = ({ name, age }: { name: string; age: number }) => {
  return (
    <h1>
      Hello {name}, you are {age} years old!
    </h1>
  );
};

// Using it without age will cause an error:
<Greeting name="Alice" />; // ❌ Error: age is required but not provided

// ✅ CORRECT: Make age optional with the ? symbol
const Greeting = ({ name, age }: { name: string; age?: number }) => {
  return (
    <h1>
      Hello {name}
      {age && `, you are ${age} years old!`}
    </h1>
  );
};

<Greeting name="Alice" />; // ✅ Works fine now!
```

### ❌ Mistake 2: Trying to Change Props

```tsx
// ❌ WRONG: You can't change props!
const UserCard = ({ user }: { user: User }) => {
  user.name = "New Name"; // ❌ This won't work and might cause errors
  return <div>{user.name}</div>;
};

// ✅ CORRECT: Props are read-only, use state if you need to change data
const UserCard = ({ user }: { user: User }) => {
  const [displayName, setDisplayName] = useState(user.name);

  return (
    <div>
      <h3>{displayName}</h3>
      <button onClick={() => setDisplayName("New Name")}>Change Name</button>
    </div>
  );
};
```

### ❌ Mistake 3: Forgetting to Pass Required Props

```tsx
// ❌ WRONG: Missing required props
const Button = ({ onClick, children }: { onClick: () => void; children: string }) => {
  return <button onClick={onClick}>{children}</button>;
};

<Button>Save</Button>  // ❌ Error: onClick is required but not provided

// ✅ CORRECT: Provide all required props
<Button onClick={() => console.log("Saved!")}>Save</Button>
```

### ❌ Mistake 4: Wrong Prop Types

```tsx
// ❌ WRONG: Passing wrong types
const Counter = ({ count }: { count: number }) => {
  return <div>Count: {count}</div>;
};

<Counter count="five" />  // ❌ Error: count should be number, not string

// ✅ CORRECT: Pass the right type
<Counter count={5} />
```

### ❌ Mistake 5: Forgetting the `key` Prop in Lists

```tsx
// ❌ WRONG: Missing key prop
const UserList = ({ users }: { users: User[] }) => {
  return (
    <div>
      {users.map((user) => (
        <UserCard user={user} /> // ❌ Missing key prop
      ))}
    </div>
  );
};

// ✅ CORRECT: Always include key prop for list items
const UserList = ({ users }: { users: User[] }) => {
  return (
    <div>
      {users.map((user) => (
        <UserCard key={user.id} user={user} /> // ✅ Has key prop
      ))}
    </div>
  );
};
```

### 🎯 Quick Fix Checklist

When you get errors, check:

- [ ] Did I provide all required props?
- [ ] Are the prop types correct (string vs number)?
- [ ] Did I use `?` for optional props?
- [ ] Am I trying to change props instead of using state?
- [ ] Did I add `key` props to list items?

---

## Props Types and Validation

TypeScript helps us catch errors before they happen! It's like having a spell-checker for your code.

### 🎯 Why Use TypeScript for Props?

**Without TypeScript:**

```tsx
// ❌ This could break at runtime if you pass wrong data
const ProductCard = ({ product, onAddToCart }) => {
  return <div>{product.name}</div>; // What if product is undefined?
};
```

**With TypeScript:**

```tsx
// ✅ TypeScript catches errors before you run the code
const ProductCard = ({ product, onAddToCart }: ProductCardProps) => {
  return <div>{product.name}</div>; // TypeScript knows product has a name
};
```

### 🏗️ Building Complex Props Step by Step

Let's build a product card component with proper TypeScript types:

```tsx
// 📋 Step 1: Define what a Product looks like (like a blueprint)
interface Product {
  id: string;           // 👈 Every product has a unique ID
  name: string;         // 👈 Every product has a name
  price: number;        // 👈 Every product has a price
  description: string;  // 👈 Every product has a description
  inStock: boolean;     // 👈 Every product has stock status
  category: string;     // 👈 Every product has a category
  tags: string[];       // 👈 Every product has tags (array of strings)
}

// 📋 Step 2: Define what props the ProductCard component needs
interface ProductCardProps {
  product: Product;                                    // 👈 The product data
  onAddToCart: (productId: string) => void;           // 👈 Function to add to cart
  onViewDetails: (productId: string) => void;         // 👈 Function to view details
  showActions?: boolean;                              // 👈 Whether to show buttons (optional)
}

// 🏷️ Step 3: Create the ProductCard component with proper types
const ProductCard = ({
  product,              // 👈 The product data
  onAddToCart,          // 👈 Function to call when "Add to Cart" is clicked
  onViewDetails,        // 👈 Function to call when "View Details" is clicked
  showActions = true,   // 👈 Default to showing action buttons
}: ProductCardProps) => {
  return (
    <div className="p-6 bg-white rounded-lg shadow hover:shadow-lg transition-shadow">
      {/* 👇 Product information section */}
      <div className="mb-4">
        <h3 className="text-lg font-semibold text-gray-900">{product.name}</h3>
        <p className="text-gray-600 text-sm mt-1">{product.description}</p>

        {/* 👇 Price and stock status */}
        <div className="flex items-center justify-between mt-2">
          <span className="text-2xl font-bold text-green-600">
            ${product.price.toFixed(2)}  {/* 👈 Format price to 2 decimal places */}
          </span>
          <span
            className={`px-2 py-1 text-xs rounded ${
              product.inStock
                ? "bg-green-100 text-green-800"    // 👈 Green if in stock
                : "bg-red-100 text-red-800"        // 👈 Red if out of stock
            }`}
          >
            {product.inStock ? "In Stock" : "Out of Stock"}
          </span>
        </div>
      </div>

      {/* 👇 Tags section */}
      <div className="mb-4">
        <div className="flex flex-wrap gap-1">
          {product.tags.map((tag) => (  {/* 👈 Loop through each tag */}
            <span
              key={tag}  {/* 👈 Important: each item needs a unique key */}
              className="px-2 py-1 bg-gray-100 text-gray-700 text-xs rounded"
            >
              {tag}
            </span>
          ))}
        </div>
      </div>

      {/* 👇 Action buttons (only show if showActions is true) */}
      {showActions && (
        <div className="flex space-x-2">
          <button
            onClick={() => onViewDetails(product.id)}  {/* 👈 Call function with product ID */}
            className="flex-1 px-3 py-2 border border-gray-300 rounded text-sm hover:bg-gray-50"
          >
            View Details
          </button>
          <button
            onClick={() => onAddToCart(product.id)}    {/* 👈 Call function with product ID */}
            disabled={!product.inStock}                {/* 👈 Disable if out of stock */}
            className={`flex-1 px-3 py-2 rounded text-sm ${
              product.inStock
                ? "bg-blue-600 text-white hover:bg-blue-700"      // 👈 Blue if in stock
                : "bg-gray-300 text-gray-500 cursor-not-allowed"  // 👈 Gray if out of stock
            }`}
          >
            Add to Cart
          </button>
        </div>
      )}
    </div>
  );
};
```

**What TypeScript gives us:**

- ✅ **Autocomplete**: Your editor knows what properties `product` has
- ✅ **Error checking**: TypeScript will warn you if you try to use `product.title` instead of `product.name`
- ✅ **Documentation**: The types serve as documentation for what the component expects
- ✅ **Refactoring safety**: If you change the `Product` interface, TypeScript will show you everywhere that needs updating

### 🎯 Union Types: Limiting Choices

Sometimes you want to limit what values can be passed. Union types let you say "it can be this OR that, but nothing else."

```tsx
// 🎨 Define specific theme options (like a menu with only 3 choices)
type Theme = "light" | "dark" | "auto";  // 👈 Can ONLY be one of these 3 values
type Size = "sm" | "md" | "lg";          // 👈 Can ONLY be one of these 3 values

// 📋 Define what props the ThemeSelector needs
interface ThemeSelectorProps {
  currentTheme: Theme;                    // 👈 Current theme (must be one of the 3 options)
  onThemeChange: (theme: Theme) => void; // 👈 Function to change theme
  size?: Size;                           // 👈 Optional size (defaults to "md")
}

// 🎛️ Theme selector component
const ThemeSelector = ({
  currentTheme,    // 👈 Which theme is currently selected
  onThemeChange,   // 👈 Function to call when user picks a new theme
  size = "md",     // 👈 Default size is "md"
}: ThemeSelectorProps) => {
  // 📊 Define all available theme options
  const themes: { value: Theme; label: string; icon: string }[] = [
    { value: "light", label: "Light", icon: "☀️" },  // 👈 Light theme option
    { value: "dark", label: "Dark", icon: "🌙" },    // 👈 Dark theme option
    { value: "auto", label: "Auto", icon: "🔄" },    // 👈 Auto theme option
  ];

  // 🎨 Define different button sizes
  const sizeClasses = {
    sm: "text-sm px-2 py-1",    // 👈 Small button style
    md: "text-base px-3 py-2",  // 👈 Medium button style
    lg: "text-lg px-4 py-3",    // 👈 Large button style
  };

  return (
    <div className="p-4 bg-white rounded-lg shadow">
      <h3 className="font-semibold mb-3">Theme</h3>
      <div className="flex space-x-2">
        {/* 👇 Create a button for each theme option */}
        {themes.map((theme) => (
          <button
            key={theme.value}
            onClick={() => onThemeChange(theme.value)}  {/* 👈 Call function with selected theme */}
            className={`${sizeClasses[size]} rounded border transition-colors ${
              currentTheme === theme.value
                ? "bg-blue-600 text-white border-blue-600"      // 👈 Blue if selected
                : "bg-white text-gray-700 border-gray-300 hover:bg-gray-50"  // 👈 White if not selected
            }`}
          >
            <span className="mr-1">{theme.icon}</span>  {/* 👈 Show the theme icon */}
            {theme.label}                               {/* 👈 Show the theme label */}
          </button>
        ))}
      </div>
    </div>
  );
};
```

**Why use union types?**

- ✅ **Prevents errors**: You can't accidentally pass "bright" instead of "light"
- ✅ **Better autocomplete**: Your editor shows you the exact options
- ✅ **Self-documenting**: The code clearly shows what values are allowed
- ✅ **Type safety**: TypeScript catches mistakes before you run the code

**Real-world example:**

```tsx
// ❌ Without union types - anything goes
const Button = ({ color }: { color: string }) => { ... }
<Button color="purple" />  // This works, but maybe you don't want purple buttons

// ✅ With union types - only specific colors allowed
const Button = ({ color }: { color: "blue" | "red" | "green" }) => { ... }
<Button color="purple" />  // ❌ TypeScript error: purple is not allowed
<Button color="blue" />    // ✅ This works perfectly
```

---

## Default Props

Default props make your components easier to use! They provide sensible defaults so users don't have to specify every single prop.

### 🎯 Why Use Default Props?

**Without defaults:**

```tsx
// ❌ Users have to specify everything, even if they want the standard look
<Card title="My Card" variant="default" padding="md" className="">
  Content here
</Card>
```

**With defaults:**

```tsx
// ✅ Users only specify what they want to change
<Card title="My Card">Content here</Card>
```

### 🏗️ Building a Flexible Card Component

```tsx
// 📋 Define what props the Card component accepts
interface CardProps {
  title: string; // 👈 Required: every card needs a title
  children: React.ReactNode; // 👈 Required: every card needs content
  variant?: "default" | "outlined" | "elevated"; // 👈 Optional: card style
  padding?: "sm" | "md" | "lg"; // 👈 Optional: how much padding
  className?: string; // 👈 Optional: extra CSS classes
}

// 🏷️ Card component with sensible defaults
const Card = ({
  title, // 👈 Required prop (no default needed)
  children, // 👈 Required prop (no default needed)
  variant = "default", // 👈 Default to standard card style
  padding = "md", // 👈 Default to medium padding
  className = "", // 👈 Default to no extra classes
}: CardProps) => {
  // 🎨 Base styling that all cards share
  const baseClasses = "rounded-lg";

  // 🎨 Different card styles
  const variantClasses = {
    default: "bg-white shadow", // 👈 Standard card with shadow
    outlined: "bg-white border border-gray-300", // 👈 Card with border
    elevated: "bg-white shadow-lg", // 👈 Card with bigger shadow
  };

  // 🎨 Different padding sizes
  const paddingClasses = {
    sm: "p-4", // 👈 Small padding
    md: "p-6", // 👈 Medium padding (default)
    lg: "p-8", // 👈 Large padding
  };

  return (
    <div
      className={`${baseClasses} ${variantClasses[variant]} ${paddingClasses[padding]} ${className}`}
    >
      <h2 className="text-xl font-bold mb-4">{title}</h2>
      {children}
    </div>
  );
};

// 🏠 Using the Card component with different configurations
const CardShowcase = () => {
  return (
    <div className="p-6 space-y-6">
      {/* 👇 Uses all defaults: variant="default", padding="md" */}
      <Card title="Default Card">
        <p>This card uses all the default settings.</p>
      </Card>

      {/* 👇 Override variant and padding */}
      <Card title="Outlined Card" variant="outlined" padding="sm">
        <p>This card has a border and small padding.</p>
      </Card>

      {/* 👇 Override variant and padding */}
      <Card title="Elevated Card" variant="elevated" padding="lg">
        <p>This card has a big shadow and large padding.</p>
      </Card>
    </div>
  );
};
```

**Key benefits of default props:**

- ✅ **Easier to use**: Users don't need to specify every option
- ✅ **Less code**: Shorter component usage
- ✅ **Consistent**: All cards look the same unless you change them
- ✅ **Flexible**: You can still override any default when needed

**How defaults work:**

- `variant = "default"` means "if no variant is provided, use 'default'"
- `padding = "md"` means "if no padding is provided, use 'md'"
- `className = ""` means "if no extra classes are provided, use empty string"

---

## Children Props

The `children` prop is special! It lets you pass JSX elements (or any content) between the opening and closing tags of a component.

### 🎯 What Are Children Props?

Think of `children` like the **contents of a box**. The box (component) provides the structure, and you put whatever you want inside it.

```tsx
// 📦 This is like a box that can hold anything
<Card title="My Card">
  <p>This paragraph is the "children"</p>
  <button>This button is also "children"</button>
</Card>
```

### 🏗️ Building a Container Component

```tsx
// 📋 Define what props the Container component accepts
interface ContainerProps {
  children: React.ReactNode; // 👈 This can be any JSX content
  className?: string; // 👈 Optional extra CSS classes
}

// 📦 Container component that wraps content
const Container = ({ children, className = "" }: ContainerProps) => {
  return (
    <div className={`max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 ${className}`}>
      {children} {/* 👈 This is where the children content goes */}
    </div>
  );
};

// 🏠 Using the Container component
const App = () => {
  return (
    <div>
      {/* 👇 Everything between <Container> and </Container> becomes "children" */}
      <Container>
        <h1>Welcome to My App</h1>
        <p>This is some content inside the container.</p>
        <button>Click me!</button>
      </Container>
    </div>
  );
};
```

**What happens:**

1. Everything between `<Container>` and `</Container>` becomes the `children` prop
2. The `Container` component receives all that content as `children`
3. The component puts the children inside its own structure

### 🎯 More Children Examples

```tsx
// 🏷️ Section component with title and children
const Section = ({
  children,
  title,
}: {
  children: React.ReactNode; // 👈 The content inside the section
  title: string; // 👈 The section title
}) => {
  return (
    <section className="py-12">
      <Container>
        <h2 className="text-3xl font-bold text-center mb-8">{title}</h2>
        {children} {/* 👈 Put the children content here */}
      </Container>
    </section>
  );
};

// 🏠 Using the Section component
const App = () => {
  return (
    <div>
      <Section title="Welcome">
        {/* 👇 This content becomes the "children" prop */}
        <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div className="p-6 bg-blue-50 rounded-lg">
            <h3 className="text-xl font-semibold mb-2">Feature 1</h3>
            <p>This is a feature description.</p>
          </div>
          <div className="p-6 bg-green-50 rounded-lg">
            <h3 className="text-xl font-semibold mb-2">Feature 2</h3>
            <p>This is another feature description.</p>
          </div>
        </div>
      </Section>
    </div>
  );
};
```

**Key points about children:**

- ✅ **Flexible**: You can put any JSX content inside
- ✅ **Reusable**: The same component can hold different content
- ✅ **Composable**: You can nest components inside other components
- ✅ **Clean**: Keeps the component interface simple

---

## Component Composition

Component composition is about building complex UIs by combining simple components together. It's like building with LEGO blocks!

### 🧱 What is Component Composition?

**Think of it like building a house:**

- **Foundation** = Basic components (Button, Input, Card)
- **Walls** = Layout components (Container, Section)
- **Rooms** = Feature components (UserProfile, ProductList)
- **House** = Complete application

### 🏗️ Building a Simple Layout System

```tsx
// 🧱 Basic building blocks
const Container = ({ children }: { children: React.ReactNode }) => (
  <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">{children}</div>
);

const Header = ({ children }: { children: React.ReactNode }) => (
  <header className="bg-white shadow">
    <Container>
      <div className="flex justify-between items-center py-6">{children}</div>
    </Container>
  </header>
);

const Main = ({ children }: { children: React.ReactNode }) => (
  <main className="max-w-7xl mx-auto py-6 px-4 sm:px-6 lg:px-8">
    {children}
  </main>
);

const Footer = ({ children }: { children: React.ReactNode }) => (
  <footer className="bg-gray-800 text-white">
    <Container>
      <div className="py-6">{children}</div>
    </Container>
  </footer>
);

// 🏠 Composing the complete layout
const Layout = ({ children }: { children: React.ReactNode }) => (
  <div className="min-h-screen flex flex-col">
    <Header>
      <h1 className="text-xl font-bold">My App</h1>
      <nav className="flex space-x-8">
        <a href="/" className="text-gray-500 hover:text-gray-900">
          Home
        </a>
        <a href="/about" className="text-gray-500 hover:text-gray-900">
          About
        </a>
        <a href="/contact" className="text-gray-500 hover:text-gray-900">
          Contact
        </a>
      </nav>
    </Header>

    <Main>
      {children} {/* 👈 Page content goes here */}
    </Main>

    <Footer>
      <p>&copy; 2024 My App. All rights reserved.</p>
    </Footer>
  </div>
);

// 🏠 Using the composed layout
const App = () => {
  return (
    <Layout>
      <h1>Welcome to My App!</h1>
      <p>This content is inside the main area.</p>
    </Layout>
  );
};
```

**Benefits of composition:**

- ✅ **Reusable**: Use the same layout for different pages
- ✅ **Maintainable**: Change the header once, it updates everywhere
- ✅ **Flexible**: Mix and match components as needed
- ✅ **Testable**: Test each component separately

### Children as Functions

```tsx
interface ToggleProps {
  children: (isOpen: boolean, toggle: () => void) => React.ReactNode;
  defaultOpen?: boolean;
}

const Toggle = ({ children, defaultOpen = false }: ToggleProps) => {
  const [isOpen, setIsOpen] = useState(defaultOpen);

  const toggle = () => setIsOpen((prev) => !prev);

  return <>{children(isOpen, toggle)}</>;
};

// Usage
const CollapsibleSection = () => {
  return (
    <div className="p-6">
      <Toggle>
        {(isOpen, toggle) => (
          <div>
            <button
              onClick={toggle}
              className="flex items-center justify-between w-full p-4 bg-gray-100 rounded-lg hover:bg-gray-200"
            >
              <span className="font-semibold">Click to toggle</span>
              <span
                className={`transform transition-transform ${
                  isOpen ? "rotate-180" : ""
                }`}
              >
                ▼
              </span>
            </button>
            {isOpen && (
              <div className="p-4 bg-white border border-gray-200 rounded-lg mt-2">
                <p>This content is now visible!</p>
                <p>You can put any content here.</p>
              </div>
            )}
          </div>
        )}
      </Toggle>
    </div>
  );
};
```

---

## Component Composition

### Layout Composition

```tsx
// Layout components
const Header = ({ children }: { children: React.ReactNode }) => (
  <header className="bg-white shadow">
    <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div className="flex justify-between items-center py-6">{children}</div>
    </div>
  </header>
);

const Main = ({ children }: { children: React.ReactNode }) => (
  <main className="max-w-7xl mx-auto py-6 px-4 sm:px-6 lg:px-8">
    {children}
  </main>
);

const Footer = ({ children }: { children: React.ReactNode }) => (
  <footer className="bg-gray-800 text-white">
    <div className="max-w-7xl mx-auto py-6 px-4 sm:px-6 lg:px-8">
      {children}
    </div>
  </footer>
);

// Navigation components
const Logo = ({ children }: { children: React.ReactNode }) => (
  <div className="flex items-center">{children}</div>
);

const Navigation = ({ children }: { children: React.ReactNode }) => (
  <nav className="flex space-x-8">{children}</nav>
);

const NavLink = ({
  children,
  href,
}: {
  children: React.ReactNode;
  href: string;
}) => (
  <a
    href={href}
    className="text-gray-500 hover:text-gray-900 px-3 py-2 rounded-md text-sm font-medium"
  >
    {children}
  </a>
);

// Complete layout
const Layout = ({ children }: { children: React.ReactNode }) => (
  <div className="min-h-screen flex flex-col">
    <Header>
      <Logo>
        <h1 className="text-xl font-bold">My App</h1>
      </Logo>
      <Navigation>
        <NavLink href="/">Home</NavLink>
        <NavLink href="/about">About</NavLink>
        <NavLink href="/contact">Contact</NavLink>
      </Navigation>
    </Header>

    <Main>{children}</Main>

    <Footer>
      <p>&copy; 2024 My App. All rights reserved.</p>
    </Footer>
  </div>
);
```

### Feature Composition

```tsx
// Base components
const Input = ({
  label,
  error,
  ...props
}: {
  label: string;
  error?: string;
} & React.InputHTMLAttributes<HTMLInputElement>) => (
  <div className="mb-4">
    <label className="block text-sm font-medium text-gray-700 mb-1">
      {label}
    </label>
    <input
      className={`w-full px-3 py-2 border rounded focus:outline-none focus:ring-2 focus:ring-blue-500 ${
        error ? "border-red-500" : "border-gray-300"
      }`}
      {...props}
    />
    {error && <p className="text-red-500 text-sm mt-1">{error}</p>}
  </div>
);

const Button = ({
  children,
  loading = false,
  ...props
}: {
  children: React.ReactNode;
  loading?: boolean;
} & React.ButtonHTMLAttributes<HTMLButtonElement>) => (
  <button
    disabled={loading}
    className={`px-4 py-2 rounded font-medium transition-colors ${
      loading
        ? "bg-gray-400 text-gray-700 cursor-not-allowed"
        : "bg-blue-600 text-white hover:bg-blue-700"
    }`}
    {...props}
  >
    {loading ? "Loading..." : children}
  </button>
);

// Composed form
const ContactForm = () => {
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    message: "",
  });
  const [errors, setErrors] = useState<Record<string, string>>({});
  const [loading, setLoading] = useState(false);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);

    // Simulate API call
    await new Promise((resolve) => setTimeout(resolve, 2000));

    setLoading(false);
    console.log("Form submitted:", formData);
  };

  return (
    <div className="max-w-md mx-auto p-6 bg-white rounded-lg shadow">
      <h2 className="text-2xl font-bold mb-6 text-center">Contact Us</h2>

      <form onSubmit={handleSubmit}>
        <Input
          label="Name"
          value={formData.name}
          onChange={(e) =>
            setFormData((prev) => ({ ...prev, name: e.target.value }))
          }
          error={errors.name}
          required
        />

        <Input
          label="Email"
          type="email"
          value={formData.email}
          onChange={(e) =>
            setFormData((prev) => ({ ...prev, email: e.target.value }))
          }
          error={errors.email}
          required
        />

        <div className="mb-4">
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Message
          </label>
          <textarea
            value={formData.message}
            onChange={(e) =>
              setFormData((prev) => ({ ...prev, message: e.target.value }))
            }
            rows={4}
            className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            required
          />
        </div>

        <Button type="submit" loading={loading} className="w-full">
          Send Message
        </Button>
      </form>
    </div>
  );
};
```

---

## Render Props Pattern

### Data Provider Pattern

```tsx
interface DataProviderProps<T> {
  url: string;
  children: (data: {
    data: T | null;
    loading: boolean;
    error: string | null;
    refetch: () => void;
  }) => React.ReactNode;
}

const DataProvider = <T,>({ url, children }: DataProviderProps<T>) => {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  const fetchData = async () => {
    setLoading(true);
    setError(null);
    try {
      const response = await fetch(url);
      const result = await response.json();
      setData(result);
    } catch (err: any) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    fetchData();
  }, [url]);

  return <>{children({ data, loading, error, refetch: fetchData })}</>;
};

// Usage
const UserList = () => {
  return (
    <div className="p-6">
      <h1 className="text-2xl font-bold mb-6">Users</h1>

      <DataProvider<
        { id: number; name: string; email: string }[]
      > url="https://jsonplaceholder.typicode.com/users">
        {({ data, loading, error, refetch }) => {
          if (loading) {
            return (
              <div className="text-center py-8">
                <div className="animate-spin rounded-full h-8 w-8 border-b-2 border-blue-600 mx-auto"></div>
                <p className="mt-2 text-gray-600">Loading users...</p>
              </div>
            );
          }

          if (error) {
            return (
              <div className="text-center py-8">
                <p className="text-red-600 mb-4">Error: {error}</p>
                <button
                  onClick={refetch}
                  className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
                >
                  Retry
                </button>
              </div>
            );
          }

          return (
            <div className="space-y-4">
              {data?.map((user) => (
                <div key={user.id} className="p-4 bg-white rounded-lg shadow">
                  <h3 className="font-semibold">{user.name}</h3>
                  <p className="text-gray-600">{user.email}</p>
                </div>
              ))}
            </div>
          );
        }}
      </DataProvider>
    </div>
  );
};
```

### Mouse Position Tracker

```tsx
interface MouseTrackerProps {
  children: (position: { x: number; y: number }) => React.ReactNode;
}

const MouseTracker = ({ children }: MouseTrackerProps) => {
  const [position, setPosition] = useState({ x: 0, y: 0 });

  useEffect(() => {
    const handleMouseMove = (e: MouseEvent) => {
      setPosition({ x: e.clientX, y: e.clientY });
    };

    window.addEventListener("mousemove", handleMouseMove);
    return () => window.removeEventListener("mousemove", handleMouseMove);
  }, []);

  return <>{children(position)}</>;
};

// Usage
const MouseFollower = () => {
  return (
    <div className="min-h-screen bg-gray-100">
      <MouseTracker>
        {({ x, y }) => (
          <div className="p-6">
            <div className="bg-white rounded-lg shadow p-6 mb-6">
              <h2 className="text-xl font-bold mb-4">Mouse Position</h2>
              <p>
                X: {x}, Y: {y}
              </p>
            </div>

            <div
              className="w-4 h-4 bg-blue-600 rounded-full absolute pointer-events-none"
              style={{
                left: x - 8,
                top: y - 8,
                transition: "all 0.1s ease-out",
              }}
            />
          </div>
        )}
      </MouseTracker>
    </div>
  );
};
```

---

## Higher-Order Components

### withLoading HOC

```tsx
interface WithLoadingProps {
  loading: boolean;
}

const withLoading = <P extends object>(Component: React.ComponentType<P>) => {
  return (props: P & WithLoadingProps) => {
    const { loading, ...rest } = props;

    if (loading) {
      return (
        <div className="flex items-center justify-center p-8">
          <div className="animate-spin rounded-full h-8 w-8 border-b-2 border-blue-600"></div>
          <span className="ml-2 text-gray-600">Loading...</span>
        </div>
      );
    }

    return <Component {...(rest as P)} />;
  };
};

// Usage
const UserProfile = ({ user }: { user: { name: string; email: string } }) => (
  <div className="p-6 bg-white rounded-lg shadow">
    <h3 className="text-lg font-semibold">{user.name}</h3>
    <p className="text-gray-600">{user.email}</p>
  </div>
);

const UserProfileWithLoading = withLoading(UserProfile);

const App = () => {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Simulate API call
    setTimeout(() => {
      setUser({ name: "John Doe", email: "john@example.com" });
      setLoading(false);
    }, 2000);
  }, []);

  return (
    <div className="p-6">
      <UserProfileWithLoading user={user} loading={loading} />
    </div>
  );
};
```

### withErrorBoundary HOC

```tsx
interface ErrorBoundaryState {
  hasError: boolean;
  error?: Error;
}

class ErrorBoundary extends React.Component<
  {
    children: React.ReactNode;
    fallback?: React.ComponentType<{ error: Error }>;
  },
  ErrorBoundaryState
> {
  constructor(props: any) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error: Error): ErrorBoundaryState {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error("Error caught by boundary:", error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      const FallbackComponent = this.props.fallback || DefaultErrorFallback;
      return <FallbackComponent error={this.state.error!} />;
    }

    return this.props.children;
  }
}

const DefaultErrorFallback = ({ error }: { error: Error }) => (
  <div className="p-6 bg-red-50 border border-red-200 rounded-lg">
    <h2 className="text-lg font-semibold text-red-800 mb-2">
      Something went wrong
    </h2>
    <p className="text-red-600 text-sm">{error.message}</p>
  </div>
);

const withErrorBoundary = <P extends object>(
  Component: React.ComponentType<P>,
  fallback?: React.ComponentType<{ error: Error }>
) => {
  return (props: P) => (
    <ErrorBoundary fallback={fallback}>
      <Component {...props} />
    </ErrorBoundary>
  );
};
```

---

## Compound Components

### Modal Compound Component

```tsx
interface ModalContextType {
  isOpen: boolean;
  close: () => void;
}

const ModalContext = createContext<ModalContextType | null>(null);

const useModal = () => {
  const context = useContext(ModalContext);
  if (!context) {
    throw new Error("useModal must be used within a Modal");
  }
  return context;
};

interface ModalProps {
  children: React.ReactNode;
  defaultOpen?: boolean;
}

const Modal = ({ children, defaultOpen = false }: ModalProps) => {
  const [isOpen, setIsOpen] = useState(defaultOpen);

  const close = () => setIsOpen(false);
  const open = () => setIsOpen(true);

  return (
    <ModalContext.Provider value={{ isOpen, close }}>
      {children}
    </ModalContext.Provider>
  );
};

const ModalTrigger = ({ children }: { children: React.ReactNode }) => {
  const { isOpen } = useModal();

  return (
    <button
      onClick={() => setIsOpen(true)}
      className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
    >
      {children}
    </button>
  );
};

const ModalContent = ({ children }: { children: React.ReactNode }) => {
  const { isOpen, close } = useModal();

  if (!isOpen) return null;

  return (
    <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
      <div className="bg-white rounded-lg shadow-xl max-w-md w-full mx-4">
        {children}
      </div>
    </div>
  );
};

const ModalHeader = ({ children }: { children: React.ReactNode }) => (
  <div className="p-6 border-b border-gray-200">{children}</div>
);

const ModalBody = ({ children }: { children: React.ReactNode }) => (
  <div className="p-6">{children}</div>
);

const ModalFooter = ({ children }: { children: React.ReactNode }) => (
  <div className="p-6 border-t border-gray-200 flex justify-end space-x-3">
    {children}
  </div>
);

const ModalClose = ({ children }: { children: React.ReactNode }) => {
  const { close } = useModal();

  return (
    <button
      onClick={close}
      className="px-4 py-2 bg-gray-300 text-gray-700 rounded hover:bg-gray-400"
    >
      {children}
    </button>
  );
};

// Usage
const ModalExample = () => {
  return (
    <div className="p-6">
      <Modal>
        <ModalTrigger>Open Modal</ModalTrigger>

        <ModalContent>
          <ModalHeader>
            <h2 className="text-xl font-bold">Modal Title</h2>
          </ModalHeader>

          <ModalBody>
            <p>This is the modal content. You can put any content here.</p>
          </ModalBody>

          <ModalFooter>
            <ModalClose>Cancel</ModalClose>
            <button className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700">
              Save
            </button>
          </ModalFooter>
        </ModalContent>
      </Modal>
    </div>
  );
};
```

---

## 🎯 Project: Building a Simple Dashboard

Let's build a dashboard step by step! We'll start simple and add complexity gradually.

### 📋 Project Overview

We're going to build a dashboard that shows:

- 📊 Statistics cards (users, revenue, etc.)
- 📈 A simple chart placeholder
- 📋 A table of recent orders

### 🏗️ Step 1: Create the Basic Card Component

```tsx
// 📋 Define what props our Card component needs
interface CardProps {
  children: React.ReactNode; // 👈 Content inside the card
  className?: string; // 👈 Optional extra CSS classes
  title?: string; // 👈 Optional card title
}

// 🏷️ Card component - our basic building block
const Card = ({ children, className = "", title }: CardProps) => (
  <div className={`bg-white rounded-lg shadow ${className}`}>
    {/* 👇 Show title if provided */}
    {title && (
      <div className="px-6 py-4 border-b border-gray-200">
        <h3 className="text-lg font-semibold text-gray-900">{title}</h3>
      </div>
    )}
    {/* 👇 Card content goes here */}
    <div className="p-6">{children}</div>
  </div>
);
```

### 🏗️ Step 2: Create the Stat Component

```tsx
// 📋 Define what a statistic needs
interface StatProps {
  label: string; // 👈 What this stat represents
  value: string | number; // 👈 The actual number/value
  change?: {
    // 👈 Optional change indicator
    value: number;
    type: "increase" | "decrease";
  };
  icon?: React.ReactNode; // 👈 Optional emoji or icon
}

// 📊 Stat component for displaying numbers
const Stat = ({ label, value, change, icon }: StatProps) => (
  <div className="flex items-center justify-between">
    <div>
      <p className="text-sm font-medium text-gray-600">{label}</p>
      <p className="text-2xl font-bold text-gray-900">{value}</p>
      {/* 👇 Show change indicator if provided */}
      {change && (
        <p
          className={`text-sm ${
            change.type === "increase" ? "text-green-600" : "text-red-600"
          }`}
        >
          {change.type === "increase" ? "↗" : "↘"} {Math.abs(change.value)}%
        </p>
      )}
    </div>
    {/* 👇 Show icon if provided */}
    {icon && <div className="text-gray-400 text-2xl">{icon}</div>}
  </div>
);
```

### 🏗️ Step 3: Create a Simple Chart Placeholder

```tsx
// 📈 Simple chart placeholder (we'll make it look like a real chart)
const Chart = ({ title, data }: { title: string; data: any[] }) => (
  <div className="h-64 bg-gray-100 rounded flex items-center justify-center">
    <div className="text-center">
      <p className="text-gray-600 font-medium">{title}</p>
      <p className="text-sm text-gray-500">
        Chart with {data.length} data points
      </p>
    </div>
  </div>
);
```

### 🏗️ Step 4: Create a Simple Table Component

```tsx
// 📋 Define what our table needs
interface TableProps {
  data: any[]; // 👈 The data to display
  columns: { key: string; label: string }[]; // 👈 Column definitions
  onRowClick?: (row: any) => void; // 👈 Optional click handler
}

// 📊 Table component for displaying data
const Table = ({ data, columns, onRowClick }: TableProps) => (
  <div className="overflow-x-auto">
    <table className="min-w-full divide-y divide-gray-200">
      {/* 👇 Table header */}
      <thead className="bg-gray-50">
        <tr>
          {columns.map((column) => (
            <th
              key={column.key}
              className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider"
            >
              {column.label}
            </th>
          ))}
        </tr>
      </thead>
      {/* 👇 Table body */}
      <tbody className="bg-white divide-y divide-gray-200">
        {data.map((row, index) => (
          <tr
            key={index}
            onClick={() => onRowClick?.(row)}
            className={onRowClick ? "hover:bg-gray-50 cursor-pointer" : ""}
          >
            {columns.map((column) => (
              <td
                key={column.key}
                className="px-6 py-4 whitespace-nowrap text-sm text-gray-900"
              >
                {row[column.key]}
              </td>
            ))}
          </tr>
        ))}
      </tbody>
    </table>
  </div>
);
```

### 🏗️ Step 5: Put It All Together - The Dashboard

```tsx
// 🏠 Main Dashboard component
const Dashboard = () => {
  // 📊 Our dashboard data
  const stats = [
    {
      label: "Total Users",
      value: "12,345",
      change: { value: 12, type: "increase" as const },
      icon: "👥",
    },
    {
      label: "Revenue",
      value: "$45,678",
      change: { value: 8, type: "increase" as const },
      icon: "💰",
    },
    {
      label: "Orders",
      value: "1,234",
      change: { value: 3, type: "decrease" as const },
      icon: "📦",
    },
    {
      label: "Conversion Rate",
      value: "3.2%",
      change: { value: 5, type: "increase" as const },
      icon: "📈",
    },
  ];

  const recentOrders = [
    {
      id: 1,
      customer: "Alice Johnson",
      product: "Laptop",
      amount: "$1,299",
      status: "Completed",
    },
    {
      id: 2,
      customer: "Bob Smith",
      product: "Phone",
      amount: "$699",
      status: "Pending",
    },
    {
      id: 3,
      customer: "Charlie Brown",
      product: "Tablet",
      amount: "$499",
      status: "Shipped",
    },
  ];

  return (
    <div className="min-h-screen bg-gray-50">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
        {/* 👇 Dashboard header */}
        <div className="mb-8">
          <h1 className="text-3xl font-bold text-gray-900">Dashboard</h1>
          <p className="text-gray-600">
            Welcome back! Here's what's happening.
          </p>
        </div>

        {/* 👇 Statistics cards grid */}
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
          {stats.map((stat, index) => (
            <Card key={index}>
              <Stat {...stat} />
            </Card>
          ))}
        </div>

        {/* 👇 Charts and tables section */}
        <div className="grid grid-cols-1 lg:grid-cols-2 gap-6 mb-8">
          <Card title="Sales Overview">
            <Chart title="Sales Chart" data={[1, 2, 3, 4, 5]} />
          </Card>

          <Card title="Recent Orders">
            <Table
              data={recentOrders}
              columns={[
                { key: "customer", label: "Customer" },
                { key: "product", label: "Product" },
                { key: "amount", label: "Amount" },
                { key: "status", label: "Status" },
              ]}
              onRowClick={(row) => {
                console.log("Selected order:", row);
              }}
            />
          </Card>
        </div>
      </div>
    </div>
  );
};

export default Dashboard;
```

### 🎯 What We Built

1. **Card Component**: A reusable container for any content
2. **Stat Component**: Displays numbers with optional change indicators
3. **Chart Component**: A placeholder for charts (you can replace with real charts later)
4. **Table Component**: Displays data in rows and columns
5. **Dashboard**: Combines all components into a complete dashboard

### 🚀 Next Steps

Try these improvements:

- Add more statistics
- Replace the chart placeholder with a real chart library
- Add filtering to the table
- Make the dashboard responsive
- Add loading states

---

## 🎯 Best Practices for Props

Here are the most important rules to follow when working with props:

### ✅ Rule 1: Keep Props Simple

**Good:**

```tsx
// ✅ Simple and focused
interface ButtonProps {
  children: React.ReactNode;
  onClick: () => void;
  variant?: "primary" | "secondary";
  disabled?: boolean;
}
```

**Bad:**

```tsx
// ❌ Too many options - hard to use and maintain
interface BadButtonProps {
  children: React.ReactNode;
  onClick: () => void;
  variant?: "primary" | "secondary" | "danger" | "warning" | "info" | "success";
  size?: "xs" | "sm" | "md" | "lg" | "xl" | "2xl";
  disabled?: boolean;
  loading?: boolean;
  icon?: React.ReactNode;
  iconPosition?: "left" | "right" | "top" | "bottom";
  fullWidth?: boolean;
  rounded?: boolean;
  shadow?: boolean;
  // ... and many more!
}
```

### ✅ Rule 2: Use Composition (Building Blocks)

**Good:**

```tsx
// ✅ Build with simple components
const Card = ({ children }: { children: React.ReactNode }) => (
  <div className="bg-white rounded-lg shadow p-6">{children}</div>
);

const CardHeader = ({ children }: { children: React.ReactNode }) => (
  <div className="mb-4 border-b pb-4">{children}</div>
);

// Usage - easy to understand
<Card>
  <CardHeader>
    <h2>Title</h2>
  </CardHeader>
  <p>Content goes here</p>
</Card>;
```

**Bad:**

```tsx
// ❌ One component trying to do everything
const BadCard = ({
  title,
  content,
  showHeader,
  headerStyle,
  contentStyle,
}: {
  title?: string;
  content?: string;
  showHeader?: boolean;
  headerStyle?: string;
  contentStyle?: string;
}) => (
  <div className="bg-white rounded-lg shadow p-6">
    {showHeader && title && (
      <div className={`mb-4 border-b pb-4 ${headerStyle}`}>
        <h2>{title}</h2>
      </div>
    )}
    <div className={contentStyle}>{content}</div>
  </div>
);
```

### ✅ Rule 3: Always Use TypeScript

**Good:**

```tsx
// ✅ TypeScript catches errors before they happen
interface ProductCardProps {
  product: {
    id: string;
    name: string;
    price: number;
    inStock: boolean;
  };
  onAddToCart: (productId: string) => void;
  showActions?: boolean;
}
```

**Bad:**

```tsx
// ❌ No type safety - errors happen at runtime
interface BadProductCardProps {
  product: any; // Could be anything!
  onAddToCart: any; // Could be anything!
  showActions?: any; // Could be anything!
}
```

### ✅ Rule 4: Make Props Explicit

**Good:**

```tsx
// ✅ Clear what the component needs
const UserProfile = ({
  user,
  onEdit,
}: {
  user: User;
  onEdit: (user: User) => void;
}) => (
  <div>
    <h3>{user.name}</h3>
    <button onClick={() => onEdit(user)}>Edit</button>
  </div>
);
```

**Bad:**

```tsx
// ❌ Hidden dependencies - hard to know what the component needs
const UserProfile = () => {
  const { user, editUser } = useContext(UserContext);
  return (
    <div>
      <h3>{user.name}</h3>
      <button onClick={() => editUser(user)}>Edit</button>
    </div>
  );
};
```

### 🎯 Quick Checklist

Before creating a component, ask:

- [ ] Do I have too many props? (More than 5-6 is usually too many)
- [ ] Are my prop types specific? (Avoid `any`)
- [ ] Is it clear what each prop does?
- [ ] Can I break this into smaller components?
- [ ] Are my props required or optional?

---

## 🎯 Practice Exercises

Try these exercises to practice what you've learned! Start with the easy ones and work your way up.

### 🟢 Exercise 1: Simple Greeting Component (Easy)

Create a `Greeting` component that accepts a name and age.

**Requirements:**

- Accept `name` (required) and `age` (optional) props
- Display "Hello, [name]!"
- If age is provided, also show "You are [age] years old"
- Use TypeScript interfaces

**Example usage:**

```tsx
<Greeting name="Alice" age={25} />
<Greeting name="Bob" />
```

### 🟡 Exercise 2: Product Card Component (Medium)

Create a `ProductCard` component for an online store.

**Requirements:**

- Accept `product` object with: name, price, inStock, image
- Accept `onAddToCart` function prop
- Show product image, name, and price
- Show "Add to Cart" button (disabled if out of stock)
- Use TypeScript interfaces

**Example usage:**

```tsx
<ProductCard
  product={{
    name: "Laptop",
    price: 999,
    inStock: true,
    image: "/laptop.jpg",
  }}
  onAddToCart={() => console.log("Added to cart!")}
/>
```

### 🟡 Exercise 3: Layout Components (Medium)

Create a simple layout system with Header, Main, and Footer components.

**Requirements:**

- `Header` component with title and navigation
- `Main` component for page content
- `Footer` component with copyright
- `Layout` component that combines them all
- Use children props

**Example usage:**

```tsx
<Layout>
  <h1>Welcome to my app!</h1>
  <p>This is the main content.</p>
</Layout>
```

### 🔴 Exercise 4: User List Component (Hard)

Create a `UserList` component that displays a list of users.

**Requirements:**

- Accept `users` array prop
- Accept `onUserClick` function prop
- Display each user in a card with name, email, and avatar
- Make cards clickable
- Use TypeScript interfaces
- Handle empty state (no users)

**Example usage:**

```tsx
<UserList
  users={[
    { id: 1, name: "Alice", email: "alice@example.com", avatar: "/alice.jpg" },
    { id: 2, name: "Bob", email: "bob@example.com", avatar: "/bob.jpg" },
  ]}
  onUserClick={(user) => console.log("Clicked user:", user)}
/>
```

### 🔴 Exercise 5: Dashboard Stats (Hard)

Create a `StatsGrid` component that displays statistics in a grid.

**Requirements:**

- Accept `stats` array prop
- Each stat has: label, value, change (optional), icon (optional)
- Display stats in a responsive grid
- Show change indicators (up/down arrows)
- Use TypeScript interfaces

**Example usage:**

```tsx
<StatsGrid
  stats={[
    {
      label: "Users",
      value: "1,234",
      change: { value: 12, type: "increase" },
      icon: "👥",
    },
    {
      label: "Revenue",
      value: "$45,678",
      change: { value: 5, type: "decrease" },
      icon: "💰",
    },
  ]}
/>
```

### 🎯 Bonus Challenge: Complete Dashboard

Combine all the components above to create a complete dashboard page!

**Requirements:**

- Use your Layout component
- Add a StatsGrid with 4 statistics
- Add a UserList with sample users
- Make it look good with CSS classes
- Add some sample data

### 💡 Tips for Success

1. **Start small**: Build one component at a time
2. **Test as you go**: Use console.log to see if your functions work
3. **Use TypeScript**: It will help catch errors early
4. **Follow the patterns**: Use the examples from this lesson as templates
5. **Don't worry about styling**: Focus on the props and functionality first

### 🆘 Need Help?

If you get stuck:

1. Look at the examples in this lesson
2. Check the troubleshooting section
3. Start with the simplest version and add features gradually
4. Use TypeScript - it will tell you what's wrong!

---

## 🎯 Key Takeaways

Here's what you've learned about props and composition:

### 🎁 Props (Properties)

- **What they are**: Data passed from parent to child components
- **Why they matter**: Make components reusable and configurable
- **Key rule**: Props are read-only - children can't change them
- **Data flow**: Always flows down (parent → child)

### 🧱 Component Composition

- **What it is**: Building complex UIs by combining simple components
- **Why it's better**: More flexible than one big component
- **How to do it**: Use `children` props and build with small pieces

### 🛡️ TypeScript for Props

- **Why use it**: Catches errors before you run the code
- **How to use it**: Define interfaces for your props
- **Best practice**: Always specify prop types, avoid `any`

### 🎯 Best Practices

1. **Keep props simple** - Don't have too many options
2. **Use composition** - Build with small, reusable pieces
3. **Always use TypeScript** - It prevents bugs
4. **Make props explicit** - Clear what each component needs
5. **Use default props** - Make components easier to use

### 🚀 What You Can Build Now

- ✅ Reusable components that accept different data
- ✅ Layout systems with Header, Main, Footer
- ✅ Data display components (cards, tables, lists)
- ✅ Interactive components with click handlers
- ✅ Type-safe components that catch errors early

### 🎓 Remember These Rules

- **Props flow down** (parent → child)
- **Props are read-only** (can't be changed by child)
- **Use TypeScript** (prevents runtime errors)
- **Keep it simple** (fewer props = easier to use)
- **Compose, don't configure** (build with small pieces)

Props and composition are the foundation of React development. Master these concepts, and you'll be able to build any UI component you can imagine!

---

**🎉 Congratulations!** You've learned the fundamentals of props and composition.

**Next Steps:** In the next chapter, we'll explore forms and event handling in React.
