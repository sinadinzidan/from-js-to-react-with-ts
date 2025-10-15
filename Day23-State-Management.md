# Day 23 — State Management

**Focus:** useState, useEffect, and state management patterns

**Concept:** Components re-render when state changes, and effects handle side operations.

**Task:** Build a todo app with local storage persistence.

**Reflection:** When should you lift state up, and how do you manage complex state?

## Prerequisites

Before starting this lesson, you should be familiar with:

- Basic React components and JSX (Day 21-22)
- TypeScript basics (Days 11-20)
- JavaScript functions and objects
- Basic HTML and CSS

**Don't worry if you're not an expert!** This lesson is designed for beginners who want to understand React state management step by step.

---

## Table of Contents

1. [Understanding State](#understanding-state)
2. [useState Hook](#usestate-hook)
3. [State Updates and Re-renders](#state-updates-and-re-renders)
4. [useEffect Hook](#useeffect-hook)
5. [State Patterns](#state-patterns)
6. [Lifting State Up](#lifting-state-up)
7. [Custom Hooks for State](#custom-hooks-for-state)
8. [State Management Best Practices](#state-management-best-practices)
9. [Project: Todo App with Persistence](#project-todo-app-with-persistence)
10. [Exercises](#exercises)

---

## Understanding State

### What is State? (Simple Explanation)

Think of state like a **memory box** for your React component. Just like you might have a box where you keep important things that can change (like your current mood, the time, or your shopping list), React components use state to remember information that can change.

**State is data that can change over time and affects what the user sees.**

### Real-World Analogy

Imagine you have a light switch:

- The switch has two states: ON or OFF
- When you flip the switch, the light changes
- The switch "remembers" its current state

In React:

- Your component has state (like the switch position)
- When state changes, the UI updates (like the light turning on/off)
- React "remembers" the current state

### Visual Understanding

```
User clicks button → setCount(count + 1) → React updates state → Component re-renders → UI shows new value

[Button] → [useState] → [React] → [Component] → [Screen]
   ↓           ↓          ↓         ↓          ↓
"Click me"  count: 0   count: 1   Re-render  "Count: 1"
```

**The Flow:**

1. User interacts with your app (clicks, types, etc.)
2. You call a state setter function (like `setCount`)
3. React updates the state
4. React re-renders your component
5. The user sees the updated UI

### Why State Matters

State makes your apps **interactive** and **dynamic**:

- **Interactive UIs**: Buttons that respond when clicked, forms that remember what you type
- **Data persistence**: Information that stays even when the page updates
- **Component communication**: Sharing data between different parts of your app
- **Side effects**: Actions that happen when data changes (like saving to a database)

### State vs Props (The Key Difference)

**Props** = Information passed TO a component (like giving someone a letter)
**State** = Information the component manages itself (like a personal diary)

```tsx
// Props: Data passed down from parent (read-only)
// Think: "Someone gave me this information, I can't change it"
const UserCard = ({ name, email }: { name: string; email: string }) => {
  return (
    <div className="p-4 bg-white rounded-lg shadow">
      <h3 className="font-semibold">{name}</h3>
      <p className="text-gray-600">{email}</p>
      {/* I can only display the name and email, I can't change them */}
    </div>
  );
};

// State: Data managed within component (can change)
// Think: "This is MY information, I can change it whenever I want"
const Counter = () => {
  const [count, setCount] = useState(0); // This is MY state

  return (
    <div className="p-4 bg-white rounded-lg shadow">
      <p className="text-2xl font-bold">Count: {count}</p>
      <button
        onClick={() => setCount(count + 1)} // I can change MY state
        className="mt-2 px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
      >
        Increment
      </button>
    </div>
  );
};
```

**Quick Rule:**

- Use **Props** when you need to pass data down to child components
- Use **State** when you need to track data that can change within a component

---

## useState Hook

### What is useState?

`useState` is React's way of giving your component a **memory**. It's like giving your component a notebook where it can write down information and remember it.

### Step-by-Step: How to Use useState

**Step 1:** Import useState from React

```tsx
import { useState } from "react";
```

**Step 2:** Create state inside your component

```tsx
const [count, setCount] = useState(0);
//     ↑      ↑           ↑
//   value  setter    initial value
```

**Step 3:** Use the value in your JSX

```tsx
<span>{count}</span>
```

**Step 4:** Update the value when something happens

```tsx
<button onClick={() => setCount(count + 1)}>+</button>
```

### Complete Example: Simple Counter

Let's build a counter step by step:

```tsx
import { useState } from "react";

const SimpleCounter = () => {
  // Step 1: Create state - start with 0
  const [count, setCount] = useState(0);

  return (
    <div className="p-6 bg-gray-50 rounded-lg">
      <h2 className="text-xl font-bold mb-4">Simple Counter</h2>
      <div className="flex items-center space-x-4">
        {/* Step 2: Button to decrease count */}
        <button
          onClick={() => setCount(count - 1)} // When clicked, subtract 1
          className="px-4 py-2 bg-red-600 text-white rounded hover:bg-red-700"
        >
          -
        </button>

        {/* Step 3: Display the current count */}
        <span className="text-2xl font-bold w-12 text-center">{count}</span>

        {/* Step 4: Button to increase count */}
        <button
          onClick={() => setCount(count + 1)} // When clicked, add 1
          className="px-4 py-2 bg-green-600 text-white rounded hover:bg-green-700"
        >
          +
        </button>
      </div>
    </div>
  );
};
```

### Understanding the useState Syntax

```tsx
const [count, setCount] = useState(0);
```

This line does three things:

1. **`count`** - The current value (starts at 0)
2. **`setCount`** - A function to change the value
3. **`useState(0)`** - Tells React to create state starting with 0

**Think of it like this:**

- `count` is like a variable that holds your data
- `setCount` is like a function that updates that data
- When you call `setCount`, React automatically updates the UI

### Multiple State Variables

Sometimes you need to track more than one piece of information. You can create multiple state variables:

```tsx
const UserForm = () => {
  // Create separate state for each input field
  const [name, setName] = useState(""); // Start with empty string
  const [email, setEmail] = useState(""); // Start with empty string
  const [age, setAge] = useState(0); // Start with 0

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault(); // Prevent page refresh
    console.log({ name, email, age }); // Show all the data
  };

  return (
    <form onSubmit={handleSubmit} className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">User Form</h2>

      <div className="space-y-4">
        {/* Name input */}
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Name
          </label>
          <input
            type="text"
            value={name} // Show current name
            onChange={(e) => setName(e.target.value)} // Update name when typing
            className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            placeholder="Enter your name"
          />
        </div>

        {/* Email input */}
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Email
          </label>
          <input
            type="email"
            value={email} // Show current email
            onChange={(e) => setEmail(e.target.value)} // Update email when typing
            className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            placeholder="Enter your email"
          />
        </div>

        {/* Age input */}
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Age
          </label>
          <input
            type="number"
            value={age} // Show current age
            onChange={(e) => setAge(Number(e.target.value))} // Convert to number and update
            className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            placeholder="Enter your age"
          />
        </div>

        <button
          type="submit"
          className="w-full px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
        >
          Submit
        </button>
      </div>
    </form>
  );
};
```

**Key Points:**

- Each input field has its own state variable
- `value={name}` shows what's currently in the input
- `onChange={(e) => setName(e.target.value)}` updates the state when you type
- `e.target.value` gets the text from the input field

### Object State (Advanced - Skip if Confusing!)

Sometimes it's easier to group related data together in one object. This is more advanced, so don't worry if it seems complex!

```tsx
const UserProfile = () => {
  // Instead of separate states, group related data together
  const [user, setUser] = useState({
    name: "",
    email: "",
    age: 0,
    isActive: false,
  });

  // Helper function to update any field in the user object
  const updateUser = (field: string, value: any) => {
    setUser((prev) => ({
      ...prev, // Keep all existing data
      [field]: value, // Update just this one field
    }));
  };

  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">User Profile</h2>

      <div className="space-y-4">
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Name
          </label>
          <input
            type="text"
            value={user.name}
            onChange={(e) => updateUser("name", e.target.value)}
            className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>

        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Email
          </label>
          <input
            type="email"
            value={user.email}
            onChange={(e) => updateUser("email", e.target.value)}
            className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>

        <div className="flex items-center">
          <input
            type="checkbox"
            checked={user.isActive}
            onChange={(e) => updateUser("isActive", e.target.checked)}
            className="mr-2"
          />
          <label className="text-sm font-medium text-gray-700">
            Active User
          </label>
        </div>

        {/* Show the current state for learning purposes */}
        <div className="p-4 bg-gray-50 rounded">
          <h3 className="font-semibold mb-2">Current State:</h3>
          <pre className="text-sm text-gray-600">
            {JSON.stringify(user, null, 2)}
          </pre>
        </div>
      </div>
    </div>
  );
};
```

**When to use Object State:**

- When you have many related pieces of data
- When you want to update multiple fields at once
- When the data naturally belongs together

**For beginners:** Stick with separate state variables until you're comfortable with the basics!

---

## Common Mistakes and Troubleshooting

### ❌ Mistake 1: Forgetting to Import useState

```tsx
// ❌ Wrong - Missing import
const Counter = () => {
  const [count, setCount] = useState(0); // Error: useState is not defined
  return <div>{count}</div>;
};

// ✅ Correct - Import useState first
import { useState } from "react";
const Counter = () => {
  const [count, setCount] = useState(0);
  return <div>{count}</div>;
};
```

### ❌ Mistake 2: Trying to Change State Directly

```tsx
// ❌ Wrong - This won't work!
const Counter = () => {
  const [count, setCount] = useState(0);

  const badIncrement = () => {
    count = count + 1; // This won't update the UI!
  };

  return <button onClick={badIncrement}>Count: {count}</button>;
};

// ✅ Correct - Use the setter function
const Counter = () => {
  const [count, setCount] = useState(0);

  const goodIncrement = () => {
    setCount(count + 1); // This will update the UI!
  };

  return <button onClick={goodIncrement}>Count: {count}</button>;
};
```

### ❌ Mistake 3: Using State in Event Handlers Without Understanding Timing

```tsx
// ❌ This might be confusing - state updates are not immediate
const Counter = () => {
  const [count, setCount] = useState(0);

  const handleClick = () => {
    console.log("Before:", count); // Shows old value
    setCount(count + 1);
    console.log("After:", count); // Still shows old value!
  };

  return <button onClick={handleClick}>Count: {count}</button>;
};

// ✅ Remember: State updates happen after the function finishes
// The new value will show on the next render
```

### ❌ Mistake 4: Not Providing Initial Value

```tsx
// ❌ Wrong - What if the user hasn't typed anything yet?
const Form = () => {
  const [name, setName] = useState(); // No initial value!

  return (
    <div>
      <input
        value={name} // This will be undefined!
        onChange={(e) => setName(e.target.value)}
      />
      <p>Hello {name}!</p> {/* This might show "Hello undefined!" */}
    </div>
  );
};

// ✅ Correct - Always provide an initial value
const Form = () => {
  const [name, setName] = useState(""); // Start with empty string

  return (
    <div>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <p>Hello {name}!</p> {/* This will show "Hello !" initially */}
    </div>
  );
};
```

### ✅ Quick Fixes Checklist

When your state isn't working:

1. ✅ Did you import `useState` from React?
2. ✅ Are you using the setter function (like `setCount`) to update state?
3. ✅ Did you provide an initial value to `useState()`?
4. ✅ Are you using the state variable (like `count`) in your JSX?
5. ✅ Remember that state updates are not immediate - they happen on the next render

---

## State Updates and Re-renders

### Functional Updates

```tsx
const AdvancedCounter = () => {
  const [count, setCount] = useState(0);

  // Good: Functional update
  const increment = () => setCount((prev) => prev + 1);

  // Good: Multiple updates batched
  const incrementByFive = () => {
    setCount((prev) => prev + 1);
    setCount((prev) => prev + 1);
    setCount((prev) => prev + 1);
    setCount((prev) => prev + 1);
    setCount((prev) => prev + 1);
  };

  // Avoid: Direct mutation
  // const badIncrement = () => {
  //   count = count + 1; // This won't trigger re-render!
  // };

  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">Advanced Counter</h2>
      <p className="text-2xl font-bold mb-4">Count: {count}</p>

      <div className="space-x-2">
        <button
          onClick={increment}
          className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
        >
          +1
        </button>
        <button
          onClick={incrementByFive}
          className="px-4 py-2 bg-green-600 text-white rounded hover:bg-green-700"
        >
          +5
        </button>
        <button
          onClick={() => setCount(0)}
          className="px-4 py-2 bg-red-600 text-white rounded hover:bg-red-700"
        >
          Reset
        </button>
      </div>
    </div>
  );
};
```

### State Update Timing

```tsx
const StateTiming = () => {
  const [count, setCount] = useState(0);

  const handleClick = () => {
    console.log("Before update:", count);
    setCount(count + 1);
    console.log("After setState call:", count); // Still old value!

    // State updates are asynchronous
    setTimeout(() => {
      console.log("In setTimeout:", count); // Still old value!
    }, 0);
  };

  // Use useEffect to see the new value
  useEffect(() => {
    console.log("Count changed to:", count);
  }, [count]);

  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">State Timing</h2>
      <p className="text-2xl font-bold mb-4">Count: {count}</p>
      <button
        onClick={handleClick}
        className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
      >
        Increment (Check Console)
      </button>
    </div>
  );
};
```

---

## useEffect Hook

### What is useEffect?

`useEffect` is React's way of saying **"do something when something changes"**. It's like having a helper that watches for changes and then does tasks for you.

**Common uses:**

- Fetch data from an API
- Set up timers
- Save data to localStorage
- Clean up when component is removed

### Step-by-Step: Basic useEffect

**Step 1:** Import useEffect

```tsx
import { useState, useEffect } from "react";
```

**Step 2:** Create state to track

```tsx
const [seconds, setSeconds] = useState(0);
```

**Step 3:** Use useEffect to do something when component loads

```tsx
useEffect(() => {
  // This code runs when the component first appears
  const interval = setInterval(() => {
    setSeconds((prev) => prev + 1);
  }, 1000);

  // Cleanup function - runs when component is removed
  return () => clearInterval(interval);
}, []); // Empty array means "run once when component loads"
```

### Complete Example: Timer

```tsx
import { useState, useEffect } from "react";

const Timer = () => {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    // Create a timer that runs every 1000ms (1 second)
    const interval = setInterval(() => {
      setSeconds((prev) => prev + 1); // Add 1 to the count
    }, 1000);

    // Cleanup: stop the timer when component is removed
    return () => clearInterval(interval);
  }, []); // Empty array = run once when component loads

  return (
    <div className="p-6 bg-white rounded-lg shadow text-center">
      <h2 className="text-xl font-bold mb-4">Timer</h2>
      <p className="text-4xl font-bold text-blue-600">{seconds}s</p>
    </div>
  );
};
```

**What happens:**

1. Component loads → useEffect runs → timer starts
2. Every second → timer updates the count
3. Component is removed → cleanup function stops the timer

### useEffect with Dependencies

```tsx
const UserProfile = ({ userId }: { userId: number }) => {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const fetchUser = async () => {
      setLoading(true);
      try {
        // Simulate API call
        await new Promise((resolve) => setTimeout(resolve, 1000));
        setUser({
          id: userId,
          name: `User ${userId}`,
          email: `user${userId}@example.com`,
        });
      } catch (error) {
        console.error("Failed to fetch user:", error);
      } finally {
        setLoading(false);
      }
    };

    fetchUser();
  }, [userId]); // Runs when userId changes

  if (loading) {
    return (
      <div className="p-6 bg-white rounded-lg shadow text-center">
        <div className="animate-spin rounded-full h-8 w-8 border-b-2 border-blue-600 mx-auto"></div>
        <p className="mt-2 text-gray-600">Loading...</p>
      </div>
    );
  }

  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">User Profile</h2>
      <div className="space-y-2">
        <p>
          <strong>ID:</strong> {user?.id}
        </p>
        <p>
          <strong>Name:</strong> {user?.name}
        </p>
        <p>
          <strong>Email:</strong> {user?.email}
        </p>
      </div>
    </div>
  );
};
```

### Multiple useEffect Hooks

```tsx
const DataFetcher = ({ url }: { url: string }) => {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  // Effect for fetching data
  useEffect(() => {
    const fetchData = async () => {
      setLoading(true);
      setError(null);
      try {
        const response = await fetch(url);
        const result = await response.json();
        setData(result);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    };

    fetchData();
  }, [url]);

  // Effect for logging data changes
  useEffect(() => {
    if (data) {
      console.log("Data updated:", data);
    }
  }, [data]);

  // Effect for updating document title
  useEffect(() => {
    document.title = loading ? "Loading..." : "Data Loaded";
  }, [loading]);

  if (loading) return <div className="p-4 text-center">Loading...</div>;
  if (error) return <div className="p-4 text-red-600">Error: {error}</div>;
  if (!data) return <div className="p-4 text-gray-600">No data</div>;

  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">Fetched Data</h2>
      <pre className="bg-gray-100 p-4 rounded text-sm overflow-auto">
        {JSON.stringify(data, null, 2)}
      </pre>
    </div>
  );
};
```

---

## State Patterns

### Toggle Pattern

```tsx
const ToggleButton = () => {
  const [isOn, setIsOn] = useState(false);

  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">Toggle Button</h2>
      <button
        onClick={() => setIsOn(!isOn)}
        className={`px-6 py-3 rounded-lg font-semibold transition-colors ${
          isOn
            ? "bg-green-600 text-white hover:bg-green-700"
            : "bg-gray-300 text-gray-700 hover:bg-gray-400"
        }`}
      >
        {isOn ? "ON" : "OFF"}
      </button>
    </div>
  );
};
```

### Form State Pattern

```tsx
const ContactForm = () => {
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    message: "",
  });
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [isSubmitted, setIsSubmitted] = useState(false);

  const handleChange = (
    e: React.ChangeEvent<HTMLInputElement | HTMLTextAreaElement>
  ) => {
    const { name, value } = e.target;
    setFormData((prev) => ({
      ...prev,
      [name]: value,
    }));
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setIsSubmitting(true);

    // Simulate API call
    await new Promise((resolve) => setTimeout(resolve, 2000));

    setIsSubmitting(false);
    setIsSubmitted(true);
  };

  if (isSubmitted) {
    return (
      <div className="p-6 bg-green-50 rounded-lg shadow text-center">
        <h2 className="text-xl font-bold text-green-800 mb-2">Message Sent!</h2>
        <p className="text-green-600">Thank you for your message.</p>
        <button
          onClick={() => {
            setIsSubmitted(false);
            setFormData({ name: "", email: "", message: "" });
          }}
          className="mt-4 px-4 py-2 bg-green-600 text-white rounded hover:bg-green-700"
        >
          Send Another
        </button>
      </div>
    );
  }

  return (
    <form onSubmit={handleSubmit} className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">Contact Form</h2>

      <div className="space-y-4">
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Name
          </label>
          <input
            type="text"
            name="name"
            value={formData.name}
            onChange={handleChange}
            required
            className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>

        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Email
          </label>
          <input
            type="email"
            name="email"
            value={formData.email}
            onChange={handleChange}
            required
            className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>

        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Message
          </label>
          <textarea
            name="message"
            value={formData.message}
            onChange={handleChange}
            required
            rows={4}
            className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>

        <button
          type="submit"
          disabled={isSubmitting}
          className={`w-full px-4 py-2 rounded font-semibold ${
            isSubmitting
              ? "bg-gray-400 text-gray-700 cursor-not-allowed"
              : "bg-blue-600 text-white hover:bg-blue-700"
          }`}
        >
          {isSubmitting ? "Sending..." : "Send Message"}
        </button>
      </div>
    </form>
  );
};
```

### List State Pattern

```tsx
const TodoList = () => {
  const [todos, setTodos] = useState([
    { id: 1, text: "Learn React", completed: false },
    { id: 2, text: "Build a project", completed: false },
  ]);
  const [newTodo, setNewTodo] = useState("");

  const addTodo = () => {
    if (newTodo.trim()) {
      setTodos((prev) => [
        ...prev,
        {
          id: Date.now(),
          text: newTodo.trim(),
          completed: false,
        },
      ]);
      setNewTodo("");
    }
  };

  const toggleTodo = (id: number) => {
    setTodos((prev) =>
      prev.map((todo) =>
        todo.id === id ? { ...todo, completed: !todo.completed } : todo
      )
    );
  };

  const deleteTodo = (id: number) => {
    setTodos((prev) => prev.filter((todo) => todo.id !== id));
  };

  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">Todo List</h2>

      <div className="flex gap-2 mb-4">
        <input
          type="text"
          value={newTodo}
          onChange={(e) => setNewTodo(e.target.value)}
          onKeyPress={(e) => e.key === "Enter" && addTodo()}
          placeholder="Add a new todo..."
          className="flex-1 px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
        <button
          onClick={addTodo}
          className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
        >
          Add
        </button>
      </div>

      <ul className="space-y-2">
        {todos.map((todo) => (
          <li
            key={todo.id}
            className={`flex items-center justify-between p-3 rounded border ${
              todo.completed
                ? "bg-gray-50 border-gray-200"
                : "bg-white border-gray-300"
            }`}
          >
            <div className="flex items-center">
              <input
                type="checkbox"
                checked={todo.completed}
                onChange={() => toggleTodo(todo.id)}
                className="mr-3"
              />
              <span
                className={
                  todo.completed
                    ? "line-through text-gray-500"
                    : "text-gray-900"
                }
              >
                {todo.text}
              </span>
            </div>
            <button
              onClick={() => deleteTodo(todo.id)}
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

## Lifting State Up

When multiple components need to share state, lift it up to their common parent.

```tsx
// Parent component manages shared state
const TodoApp = () => {
  const [todos, setTodos] = useState([
    { id: 1, text: "Learn React", completed: false },
    { id: 2, text: "Build a project", completed: false },
  ]);

  const addTodo = (text: string) => {
    setTodos((prev) => [
      ...prev,
      {
        id: Date.now(),
        text,
        completed: false,
      },
    ]);
  };

  const toggleTodo = (id: number) => {
    setTodos((prev) =>
      prev.map((todo) =>
        todo.id === id ? { ...todo, completed: !todo.completed } : todo
      )
    );
  };

  const deleteTodo = (id: number) => {
    setTodos((prev) => prev.filter((todo) => todo.id !== id));
  };

  return (
    <div className="p-6 bg-gray-50 min-h-screen">
      <div className="max-w-2xl mx-auto">
        <h1 className="text-3xl font-bold text-center mb-8">Todo App</h1>

        <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
          <AddTodoForm onAdd={addTodo} />
          <TodoList todos={todos} onToggle={toggleTodo} onDelete={deleteTodo} />
        </div>
      </div>
    </div>
  );
};

// Child component for adding todos
const AddTodoForm = ({ onAdd }: { onAdd: (text: string) => void }) => {
  const [text, setText] = useState("");

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    if (text.trim()) {
      onAdd(text.trim());
      setText("");
    }
  };

  return (
    <div className="bg-white rounded-lg shadow p-6">
      <h2 className="text-xl font-bold mb-4">Add Todo</h2>
      <form onSubmit={handleSubmit}>
        <div className="flex gap-2">
          <input
            type="text"
            value={text}
            onChange={(e) => setText(e.target.value)}
            placeholder="What needs to be done?"
            className="flex-1 px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
          <button
            type="submit"
            className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
          >
            Add
          </button>
        </div>
      </form>
    </div>
  );
};

// Child component for displaying todos
const TodoList = ({
  todos,
  onToggle,
  onDelete,
}: {
  todos: Array<{ id: number; text: string; completed: boolean }>;
  onToggle: (id: number) => void;
  onDelete: (id: number) => void;
}) => {
  return (
    <div className="bg-white rounded-lg shadow p-6">
      <h2 className="text-xl font-bold mb-4">Todos ({todos.length})</h2>

      {todos.length === 0 ? (
        <p className="text-gray-500 text-center py-8">No todos yet!</p>
      ) : (
        <ul className="space-y-2">
          {todos.map((todo) => (
            <li
              key={todo.id}
              className={`flex items-center justify-between p-3 rounded border ${
                todo.completed
                  ? "bg-gray-50 border-gray-200"
                  : "bg-white border-gray-300"
              }`}
            >
              <div className="flex items-center">
                <input
                  type="checkbox"
                  checked={todo.completed}
                  onChange={() => onToggle(todo.id)}
                  className="mr-3"
                />
                <span
                  className={
                    todo.completed
                      ? "line-through text-gray-500"
                      : "text-gray-900"
                  }
                >
                  {todo.text}
                </span>
              </div>
              <button
                onClick={() => onDelete(todo.id)}
                className="text-red-600 hover:text-red-800 font-bold"
              >
                ×
              </button>
            </li>
          ))}
        </ul>
      )}
    </div>
  );
};
```

---

## Custom Hooks for State

Custom hooks let you extract and reuse stateful logic.

### useLocalStorage Hook

```tsx
const useLocalStorage = (key: string, initialValue: any) => {
  const [storedValue, setStoredValue] = useState(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      return initialValue;
    }
  });

  const setValue = (value: any) => {
    try {
      setStoredValue(value);
      window.localStorage.setItem(key, JSON.stringify(value));
    } catch (error) {
      console.error("Error saving to localStorage:", error);
    }
  };

  return [storedValue, setValue];
};

// Usage
const Settings = () => {
  const [theme, setTheme] = useLocalStorage("theme", "light");
  const [language, setLanguage] = useLocalStorage("language", "en");

  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">Settings</h2>

      <div className="space-y-4">
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Theme
          </label>
          <select
            value={theme}
            onChange={(e) => setTheme(e.target.value)}
            className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
          >
            <option value="light">Light</option>
            <option value="dark">Dark</option>
          </select>
        </div>

        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Language
          </label>
          <select
            value={language}
            onChange={(e) => setLanguage(e.target.value)}
            className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
          >
            <option value="en">English</option>
            <option value="es">Spanish</option>
            <option value="fr">French</option>
          </select>
        </div>

        <div className="p-4 bg-gray-50 rounded">
          <h3 className="font-semibold mb-2">Current Settings:</h3>
          <p>Theme: {theme}</p>
          <p>Language: {language}</p>
        </div>
      </div>
    </div>
  );
};
```

### useCounter Hook

```tsx
const useCounter = (initialValue: number = 0) => {
  const [count, setCount] = useState(initialValue);

  const increment = () => setCount((prev) => prev + 1);
  const decrement = () => setCount((prev) => prev - 1);
  const reset = () => setCount(initialValue);
  const setValue = (value: number) => setCount(value);

  return {
    count,
    increment,
    decrement,
    reset,
    setValue,
  };
};

// Usage
const CounterWithCustomHook = () => {
  const { count, increment, decrement, reset } = useCounter(0);

  return (
    <div className="p-6 bg-white rounded-lg shadow text-center">
      <h2 className="text-xl font-bold mb-4">Custom Hook Counter</h2>
      <p className="text-4xl font-bold text-blue-600 mb-4">{count}</p>

      <div className="space-x-2">
        <button
          onClick={decrement}
          className="px-4 py-2 bg-red-600 text-white rounded hover:bg-red-700"
        >
          -
        </button>
        <button
          onClick={reset}
          className="px-4 py-2 bg-gray-600 text-white rounded hover:bg-gray-700"
        >
          Reset
        </button>
        <button
          onClick={increment}
          className="px-4 py-2 bg-green-600 text-white rounded hover:bg-green-700"
        >
          +
        </button>
      </div>
    </div>
  );
};
```

---

## State Management Best Practices

### 1. Keep State Close to Where It's Used

```tsx
// Good: State is local to the component that needs it
const UserAvatar = ({ userId }: { userId: number }) => {
  const [avatar, setAvatar] = useState(null);

  useEffect(() => {
    // Fetch avatar for this specific user
  }, [userId]);

  return <img src={avatar} alt="User avatar" />;
};

// Avoid: Lifting state too high
const App = () => {
  const [allUserAvatars, setAllUserAvatars] = useState({});
  // This state is used by many components that don't need it
};
```

### 2. Use Functional Updates

```tsx
// Good: Functional update
const increment = () => setCount((prev) => prev + 1);

// Avoid: Direct state reference
const increment = () => setCount(count + 1);
```

### 3. Batch Related State Updates

```tsx
// Good: Single state object for related data
const [user, setUser] = useState({
  name: "",
  email: "",
  age: 0,
});

// Avoid: Multiple separate states for related data
const [name, setName] = useState("");
const [email, setEmail] = useState("");
const [age, setAge] = useState(0);
```

### 4. Use useEffect Dependencies Correctly

```tsx
// Good: Specific dependencies
useEffect(() => {
  fetchUser(userId);
}, [userId]);

// Avoid: Missing dependencies
useEffect(() => {
  fetchUser(userId); // userId not in deps array
}, []);
```

---

## Project: Todo App with Persistence

Let's build a complete todo app with local storage persistence:

```tsx
// types/Todo.ts
export interface Todo {
  id: string;
  text: string;
  completed: boolean;
  createdAt: Date;
}

// hooks/useTodos.ts
import { useState, useEffect } from "react";
import { Todo } from "../types/Todo";

export const useTodos = () => {
  const [todos, setTodos] = useState<Todo[]>([]);

  // Load todos from localStorage on mount
  useEffect(() => {
    const savedTodos = localStorage.getItem("todos");
    if (savedTodos) {
      try {
        const parsedTodos = JSON.parse(savedTodos).map((todo: any) => ({
          ...todo,
          createdAt: new Date(todo.createdAt),
        }));
        setTodos(parsedTodos);
      } catch (error) {
        console.error("Error loading todos:", error);
      }
    }
  }, []);

  // Save todos to localStorage whenever todos change
  useEffect(() => {
    localStorage.setItem("todos", JSON.stringify(todos));
  }, [todos]);

  const addTodo = (text: string) => {
    const newTodo: Todo = {
      id: Date.now().toString(),
      text: text.trim(),
      completed: false,
      createdAt: new Date(),
    };
    setTodos((prev) => [...prev, newTodo]);
  };

  const toggleTodo = (id: string) => {
    setTodos((prev) =>
      prev.map((todo) =>
        todo.id === id ? { ...todo, completed: !todo.completed } : todo
      )
    );
  };

  const deleteTodo = (id: string) => {
    setTodos((prev) => prev.filter((todo) => todo.id !== id));
  };

  const clearCompleted = () => {
    setTodos((prev) => prev.filter((todo) => !todo.completed));
  };

  return {
    todos,
    addTodo,
    toggleTodo,
    deleteTodo,
    clearCompleted,
  };
};

// components/TodoApp.tsx
import { useState } from "react";
import { useTodos } from "../hooks/useTodos";

const TodoApp = () => {
  const { todos, addTodo, toggleTodo, deleteTodo, clearCompleted } = useTodos();
  const [filter, setFilter] = useState<"all" | "active" | "completed">("all");
  const [newTodo, setNewTodo] = useState("");

  const filteredTodos = todos.filter((todo) => {
    switch (filter) {
      case "active":
        return !todo.completed;
      case "completed":
        return todo.completed;
      default:
        return true;
    }
  });

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    if (newTodo.trim()) {
      addTodo(newTodo.trim());
      setNewTodo("");
    }
  };

  const completedCount = todos.filter((todo) => todo.completed).length;
  const activeCount = todos.length - completedCount;

  return (
    <div className="min-h-screen bg-gray-50 py-8">
      <div className="max-w-2xl mx-auto px-4">
        <div className="bg-white rounded-lg shadow-lg overflow-hidden">
          {/* Header */}
          <div className="bg-blue-600 text-white p-6">
            <h1 className="text-3xl font-bold text-center">Todo App</h1>
            <p className="text-center text-blue-100 mt-2">
              {activeCount} active, {completedCount} completed
            </p>
          </div>

          {/* Add Todo Form */}
          <form onSubmit={handleSubmit} className="p-6 border-b">
            <div className="flex gap-2">
              <input
                type="text"
                value={newTodo}
                onChange={(e) => setNewTodo(e.target.value)}
                placeholder="What needs to be done?"
                className="flex-1 px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
              />
              <button
                type="submit"
                className="px-6 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors"
              >
                Add
              </button>
            </div>
          </form>

          {/* Filters */}
          <div className="flex border-b">
            {(["all", "active", "completed"] as const).map((filterType) => (
              <button
                key={filterType}
                onClick={() => setFilter(filterType)}
                className={`flex-1 py-3 px-4 text-sm font-medium transition-colors ${
                  filter === filterType
                    ? "bg-blue-50 text-blue-600 border-b-2 border-blue-600"
                    : "text-gray-600 hover:text-gray-900 hover:bg-gray-50"
                }`}
              >
                {filterType.charAt(0).toUpperCase() + filterType.slice(1)}
              </button>
            ))}
          </div>

          {/* Todo List */}
          <div className="max-h-96 overflow-y-auto">
            {filteredTodos.length === 0 ? (
              <div className="p-8 text-center text-gray-500">
                <p className="text-lg">
                  {filter === "all"
                    ? "No todos yet. Add one above!"
                    : `No ${filter} todos.`}
                </p>
              </div>
            ) : (
              <ul className="divide-y divide-gray-200">
                {filteredTodos.map((todo) => (
                  <li key={todo.id} className="p-4 hover:bg-gray-50">
                    <div className="flex items-center justify-between">
                      <div className="flex items-center">
                        <input
                          type="checkbox"
                          checked={todo.completed}
                          onChange={() => toggleTodo(todo.id)}
                          className="h-4 w-4 text-blue-600 rounded focus:ring-blue-500"
                        />
                        <div className="ml-3">
                          <p
                            className={`text-sm ${
                              todo.completed
                                ? "line-through text-gray-500"
                                : "text-gray-900"
                            }`}
                          >
                            {todo.text}
                          </p>
                          <p className="text-xs text-gray-500">
                            {todo.createdAt.toLocaleDateString()}
                          </p>
                        </div>
                      </div>
                      <button
                        onClick={() => deleteTodo(todo.id)}
                        className="text-red-600 hover:text-red-800 font-bold text-lg"
                      >
                        ×
                      </button>
                    </div>
                  </li>
                ))}
              </ul>
            )}
          </div>

          {/* Footer */}
          {completedCount > 0 && (
            <div className="p-4 bg-gray-50 border-t">
              <button
                onClick={clearCompleted}
                className="w-full py-2 px-4 text-sm text-red-600 hover:text-red-800 font-medium"
              >
                Clear {completedCount} completed todo
                {completedCount !== 1 ? "s" : ""}
              </button>
            </div>
          )}
        </div>
      </div>
    </div>
  );
};

export default TodoApp;
```

---

## Exercises

### Exercise 1: Simple Counter (Beginner)

**Goal:** Create a basic counter with + and - buttons.

**Step-by-step instructions:**

1. Create a new component called `MyCounter`
2. Use `useState` to track a number (start with 0)
3. Add two buttons: one to increase (+1) and one to decrease (-1)
4. Display the current count
5. Add a "Reset" button that sets the count back to 0

**Hint:** You can use the SimpleCounter example from earlier as a starting point!

### Exercise 2: Name Greeter (Beginner)

**Goal:** Create a form that greets the user by name.

**Step-by-step instructions:**

1. Create a component called `NameGreeter`
2. Use `useState` to track a name (start with empty string)
3. Add an input field where users can type their name
4. Display "Hello, [name]!" below the input
5. If no name is entered, show "Hello, stranger!"

### Exercise 3: Todo List (Intermediate)

**Goal:** Build a simple todo list.

**Step-by-step instructions:**

1. Create a component called `TodoList`
2. Use `useState` to track an array of todos (start with empty array)
3. Add an input field and "Add" button to add new todos
4. Display the list of todos
5. Add a checkbox to each todo to mark it as complete
6. Add a delete button (×) to remove todos

**Hint:** Each todo should be an object with `id`, `text`, and `completed` properties.

### Exercise 4: Theme Switcher (Intermediate)

**Goal:** Create a simple theme switcher.

**Step-by-step instructions:**

1. Create a component called `ThemeSwitcher`
2. Use `useState` to track the current theme ("light" or "dark")
3. Add a button to toggle between light and dark themes
4. Change the background color based on the theme
5. Use `useEffect` to save the theme to localStorage
6. Load the saved theme when the component first loads

### Exercise 5: Timer (Advanced)

**Goal:** Create a countdown timer.

**Step-by-step instructions:**

1. Create a component called `CountdownTimer`
2. Use `useState` to track the remaining time (start with 60 seconds)
3. Use `useEffect` to create a timer that decreases the count every second
4. Add buttons to start, pause, and reset the timer
5. When the timer reaches 0, show an alert
6. Make sure to clean up the timer when the component is removed

**Hint:** You'll need to use `useEffect` with cleanup to manage the timer.

---

## Exercise Solutions (Don't peek until you try!)

<details>
<summary>Click to see Exercise 1 Solution</summary>

```tsx
const MyCounter = () => {
  const [count, setCount] = useState(0);

  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">My Counter</h2>
      <p className="text-2xl font-bold mb-4">Count: {count}</p>

      <div className="space-x-2">
        <button
          onClick={() => setCount(count - 1)}
          className="px-4 py-2 bg-red-600 text-white rounded"
        >
          -
        </button>
        <button
          onClick={() => setCount(0)}
          className="px-4 py-2 bg-gray-600 text-white rounded"
        >
          Reset
        </button>
        <button
          onClick={() => setCount(count + 1)}
          className="px-4 py-2 bg-green-600 text-white rounded"
        >
          +
        </button>
      </div>
    </div>
  );
};
```

</details>

<details>
<summary>Click to see Exercise 2 Solution</summary>

```tsx
const NameGreeter = () => {
  const [name, setName] = useState("");

  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">Name Greeter</h2>

      <input
        type="text"
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="Enter your name"
        className="w-full px-3 py-2 border border-gray-300 rounded mb-4"
      />

      <p className="text-lg">{name ? `Hello, ${name}!` : "Hello, stranger!"}</p>
    </div>
  );
};
```

</details>

---

## Key Takeaways

### 🎯 What You've Learned

1. **State** = Data that can change and makes your UI update
2. **useState** = React's way to give components memory
3. **useEffect** = React's way to do things when something changes
4. **Props vs State** = Props come from outside, State is managed inside
5. **Common Mistakes** = Always import useState, use setter functions, provide initial values

### 🧠 Mental Models

**Think of State like:**

- A notebook where your component writes down important information
- A light switch that remembers if it's on or off
- A shopping cart that remembers what you've added

**Think of useEffect like:**

- A helper that watches for changes and does tasks
- A timer that runs code at specific times
- A cleanup crew that tidies up when you're done

### ✅ Beginner Checklist

Before moving to the next lesson, make sure you can:

- [ ] Create state with `useState`
- [ ] Update state with setter functions
- [ ] Use state values in your JSX
- [ ] Handle form inputs with state
- [ ] Fix common state mistakes
- [ ] Use `useEffect` for simple tasks

### 🚀 Next Steps

You're now ready to:

- Build interactive forms and components
- Create dynamic user interfaces
- Handle user input and events
- Manage data that changes over time

**Remember:** State management is the heart of interactive React applications. Take your time to practice these concepts - they're the foundation of everything else you'll build!

---

**Next Steps:** In the next chapter, we'll explore useEffect and side effects in more detail.
