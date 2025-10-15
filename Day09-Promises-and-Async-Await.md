# Day 9 — Promises & Async/Await

## 🎯 What You'll Learn Today

- What asynchronous programming is and why it's important
- How to work with Promises to handle async operations
- How to use async/await for cleaner async code
- How to fetch data from APIs
- How to handle errors in async operations

## 📚 The Big Picture

Yesterday you learned about modules. Today you'll learn about asynchronous programming - how to handle operations that take time to complete, like loading data from the internet. Think of it like ordering food: you place your order (start the operation), do other things while waiting (your code continues), and get your food when it's ready (the operation completes).

## 🔍 Step-by-Step Learning

### What Is Asynchronous Programming?

Asynchronous programming allows your code to continue running while waiting for slow operations to complete. This is important because:

- **Web requests** take time to complete
- **File operations** can be slow
- **User interactions** happen at unpredictable times
- **Your app stays responsive** during these operations

**Real-world analogy:** A restaurant

- You order food (start async operation)
- You can talk to friends while waiting (other code runs)
- Food arrives when ready (callback/result)
- You don't block the entire restaurant (app stays responsive)

## 🔄 Understanding Promises

A Promise represents a value that will be available in the future. It has three states:

- **Pending**: The operation is still running
- **Fulfilled**: The operation completed successfully
- **Rejected**: The operation failed

### Creating a Promise

```javascript
// Simple Promise example
let myPromise = new Promise(function (resolve, reject) {
  // Simulate some work
  setTimeout(function () {
    let success = true; // Change this to false to see rejection

    if (success) {
      resolve("Operation completed successfully!");
    } else {
      reject("Operation failed!");
    }
  }, 2000); // Wait 2 seconds
});

// Using the Promise
myPromise
  .then(function (result) {
    console.log("Success:", result);
  })
  .catch(function (error) {
    console.log("Error:", error);
  });
```

### Promise with Different Scenarios

```javascript
function simulateAsyncOperation(shouldSucceed) {
  return new Promise(function (resolve, reject) {
    setTimeout(function () {
      if (shouldSucceed) {
        resolve("Data loaded successfully!");
      } else {
        reject("Failed to load data!");
      }
    }, 1000);
  });
}

// Test success case
simulateAsyncOperation(true)
  .then(function (result) {
    console.log("Success:", result);
  })
  .catch(function (error) {
    console.log("Error:", error);
  });

// Test failure case
simulateAsyncOperation(false)
  .then(function (result) {
    console.log("Success:", result);
  })
  .catch(function (error) {
    console.log("Error:", error);
  });
```

## ⚡ Async/Await (The Modern Way)

Async/await makes working with Promises much cleaner and easier to read.

### Basic Async/Await

```javascript
async function loadData() {
  try {
    console.log("Starting to load data...");

    let result = await simulateAsyncOperation(true);
    console.log("Data loaded:", result);

    return result;
  } catch (error) {
    console.log("Error loading data:", error);
    throw error; // Re-throw if you want calling code to handle it
  }
}

// Call the async function
loadData()
  .then(function (result) {
    console.log("Final result:", result);
  })
  .catch(function (error) {
    console.log("Final error:", error);
  });
```

### Multiple Async Operations

```javascript
async function loadMultipleData() {
  try {
    console.log("Loading first piece of data...");
    let data1 = await simulateAsyncOperation(true);

    console.log("Loading second piece of data...");
    let data2 = await simulateAsyncOperation(true);

    console.log("Both pieces loaded:", data1, data2);
    return { data1, data2 };
  } catch (error) {
    console.log("Error loading data:", error);
  }
}
```

### Parallel Operations

```javascript
async function loadDataInParallel() {
  try {
    console.log("Starting parallel operations...");

    // Start all operations at the same time
    let promise1 = simulateAsyncOperation(true);
    let promise2 = simulateAsyncOperation(true);
    let promise3 = simulateAsyncOperation(true);

    // Wait for all to complete
    let [result1, result2, result3] = await Promise.all([
      promise1,
      promise2,
      promise3,
    ]);

    console.log("All operations completed:", result1, result2, result3);
    return [result1, result2, result3];
  } catch (error) {
    console.log("One or more operations failed:", error);
  }
}
```

## 🌐 Fetching Data from APIs

### Basic Fetch

```javascript
async function fetchUserData() {
  try {
    console.log("Fetching user data...");

    let response = await fetch("https://jsonplaceholder.typicode.com/users/1");

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }

    let userData = await response.json();
    console.log("User data:", userData);
    return userData;
  } catch (error) {
    console.log("Error fetching user data:", error);
  }
}
```

### Fetch with Error Handling

```javascript
async function fetchPosts() {
  try {
    let response = await fetch("https://jsonplaceholder.typicode.com/posts");

    if (!response.ok) {
      throw new Error(`Failed to fetch posts: ${response.status}`);
    }

    let posts = await response.json();
    console.log(`Fetched ${posts.length} posts`);
    return posts;
  } catch (error) {
    console.error("Error fetching posts:", error);
    return []; // Return empty array on error
  }
}
```

### Multiple API Calls

```javascript
async function fetchUserAndPosts(userId) {
  try {
    // Fetch user and posts in parallel
    let [userResponse, postsResponse] = await Promise.all([
      fetch(`https://jsonplaceholder.typicode.com/users/${userId}`),
      fetch(`https://jsonplaceholder.typicode.com/posts?userId=${userId}`),
    ]);

    if (!userResponse.ok || !postsResponse.ok) {
      throw new Error("Failed to fetch user or posts");
    }

    let [user, posts] = await Promise.all([
      userResponse.json(),
      postsResponse.json(),
    ]);

    return { user, posts };
  } catch (error) {
    console.error("Error fetching user and posts:", error);
    return null;
  }
}
```

## 💻 Task: API Data Fetcher

Fetch posts from `jsonplaceholder.typicode.com` and display titles.

### Step 1: Understanding the Task

We want to:

1. Fetch posts from a fake API
2. Display the post titles on a web page
3. Handle loading states and errors
4. Make it interactive

### Step 2: HTML Structure

Create `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>API Data Fetcher</title>
    <style>
      body {
        font-family: Arial, sans-serif;
        max-width: 800px;
        margin: 0 auto;
        padding: 20px;
      }
      .container {
        background-color: #f5f5f5;
        padding: 20px;
        border-radius: 10px;
      }
      button {
        background-color: #4caf50;
        color: white;
        padding: 10px 20px;
        border: none;
        border-radius: 5px;
        cursor: pointer;
        font-size: 16px;
        margin: 10px 5px;
      }
      button:hover {
        background-color: #45a049;
      }
      button:disabled {
        background-color: #cccccc;
        cursor: not-allowed;
      }
      .loading {
        color: #666;
        font-style: italic;
      }
      .error {
        color: #f44336;
        background-color: #ffebee;
        padding: 10px;
        border-radius: 5px;
        margin: 10px 0;
      }
      .post {
        background-color: white;
        padding: 15px;
        margin: 10px 0;
        border-radius: 5px;
        border-left: 4px solid #4caf50;
      }
      .post-title {
        font-weight: bold;
        color: #333;
        margin-bottom: 5px;
      }
      .post-body {
        color: #666;
        font-size: 14px;
      }
    </style>
  </head>
  <body>
    <div class="container">
      <h1>API Data Fetcher</h1>
      <p>Click the button to fetch posts from the API:</p>

      <button id="fetchBtn">Fetch Posts</button>
      <button id="clearBtn">Clear Posts</button>

      <div id="status"></div>
      <div id="posts"></div>
    </div>

    <script type="module" src="main.js"></script>
  </body>
</html>
```

### Step 3: JavaScript Code

Create `main.js`:

```javascript
// main.js
class PostFetcher {
  constructor() {
    this.fetchBtn = document.getElementById("fetchBtn");
    this.clearBtn = document.getElementById("clearBtn");
    this.status = document.getElementById("status");
    this.posts = document.getElementById("posts");

    this.setupEventListeners();
  }

  setupEventListeners() {
    this.fetchBtn.addEventListener("click", () => this.fetchPosts());
    this.clearBtn.addEventListener("click", () => this.clearPosts());
  }

  async fetchPosts() {
    try {
      this.setLoading(true);
      this.showStatus("Loading posts...", "loading");

      let response = await fetch("https://jsonplaceholder.typicode.com/posts");

      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`);
      }

      let posts = await response.json();
      this.displayPosts(posts);
      this.showStatus(`Successfully loaded ${posts.length} posts!`, "success");
    } catch (error) {
      console.error("Error fetching posts:", error);
      this.showStatus(`Error: ${error.message}`, "error");
    } finally {
      this.setLoading(false);
    }
  }

  displayPosts(posts) {
    this.posts.innerHTML = "";

    // Show first 10 posts
    let postsToShow = posts.slice(0, 10);

    postsToShow.forEach((post, index) => {
      let postElement = this.createPostElement(post, index + 1);
      this.posts.appendChild(postElement);
    });
  }

  createPostElement(post, number) {
    let postDiv = document.createElement("div");
    postDiv.className = "post";

    postDiv.innerHTML = `
      <div class="post-title">${number}. ${post.title}</div>
      <div class="post-body">${post.body}</div>
    `;

    return postDiv;
  }

  showStatus(message, type) {
    this.status.innerHTML = `<div class="${type}">${message}</div>`;
  }

  clearPosts() {
    this.posts.innerHTML = "";
    this.status.innerHTML = "";
  }

  setLoading(isLoading) {
    this.fetchBtn.disabled = isLoading;
    this.fetchBtn.textContent = isLoading ? "Loading..." : "Fetch Posts";
  }
}

// Initialize the app when the page loads
document.addEventListener("DOMContentLoaded", function () {
  new PostFetcher();
});
```

### Step 4: Test Your Application

1. Open `index.html` in your browser
2. Click "Fetch Posts" to load data from the API
3. You should see 10 posts displayed
4. Try clicking "Clear Posts" to remove them
5. Check the browser console for any errors

### Step 5: Bonus Challenges

1. Add a search feature to filter posts by title
2. Add pagination to show posts in batches of 5
3. Fetch user information for each post
4. Add a "Refresh" button that fetches new random posts
5. Save posts to localStorage and load them on page refresh
6. Add error retry functionality

## 🧠 Reflection

What happens when you forget to `await` a Promise?

**Think about:**

- Why is asynchronous programming important for web applications?
- What are the benefits of using async/await over traditional callbacks?
- How do Promises help handle errors in async operations?
- When would you use Promise.all() vs sequential await calls?

**Write your answer here:**

```
[Your reflection goes here - just a few sentences about what you learned]
```

## 📖 Additional Reading

- [MDN: Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- [MDN: async function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
- [MDN: await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/await)
- [MDN: fetch()](https://developer.mozilla.org/en-US/docs/Web/API/fetch)

## ✅ Success Criteria

- [ ] I understand what asynchronous programming is
- [ ] I can create and use Promises
- [ ] I can use async/await for cleaner async code
- [ ] I can fetch data from APIs using fetch()
- [ ] I can handle errors in async operations
- [ ] I understand the difference between sequential and parallel async operations
- [ ] I successfully created an API data fetcher
- [ ] I can debug async code issues
- [ ] I understand when to use Promises vs async/await

## 🎉 Congratulations!

You've learned how to handle asynchronous operations in JavaScript! This is crucial for building modern web applications that interact with servers and APIs. Tomorrow we'll learn about classes and prototypes - how to create reusable object blueprints in JavaScript!
