# Day 27 — useRef & DOM Access

**Focus:** Learning how to directly control HTML elements and store data that doesn't need to update the screen

**What You'll Learn:**

- What the DOM is and why we need to access it
- How `useRef` works and when to use it
- How to make forms more user-friendly with auto-focus
- How to store data that doesn't need to show on screen

**Prerequisites:** You should know about `useState`, `useEffect`, and basic React components from previous days.

**Task:** Build a smart form that automatically focuses inputs and tracks user interactions.

**Reflection:** When should you use `useRef` instead of `useState`?

---

## Table of Contents

1. [What is useRef?](#what-is-useref)
2. [useRef vs useState](#useref-vs-usestate)
3. [Accessing DOM Elements](#accessing-dom-elements)
4. [Focusing Elements](#focusing-elements)
5. [Measuring Elements](#measuring-elements)
6. [Storing Previous Values](#storing-previous-values)
7. [Timer References](#timer-references)
8. [Scroll Position Tracking](#scroll-position-tracking)
9. [Project: Auto-Focus Form](#project-auto-focus-form)
10. [Best Practices](#best-practices)
11. [Exercises](#exercises)

---

## What is the DOM and Why Do We Need useRef?

### Understanding the DOM First

Before we learn about `useRef`, let's understand what the **DOM** is:

- **DOM** = Document Object Model
- It's how your browser represents your HTML elements
- Each HTML element (like `<input>`, `<button>`, `<div>`) becomes a DOM element
- You can think of it as a tree structure of all your HTML elements

**Why do we need to access DOM elements directly?**

- Sometimes React's normal way of handling things isn't enough
- We might need to focus an input, measure an element's size, or scroll to a specific position
- These are things that require direct access to the actual HTML element

### What is useRef?

`useRef` is a React hook that gives you two main abilities:

1. **Store values** that don't need to update the screen when they change
2. **Get direct access** to DOM elements (HTML elements)

Think of `useRef` as a **special box** that can hold any value and doesn't cause the component to re-render when you change what's inside.

### Key Points About useRef

- **Doesn't trigger re-renders** - When you change the value, the screen doesn't update
- **Persists between renders** - Unlike regular variables, the value stays even when the component re-renders
- **Mutable** - You can change the value directly (no setter function needed)
- **Returns an object** with a `current` property that holds your value

### Basic useRef Example

Let's start with a simple example to understand how `useRef` works:

```tsx
import { useRef } from "react";

const BasicRef = () => {
  // Create a ref to store a number
  // The 0 is the initial value
  const countRef = useRef(0);

  const handleClick = () => {
    // Change the value directly (no setter function needed!)
    countRef.current += 1;

    // Log to console to see the value
    console.log("Count is now:", countRef.current);

    // IMPORTANT: This won't cause the component to re-render!
    // The screen won't update to show the new count
  };

  return (
    <div className="p-6 bg-white rounded-lg shadow text-center">
      <h2 className="text-xl font-bold mb-4">useRef Example</h2>
      <p className="mb-4">
        Click the button and check the browser console (F12)
      </p>

      <button
        onClick={handleClick}
        className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
      >
        Increment (Check Console)
      </button>

      <p className="mt-4 text-gray-600">
        The count is stored but doesn't update the UI
      </p>

      {/* This will always show 0 because the component doesn't re-render */}
      <p className="text-sm text-red-600">
        Displayed count: {countRef.current} (always 0!)
      </p>
    </div>
  );
};
```

**What's happening here?**

1. We create a ref with `useRef(0)` - the 0 is the starting value
2. We access the value with `countRef.current`
3. We change the value with `countRef.current += 1`
4. The value changes, but the screen doesn't update because refs don't trigger re-renders

---

## useRef vs useState: When to Use Which?

This is one of the most important concepts to understand! Let's compare them side by side.

### The Key Difference

**useState**: Changes the value AND updates the screen
**useRef**: Changes the value but does NOT update the screen

### useState - For Things That Need to Show on Screen

Use `useState` when you want the user to see changes:

```tsx
import { useState } from "react";

const StateExample = () => {
  // This will show on screen and update when changed
  const [count, setCount] = useState(0);

  const handleClick = () => {
    setCount(count + 1); // This causes a re-render AND updates the screen
  };

  return (
    <div className="p-6 bg-white rounded-lg shadow text-center">
      <h2 className="text-xl font-bold mb-4">useState Example</h2>
      <p className="text-3xl font-bold text-blue-600 mb-4">{count}</p>
      <button
        onClick={handleClick}
        className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
      >
        Increment
      </button>
      <p className="text-sm text-green-600 mt-2">
        ✅ The number on screen updates when you click!
      </p>
    </div>
  );
};
```

### useRef - For Things That Don't Need to Show on Screen

Use `useRef` when you want to store data but don't need the user to see it change:

```tsx
import { useState, useRef } from "react";

const RefExample = () => {
  // This will show on screen and update
  const [renderCount, setRenderCount] = useState(0);

  // This will NOT show on screen when it changes
  const clickCountRef = useRef(0);

  const handleClick = () => {
    // This changes the value but doesn't update the screen
    clickCountRef.current += 1;

    // This changes the value AND updates the screen
    setRenderCount(renderCount + 1);
  };

  return (
    <div className="p-6 bg-white rounded-lg shadow text-center">
      <h2 className="text-xl font-bold mb-4">useRef vs useState</h2>

      <div className="mb-4">
        <p className="mb-2">Render count (useState): {renderCount}</p>
        <p className="mb-4">Click count (useRef): {clickCountRef.current}</p>
      </div>

      <button
        onClick={handleClick}
        className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
      >
        Click Me
      </button>

      <div className="mt-4 text-sm">
        <p className="text-green-600">✅ Render count updates immediately</p>
        <p className="text-red-600">
          ❌ Click count only updates when component re-renders
        </p>
      </div>
    </div>
  );
};
```

### Simple Decision Guide

**Use useState when:**

- ✅ You want the user to see the value change
- ✅ The value affects what's displayed on screen
- ✅ You need the component to re-render when the value changes

**Use useRef when:**

- ✅ You want to store a value that doesn't need to show on screen
- ✅ You need to access DOM elements directly
- ✅ You want to store timers, previous values, or other "behind the scenes" data
- ✅ You want to avoid unnecessary re-renders

### Real-World Examples

**useState examples:**

- User's name in a form
- Number of items in a shopping cart
- Whether a modal is open or closed
- Current page number

**useRef examples:**

- Timer ID (so you can clear it later)
- Reference to an input element (so you can focus it)
- Previous value (to compare with current value)
- Scroll position

---

## Accessing DOM Elements

The most common and useful way to use `useRef` is to get direct access to HTML elements (DOM elements).

### Why Do We Need Direct Access?

Sometimes React's normal way of handling things isn't enough. We might need to:

- Focus an input field automatically
- Get the size of an element
- Scroll to a specific position
- Clear an input field
- Get the current value without using state

### How to Connect a Ref to an Element

To connect a ref to an HTML element, you use the `ref` attribute:

```tsx
import { useRef } from 'react';

const DomAccess = () => {
  // Step 1: Create a ref (starts as null)
  const inputRef = useRef(null);

  const handleClick = () => {
    // Step 3: Access the element through inputRef.current
    console.log("Input value:", inputRef.current.value);
    console.log("Input element:", inputRef.current);

    // You can also do things like:
    // inputRef.current.focus(); // Focus the input
    // inputRef.current.select(); // Select all text
    // inputRef.current.value = ""; // Clear the input
  };

  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">DOM Access</h2>
      <p className="text-gray-600 mb-4">
        Type something in the input, then click the button to see the value in the console.
      </p>

      {/* Step 2: Connect the ref to the input element */}
      <input
        ref={inputRef}  {/* This connects our ref to this input */}
        type="text"
        placeholder="Type something..."
        className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500 mb-4"
      />

      <button
        onClick={handleClick}
        className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
      >
        Get Input Value (Check Console)
      </button>

      <p className="text-sm text-gray-500 mt-2">
        Open browser console (F12) to see the logged values
      </p>
    </div>
  );
};
```

### Step-by-Step Breakdown

1. **Create the ref**: `const inputRef = useRef(null);`
2. **Connect to element**: Add `ref={inputRef}` to your HTML element
3. **Access the element**: Use `inputRef.current` to get the actual HTML element

**Important**: The ref starts as `null` and becomes the actual element after the component renders.

### Multiple Element References

You can create multiple refs to access different elements:

```tsx
import { useRef } from 'react';

const MultipleRefs = () => {
  // Create separate refs for each input
  const nameRef = useRef(null);
  const emailRef = useRef(null);
  const messageRef = useRef(null);

  const handleSubmit = () => {
    // Get values from all inputs using their refs
    const formData = {
      name: nameRef.current.value,
      email: emailRef.current.value,
      message: messageRef.current.value,
    };

    console.log("Form data:", formData);
    alert("Check console for form data");
  };

  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">Multiple Refs</h2>
      <p className="text-gray-600 mb-4">
        Fill out the form and click the button to see all values in the console.
      </p>

      <div className="space-y-4">
        <input
          ref={nameRef}  {/* Each input gets its own ref */}
          type="text"
          placeholder="Your name"
          className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
        />

        <input
          ref={emailRef}  {/* Different ref for email */}
          type="email"
          placeholder="Your email"
          className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
        />

        <textarea
          ref={messageRef}  {/* Different ref for message */}
          placeholder="Your message"
          rows={3}
          className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
        />

        <button
          onClick={handleSubmit}
          className="w-full px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
        >
          Get All Values (Check Console)
        </button>
      </div>
    </div>
  );
};
```

**Key Points:**

- Each element needs its own ref
- You can access each element separately using its ref
- This is useful when you need to get values from multiple inputs without using state

---

## Focusing Elements

One of the most useful features of `useRef` is automatically focusing elements. This makes your forms more user-friendly!

### What is "Focus"?

When an element is "focused", it means:

- The cursor appears in the input field
- The user can start typing immediately
- The element is highlighted (usually with a border or outline)

### Auto-Focus When Component Loads

This is perfect for forms where you want the first input to be ready for typing immediately:

```tsx
import { useRef, useEffect } from 'react';

const AutoFocus = () => {
  // Create a ref for the input
  const inputRef = useRef(null);

  // Use useEffect to focus the input when component first loads
  useEffect(() => {
    // Focus the input when component mounts (first time it appears)
    inputRef.current.focus();
  }, []); // Empty array means this runs only once

  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">Auto-Focus Input</h2>
      <p className="text-gray-600 mb-4">
        This input will be focused automatically when the page loads.
        You can start typing immediately!
      </p>

      <input
        ref={inputRef}  {/* Connect the ref to this input */}
        type="text"
        placeholder="I'm automatically focused!"
        className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
      />

      <p className="text-sm text-green-600 mt-2">
        ✅ The cursor should be blinking in this input when the page loads
      </p>
    </div>
  );
};
```

**How it works:**

1. We create a ref for the input
2. We use `useEffect` with an empty dependency array `[]` to run code only once when the component first loads
3. Inside the effect, we call `inputRef.current.focus()` to focus the input
4. The user can start typing immediately without clicking on the input first

### Auto-Advance to Next Input

This creates a smart form that automatically moves to the next input when the current one is filled:

```tsx
import { useRef } from "react";

const FocusNext = () => {
  // Create refs for each input
  const input1Ref = useRef(null);
  const input2Ref = useRef(null);
  const input3Ref = useRef(null);

  // Function to move focus to the next input
  const focusNext = (currentRef, nextRef) => {
    // Check if current input has 3 or more characters
    if (currentRef.current.value.length >= 3 && nextRef) {
      // Move focus to the next input
      nextRef.current.focus();
    }
  };

  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">Smart Form - Auto-Advance</h2>
      <p className="text-gray-600 mb-4">
        Type 3 characters in any input to automatically move to the next one!
      </p>

      <div className="space-y-4">
        <input
          ref={input1Ref}
          type="text"
          placeholder="First input (type 3+ chars)"
          onChange={() => focusNext(input1Ref, input2Ref)}
          className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
        />

        <input
          ref={input2Ref}
          type="text"
          placeholder="Second input (type 3+ chars)"
          onChange={() => focusNext(input2Ref, input3Ref)}
          className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
        />

        <input
          ref={input3Ref}
          type="text"
          placeholder="Third input (final)"
          className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
      </div>

      <p className="text-sm text-blue-600 mt-4">
        💡 Try typing "abc" in the first input - it should automatically move to
        the second!
      </p>
    </div>
  );
};
```

**How it works:**

1. Each input has its own ref
2. When you type in an input, the `onChange` event fires
3. The `focusNext` function checks if you've typed 3+ characters
4. If yes, it moves focus to the next input automatically
5. This creates a smooth, user-friendly form experience

---

## Measuring Elements

You can use refs to get information about element size and position. This is useful for:

- Creating responsive layouts
- Building custom components that need to know their size
- Animations that depend on element dimensions

### Getting Element Dimensions

```tsx
import { useRef, useState } from 'react';

const MeasureElement = () => {
  // Ref to access the box element
  const boxRef = useRef(null);

  // State to store the measurements (this WILL update the UI)
  const [dimensions, setDimensions] = useState({ width: 0, height: 0 });

  const measureBox = () => {
    // Check if the ref exists (safety check)
    if (boxRef.current) {
      // getBoundingClientRect() gives us size and position information
      const rect = boxRef.current.getBoundingClientRect();

      // Update state with the measurements (rounded to whole numbers)
      setDimensions({
        width: Math.round(rect.width),
        height: Math.round(rect.height),
      });
    }
  };

  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">Measure Element</h2>
      <p className="text-gray-600 mb-4">
        Click the button to measure the blue box below and see its dimensions.
      </p>

      <div className="mb-4">
        <button
          onClick={measureBox}
          className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
        >
          Measure Box
        </button>
      </div>

      {/* The box we want to measure */}
      <div
        ref={boxRef}  {/* Connect ref to this div */}
        className="w-32 h-24 bg-blue-100 border-2 border-blue-300 rounded"
      >
        <p className="text-center text-sm text-blue-800 pt-8">Box</p>
      </div>

      {/* Show measurements only if we've measured something */}
      {dimensions.width > 0 && (
        <div className="mt-4 p-3 bg-gray-100 rounded">
          <p className="text-sm font-medium">Measurements:</p>
          <p className="text-sm">Width: {dimensions.width}px</p>
          <p className="text-sm">Height: {dimensions.height}px</p>
        </div>
      )}
    </div>
  );
};
```

**What's happening here:**

1. We create a ref to access the box element
2. We use state to store the measurements (because we want to show them on screen)
3. When the button is clicked, we call `getBoundingClientRect()` to get size information
4. We update the state with the measurements, which causes the UI to update and show the numbers

**Key method:** `getBoundingClientRect()` returns an object with:

- `width` and `height` - the element's size
- `x`, `y` - the element's position on the page
- `top`, `left`, `right`, `bottom` - position relative to the viewport

---

## Storing Previous Values

Sometimes you need to remember what a value was before it changed. This is perfect for `useRef` because:

- You don't need the UI to update when the previous value changes
- You just need to store it for comparison or other logic

### Why Store Previous Values?

Common use cases:

- Compare current value with previous value
- Detect when something has changed
- Keep track of history
- Implement undo functionality

### Previous Value Tracker

```tsx
import { useState, useRef, useEffect } from "react";

const PreviousValue = () => {
  // State for the current count (this updates the UI)
  const [count, setCount] = useState(0);

  // Ref to store the previous count (this doesn't update the UI)
  const prevCountRef = useRef();

  // This effect runs after every render
  useEffect(() => {
    // Store the current count as the "previous" value
    // This happens AFTER the component renders with the new count
    prevCountRef.current = count;
  }); // No dependency array means this runs after every render

  const increment = () => setCount(count + 1);
  const decrement = () => setCount(count - 1);

  return (
    <div className="p-6 bg-white rounded-lg shadow text-center">
      <h2 className="text-xl font-bold mb-4">Previous Value Tracker</h2>
      <p className="text-gray-600 mb-4">
        Click the buttons to change the count and see the previous value.
      </p>

      <div className="mb-4">
        <p className="text-2xl font-bold text-blue-600 mb-2">
          Current: {count}
        </p>
        <p className="text-lg text-gray-600">
          Previous:{" "}
          {prevCountRef.current !== undefined ? prevCountRef.current : "None"}
        </p>
      </div>

      <div className="space-x-2">
        <button
          onClick={decrement}
          className="px-4 py-2 bg-red-600 text-white rounded hover:bg-red-700"
        >
          - (Decrease)
        </button>
        <button
          onClick={increment}
          className="px-4 py-2 bg-green-600 text-white rounded hover:bg-green-700"
        >
          + (Increase)
        </button>
      </div>

      <p className="text-sm text-gray-500 mt-4">
        💡 Notice how the "Previous" value is always one step behind the
        "Current" value
      </p>
    </div>
  );
};
```

**How it works:**

1. When you click a button, `setCount` updates the state
2. The component re-renders with the new count
3. After the render, `useEffect` runs and stores the current count in the ref
4. The ref now holds the "previous" value for the next render
5. This creates a one-step delay, which is exactly what we want for tracking previous values

**Important:** The `useEffect` has no dependency array `[]`, so it runs after every render, not just once.

---

## Timer References

Refs are perfect for storing timer IDs that need to be cleared later. This is a common pattern in React!

### Why Use Refs for Timers?

When you create a timer with `setInterval()`, it returns an ID that you need to store so you can stop the timer later with `clearInterval()`.

**Why not use state for the timer ID?**

- The timer ID doesn't need to show on screen
- We don't want the component to re-render every time we store the timer ID
- Refs are perfect for this "behind the scenes" data

### Timer with Cleanup

```tsx
import { useState, useRef, useEffect } from "react";

const TimerWithRef = () => {
  // State for the timer display (this updates the UI)
  const [seconds, setSeconds] = useState(0);
  const [isRunning, setIsRunning] = useState(false);

  // Ref to store the timer ID (this doesn't update the UI)
  const timerRef = useRef(null);

  const startTimer = () => {
    if (!isRunning) {
      setIsRunning(true);

      // Create a timer that runs every 1000ms (1 second)
      timerRef.current = setInterval(() => {
        setSeconds((prev) => prev + 1);
      }, 1000);
    }
  };

  const stopTimer = () => {
    if (isRunning) {
      setIsRunning(false);

      // Stop the timer using the stored ID
      clearInterval(timerRef.current);
    }
  };

  const resetTimer = () => {
    stopTimer();
    setSeconds(0);
  };

  // Cleanup: Stop timer when component is removed from screen
  useEffect(() => {
    return () => {
      if (timerRef.current) {
        clearInterval(timerRef.current);
      }
    };
  }, []);

  return (
    <div className="p-6 bg-white rounded-lg shadow text-center">
      <h2 className="text-xl font-bold mb-4">Timer with useRef</h2>
      <p className="text-gray-600 mb-4">
        Start the timer and watch it count up. The timer ID is stored in a ref.
      </p>

      <p className="text-4xl font-bold text-blue-600 mb-6">{seconds}s</p>

      <div className="space-x-2">
        <button
          onClick={startTimer}
          disabled={isRunning}
          className="px-4 py-2 bg-green-600 text-white rounded hover:bg-green-700 disabled:bg-gray-400"
        >
          Start
        </button>
        <button
          onClick={stopTimer}
          disabled={!isRunning}
          className="px-4 py-2 bg-red-600 text-white rounded hover:bg-red-700 disabled:bg-gray-400"
        >
          Stop
        </button>
        <button
          onClick={resetTimer}
          className="px-4 py-2 bg-gray-600 text-white rounded hover:bg-gray-700"
        >
          Reset
        </button>
      </div>

      <p className="text-sm text-gray-500 mt-4">
        💡 The timer ID is stored in a ref so we can stop it later
      </p>
    </div>
  );
};
```

**How it works:**

1. When you click "Start", `setInterval()` creates a timer and returns an ID
2. We store this ID in `timerRef.current` (not in state!)
3. The timer runs every second and updates the seconds state
4. When you click "Stop", we use `clearInterval(timerRef.current)` to stop the timer
5. The cleanup function ensures the timer stops if the component is removed

**Key points:**

- `setInterval()` returns a timer ID
- We store this ID in a ref (not state)
- We use `clearInterval()` with the stored ID to stop the timer
- Always clean up timers when the component unmounts

---

## Scroll Position Tracking

You can track scroll position and other scroll-related information using refs. This is useful for:

- Creating "scroll to top" buttons
- Hiding/showing navigation bars based on scroll direction
- Implementing infinite scrolling
- Creating scroll-based animations

### Scroll Tracker

```tsx
import { useState, useRef, useEffect } from "react";

const ScrollTracker = () => {
  // State for values that need to show on screen
  const [scrollY, setScrollY] = useState(0);
  const [scrollDirection, setScrollDirection] = useState("down");

  // Ref to store the previous scroll position (doesn't need to show on screen)
  const lastScrollY = useRef(0);

  useEffect(() => {
    const handleScroll = () => {
      // Get current scroll position
      const currentScrollY = window.scrollY;

      // Update the displayed scroll position
      setScrollY(currentScrollY);

      // Determine scroll direction by comparing with previous position
      if (currentScrollY > lastScrollY.current) {
        setScrollDirection("down");
      } else {
        setScrollDirection("up");
      }

      // Store current position as "previous" for next comparison
      lastScrollY.current = currentScrollY;
    };

    // Listen for scroll events
    window.addEventListener("scroll", handleScroll);

    // Cleanup: Remove the event listener when component unmounts
    return () => window.removeEventListener("scroll", handleScroll);
  }, []);

  return (
    <div className="p-6 bg-white rounded-lg shadow">
      <h2 className="text-xl font-bold mb-4">Scroll Tracker</h2>
      <p className="text-gray-600 mb-4">
        Scroll up and down on this page to see the values change in real-time.
      </p>

      <div className="grid grid-cols-2 gap-4 mb-4">
        <div className="p-4 bg-blue-50 rounded">
          <p className="text-sm text-blue-600 font-medium">Scroll Position</p>
          <p className="text-2xl font-bold text-blue-800">{scrollY}px</p>
        </div>
        <div className="p-4 bg-green-50 rounded">
          <p className="text-sm text-green-600 font-medium">Direction</p>
          <p className="text-2xl font-bold text-green-800 capitalize">
            {scrollDirection}
          </p>
        </div>
      </div>

      <p className="text-gray-600 text-sm mb-4">
        The previous scroll position is stored in a ref to compare with the
        current position.
      </p>

      {/* Add some height to make scrolling possible */}
      <div className="h-32 bg-gray-100 rounded mt-4 flex items-center justify-center">
        <p className="text-gray-600">Scroll up and down to see changes</p>
      </div>
    </div>
  );
};
```

**How it works:**

1. We use state for `scrollY` and `scrollDirection` because we want to show them on screen
2. We use a ref for `lastScrollY` because we just need to store it for comparison
3. The scroll event listener updates the current position and compares it with the previous position
4. We store the current position in the ref so it becomes the "previous" position for the next scroll event
5. This creates a smooth tracking of scroll direction

**Key concepts:**

- `window.scrollY` gives you the current scroll position
- We compare current position with previous position to determine direction
- The ref stores the previous position without causing re-renders
- Always clean up event listeners in the useEffect cleanup function

---

## Project: Auto-Focus Form

Let's build a complete form that demonstrates multiple useRef features:

```tsx
const AutoFocusForm = () => {
  const nameRef = useRef(null);
  const emailRef = useRef(null);
  const phoneRef = useRef(null);
  const messageRef = useRef(null);
  const submitButtonRef = useRef(null);

  const [formData, setFormData] = useState({
    name: "",
    email: "",
    phone: "",
    message: "",
  });
  const [currentField, setCurrentField] = useState("name");

  // Auto-focus first input on mount
  useEffect(() => {
    nameRef.current.focus();
  }, []);

  // Focus next field when current field is complete
  const focusNext = (currentRef, nextRef, fieldName) => {
    if (currentRef.current.value.length >= 2 && nextRef) {
      nextRef.current.focus();
      setCurrentField(fieldName);
    }
  };

  const handleChange = (field, value) => {
    setFormData((prev) => ({ ...prev, [field]: value }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log("Form submitted:", formData);
    alert("Form submitted! Check console.");
  };

  const clearForm = () => {
    setFormData({ name: "", email: "", phone: "", message: "" });
    nameRef.current.focus();
    setCurrentField("name");
  };

  return (
    <div className="max-w-md mx-auto p-6 bg-white rounded-lg shadow">
      <h2 className="text-2xl font-bold mb-6 text-center">Auto-Focus Form</h2>

      <form onSubmit={handleSubmit} className="space-y-4">
        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Name *
          </label>
          <input
            ref={nameRef}
            type="text"
            value={formData.name}
            onChange={(e) => {
              handleChange("name", e.target.value);
              focusNext(nameRef, emailRef, "email");
            }}
            className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            placeholder="Enter your name"
          />
        </div>

        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Email *
          </label>
          <input
            ref={emailRef}
            type="email"
            value={formData.email}
            onChange={(e) => {
              handleChange("email", e.target.value);
              focusNext(emailRef, phoneRef, "phone");
            }}
            className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            placeholder="Enter your email"
          />
        </div>

        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Phone
          </label>
          <input
            ref={phoneRef}
            type="tel"
            value={formData.phone}
            onChange={(e) => {
              handleChange("phone", e.target.value);
              focusNext(phoneRef, messageRef, "message");
            }}
            className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            placeholder="Enter your phone"
          />
        </div>

        <div>
          <label className="block text-sm font-medium text-gray-700 mb-1">
            Message
          </label>
          <textarea
            ref={messageRef}
            value={formData.message}
            onChange={(e) => {
              handleChange("message", e.target.value);
              if (e.target.value.length >= 10) {
                submitButtonRef.current.focus();
                setCurrentField("submit");
              }
            }}
            rows={3}
            className="w-full px-3 py-2 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            placeholder="Enter your message"
          />
        </div>

        <div className="flex space-x-2">
          <button
            ref={submitButtonRef}
            type="submit"
            className="flex-1 px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
          >
            Submit
          </button>
          <button
            type="button"
            onClick={clearForm}
            className="px-4 py-2 bg-gray-600 text-white rounded hover:bg-gray-700"
          >
            Clear
          </button>
        </div>
      </form>

      <div className="mt-4 p-3 bg-gray-50 rounded">
        <p className="text-sm text-gray-600">
          Current field: <span className="font-semibold">{currentField}</span>
        </p>
        <p className="text-xs text-gray-500 mt-1">
          Type 2+ characters to auto-advance to next field
        </p>
      </div>
    </div>
  );
};

export default AutoFocusForm;
```

---

## Common Beginner Mistakes

Let's look at some mistakes beginners often make with `useRef` and how to avoid them:

### Mistake 1: Forgetting to Check if Ref Exists

**❌ Wrong:**

```tsx
const BadExample = () => {
  const inputRef = useRef(null);

  const handleClick = () => {
    // This will crash if the ref is null!
    inputRef.current.focus();
  };

  return <button onClick={handleClick}>Focus Input</button>;
};
```

**✅ Correct:**

```tsx
const GoodExample = () => {
  const inputRef = useRef(null);

  const handleClick = () => {
    // Always check if the ref exists first
    if (inputRef.current) {
      inputRef.current.focus();
    }
  };

  return <button onClick={handleClick}>Focus Input</button>;
};
```

### Mistake 2: Using useRef for Values That Should Update the UI

**❌ Wrong:**

```tsx
const BadExample = () => {
  const countRef = useRef(0);

  const handleClick = () => {
    countRef.current += 1;
    // The UI won't update! The user won't see the new count
  };

  return (
    <div>
      <p>Count: {countRef.current}</p> {/* This will always show 0 */}
      <button onClick={handleClick}>Increment</button>
    </div>
  );
};
```

**✅ Correct:**

```tsx
const GoodExample = () => {
  const [count, setCount] = useState(0);

  const handleClick = () => {
    setCount(count + 1); // This will update the UI
  };

  return (
    <div>
      <p>Count: {count}</p> {/* This will show the actual count */}
      <button onClick={handleClick}>Increment</button>
    </div>
  );
};
```

### Mistake 3: Not Cleaning Up Timers

**❌ Wrong:**

```tsx
const BadExample = () => {
  const timerRef = useRef(null);

  useEffect(() => {
    timerRef.current = setInterval(() => {
      console.log("Timer running");
    }, 1000);

    // Missing cleanup! Timer will keep running even after component is removed
  }, []);

  return <div>Timer Example</div>;
};
```

**✅ Correct:**

```tsx
const GoodExample = () => {
  const timerRef = useRef(null);

  useEffect(() => {
    timerRef.current = setInterval(() => {
      console.log("Timer running");
    }, 1000);

    // Always clean up timers
    return () => {
      if (timerRef.current) {
        clearInterval(timerRef.current);
      }
    };
  }, []);

  return <div>Timer Example</div>;
};
```

### Mistake 4: Trying to Access Ref Before Component Renders

**❌ Wrong:**

```tsx
const BadExample = () => {
  const inputRef = useRef(null);

  // This will crash! The ref is null at this point
  inputRef.current.focus();

  return <input ref={inputRef} />;
};
```

**✅ Correct:**

```tsx
const GoodExample = () => {
  const inputRef = useRef(null);

  useEffect(() => {
    // This runs after the component renders, so the ref is available
    inputRef.current.focus();
  }, []);

  return <input ref={inputRef} />;
};
```

### Mistake 5: Using Refs in Render Logic

**❌ Wrong:**

```tsx
const BadExample = () => {
  const inputRef = useRef(null);

  // Don't do this! Refs shouldn't be used in render logic
  const isFocused = inputRef.current === document.activeElement;

  return <input ref={inputRef} />;
};
```

**✅ Correct:**

```tsx
const GoodExample = () => {
  const inputRef = useRef(null);
  const [isFocused, setIsFocused] = useState(false);

  return (
    <input
      ref={inputRef}
      onFocus={() => setIsFocused(true)}
      onBlur={() => setIsFocused(false)}
    />
  );
};
```

### Quick Checklist to Avoid Mistakes

- ✅ Always check `if (ref.current)` before using a ref
- ✅ Use `useState` for values that need to update the UI
- ✅ Use `useRef` for values that don't need to update the UI
- ✅ Always clean up timers and event listeners
- ✅ Use `useEffect` to access refs after component renders
- ✅ Don't use refs in render logic or conditional statements

---

## Best Practices

### 1. Use useRef for DOM Access

```tsx
// ✅ GOOD: Using ref for DOM access
const inputRef = useRef(null);
<input ref={inputRef} />;

// ❌ BAD: Using state for DOM access
const [inputElement, setInputElement] = useState(null);
```

### 2. Check if Ref Exists Before Using

```tsx
// ✅ GOOD: Check if ref exists
const handleClick = () => {
  if (inputRef.current) {
    inputRef.current.focus();
  }
};

// ❌ BAD: Don't check
const handleClick = () => {
  inputRef.current.focus(); // Could be null!
};
```

### 3. Use useRef for Values That Don't Need Re-renders

```tsx
// ✅ GOOD: Timer ID doesn't need re-render
const timerRef = useRef(null);
timerRef.current = setInterval(() => {}, 1000);

// ❌ BAD: Using state for timer ID
const [timerId, setTimerId] = useState(null);
```

### 4. Clean Up Refs in useEffect

```tsx
// ✅ GOOD: Clean up timers
useEffect(() => {
  return () => {
    if (timerRef.current) {
      clearInterval(timerRef.current);
    }
  };
}, []);
```

### 5. Don't Use Refs for Values That Should Trigger Re-renders

```tsx
// ✅ GOOD: Use state for UI values
const [count, setCount] = useState(0);

// ❌ BAD: Using ref for UI values
const countRef = useRef(0);
// This won't update the UI when changed!
```

---

## Exercises

Practice what you've learned with these beginner-friendly exercises. Start with Exercise 1 and work your way up!

### Exercise 1: Focus Management (Beginner)

Create a form that focuses the next input when you press Enter.

**What you'll learn:** Basic ref usage and keyboard event handling

**Requirements:**

- Three text inputs (Name, Email, Message)
- Press Enter to move to next field
- Focus the last input when the second one is complete

**Hints:**

- Use `onKeyDown` event to detect Enter key
- Create refs for each input: `nameRef`, `emailRef`, `messageRef`
- Use `inputRef.current.focus()` to focus an input
- Check if the key pressed is 'Enter' with `e.key === 'Enter'`

**Starter code:**

```tsx
const FocusForm = () => {
  // Create your refs here
  const nameRef = useRef(null);
  // Add more refs...

  const handleKeyDown = (e, nextRef) => {
    // Check if Enter was pressed
    // Focus the next input
  };

  return (
    <div>
      <input
        ref={nameRef}
        placeholder="Name"
        onKeyDown={(e) => handleKeyDown(e, emailRef)}
      />
      {/* Add more inputs... */}
    </div>
  );
};
```

### Exercise 2: Element Measurer (Beginner)

Build a component that measures any element you click.

**What you'll learn:** Using refs to get element dimensions

**Requirements:**

- Click any element to measure it
- Show width, height, and position
- Display measurements in a tooltip or box

**Hints:**

- Use `onClick` event on elements
- Use `getBoundingClientRect()` to get measurements
- Store measurements in state to display them
- Use a ref to access the clicked element

**Starter code:**

```tsx
const ElementMeasurer = () => {
  const [measurements, setMeasurements] = useState(null);

  const measureElement = (e) => {
    // Get the element that was clicked
    // Use getBoundingClientRect() to get size
    // Update state with measurements
  };

  return (
    <div>
      <div onClick={measureElement}>Click me to measure!</div>
      <div onClick={measureElement}>Or click me!</div>
      {/* Show measurements here */}
    </div>
  );
};
```

### Exercise 3: Scroll to Top (Intermediate)

Create a button that smoothly scrolls to the top of the page.

**What you'll learn:** Scroll position tracking and smooth scrolling

**Requirements:**

- Button appears when scrolled down 200px or more
- Smooth scroll animation to top
- Hide button when at top

**Hints:**

- Use `window.scrollY` to get scroll position
- Use `window.scrollTo({ top: 0, behavior: 'smooth' })` for smooth scrolling
- Use state to show/hide the button
- Use `useEffect` with scroll event listener

**Starter code:**

```tsx
const ScrollToTop = () => {
  const [showButton, setShowButton] = useState(false);

  useEffect(() => {
    const handleScroll = () => {
      // Check if scrolled down enough
      // Update showButton state
    };

    window.addEventListener("scroll", handleScroll);
    return () => window.removeEventListener("scroll", handleScroll);
  }, []);

  const scrollToTop = () => {
    // Scroll to top smoothly
  };

  return (
    <div>
      {/* Your content here */}
      {showButton && <button onClick={scrollToTop}>↑ Back to Top</button>}
    </div>
  );
};
```

### Exercise 4: Input Character Counter (Intermediate)

Build an input with a character counter that changes color.

**What you'll learn:** Combining refs with state for real-time updates

**Requirements:**

- Text input with 100 character limit
- Counter shows remaining characters
- Red when near limit (10 or fewer), green when safe

**Hints:**

- Use state for the input value
- Use `onChange` to update the value
- Calculate remaining characters: `100 - value.length`
- Use conditional styling based on remaining characters

**Starter code:**

```tsx
const CharacterCounter = () => {
  const [value, setValue] = useState("");
  const maxLength = 100;

  const remaining = maxLength - value.length;
  const isNearLimit = remaining <= 10;

  return (
    <div>
      <textarea
        value={value}
        onChange={(e) => setValue(e.target.value)}
        maxLength={maxLength}
        placeholder="Type something..."
      />
      <div className={isNearLimit ? "text-red-500" : "text-green-500"}>
        {remaining} characters remaining
      </div>
    </div>
  );
};
```

### Exercise 5: Timer with Pause (Advanced)

Create a timer that can be paused and resumed.

**What you'll learn:** Complex timer management with refs

**Requirements:**

- Start, pause, resume, reset buttons
- Display current time in MM:SS format
- Store timer state in ref
- Proper cleanup

**Hints:**

- Use state for display time and running status
- Use ref to store timer ID
- Use `setInterval` to update time every second
- Handle different button states (start, pause, resume)

**Starter code:**

```tsx
const Timer = () => {
  const [time, setTime] = useState(0);
  const [isRunning, setIsRunning] = useState(false);
  const timerRef = useRef(null);

  const formatTime = (seconds) => {
    // Convert seconds to MM:SS format
  };

  const startTimer = () => {
    // Start the timer
  };

  const pauseTimer = () => {
    // Pause the timer
  };

  const resetTimer = () => {
    // Reset the timer
  };

  return (
    <div>
      <div>{formatTime(time)}</div>
      <button onClick={startTimer}>Start</button>
      <button onClick={pauseTimer}>Pause</button>
      <button onClick={resetTimer}>Reset</button>
    </div>
  );
};
```

### Exercise Solutions

**Need help?** Here are the solutions:

<details>
<summary>Click to see Exercise 1 Solution</summary>

```tsx
const FocusForm = () => {
  const nameRef = useRef(null);
  const emailRef = useRef(null);
  const messageRef = useRef(null);

  const handleKeyDown = (e, nextRef) => {
    if (e.key === "Enter" && nextRef) {
      nextRef.current.focus();
    }
  };

  return (
    <div className="space-y-4">
      <input
        ref={nameRef}
        placeholder="Name"
        onKeyDown={(e) => handleKeyDown(e, emailRef)}
        className="w-full p-2 border rounded"
      />
      <input
        ref={emailRef}
        placeholder="Email"
        onKeyDown={(e) => handleKeyDown(e, messageRef)}
        className="w-full p-2 border rounded"
      />
      <input
        ref={messageRef}
        placeholder="Message"
        className="w-full p-2 border rounded"
      />
    </div>
  );
};
```

</details>

<details>
<summary>Click to see Exercise 2 Solution</summary>

```tsx
const ElementMeasurer = () => {
  const [measurements, setMeasurements] = useState(null);

  const measureElement = (e) => {
    const rect = e.target.getBoundingClientRect();
    setMeasurements({
      width: Math.round(rect.width),
      height: Math.round(rect.height),
      x: Math.round(rect.x),
      y: Math.round(rect.y),
    });
  };

  return (
    <div>
      <div onClick={measureElement} className="p-4 bg-blue-100 cursor-pointer">
        Click me to measure!
      </div>
      <div onClick={measureElement} className="p-4 bg-green-100 cursor-pointer">
        Or click me!
      </div>

      {measurements && (
        <div className="mt-4 p-4 bg-gray-100 rounded">
          <p>Width: {measurements.width}px</p>
          <p>Height: {measurements.height}px</p>
          <p>X: {measurements.x}px</p>
          <p>Y: {measurements.y}px</p>
        </div>
      )}
    </div>
  );
};
```

</details>

---

## Key Takeaways

Here's what you should remember about `useRef`:

### The Basics

1. **useRef** stores values that don't trigger re-renders when they change
2. **DOM access** is the most common and useful way to use useRef
3. **Always check** if `ref.current` exists before using it
4. **useRef vs useState** - use refs for values that don't need to show on screen

### When to Use useRef

5. **Auto-focus** inputs to improve user experience
6. **Timer management** - store timer IDs so you can stop them later
7. **Previous values** - track what a value was before it changed
8. **Element measurement** - get size and position of elements
9. **Scroll tracking** - monitor scroll position and direction

### Best Practices

10. **Clean up** timers and event listeners in useEffect cleanup
11. **Don't use refs** for values that should update the UI
12. **Use useEffect** to access refs after the component renders
13. **Check for null** before accessing `ref.current`

### Quick Decision Guide

- **Need the UI to update?** → Use `useState`
- **Need to access DOM elements?** → Use `useRef`
- **Need to store data that doesn't affect the screen?** → Use `useRef`
- **Need to store timer IDs, previous values, or other "behind the scenes" data?** → Use `useRef`

### Remember

`useRef` is a powerful tool for DOM manipulation and storing values that don't need to trigger re-renders. It's essential for creating interactive and accessible user interfaces. The key is understanding when you need the UI to update (use state) versus when you just need to store or access data (use refs).

---

**Next Steps:** In the next chapter, we'll explore the Context API for sharing data between components.
