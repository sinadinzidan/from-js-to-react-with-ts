# Day 29 — Component Optimization

**Focus:** Making your React apps faster and more efficient

**Concept:** Prevent unnecessary re-renders and expensive calculations to improve performance.

**Task:** Optimize a slow component using memoization techniques.

**Reflection:** When should you optimize components and when should you not?

---

## Prerequisites

Before starting this lesson, you should be familiar with:

- React components and JSX
- useState and useEffect hooks
- Props and state management
- Basic JavaScript functions and arrays
- How React renders components

If you need to review these concepts, check out the previous lessons in this series.

---

## Table of Contents

1. [What is Component Optimization?](#what-is-component-optimization)
2. [When to Optimize](#when-to-optimize)
3. [React.memo - Prevent Unnecessary Re-renders](#reactmemo---prevent-unnecessary-re-renders)
4. [useMemo - Memoize Expensive Calculations](#usememo---memoize-expensive-calculations)
5. [useCallback - Memoize Functions](#usecallback---memoize-functions)
6. [useMemo vs useCallback](#usememo-vs-usecallback)
7. [Common Optimization Patterns](#common-optimization-patterns)
8. [Performance Monitoring](#performance-monitoring)
9. [Project: Optimized Todo App](#project-optimized-todo-app)
10. [Best Practices](#best-practices)
11. [Exercises](#exercises)

---

## What is Component Optimization?

Think of component optimization like organizing your room. When everything is in its place, you can find things quickly and work more efficiently. Similarly, when React components are optimized, they run faster and use less computer resources.

### What Does "Optimization" Mean?

**Optimization** means making something work better. In React, this means:

- Making components render faster
- Using less memory (RAM)
- Reducing unnecessary work
- Making your app feel more responsive

### Why Should You Care About Optimization?

Imagine you're watching a video that keeps pausing to load. That's frustrating, right? The same thing happens with slow React apps:

- **Users get frustrated** - Slow apps feel broken
- **Battery drains faster** - Especially on phones and tablets
- **Animations stutter** - Like a choppy video
- **App crashes** - When it uses too much memory

### Understanding React Re-renders

Every time React updates your screen, it's called a "re-render." Think of it like repainting a picture - sometimes you need to repaint the whole thing, sometimes just a small part.

React re-renders a component when:

1. **State changes** - When you update data with `useState`

   ```tsx
   const [count, setCount] = useState(0);
   // When setCount runs, the component re-renders
   ```

2. **Props change** - When a parent component passes new data

   ```tsx
   <MyComponent name="John" age={25} />
   // If name or age changes, MyComponent re-renders
   ```

3. **Parent re-renders** - When the parent component updates

   ```tsx
   // If ParentComponent re-renders, ChildComponent re-renders too
   <ParentComponent>
     <ChildComponent />
   </ParentComponent>
   ```

4. **Context changes** - When shared data updates
   ```tsx
   // If the theme context changes, all components using it re-render
   const theme = useContext(ThemeContext);
   ```

### The Problem: Unnecessary Re-renders

Sometimes React re-renders components even when nothing important has changed. This is like repainting your entire house when you only wanted to change one light bulb - it's wasteful!

**Visual Example:**

```
❌ WITHOUT Optimization:
Parent Component Updates
    ↓
All Child Components Re-render (even if they don't need to)
    ↓
Wasted Time and Resources

✅ WITH Optimization:
Parent Component Updates
    ↓
Only Child Components That Actually Changed Re-render
    ↓
Efficient and Fast
```

**Real-world analogy:**

- **Without optimization:** Like updating your entire contact list when you only changed one phone number
- **With optimization:** Like only updating the specific contact that changed

---

## When to Optimize

**Important Rule:** Don't optimize everything! Only optimize when you have a real performance problem.

Think of optimization like medicine - you only take it when you're sick. Taking medicine when you're healthy can actually make you feel worse.

### ✅ Good Times to Optimize

You should consider optimizing when you notice:

1. **Large lists** (100+ items)

   - Like a phone contact list with thousands of names
   - Scrolling becomes slow or choppy

2. **Expensive calculations** (sorting, filtering, math)

   - Like calculating the total of 10,000 numbers
   - The app freezes for a moment

3. **Frequent re-renders** (animations, real-time data)

   - Like a live sports score that updates every second
   - The screen flickers or stutters

4. **Slow user interactions** (typing, scrolling)
   - Like typing in a search box that takes time to respond
   - Users complain the app feels "laggy"

### ❌ Don't Optimize These

You DON'T need to optimize:

1. **Small components** (simple buttons, text)

   - A button that just says "Click me" doesn't need optimization
   - The optimization would be more complex than the component itself

2. **Rarely changing data** (user profile, settings)

   - A user's name that only changes once doesn't need optimization
   - The data is already "stable"

3. **Early development** (focus on features first)

   - When you're still building your app, focus on making it work
   - Optimization comes later when you know what's slow

4. **Premature optimization** (optimize when needed)
   - Don't guess what might be slow
   - Wait until you have real problems

### How to Find Performance Issues

Before you optimize, you need to find what's actually slow. Here's how:

**Step 1: Add Console Logs**

```tsx
// Add this to see when components re-render
const MyComponent = () => {
  console.log("MyComponent rendered!"); // This will show in browser console

  return <div>Hello World</div>;
};
```

**Step 2: Check Browser Performance**

1. Open your browser's Developer Tools (F12)
2. Go to the "Performance" tab
3. Click "Record" and interact with your app
4. Stop recording to see what's slow

**Step 3: Use React DevTools**

1. Install the React DevTools browser extension
2. Go to the "Profiler" tab
3. Record your app's performance
4. See which components render most often

---

## React.memo - Prevent Unnecessary Re-renders

`React.memo` is like putting a "Do Not Disturb" sign on your component. It tells React: "Don't re-render this component unless the props actually change."

### What is React.memo?

Think of `React.memo` like a smart assistant that remembers what your component looked like last time. If the props (the data passed to the component) are the same, it says "No need to re-render, nothing changed!"

**Visual Example:**

```
❌ WITHOUT React.memo:
Component receives props: {name: "John", age: 25}
    ↓
Component re-renders
    ↓
Component receives same props: {name: "John", age: 25}
    ↓
Component re-renders again (unnecessary!)

✅ WITH React.memo:
Component receives props: {name: "John", age: 25}
    ↓
Component re-renders
    ↓
Component receives same props: {name: "John", age: 25}
    ↓
React.memo says: "Props are the same, skip re-render!"
```

### Step-by-Step: How to Use React.memo

**Step 1: Import memo**

```tsx
import { memo } from "react";
```

**Step 2: Wrap your component with memo**

```tsx
// Before: Component re-renders every time
const MyComponent = ({ name, age }) => {
  console.log("MyComponent rendered"); // This runs every time
  return (
    <div>
      Hello {name}, you are {age} years old
    </div>
  );
};

// After: Component only re-renders when props change
const MyComponent = memo(({ name, age }) => {
  console.log("MyComponent rendered"); // This only runs when name or age changes
  return (
    <div>
      Hello {name}, you are {age} years old
    </div>
  );
});
```

### Complete Example: Before and After

Let's see the difference with a real example:

```tsx
import { memo, useState } from "react";

// ❌ WITHOUT memo - re-renders every time parent renders
const ExpensiveComponent = ({ name, age }) => {
  console.log("ExpensiveComponent rendered"); // This runs every time!

  return (
    <div className="p-4 bg-white rounded-lg shadow">
      <h3 className="font-bold">{name}</h3>
      <p>Age: {age}</p>
    </div>
  );
};

// ✅ WITH memo - only re-renders when props change
const OptimizedComponent = memo(({ name, age }) => {
  console.log("OptimizedComponent rendered"); // This only runs when name or age changes!

  return (
    <div className="p-4 bg-white rounded-lg shadow">
      <h3 className="font-bold">{name}</h3>
      <p>Age: {age}</p>
    </div>
  );
});

// The parent component that uses both
const App = () => {
  const [count, setCount] = useState(0); // This changes frequently
  const [user, setUser] = useState({ name: "John", age: 25 }); // This rarely changes

  return (
    <div className="p-6">
      {/* This button changes count, which causes re-renders */}
      <button
        onClick={() => setCount(count + 1)}
        className="px-4 py-2 bg-blue-600 text-white rounded mb-4"
      >
        Count: {count}
      </button>

      {/* ❌ This re-renders every time count changes (unnecessary!) */}
      <ExpensiveComponent name={user.name} age={user.age} />

      {/* ✅ This only re-renders when user.name or user.age changes */}
      <OptimizedComponent name={user.name} age={user.age} />
    </div>
  );
};
```

### What Happens in This Example?

1. **When you click the count button:**

   - `ExpensiveComponent` re-renders (even though name and age didn't change!)
   - `OptimizedComponent` does NOT re-render (because name and age are the same)

2. **When you change the user's name or age:**
   - Both components re-render (because the props actually changed)

### When to Use React.memo

Use `React.memo` when:

- ✅ Your component receives props that don't change often
- ✅ Your component is expensive to render (lots of calculations or DOM elements)
- ✅ The parent component re-renders frequently

Don't use `React.memo` when:

- ❌ Your component's props change on every render
- ❌ Your component is very simple (just a button or text)
- ❌ You're not sure if you need it (measure first!)

### React.memo with Custom Comparison

```tsx
import { memo } from "react";

const UserCard = memo(
  ({ user, onEdit }) => {
    console.log("UserCard rendered");

    return (
      <div className="p-4 bg-white rounded-lg shadow">
        <h3 className="font-bold">{user.name}</h3>
        <p>{user.email}</p>
        <button
          onClick={() => onEdit(user.id)}
          className="mt-2 px-3 py-1 bg-blue-600 text-white rounded text-sm"
        >
          Edit
        </button>
      </div>
    );
  },
  (prevProps, nextProps) => {
    // Custom comparison function
    // Return true if props are equal (don't re-render)
    // Return false if props are different (re-render)

    return (
      prevProps.user.id === nextProps.user.id &&
      prevProps.user.name === nextProps.user.name &&
      prevProps.user.email === nextProps.user.email
    );
  }
);
```

---

## useMemo - Memoize Expensive Calculations

`useMemo` is like having a calculator that remembers the last answer. If you give it the same numbers, it doesn't recalculate - it just gives you the answer it already knows!

### What is useMemo?

Think of `useMemo` like this:

- You ask: "What's 2 + 2?"
- Calculator: "4" (calculates it)
- You ask again: "What's 2 + 2?"
- Calculator: "4" (remembers the answer, doesn't calculate again)

**Visual Example:**

```
❌ WITHOUT useMemo:
Component renders with data: [1, 2, 3, 4, 5]
    ↓
Expensive calculation runs: sum = 15
    ↓
Component re-renders with same data: [1, 2, 3, 4, 5]
    ↓
Expensive calculation runs again: sum = 15 (wasteful!)

✅ WITH useMemo:
Component renders with data: [1, 2, 3, 4, 5]
    ↓
Expensive calculation runs: sum = 15
    ↓
Component re-renders with same data: [1, 2, 3, 4, 5]
    ↓
useMemo says: "Data is the same, use cached result: 15"
```

### When to Use useMemo

Use `useMemo` when you have:

- **Expensive calculations** (sorting large arrays, complex math)
- **Filtering or searching** through lots of data
- **Creating objects or arrays** that are used as dependencies

### Step-by-Step: How to Use useMemo

**Step 1: Import useMemo**

```tsx
import { useMemo } from "react";
```

**Step 2: Wrap your expensive calculation**

```tsx
// Before: Calculation runs every time
const MyComponent = ({ numbers }) => {
  const result = numbers.reduce((sum, num) => sum + num * num, 0); // Runs every render!
  return <div>Result: {result}</div>;
};

// After: Calculation only runs when numbers change
const MyComponent = ({ numbers }) => {
  const result = useMemo(() => {
    return numbers.reduce((sum, num) => sum + num * num, 0); // Only runs when numbers change!
  }, [numbers]); // Dependencies: when these change, recalculate

  return <div>Result: {result}</div>;
};
```

### Complete Example: Before and After

```tsx
import { useState, useMemo } from "react";

// ❌ WITHOUT useMemo - calculation runs every time
const ExpensiveCalculation = ({ numbers }) => {
  // This runs on every render - even when numbers haven't changed!
  const expensiveValue = numbers.reduce((sum, num) => {
    console.log("Calculating..."); // This runs every time!
    return sum + num * num;
  }, 0);

  return (
    <div className="p-4 bg-white rounded-lg shadow">
      <h3 className="font-bold">Expensive Calculation</h3>
      <p>Result: {expensiveValue}</p>
    </div>
  );
};

// ✅ WITH useMemo - calculation only runs when numbers change
const OptimizedCalculation = ({ numbers }) => {
  // This only runs when the numbers array changes
  const expensiveValue = useMemo(() => {
    console.log("Calculating with useMemo..."); // This only runs when numbers change!
    return numbers.reduce((sum, num) => sum + num * num, 0);
  }, [numbers]); // Dependencies: recalculate when numbers changes

  return (
    <div className="p-4 bg-white rounded-lg shadow">
      <h3 className="font-bold">Optimized Calculation</h3>
      <p>Result: {expensiveValue}</p>
    </div>
  );
};

// The parent component
const App = () => {
  const [count, setCount] = useState(0); // This changes frequently
  const [numbers] = useState([1, 2, 3, 4, 5]); // This rarely changes

  return (
    <div className="p-6">
      {/* This button changes count, which causes re-renders */}
      <button
        onClick={() => setCount(count + 1)}
        className="px-4 py-2 bg-blue-600 text-white rounded mb-4"
      >
        Count: {count}
      </button>

      {/* ❌ This recalculates every time count changes (unnecessary!) */}
      <ExpensiveCalculation numbers={numbers} />

      {/* ✅ This only recalculates when numbers change */}
      <OptimizedCalculation numbers={numbers} />
    </div>
  );
};
```

### What Happens in This Example?

1. **When you click the count button:**

   - `ExpensiveCalculation` recalculates the sum (even though numbers didn't change!)
   - `OptimizedCalculation` does NOT recalculate (because numbers are the same)

2. **When you change the numbers array:**
   - Both components recalculate (because the numbers actually changed)

### Understanding Dependencies

The second parameter `[numbers]` is called the "dependency array." It tells React when to recalculate:

```tsx
const result = useMemo(() => {
  // Your expensive calculation here
  return expensiveCalculation(data);
}, [data]); // ← This is the dependency array
```

- **Empty array `[]`**: Only calculate once, never recalculate
- **`[data]`**: Recalculate when `data` changes
- **`[data, filter]`**: Recalculate when `data` OR `filter` changes

### useMemo for Filtering and Sorting

```tsx
import { useState, useMemo } from "react";

const UserList = ({ users, searchTerm, sortBy }) => {
  // Expensive operations - filtering and sorting
  const filteredAndSortedUsers = useMemo(() => {
    console.log("Filtering and sorting users...");

    let filtered = users.filter((user) =>
      user.name.toLowerCase().includes(searchTerm.toLowerCase())
    );

    return filtered.sort((a, b) => {
      if (sortBy === "name") return a.name.localeCompare(b.name);
      if (sortBy === "age") return a.age - b.age;
      return 0;
    });
  }, [users, searchTerm, sortBy]);

  return (
    <div className="p-4 bg-white rounded-lg shadow">
      <h3 className="font-bold mb-4">
        Users ({filteredAndSortedUsers.length})
      </h3>
      <div className="space-y-2">
        {filteredAndSortedUsers.map((user) => (
          <div key={user.id} className="p-2 bg-gray-100 rounded">
            <p className="font-medium">{user.name}</p>
            <p className="text-sm text-gray-600">Age: {user.age}</p>
          </div>
        ))}
      </div>
    </div>
  );
};

const App = () => {
  const [searchTerm, setSearchTerm] = useState("");
  const [sortBy, setSortBy] = useState("name");
  const [users] = useState([
    { id: 1, name: "Alice", age: 25 },
    { id: 2, name: "Bob", age: 30 },
    { id: 3, name: "Charlie", age: 22 },
    { id: 4, name: "Diana", age: 28 },
  ]);

  return (
    <div className="p-6">
      <div className="mb-4 space-y-2">
        <input
          type="text"
          value={searchTerm}
          onChange={(e) => setSearchTerm(e.target.value)}
          placeholder="Search users..."
          className="w-full px-3 py-2 border border-gray-300 rounded"
        />
        <select
          value={sortBy}
          onChange={(e) => setSortBy(e.target.value)}
          className="px-3 py-2 border border-gray-300 rounded"
        >
          <option value="name">Sort by Name</option>
          <option value="age">Sort by Age</option>
        </select>
      </div>

      <UserList users={users} searchTerm={searchTerm} sortBy={sortBy} />
    </div>
  );
};
```

---

## useCallback - Memoize Functions

`useCallback` is like having a recipe that you only rewrite when the ingredients change. If the ingredients are the same, you just use the same recipe!

### What is useCallback?

Think of `useCallback` like this:

- You have a recipe for making cookies
- If the ingredients don't change, you use the same recipe
- If you change the ingredients, you need a new recipe

In React, functions are like recipes, and the data they use are like ingredients.

**Visual Example:**

```
❌ WITHOUT useCallback:
Component renders
    ↓
New function created: handleClick()
    ↓
Component re-renders
    ↓
New function created: handleClick() (different function!)
    ↓
Child component re-renders because function changed

✅ WITH useCallback:
Component renders
    ↓
Function created: handleClick()
    ↓
Component re-renders
    ↓
useCallback says: "Dependencies haven't changed, reuse same function"
    ↓
Child component doesn't re-render
```

### When to Use useCallback

Use `useCallback` when:

- **Passing functions as props** to memoized components
- **Functions are dependencies** of other hooks (useEffect, useMemo)
- **Functions are expensive to create**

### Step-by-Step: How to Use useCallback

**Step 1: Import useCallback**

```tsx
import { useCallback } from "react";
```

**Step 2: Wrap your function with useCallback**

```tsx
// Before: New function created every time
const MyComponent = ({ data }) => {
  const handleClick = () => {
    console.log("Clicked!", data); // New function every render!
  };

  return <button onClick={handleClick}>Click me</button>;
};

// After: Function only recreated when data changes
const MyComponent = ({ data }) => {
  const handleClick = useCallback(() => {
    console.log("Clicked!", data); // Only recreated when data changes!
  }, [data]); // Dependencies: when these change, create new function

  return <button onClick={handleClick}>Click me</button>;
};
```

### Complete Example: Before and After

```tsx
import { useState, useCallback, memo } from "react";

// ❌ WITHOUT useCallback - new function on every render
const ExpensiveChild = ({ onClick, label }) => {
  console.log(`${label} rendered`); // This runs every time!

  return (
    <button
      onClick={onClick}
      className="px-4 py-2 bg-blue-600 text-white rounded"
    >
      {label}
    </button>
  );
};

// ✅ WITH useCallback - function only changes when dependencies change
const OptimizedChild = memo(({ onClick, label }) => {
  console.log(`${label} rendered`); // This only runs when onClick or label changes!

  return (
    <button
      onClick={onClick}
      className="px-4 py-2 bg-green-600 text-white rounded"
    >
      {label}
    </button>
  );
});

const App = () => {
  const [count, setCount] = useState(0);
  const [name, setName] = useState("");

  // ❌ This creates a new function on every render
  const handleClick1 = () => {
    console.log("Button 1 clicked");
  };

  // ✅ This only creates a new function when count changes
  const handleClick2 = useCallback(() => {
    console.log("Button 2 clicked");
  }, [count]); // Dependencies: only recreate when count changes

  return (
    <div className="p-6">
      <div className="mb-4">
        <button
          onClick={() => setCount(count + 1)}
          className="px-4 py-2 bg-gray-600 text-white rounded mr-2"
        >
          Count: {count}
        </button>
        <input
          type="text"
          value={name}
          onChange={(e) => setName(e.target.value)}
          placeholder="Type something..."
          className="px-3 py-2 border border-gray-300 rounded"
        />
      </div>

      <div className="space-x-2">
        {/* ❌ This re-renders every time because onClick is always new */}
        <ExpensiveChild onClick={handleClick1} label="Button 1" />

        {/* ✅ This only re-renders when count changes (because onClick is memoized) */}
        <OptimizedChild onClick={handleClick2} label="Button 2" />
      </div>
    </div>
  );
};
```

### What Happens in This Example?

1. **When you type in the input:**

   - `ExpensiveChild` re-renders (because `handleClick1` is always a new function)
   - `OptimizedChild` does NOT re-render (because `handleClick2` is the same function)

2. **When you click the count button:**
   - `ExpensiveChild` re-renders (because `handleClick1` is always a new function)
   - `OptimizedChild` re-renders (because `handleClick2` is recreated when count changes)

### Understanding Dependencies

The second parameter `[count]` tells React when to create a new function:

```tsx
const handleClick = useCallback(() => {
  // Your function here
  doSomething(count);
}, [count]); // ← This is the dependency array
```

- **Empty array `[]`**: Function never changes
- **`[count]`**: Create new function when `count` changes
- **`[count, name]`**: Create new function when `count` OR `name` changes

### useCallback with Dependencies

```tsx
import { useState, useCallback, memo } from "react";

const TodoItem = memo(({ todo, onToggle, onDelete }) => {
  console.log(`TodoItem ${todo.id} rendered`);

  return (
    <div className="flex items-center justify-between p-3 bg-white rounded-lg shadow">
      <div className="flex items-center">
        <input
          type="checkbox"
          checked={todo.completed}
          onChange={() => onToggle(todo.id)}
          className="mr-3"
        />
        <span className={todo.completed ? "line-through text-gray-500" : ""}>
          {todo.text}
        </span>
      </div>
      <button
        onClick={() => onDelete(todo.id)}
        className="px-2 py-1 bg-red-600 text-white rounded text-sm"
      >
        Delete
      </button>
    </div>
  );
});

const TodoList = () => {
  const [todos, setTodos] = useState([
    { id: 1, text: "Learn React", completed: false },
    { id: 2, text: "Build an app", completed: false },
    { id: 3, text: "Deploy to production", completed: false },
  ]);
  const [newTodo, setNewTodo] = useState("");

  // These functions are memoized and only change when todos change
  const handleToggle = useCallback((id) => {
    setTodos((prev) =>
      prev.map((todo) =>
        todo.id === id ? { ...todo, completed: !todo.completed } : todo
      )
    );
  }, []);

  const handleDelete = useCallback((id) => {
    setTodos((prev) => prev.filter((todo) => todo.id !== id));
  }, []);

  const handleAdd = useCallback(() => {
    if (newTodo.trim()) {
      setTodos((prev) => [
        ...prev,
        {
          id: Date.now(),
          text: newTodo,
          completed: false,
        },
      ]);
      setNewTodo("");
    }
  }, [newTodo]);

  return (
    <div className="max-w-md mx-auto p-6">
      <h2 className="text-2xl font-bold mb-4">Todo List</h2>

      <div className="mb-4 flex">
        <input
          type="text"
          value={newTodo}
          onChange={(e) => setNewTodo(e.target.value)}
          placeholder="Add new todo..."
          className="flex-1 px-3 py-2 border border-gray-300 rounded-l"
        />
        <button
          onClick={handleAdd}
          className="px-4 py-2 bg-blue-600 text-white rounded-r"
        >
          Add
        </button>
      </div>

      <div className="space-y-2">
        {todos.map((todo) => (
          <TodoItem
            key={todo.id}
            todo={todo}
            onToggle={handleToggle}
            onDelete={handleDelete}
          />
        ))}
      </div>
    </div>
  );
};

export default TodoList;
```

---

## useMemo vs useCallback

Understanding the difference is important:

### useMemo - For Values

```tsx
// useMemo stores the RESULT of a function
const expensiveValue = useMemo(() => {
  return heavyCalculation(data);
}, [data]);
```

### useCallback - For Functions

```tsx
// useCallback stores the FUNCTION itself
const expensiveFunction = useCallback(() => {
  doSomething();
}, [dependency]);
```

### When to Use Each

```tsx
const MyComponent = ({ items, onItemClick }) => {
  // Use useMemo for expensive calculations
  const sortedItems = useMemo(() => {
    return items.sort((a, b) => a.name.localeCompare(b.name));
  }, [items]);

  // Use useCallback for functions passed as props
  const handleClick = useCallback(
    (id) => {
      onItemClick(id);
    },
    [onItemClick]
  );

  return (
    <div>
      {sortedItems.map((item) => (
        <Item key={item.id} item={item} onClick={handleClick} />
      ))}
    </div>
  );
};
```

---

## Common Optimization Patterns

### 1. List Optimization

```tsx
import { memo, useMemo, useCallback } from "react";

const ListItem = memo(({ item, onSelect }) => {
  return (
    <div
      onClick={() => onSelect(item.id)}
      className="p-3 bg-white rounded-lg shadow cursor-pointer hover:bg-gray-50"
    >
      <h3 className="font-bold">{item.title}</h3>
      <p className="text-gray-600">{item.description}</p>
    </div>
  );
});

const OptimizedList = ({ items, searchTerm, onItemSelect }) => {
  // Memoize filtered items
  const filteredItems = useMemo(() => {
    return items.filter((item) =>
      item.title.toLowerCase().includes(searchTerm.toLowerCase())
    );
  }, [items, searchTerm]);

  // Memoize click handler
  const handleSelect = useCallback(
    (id) => {
      onItemSelect(id);
    },
    [onItemSelect]
  );

  return (
    <div className="space-y-2">
      {filteredItems.map((item) => (
        <ListItem key={item.id} item={item} onSelect={handleSelect} />
      ))}
    </div>
  );
};
```

### 2. Form Optimization

```tsx
import { memo, useCallback, useState } from "react";

const FormField = memo(({ label, value, onChange, type = "text" }) => {
  return (
    <div className="mb-4">
      <label className="block text-sm font-medium text-gray-700 mb-1">
        {label}
      </label>
      <input
        type={type}
        value={value}
        onChange={onChange}
        className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
      />
    </div>
  );
});

const OptimizedForm = ({ onSubmit }) => {
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    age: "",
  });

  // Memoize change handlers
  const handleNameChange = useCallback((e) => {
    setFormData((prev) => ({ ...prev, name: e.target.value }));
  }, []);

  const handleEmailChange = useCallback((e) => {
    setFormData((prev) => ({ ...prev, email: e.target.value }));
  }, []);

  const handleAgeChange = useCallback((e) => {
    setFormData((prev) => ({ ...prev, age: e.target.value }));
  }, []);

  const handleSubmit = useCallback(
    (e) => {
      e.preventDefault();
      onSubmit(formData);
    },
    [formData, onSubmit]
  );

  return (
    <form
      onSubmit={handleSubmit}
      className="max-w-md mx-auto p-6 bg-white rounded-lg shadow"
    >
      <h2 className="text-2xl font-bold mb-6">User Form</h2>

      <FormField
        label="Name"
        value={formData.name}
        onChange={handleNameChange}
      />

      <FormField
        label="Email"
        type="email"
        value={formData.email}
        onChange={handleEmailChange}
      />

      <FormField
        label="Age"
        type="number"
        value={formData.age}
        onChange={handleAgeChange}
      />

      <button
        type="submit"
        className="w-full px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
      >
        Submit
      </button>
    </form>
  );
};
```

---

## Performance Monitoring

### React DevTools Profiler

1. Install React DevTools browser extension
2. Open DevTools → Profiler tab
3. Click record, interact with your app
4. Stop recording to see performance data

### Simple Performance Check

```tsx
import { useState, useEffect } from "react";

const PerformanceMonitor = () => {
  const [renderCount, setRenderCount] = useState(0);

  useEffect(() => {
    setRenderCount((prev) => prev + 1);
  });

  return (
    <div className="p-4 bg-yellow-100 rounded-lg">
      <p className="text-sm">This component has rendered {renderCount} times</p>
    </div>
  );
};

// Add this to components you want to monitor
const MyComponent = () => {
  return (
    <div>
      <PerformanceMonitor />
      {/* Your component content */}
    </div>
  );
};
```

---

## Project: Optimized Todo App

Let's build a complete optimized todo app step by step. We'll break it down into small, manageable parts so you can understand each piece.

### Project Overview

We'll build a todo app that demonstrates all the optimization techniques we've learned:

- React.memo for preventing unnecessary re-renders
- useMemo for expensive calculations
- useCallback for event handlers

### Step 1: Basic Todo App (No Optimization)

First, let's build the basic version without any optimization:

```tsx
import { useState } from "react";

// Basic TodoItem component (not optimized yet)
const TodoItem = ({ todo, onToggle, onDelete }) => {
  console.log(`TodoItem ${todo.id} rendered`); // This will help us see re-renders

  return (
    <div className="flex items-center justify-between p-3 bg-white rounded-lg shadow">
      <div className="flex items-center">
        <input
          type="checkbox"
          checked={todo.completed}
          onChange={() => onToggle(todo.id)}
          className="mr-3"
        />
        <span className={todo.completed ? "line-through text-gray-500" : ""}>
          {todo.text}
        </span>
      </div>
      <button
        onClick={() => onDelete(todo.id)}
        className="px-2 py-1 bg-red-600 text-white rounded text-sm"
      >
        Delete
      </button>
    </div>
  );
};

// Basic TodoApp (not optimized yet)
const TodoApp = () => {
  const [todos, setTodos] = useState([
    { id: 1, text: "Learn React optimization", completed: false },
    { id: 2, text: "Build a todo app", completed: false },
    { id: 3, text: "Deploy to production", completed: true },
  ]);
  const [newTodo, setNewTodo] = useState("");

  // Basic event handlers (not optimized yet)
  const handleToggle = (id) => {
    setTodos((prev) =>
      prev.map((todo) =>
        todo.id === id ? { ...todo, completed: !todo.completed } : todo
      )
    );
  };

  const handleDelete = (id) => {
    setTodos((prev) => prev.filter((todo) => todo.id !== id));
  };

  const handleAdd = () => {
    if (newTodo.trim()) {
      setTodos((prev) => [
        ...prev,
        {
          id: Date.now(),
          text: newTodo,
          completed: false,
        },
      ]);
      setNewTodo("");
    }
  };

  return (
    <div className="max-w-md mx-auto p-6">
      <h2 className="text-2xl font-bold mb-4">Todo List</h2>

      <div className="mb-4 flex">
        <input
          type="text"
          value={newTodo}
          onChange={(e) => setNewTodo(e.target.value)}
          placeholder="Add new todo..."
          className="flex-1 px-3 py-2 border border-gray-300 rounded-l"
        />
        <button
          onClick={handleAdd}
          className="px-4 py-2 bg-blue-600 text-white rounded-r"
        >
          Add
        </button>
      </div>

      <div className="space-y-2">
        {todos.map((todo) => (
          <TodoItem
            key={todo.id}
            todo={todo}
            onToggle={handleToggle}
            onDelete={handleDelete}
          />
        ))}
      </div>
    </div>
  );
};

export default TodoApp;
```

### Step 2: Add React.memo Optimization

Now let's add React.memo to prevent unnecessary re-renders:

```tsx
import { useState, memo } from "react";

// ✅ Optimized TodoItem with React.memo
const TodoItem = memo(({ todo, onToggle, onDelete }) => {
  console.log(`TodoItem ${todo.id} rendered`); // This will show when it actually re-renders

  return (
    <div className="flex items-center justify-between p-3 bg-white rounded-lg shadow">
      <div className="flex items-center">
        <input
          type="checkbox"
          checked={todo.completed}
          onChange={() => onToggle(todo.id)}
          className="mr-3"
        />
        <span className={todo.completed ? "line-through text-gray-500" : ""}>
          {todo.text}
        </span>
      </div>
      <button
        onClick={() => onDelete(todo.id)}
        className="px-2 py-1 bg-red-600 text-white rounded text-sm"
      >
        Delete
      </button>
    </div>
  );
});

// Rest of the component stays the same...
```

### Step 3: Add useCallback Optimization

Now let's add useCallback to prevent functions from being recreated:

```tsx
import { useState, memo, useCallback } from "react";

// TodoItem component (same as Step 2)
const TodoItem = memo(({ todo, onToggle, onDelete }) => {
  // ... same as before
});

// ✅ Optimized TodoApp with useCallback
const TodoApp = () => {
  const [todos, setTodos] = useState([
    { id: 1, text: "Learn React optimization", completed: false },
    { id: 2, text: "Build a todo app", completed: false },
    { id: 3, text: "Deploy to production", completed: true },
  ]);
  const [newTodo, setNewTodo] = useState("");

  // ✅ Optimized event handlers with useCallback
  const handleToggle = useCallback((id) => {
    setTodos((prev) =>
      prev.map((todo) =>
        todo.id === id ? { ...todo, completed: !todo.completed } : todo
      )
    );
  }, []); // No dependencies needed

  const handleDelete = useCallback((id) => {
    setTodos((prev) => prev.filter((todo) => todo.id !== id));
  }, []); // No dependencies needed

  const handleAdd = useCallback(() => {
    if (newTodo.trim()) {
      setTodos((prev) => [
        ...prev,
        {
          id: Date.now(),
          text: newTodo,
          completed: false,
        },
      ]);
      setNewTodo("");
    }
  }, [newTodo]); // Depends on newTodo

  // Rest of the component stays the same...
};
```

### Step 4: Add useMemo for Statistics

Finally, let's add useMemo for expensive calculations:

```tsx
import { useState, memo, useCallback, useMemo } from "react";

// TodoItem component (same as before)
const TodoItem = memo(({ todo, onToggle, onDelete }) => {
  // ... same as before
});

// ✅ Fully optimized TodoApp
const TodoApp = () => {
  const [todos, setTodos] = useState([
    { id: 1, text: "Learn React optimization", completed: false },
    { id: 2, text: "Build a todo app", completed: false },
    { id: 3, text: "Deploy to production", completed: true },
  ]);
  const [newTodo, setNewTodo] = useState("");

  // ✅ Optimized event handlers (same as Step 3)
  const handleToggle = useCallback((id) => {
    setTodos((prev) =>
      prev.map((todo) =>
        todo.id === id ? { ...todo, completed: !todo.completed } : todo
      )
    );
  }, []);

  const handleDelete = useCallback((id) => {
    setTodos((prev) => prev.filter((todo) => todo.id !== id));
  }, []);

  const handleAdd = useCallback(() => {
    if (newTodo.trim()) {
      setTodos((prev) => [
        ...prev,
        {
          id: Date.now(),
          text: newTodo,
          completed: false,
        },
      ]);
      setNewTodo("");
    }
  }, [newTodo]);

  // ✅ Optimized statistics calculation with useMemo
  const stats = useMemo(() => {
    console.log("Calculating statistics..."); // This will show when it runs
    const total = todos.length;
    const completed = todos.filter((todo) => todo.completed).length;
    const active = total - completed;
    return { total, completed, active };
  }, [todos]); // Only recalculate when todos change

  return (
    <div className="max-w-md mx-auto p-6">
      <h2 className="text-2xl font-bold mb-4">Todo List</h2>

      {/* ✅ Statistics display */}
      <div className="mb-4 p-4 bg-gray-100 rounded-lg">
        <div className="grid grid-cols-3 gap-4 text-center">
          <div>
            <p className="text-2xl font-bold text-blue-600">{stats.total}</p>
            <p className="text-sm text-gray-600">Total</p>
          </div>
          <div>
            <p className="text-2xl font-bold text-green-600">{stats.active}</p>
            <p className="text-sm text-gray-600">Active</p>
          </div>
          <div>
            <p className="text-2xl font-bold text-gray-600">
              {stats.completed}
            </p>
            <p className="text-sm text-gray-600">Completed</p>
          </div>
        </div>
      </div>

      <div className="mb-4 flex">
        <input
          type="text"
          value={newTodo}
          onChange={(e) => setNewTodo(e.target.value)}
          placeholder="Add new todo..."
          className="flex-1 px-3 py-2 border border-gray-300 rounded-l"
        />
        <button
          onClick={handleAdd}
          className="px-4 py-2 bg-blue-600 text-white rounded-r"
        >
          Add
        </button>
      </div>

      <div className="space-y-2">
        {todos.map((todo) => (
          <TodoItem
            key={todo.id}
            todo={todo}
            onToggle={handleToggle}
            onDelete={handleDelete}
          />
        ))}
      </div>
    </div>
  );
};

export default TodoApp;
```

### What We Learned

1. **Step 1:** We built a basic todo app to understand the problem
2. **Step 2:** We added React.memo to prevent unnecessary re-renders
3. **Step 3:** We added useCallback to prevent function recreation
4. **Step 4:** We added useMemo to optimize expensive calculations

### Testing the Optimizations

To see the difference:

1. **Before optimization:** Every action causes all components to re-render
2. **After optimization:** Only the components that actually need to update will re-render

Check the console logs to see the difference in behavior!

### Complete Optimized Todo App

Here's the complete version with all optimizations:

```tsx
import { useState, useMemo, useCallback, memo } from "react";

// Memoized TodoItem component
const TodoItem = memo(({ todo, onToggle, onDelete, onEdit }) => {
  const [isEditing, setIsEditing] = useState(false);
  const [editText, setEditText] = useState(todo.text);

  const handleSave = useCallback(() => {
    if (editText.trim()) {
      onEdit(todo.id, editText);
      setIsEditing(false);
    }
  }, [todo.id, editText, onEdit]);

  const handleCancel = useCallback(() => {
    setEditText(todo.text);
    setIsEditing(false);
  }, [todo.text]);

  return (
    <div className="flex items-center justify-between p-3 bg-white rounded-lg shadow">
      <div className="flex items-center flex-1">
        <input
          type="checkbox"
          checked={todo.completed}
          onChange={() => onToggle(todo.id)}
          className="mr-3"
        />

        {isEditing ? (
          <input
            type="text"
            value={editText}
            onChange={(e) => setEditText(e.target.value)}
            onKeyPress={(e) => e.key === "Enter" && handleSave()}
            className="flex-1 px-2 py-1 border border-gray-300 rounded"
            autoFocus
          />
        ) : (
          <span
            className={`flex-1 ${
              todo.completed ? "line-through text-gray-500" : ""
            }`}
            onDoubleClick={() => setIsEditing(true)}
          >
            {todo.text}
          </span>
        )}
      </div>

      <div className="flex space-x-2">
        {isEditing ? (
          <>
            <button
              onClick={handleSave}
              className="px-2 py-1 bg-green-600 text-white rounded text-sm"
            >
              Save
            </button>
            <button
              onClick={handleCancel}
              className="px-2 py-1 bg-gray-600 text-white rounded text-sm"
            >
              Cancel
            </button>
          </>
        ) : (
          <>
            <button
              onClick={() => setIsEditing(true)}
              className="px-2 py-1 bg-blue-600 text-white rounded text-sm"
            >
              Edit
            </button>
            <button
              onClick={() => onDelete(todo.id)}
              className="px-2 py-1 bg-red-600 text-white rounded text-sm"
            >
              Delete
            </button>
          </>
        )}
      </div>
    </div>
  );
});

// Memoized Filter component
const FilterButtons = memo(({ filter, onFilterChange }) => {
  const filters = [
    { key: "all", label: "All" },
    { key: "active", label: "Active" },
    { key: "completed", label: "Completed" },
  ];

  return (
    <div className="flex space-x-2">
      {filters.map(({ key, label }) => (
        <button
          key={key}
          onClick={() => onFilterChange(key)}
          className={`px-3 py-1 rounded text-sm ${
            filter === key
              ? "bg-blue-600 text-white"
              : "bg-gray-200 text-gray-700 hover:bg-gray-300"
          }`}
        >
          {label}
        </button>
      ))}
    </div>
  );
});

// Main TodoApp component
const OptimizedTodoApp = () => {
  const [todos, setTodos] = useState([
    { id: 1, text: "Learn React optimization", completed: false },
    { id: 2, text: "Build a todo app", completed: false },
    { id: 3, text: "Deploy to production", completed: true },
  ]);
  const [newTodo, setNewTodo] = useState("");
  const [filter, setFilter] = useState("all");

  // Memoized filtered todos
  const filteredTodos = useMemo(() => {
    switch (filter) {
      case "active":
        return todos.filter((todo) => !todo.completed);
      case "completed":
        return todos.filter((todo) => todo.completed);
      default:
        return todos;
    }
  }, [todos, filter]);

  // Memoized statistics
  const stats = useMemo(() => {
    const total = todos.length;
    const completed = todos.filter((todo) => todo.completed).length;
    const active = total - completed;

    return { total, completed, active };
  }, [todos]);

  // Memoized event handlers
  const handleAddTodo = useCallback(() => {
    if (newTodo.trim()) {
      setTodos((prev) => [
        ...prev,
        {
          id: Date.now(),
          text: newTodo,
          completed: false,
        },
      ]);
      setNewTodo("");
    }
  }, [newTodo]);

  const handleToggleTodo = useCallback((id) => {
    setTodos((prev) =>
      prev.map((todo) =>
        todo.id === id ? { ...todo, completed: !todo.completed } : todo
      )
    );
  }, []);

  const handleDeleteTodo = useCallback((id) => {
    setTodos((prev) => prev.filter((todo) => todo.id !== id));
  }, []);

  const handleEditTodo = useCallback((id, newText) => {
    setTodos((prev) =>
      prev.map((todo) => (todo.id === id ? { ...todo, text: newText } : todo))
    );
  }, []);

  const handleClearCompleted = useCallback(() => {
    setTodos((prev) => prev.filter((todo) => !todo.completed));
  }, []);

  return (
    <div className="max-w-2xl mx-auto p-6">
      <h1 className="text-3xl font-bold mb-6 text-center">
        Optimized Todo App
      </h1>

      {/* Add new todo */}
      <div className="mb-6 flex">
        <input
          type="text"
          value={newTodo}
          onChange={(e) => setNewTodo(e.target.value)}
          onKeyPress={(e) => e.key === "Enter" && handleAddTodo()}
          placeholder="Add new todo..."
          className="flex-1 px-3 py-2 border border-gray-300 rounded-l focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
        <button
          onClick={handleAddTodo}
          className="px-4 py-2 bg-blue-600 text-white rounded-r hover:bg-blue-700"
        >
          Add
        </button>
      </div>

      {/* Statistics */}
      <div className="mb-4 p-4 bg-gray-100 rounded-lg">
        <div className="grid grid-cols-3 gap-4 text-center">
          <div>
            <p className="text-2xl font-bold text-blue-600">{stats.total}</p>
            <p className="text-sm text-gray-600">Total</p>
          </div>
          <div>
            <p className="text-2xl font-bold text-green-600">{stats.active}</p>
            <p className="text-sm text-gray-600">Active</p>
          </div>
          <div>
            <p className="text-2xl font-bold text-gray-600">
              {stats.completed}
            </p>
            <p className="text-sm text-gray-600">Completed</p>
          </div>
        </div>
      </div>

      {/* Filter buttons */}
      <div className="mb-4 flex justify-between items-center">
        <FilterButtons filter={filter} onFilterChange={setFilter} />

        {stats.completed > 0 && (
          <button
            onClick={handleClearCompleted}
            className="px-3 py-1 bg-red-600 text-white rounded text-sm hover:bg-red-700"
          >
            Clear Completed
          </button>
        )}
      </div>

      {/* Todo list */}
      <div className="space-y-2">
        {filteredTodos.map((todo) => (
          <TodoItem
            key={todo.id}
            todo={todo}
            onToggle={handleToggleTodo}
            onDelete={handleDeleteTodo}
            onEdit={handleEditTodo}
          />
        ))}
      </div>

      {filteredTodos.length === 0 && (
        <div className="text-center py-8 text-gray-500">
          {filter === "all" ? "No todos yet!" : `No ${filter} todos!`}
        </div>
      )}
    </div>
  );
};

export default OptimizedTodoApp;
```

---

## Best Practices

### 1. Don't Over-Optimize

```tsx
// ❌ BAD: Unnecessary memoization
const SimpleButton = memo(({ onClick, children }) => {
  return <button onClick={onClick}>{children}</button>;
});

// ✅ GOOD: Only memoize when needed
const SimpleButton = ({ onClick, children }) => {
  return <button onClick={onClick}>{children}</button>;
};
```

### 2. Use Dependencies Correctly

```tsx
// ❌ BAD: Missing dependencies
const MyComponent = ({ data }) => {
  const processedData = useMemo(() => {
    return data.map((item) => item.value * 2);
  }, []); // Missing data dependency!

  return <div>{processedData}</div>;
};

// ✅ GOOD: Correct dependencies
const MyComponent = ({ data }) => {
  const processedData = useMemo(() => {
    return data.map((item) => item.value * 2);
  }, [data]); // Correct dependency

  return <div>{processedData}</div>;
};
```

### 3. Memoize Expensive Operations

```tsx
// ❌ BAD: Expensive operation on every render
const MyComponent = ({ items }) => {
  const sortedItems = items.sort((a, b) => a.name.localeCompare(b.name));

  return (
    <div>
      {sortedItems.map((item) => (
        <Item key={item.id} item={item} />
      ))}
    </div>
  );
};

// ✅ GOOD: Memoize expensive operations
const MyComponent = ({ items }) => {
  const sortedItems = useMemo(() => {
    return items.sort((a, b) => a.name.localeCompare(b.name));
  }, [items]);

  return (
    <div>
      {sortedItems.map((item) => (
        <Item key={item.id} item={item} />
      ))}
    </div>
  );
};
```

### 4. Profile Before Optimizing

```tsx
// Add this to see render counts
const RenderCounter = ({ name }) => {
  const renderCount = useRef(0);
  renderCount.current += 1;

  console.log(`${name} rendered ${renderCount.current} times`);

  return null;
};

// Use in components
const MyComponent = () => {
  return (
    <div>
      <RenderCounter name="MyComponent" />
      {/* Your component content */}
    </div>
  );
};
```

---

## Common Mistakes and Troubleshooting

### ❌ Common Mistake 1: Forgetting Dependencies

```tsx
// ❌ BAD: Missing dependencies
const MyComponent = ({ data }) => {
  const result = useMemo(() => {
    return data.map((item) => item.value * 2);
  }, []); // Missing data dependency!

  return <div>{result}</div>;
};

// ✅ GOOD: Correct dependencies
const MyComponent = ({ data }) => {
  const result = useMemo(() => {
    return data.map((item) => item.value * 2);
  }, [data]); // Include all dependencies

  return <div>{result}</div>;
};
```

**Problem:** The calculation won't update when `data` changes.

**Solution:** Always include all variables used inside the hook in the dependency array.

### ❌ Common Mistake 2: Over-Optimizing Simple Components

```tsx
// ❌ BAD: Unnecessary optimization
const SimpleButton = memo(({ onClick, children }) => {
  return <button onClick={onClick}>{children}</button>;
});

// ✅ GOOD: Keep it simple
const SimpleButton = ({ onClick, children }) => {
  return <button onClick={onClick}>{children}</button>;
};
```

**Problem:** The optimization is more complex than the component itself.

**Solution:** Only optimize when you have a real performance problem.

### ❌ Common Mistake 3: Wrong Dependencies in useCallback

```tsx
// ❌ BAD: Missing dependencies
const MyComponent = ({ items, onItemClick }) => {
  const handleClick = useCallback((id) => {
    onItemClick(id); // Uses onItemClick but doesn't include it in dependencies
  }, []); // Missing onItemClick dependency!

  return <div>{/* render items */}</div>;
};

// ✅ GOOD: Correct dependencies
const MyComponent = ({ items, onItemClick }) => {
  const handleClick = useCallback(
    (id) => {
      onItemClick(id);
    },
    [onItemClick]
  ); // Include onItemClick

  return <div>{/* render items */}</div>;
};
```

**Problem:** The function won't update when `onItemClick` changes.

**Solution:** Include all variables and functions used inside the callback.

### ❌ Common Mistake 4: Using useMemo for Simple Values

```tsx
// ❌ BAD: Unnecessary useMemo
const MyComponent = ({ name }) => {
  const displayName = useMemo(() => {
    return name.toUpperCase(); // Simple operation doesn't need memoization
  }, [name]);

  return <div>{displayName}</div>;
};

// ✅ GOOD: Keep it simple
const MyComponent = ({ name }) => {
  const displayName = name.toUpperCase(); // Simple operations are fast

  return <div>{displayName}</div>;
};
```

**Problem:** The memoization overhead is more expensive than the simple operation.

**Solution:** Only use `useMemo` for expensive calculations.

### 🔧 Troubleshooting Tips

**1. My component still re-renders even with React.memo**

- Check if your props are objects or arrays that change reference
- Make sure you're not passing inline objects: `<Component data={{name: 'John'}} />`
- Use `useMemo` to memoize object props

**2. My useMemo/useCallback isn't working**

- Check your dependency array - are you missing any dependencies?
- Make sure the dependencies are actually changing when you expect them to
- Add console.logs to see when the memoized value is recalculated

**3. My app is slower after optimization**

- You might be over-optimizing
- Remove optimizations one by one to find the problem
- Use React DevTools Profiler to measure actual performance

**4. I'm getting infinite loops**

- Check your dependency arrays - you might have a dependency that changes on every render
- Make sure you're not creating new objects/arrays in the dependency array

### 🧪 How to Test Your Optimizations

**Step 1: Add Console Logs**

```tsx
const MyComponent = memo(({ data }) => {
  console.log("MyComponent rendered with:", data);
  return <div>{data}</div>;
});
```

**Step 2: Use React DevTools Profiler**

1. Install React DevTools
2. Go to Profiler tab
3. Record your app's performance
4. See which components render most often

**Step 3: Measure Before and After**

```tsx
// Add this to measure render times
const useRenderTime = () => {
  const startTime = performance.now();
  useEffect(() => {
    const endTime = performance.now();
    console.log(`Render took ${endTime - startTime} milliseconds`);
  });
};
```

---

## Exercises

### Exercise 1: Optimize a Simple Counter (Beginner)

**Goal:** Learn the basics of React.memo with a simple example.

**What you'll build:** A counter app with multiple counters that can be incremented independently.

**Step-by-step instructions:**

1. **Create the basic structure:**

   ```tsx
   import { useState } from "react";

   const Counter = ({ name, count, onIncrement }) => {
     console.log(`${name} rendered`); // This will help us see re-renders

     return (
       <div className="p-4 border rounded">
         <h3>
           {name}: {count}
         </h3>
         <button onClick={onIncrement}>Increment</button>
       </div>
     );
   };

   const App = () => {
     const [count1, setCount1] = useState(0);
     const [count2, setCount2] = useState(0);
     const [count3, setCount3] = useState(0);

     return (
       <div>
         <Counter
           name="Counter 1"
           count={count1}
           onIncrement={() => setCount1(count1 + 1)}
         />
         <Counter
           name="Counter 2"
           count={count2}
           onIncrement={() => setCount2(count2 + 1)}
         />
         <Counter
           name="Counter 3"
           count={count3}
           onIncrement={() => setCount3(count3 + 1)}
         />
       </div>
     );
   };
   ```

2. **Test the problem:** Click any counter and notice all counters re-render (check the console).

3. **Add React.memo:** Wrap the Counter component with `memo`:

   ```tsx
   import { memo } from "react";

   const Counter = memo(({ name, count, onIncrement }) => {
     // ... rest of the component
   });
   ```

4. **Test the solution:** Now only the clicked counter should re-render.

**What you learned:** How React.memo prevents unnecessary re-renders.

---

### Exercise 2: Optimize a Search List (Intermediate)

**Goal:** Learn useMemo for expensive operations like filtering and sorting.

**What you'll build:** A searchable list with filtering and sorting.

**Step-by-step instructions:**

1. **Create the basic list:**

   ```tsx
   import { useState } from "react";

   const UserList = ({ users, searchTerm, sortBy }) => {
     // This will be expensive with many users
     const filteredUsers = users.filter((user) =>
       user.name.toLowerCase().includes(searchTerm.toLowerCase())
     );

     const sortedUsers = filteredUsers.sort((a, b) => {
       if (sortBy === "name") return a.name.localeCompare(b.name);
       if (sortBy === "age") return a.age - b.age;
       return 0;
     });

     return (
       <div>
         {sortedUsers.map((user) => (
           <div key={user.id} className="p-2 border">
             {user.name} - {user.age} years old
           </div>
         ))}
       </div>
     );
   };
   ```

2. **Add the parent component:**

   ```tsx
   const App = () => {
     const [searchTerm, setSearchTerm] = useState("");
     const [sortBy, setSortBy] = useState("name");
     const [users] = useState([
       { id: 1, name: "Alice", age: 25 },
       { id: 2, name: "Bob", age: 30 },
       // Add more users...
     ]);

     return (
       <div>
         <input
           value={searchTerm}
           onChange={(e) => setSearchTerm(e.target.value)}
           placeholder="Search users..."
         />
         <select value={sortBy} onChange={(e) => setSortBy(e.target.value)}>
           <option value="name">Sort by Name</option>
           <option value="age">Sort by Age</option>
         </select>
         <UserList users={users} searchTerm={searchTerm} sortBy={sortBy} />
       </div>
     );
   };
   ```

3. **Add useMemo to optimize:**

   ```tsx
   import { useMemo } from "react";

   const UserList = ({ users, searchTerm, sortBy }) => {
     const filteredAndSortedUsers = useMemo(() => {
       console.log("Filtering and sorting..."); // This will show when it runs

       const filtered = users.filter((user) =>
         user.name.toLowerCase().includes(searchTerm.toLowerCase())
       );

       return filtered.sort((a, b) => {
         if (sortBy === "name") return a.name.localeCompare(b.name);
         if (sortBy === "age") return a.age - b.age;
         return 0;
       });
     }, [users, searchTerm, sortBy]); // Only recalculate when these change

     return (
       <div>
         {filteredAndSortedUsers.map((user) => (
           <div key={user.id} className="p-2 border">
             {user.name} - {user.age} years old
           </div>
         ))}
       </div>
     );
   };
   ```

**What you learned:** How useMemo prevents expensive calculations from running unnecessarily.

---

### Exercise 3: Optimize a Form (Intermediate)

**Goal:** Learn useCallback for event handlers.

**What you'll build:** A form with multiple fields that uses useCallback to prevent unnecessary re-renders.

**Step-by-step instructions:**

1. **Create the form fields:**

   ```tsx
   import { memo } from "react";

   const FormField = memo(({ label, value, onChange, type = "text" }) => {
     console.log(`${label} field rendered`); // This will help us see re-renders

     return (
       <div className="mb-4">
         <label>{label}:</label>
         <input
           type={type}
           value={value}
           onChange={onChange}
           className="w-full p-2 border rounded"
         />
       </div>
     );
   });
   ```

2. **Create the form without optimization:**

   ```tsx
   const Form = () => {
     const [formData, setFormData] = useState({
       name: "",
       email: "",
       age: "",
     });

     // These functions are recreated on every render
     const handleNameChange = (e) => {
       setFormData((prev) => ({ ...prev, name: e.target.value }));
     };

     const handleEmailChange = (e) => {
       setFormData((prev) => ({ ...prev, email: e.target.value }));
     };

     const handleAgeChange = (e) => {
       setFormData((prev) => ({ ...prev, age: e.target.value }));
     };

     return (
       <form className="max-w-md mx-auto p-6">
         <h2>User Form</h2>
         <FormField
           label="Name"
           value={formData.name}
           onChange={handleNameChange}
         />
         <FormField
           label="Email"
           value={formData.email}
           onChange={handleEmailChange}
           type="email"
         />
         <FormField
           label="Age"
           value={formData.age}
           onChange={handleAgeChange}
           type="number"
         />
       </form>
     );
   };
   ```

3. **Add useCallback to optimize:**

   ```tsx
   import { useCallback } from "react";

   const Form = () => {
     const [formData, setFormData] = useState({
       name: "",
       email: "",
       age: "",
     });

     // These functions are now memoized
     const handleNameChange = useCallback((e) => {
       setFormData((prev) => ({ ...prev, name: e.target.value }));
     }, []); // No dependencies needed

     const handleEmailChange = useCallback((e) => {
       setFormData((prev) => ({ ...prev, email: e.target.value }));
     }, []);

     const handleAgeChange = useCallback((e) => {
       setFormData((prev) => ({ ...prev, age: e.target.value }));
     }, []);

     // ... rest of the component
   };
   ```

**What you learned:** How useCallback prevents functions from being recreated on every render.

---

### Exercise 4: Build a Complete Optimized Todo App (Advanced)

**Goal:** Combine all optimization techniques in a real project.

**What you'll build:** A todo app with filtering, editing, and all optimization techniques.

**Step-by-step instructions:**

1. **Start with the basic structure** (from the project section above)
2. **Add React.memo to TodoItem component**
3. **Add useMemo for filtered todos**
4. **Add useCallback for event handlers**
5. **Test the performance** with React DevTools

**What you learned:** How to combine all optimization techniques in a real project.

---

### Exercise 5: Performance Monitoring (Advanced)

**Goal:** Learn how to measure and monitor performance.

**What you'll build:** Add performance monitoring to an existing app.

**Step-by-step instructions:**

1. **Add render counting:**

   ```tsx
   const useRenderCount = (componentName) => {
     const renderCount = useRef(0);
     renderCount.current += 1;
     console.log(`${componentName} rendered ${renderCount.current} times`);
   };
   ```

2. **Add timing measurements:**

   ```tsx
   const useRenderTime = () => {
     const startTime = performance.now();
     useEffect(() => {
       const endTime = performance.now();
       console.log(`Render took ${endTime - startTime} milliseconds`);
     });
   };
   ```

3. **Use React DevTools Profiler** to measure before and after optimizations

**What you learned:** How to measure performance and identify bottlenecks.

---

## Glossary of Terms

**Component:** A reusable piece of UI code in React. Like a building block that you can use over and over.

**Re-render:** When React updates the screen to show new information. Like refreshing a webpage.

**Props:** Data that gets passed from a parent component to a child component. Like passing a note from one person to another.

**State:** Data that can change over time in a component. Like a counter that goes up when you click a button.

**Memoization:** A technique that stores the result of a calculation so you don't have to do it again. Like remembering that 2 + 2 = 4.

**React.memo:** A React feature that prevents a component from re-rendering if its props haven't changed.

**useMemo:** A React hook that stores the result of an expensive calculation and only recalculates when dependencies change.

**useCallback:** A React hook that stores a function and only creates a new one when dependencies change.

**Dependencies:** The values that a hook depends on. When these change, the hook runs again.

**Performance:** How fast and smoothly your app runs. Good performance means the app feels responsive and doesn't lag.

**Optimization:** Making something work better or faster. In React, this usually means preventing unnecessary work.

**Profiler:** A tool that helps you see which parts of your app are slow or using too much resources.

**Console:** A place in your browser where you can see messages and errors from your code. Press F12 to open it.

**Browser DevTools:** Tools built into your browser that help you debug and analyze your web app.

---

## Key Takeaways

1. **Don't optimize prematurely** - Only optimize when you have performance issues
2. **React.memo** prevents unnecessary re-renders when props don't change
3. **useMemo** stores expensive calculation results
4. **useCallback** stores function references to prevent re-creation
5. **Profile first** - Use React DevTools to find real performance issues
6. **Dependencies matter** - Always include all dependencies in useMemo/useCallback
7. **Measure impact** - Make sure optimizations actually improve performance
8. **Start simple** - Begin with React.memo, then add useMemo/useCallback as needed
9. **Test thoroughly** - Optimizations can sometimes cause bugs
10. **Document decisions** - Explain why you optimized certain components

Component optimization is a powerful tool, but use it wisely. Focus on real performance problems and measure the impact of your optimizations.

---

**Next Steps:** In the next chapter, we'll build a final project that combines all the concepts we've learned throughout this React journey.
