# Day 10 — Classes & Prototypes

## 🎯 What You'll Learn Today

- What classes are and how to create them
- How to create objects from classes (instances)
- How to add methods and properties to classes
- How inheritance works in JavaScript
- How JavaScript's prototype system works under the hood

## 📚 The Big Picture

Yesterday you learned about asynchronous programming. Today you'll learn about classes and prototypes - how to create reusable blueprints for objects. Think of classes like cookie cutters: you create one cutter (class) and use it to make many cookies (objects) that all have the same shape but can have different decorations.

## 🔍 Step-by-Step Learning

### What Are Classes?

Classes are blueprints for creating objects. They define what properties and methods an object should have. In JavaScript, classes are a modern way to work with the underlying prototype system.

**Real-world analogy:** A car factory

- The factory blueprint (class) defines how to make cars
- Each car (object) made from the blueprint has the same structure
- But each car can have different colors, models, etc. (different property values)

## 🏗️ Creating Classes

### Basic Class Definition

```javascript
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  greet() {
    return `Hello, my name is ${this.name} and I am ${this.age} years old.`;
  }

  haveBirthday() {
    this.age++;
    return `Happy birthday! I am now ${this.age} years old.`;
  }
}

// Create instances (objects) from the class
let person1 = new Person("Sarah", 25);
let person2 = new Person("Mike", 30);

console.log(person1.greet()); // "Hello, my name is Sarah and I am 25 years old."
console.log(person2.greet()); // "Hello, my name is Mike and I am 30 years old."

person1.haveBirthday();
console.log(person1.greet()); // "Hello, my name is Sarah and I am 26 years old."
```

### Class with More Methods

```javascript
class BankAccount {
  constructor(accountNumber, initialBalance = 0) {
    this.accountNumber = accountNumber;
    this.balance = initialBalance;
    this.transactions = [];
  }

  deposit(amount) {
    if (amount > 0) {
      this.balance += amount;
      this.transactions.push({
        type: "deposit",
        amount: amount,
        date: new Date(),
      });
      return `Deposited $${amount}. New balance: $${this.balance}`;
    } else {
      return "Deposit amount must be positive";
    }
  }

  withdraw(amount) {
    if (amount > 0 && amount <= this.balance) {
      this.balance -= amount;
      this.transactions.push({
        type: "withdrawal",
        amount: amount,
        date: new Date(),
      });
      return `Withdrew $${amount}. New balance: $${this.balance}`;
    } else if (amount > this.balance) {
      return "Insufficient funds";
    } else {
      return "Withdrawal amount must be positive";
    }
  }

  getBalance() {
    return this.balance;
  }

  getTransactionHistory() {
    return this.transactions;
  }
}

// Create a bank account
let account = new BankAccount("123456", 1000);
console.log(account.deposit(500)); // "Deposited $500. New balance: $1500"
console.log(account.withdraw(200)); // "Withdrew $200. New balance: $1300"
console.log(account.getBalance()); // 1300
```

## 🔄 Inheritance

Inheritance allows one class to inherit properties and methods from another class.

### Basic Inheritance

```javascript
// Parent class
class Animal {
  constructor(name, species) {
    this.name = name;
    this.species = species;
  }

  speak() {
    return `${this.name} makes a sound`;
  }

  eat() {
    return `${this.name} is eating`;
  }
}

// Child class that inherits from Animal
class Dog extends Animal {
  constructor(name, breed) {
    super(name, "Dog"); // Call parent constructor
    this.breed = breed;
  }

  speak() {
    return `${this.name} barks!`;
  }

  fetch() {
    return `${this.name} is fetching the ball`;
  }
}

// Another child class
class Cat extends Animal {
  constructor(name, color) {
    super(name, "Cat");
    this.color = color;
  }

  speak() {
    return `${this.name} meows!`;
  }

  climb() {
    return `${this.name} is climbing the tree`;
  }
}

// Create instances
let dog = new Dog("Buddy", "Golden Retriever");
let cat = new Cat("Whiskers", "Orange");

console.log(dog.speak()); // "Buddy barks!"
console.log(cat.speak()); // "Whiskers meows!"
console.log(dog.eat()); // "Buddy is eating" (inherited method)
console.log(cat.climb()); // "Whiskers is climbing the tree"
```

### More Complex Inheritance

```javascript
class Vehicle {
  constructor(make, model, year) {
    this.make = make;
    this.model = model;
    this.year = year;
    this.isRunning = false;
  }

  start() {
    this.isRunning = true;
    return `${this.make} ${this.model} is now running`;
  }

  stop() {
    this.isRunning = false;
    return `${this.make} ${this.model} has stopped`;
  }

  getInfo() {
    return `${this.year} ${this.make} ${this.model}`;
  }
}

class Car extends Vehicle {
  constructor(make, model, year, doors) {
    super(make, model, year);
    this.doors = doors;
    this.fuelLevel = 100;
  }

  drive() {
    if (this.isRunning) {
      this.fuelLevel -= 10;
      return `Driving the ${this.getInfo()}. Fuel level: ${this.fuelLevel}%`;
    } else {
      return "Start the car first!";
    }
  }

  refuel() {
    this.fuelLevel = 100;
    return "Car has been refueled";
  }
}

class Motorcycle extends Vehicle {
  constructor(make, model, year, hasWindshield) {
    super(make, model, year);
    this.hasWindshield = hasWindshield;
  }

  wheelie() {
    if (this.isRunning) {
      return `${this.getInfo()} is doing a wheelie!`;
    } else {
      return "Start the motorcycle first!";
    }
  }
}

// Create instances
let car = new Car("Toyota", "Camry", 2023, 4);
let motorcycle = new Motorcycle("Honda", "CBR600", 2023, true);

console.log(car.start()); // "Toyota Camry is now running"
console.log(car.drive()); // "Driving the 2023 Toyota Camry. Fuel level: 90%"
console.log(motorcycle.start()); // "Honda CBR600 is now running"
console.log(motorcycle.wheelie()); // "2023 Honda CBR600 is doing a wheelie!"
```

## 🔧 Static Methods and Properties

Static methods and properties belong to the class itself, not to instances of the class.

```javascript
class MathUtils {
  static PI = 3.14159;

  static add(a, b) {
    return a + b;
  }

  static multiply(a, b) {
    return a * b;
  }

  static circleArea(radius) {
    return this.PI * radius * radius;
  }
}

// Use static methods without creating an instance
console.log(MathUtils.add(5, 3)); // 8
console.log(MathUtils.multiply(4, 7)); // 28
console.log(MathUtils.circleArea(5)); // 78.53975
console.log(MathUtils.PI); // 3.14159
```

## 🎭 Understanding Prototypes

JavaScript uses prototypes under the hood. Classes are syntactic sugar over the prototype system.

### Prototype vs Class

```javascript
// Using prototypes (old way)
function Person(name, age) {
  this.name = name;
  this.age = age;
}

Person.prototype.greet = function () {
  return `Hello, my name is ${this.name}`;
};

Person.prototype.haveBirthday = function () {
  this.age++;
};

// Using classes (new way)
class PersonClass {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  greet() {
    return `Hello, my name is ${this.name}`;
  }

  haveBirthday() {
    this.age++;
  }
}

// Both work the same way
let person1 = new Person("John", 25);
let person2 = new PersonClass("Jane", 30);

console.log(person1.greet()); // "Hello, my name is John"
console.log(person2.greet()); // "Hello, my name is Jane"
```

## 💻 Task: User Management System

Create a `User` class with methods for login/logout and user management.

### Step 1: Understanding the Task

We want to create:

1. A User class with properties like name, email, and login status
2. Methods for login, logout, and user management
3. A system to track multiple users
4. A simple interface to interact with users

### Step 2: Planning Your Approach

1. Create a User class with constructor and methods
2. Create a UserManager class to handle multiple users
3. Add methods for user operations
4. Create a simple interface to test the system

### Step 3: User Class

```javascript
class User {
  constructor(name, email, password) {
    this.name = name;
    this.email = email;
    this.password = password; // In real apps, this would be hashed
    this.isLoggedIn = false;
    this.loginAttempts = 0;
    this.isLocked = false;
    this.createdAt = new Date();
  }

  login(enteredPassword) {
    if (this.isLocked) {
      return "Account is locked due to too many failed attempts";
    }

    if (enteredPassword === this.password) {
      this.isLoggedIn = true;
      this.loginAttempts = 0; // Reset attempts on successful login
      return `Welcome back, ${this.name}!`;
    } else {
      this.loginAttempts++;
      if (this.loginAttempts >= 3) {
        this.isLocked = true;
        return "Account locked due to too many failed attempts";
      }
      return `Invalid password. ${3 - this.loginAttempts} attempts remaining`;
    }
  }

  logout() {
    if (this.isLoggedIn) {
      this.isLoggedIn = false;
      return `Goodbye, ${this.name}!`;
    } else {
      return "You are not logged in";
    }
  }

  getProfile() {
    return {
      name: this.name,
      email: this.email,
      isLoggedIn: this.isLoggedIn,
      isLocked: this.isLocked,
      createdAt: this.createdAt,
    };
  }

  updatePassword(oldPassword, newPassword) {
    if (this.isLoggedIn && oldPassword === this.password) {
      this.password = newPassword;
      return "Password updated successfully";
    } else if (!this.isLoggedIn) {
      return "You must be logged in to change your password";
    } else {
      return "Current password is incorrect";
    }
  }

  unlock() {
    this.isLocked = false;
    this.loginAttempts = 0;
    return "Account unlocked";
  }
}
```

### Step 4: UserManager Class

```javascript
class UserManager {
  constructor() {
    this.users = [];
    this.currentUser = null;
  }

  registerUser(name, email, password) {
    // Check if user already exists
    let existingUser = this.users.find((user) => user.email === email);
    if (existingUser) {
      return "User with this email already exists";
    }

    // Create new user
    let newUser = new User(name, email, password);
    this.users.push(newUser);
    return `User ${name} registered successfully`;
  }

  loginUser(email, password) {
    let user = this.users.find((user) => user.email === email);
    if (!user) {
      return "User not found";
    }

    let result = user.login(password);
    if (user.isLoggedIn) {
      this.currentUser = user;
    }
    return result;
  }

  logoutCurrentUser() {
    if (this.currentUser) {
      let result = this.currentUser.logout();
      this.currentUser = null;
      return result;
    } else {
      return "No user is currently logged in";
    }
  }

  getCurrentUser() {
    return this.currentUser ? this.currentUser.getProfile() : null;
  }

  getAllUsers() {
    return this.users.map((user) => user.getProfile());
  }

  findUserByEmail(email) {
    return this.users.find((user) => user.email === email);
  }

  unlockUser(email) {
    let user = this.findUserByEmail(email);
    if (user) {
      return user.unlock();
    } else {
      return "User not found";
    }
  }
}
```

### Step 5: Testing the System

```javascript
// Create a user manager
let userManager = new UserManager();

// Test the system
console.log("=== User Management System Test ===");

// Register users
console.log(
  userManager.registerUser("John Doe", "john@example.com", "password123")
);
console.log(
  userManager.registerUser("Jane Smith", "jane@example.com", "mypassword")
);
console.log(
  userManager.registerUser("Bob Johnson", "bob@example.com", "secret123")
);

// Try to register duplicate user
console.log(
  userManager.registerUser("John Doe", "john@example.com", "password123")
);

// Login attempts
console.log("\n=== Login Tests ===");
console.log(userManager.loginUser("john@example.com", "wrongpassword"));
console.log(userManager.loginUser("john@example.com", "password123"));

// Check current user
console.log("\nCurrent user:", userManager.getCurrentUser());

// Try to login another user
console.log(userManager.loginUser("jane@example.com", "mypassword"));

// Logout
console.log(userManager.logoutCurrentUser());

// Show all users
console.log("\nAll users:", userManager.getAllUsers());

// Test account locking
console.log("\n=== Account Locking Test ===");
let user = userManager.findUserByEmail("bob@example.com");
console.log(user.login("wrong1"));
console.log(user.login("wrong2"));
console.log(user.login("wrong3")); // Should lock account
console.log(user.login("secret123")); // Should fail because locked

// Unlock account
console.log(userManager.unlockUser("bob@example.com"));
console.log(user.login("secret123")); // Should work now
```

### Step 6: Bonus Challenges

1. Add email validation to the registration process
2. Add password strength requirements
3. Create a UserSession class to track login sessions
4. Add user roles (admin, regular user) with different permissions
5. Create a method to delete users
6. Add password reset functionality
7. Create a simple HTML interface for the user management system

## 🧠 Reflection

How is `this` context different inside a class?

**Think about:**

- What does `this` refer to in different contexts?
- How does inheritance work in JavaScript?
- What are the benefits of using classes over plain objects?
- When would you use static methods vs instance methods?

**Write your answer here:**

```
[Your reflection goes here - just a few sentences about what you learned]
```

## 📖 Additional Reading

- [MDN: Classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
- [MDN: Inheritance and the prototype chain](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain)
- [MDN: super](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/super)

## ✅ Success Criteria

- [ ] I understand what classes are and how to create them
- [ ] I can create instances from classes using the `new` keyword
- [ ] I can add methods and properties to classes
- [ ] I understand how inheritance works with `extends` and `super`
- [ ] I can use static methods and properties
- [ ] I understand the difference between classes and prototypes
- [ ] I understand how `this` works in different contexts
- [ ] I successfully created a user management system
- [ ] I can debug class-related issues

## 🎉 Congratulations!

You've completed the JavaScript foundations section! You now have a solid understanding of:

- Variables and scope
- Data types and type conversion
- Functions and arrow functions
- Objects and arrays
- Array methods
- Destructuring and spread operators
- DOM manipulation
- Modules and imports
- Promises and async/await
- Classes and prototypes

Tomorrow we'll start learning TypeScript - a powerful language that adds static typing to JavaScript, making your code more reliable and easier to maintain!
