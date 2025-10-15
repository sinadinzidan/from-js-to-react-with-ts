# Day 11 — TypeScript Setup

## 🎯 What You'll Learn Today

- What TypeScript is and why it's useful
- How to install and set up TypeScript
- How to configure TypeScript with `tsconfig.json`
- How to compile TypeScript to JavaScript
- How to set up a development environment for TypeScript

## 📚 The Big Picture

Yesterday you completed the JavaScript foundations! Today you'll learn about TypeScript - a powerful language that adds static typing to JavaScript. Think of TypeScript like JavaScript with a safety net: it catches errors before your code runs, making your applications more reliable and easier to maintain.

## 🔍 Step-by-Step Learning

### What Is TypeScript?

TypeScript is JavaScript with additional features, most importantly **static typing**. This means you can specify what type of data a variable should hold, and TypeScript will check this for you.

**Real-world analogy:** A recipe with detailed instructions

- JavaScript is like a basic recipe: "Add some flour"
- TypeScript is like a detailed recipe: "Add 2 cups of all-purpose flour"
- The detailed instructions prevent mistakes and make the result more predictable

### Why Use TypeScript?

- **Catch errors early**: Find bugs before your code runs
- **Better code completion**: Your editor can suggest better options
- **Easier refactoring**: Change code with confidence
- **Self-documenting**: Types serve as documentation
- **Team collaboration**: Everyone understands what data should look like

## 🛠️ Installing TypeScript

### Method 1: Install Globally (Recommended for Learning)

```bash
# Install TypeScript globally
npm install -g typescript

# Check if installation worked
tsc --version
```

### Method 2: Install in a Project

```bash
# Create a new project folder
mkdir my-typescript-project
cd my-typescript-project

# Initialize npm (creates package.json)
npm init -y

# Install TypeScript as a dev dependency
npm install --save-dev typescript

# Install TypeScript types for Node.js
npm install --save-dev @types/node
```

## ⚙️ Setting Up TypeScript Configuration

### Create `tsconfig.json`

Create a file called `tsconfig.json` in your project root:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### Understanding `tsconfig.json` Options

```json
{
  "compilerOptions": {
    // What version of JavaScript to compile to
    "target": "ES2020",

    // How modules should be handled
    "module": "commonjs",

    // Where to put compiled JavaScript files
    "outDir": "./dist",

    // Where your TypeScript source files are
    "rootDir": "./src",

    // Enable strict type checking
    "strict": true,

    // Allow importing JSON files
    "resolveJsonModule": true,

    // Skip type checking of declaration files
    "skipLibCheck": true
  },

  // Which files to include
  "include": ["src/**/*"],

  // Which files to exclude
  "exclude": ["node_modules", "dist"]
}
```

## 📁 Project Structure

Set up your project like this:

```
my-typescript-project/
├── src/
│   ├── index.ts
│   └── utils.ts
├── dist/                 (created when you compile)
├── tsconfig.json
└── package.json
```

## ✍️ Your First TypeScript File

### Create `src/index.ts`

```typescript
// src/index.ts
function greet(name: string): string {
  return `Hello, ${name}!`;
}

function add(a: number, b: number): number {
  return a + b;
}

// Test the functions
console.log(greet("TypeScript"));
console.log(add(5, 3));

// This will cause a TypeScript error:
// console.log(add("5", "3")); // Error: Argument of type 'string' is not assignable to parameter of type 'number'
```

### Compile TypeScript to JavaScript

```bash
# Compile all TypeScript files
tsc

# Or compile a specific file
tsc src/index.ts

# Watch for changes and recompile automatically
tsc --watch
```

### Check the Generated JavaScript

After compiling, you'll find `dist/index.js`:

```javascript
// dist/index.js
function greet(name) {
  return `Hello, ${name}!`;
}

function add(a, b) {
  return a + b;
}

// Test the functions
console.log(greet("TypeScript"));
console.log(add(5, 3));
```

## 🔧 Development Tools

### VS Code Setup

1. **Install VS Code** (if you haven't already)
2. **Install TypeScript extension** (usually comes built-in)
3. **Configure settings** (optional):

```json
// .vscode/settings.json
{
  "typescript.preferences.includePackageJsonAutoImports": "on",
  "typescript.suggest.autoImports": true,
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll": true
  }
}
```

### Useful VS Code Extensions

- **TypeScript Importer**: Auto-imports TypeScript modules
- **Prettier**: Code formatting
- **ESLint**: Code linting
- **Auto Rename Tag**: Automatically rename paired HTML/JSX tags

## 🚀 Running TypeScript

### Method 1: Compile Then Run

```bash
# Compile TypeScript to JavaScript
tsc

# Run the compiled JavaScript
node dist/index.js
```

### Method 2: Use ts-node (Development)

```bash
# Install ts-node
npm install --save-dev ts-node

# Run TypeScript directly
npx ts-node src/index.ts
```

### Method 3: Add Scripts to package.json

```json
{
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js",
    "dev": "ts-node src/index.ts",
    "watch": "tsc --watch"
  }
}
```

Then run:

```bash
npm run build    # Compile TypeScript
npm start        # Run compiled JavaScript
npm run dev      # Run TypeScript directly
npm run watch    # Watch for changes
```

## 💻 Task: TypeScript Setup and First Program

Install TS, initialize `tsconfig.json`, and compile a simple `.ts` file.

### Step 1: Understanding the Task

We want to:

1. Set up a TypeScript development environment
2. Create a simple TypeScript program
3. Configure TypeScript compilation
4. Test the setup by running our program

### Step 2: Project Setup

```bash
# Create project directory
mkdir typescript-hello-world
cd typescript-hello-world

# Initialize npm
npm init -y

# Install TypeScript
npm install --save-dev typescript @types/node

# Install ts-node for development
npm install --save-dev ts-node
```

### Step 3: Create TypeScript Configuration

Create `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### Step 4: Create Source Files

Create `src/index.ts`:

```typescript
// src/index.ts
interface Person {
  name: string;
  age: number;
  email: string;
}

class Student {
  private name: string;
  private age: number;
  private email: string;
  private courses: string[];

  constructor(name: string, age: number, email: string) {
    this.name = name;
    this.age = age;
    this.email = email;
    this.courses = [];
  }

  public addCourse(course: string): void {
    this.courses.push(course);
  }

  public getInfo(): string {
    return `Student: ${this.name}, Age: ${this.age}, Email: ${this.email}`;
  }

  public getCourses(): string[] {
    return [...this.courses]; // Return a copy
  }
}

function createStudent(person: Person): Student {
  return new Student(person.name, person.age, person.email);
}

// Test the code
const person: Person = {
  name: "Alice Johnson",
  age: 20,
  email: "alice@university.edu",
};

const student = createStudent(person);
student.addCourse("Computer Science 101");
student.addCourse("Mathematics 201");

console.log(student.getInfo());
console.log("Courses:", student.getCourses());

// This will cause TypeScript errors (uncomment to see):
// student.addCourse(123); // Error: Argument of type 'number' is not assignable to parameter of type 'string'
// student.name = "Bob"; // Error: Property 'name' is private
```

### Step 5: Add Package Scripts

Update `package.json`:

```json
{
  "name": "typescript-hello-world",
  "version": "1.0.0",
  "description": "A simple TypeScript project",
  "main": "dist/index.js",
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js",
    "dev": "ts-node src/index.ts",
    "watch": "tsc --watch",
    "clean": "rm -rf dist"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "ts-node": "^10.9.0",
    "typescript": "^5.0.0"
  }
}
```

### Step 6: Test Your Setup

```bash
# Method 1: Compile and run
npm run build
npm start

# Method 2: Run directly with ts-node
npm run dev

# Method 3: Watch for changes
npm run watch
```

### Step 7: Verify the Output

You should see:

```
Student: Alice Johnson, Age: 20, Email: alice@university.edu
Courses: [ 'Computer Science 101', 'Mathematics 201' ]
```

### Step 8: Check Generated Files

After running `npm run build`, check the `dist` folder:

- `dist/index.js` - Compiled JavaScript
- `dist/index.d.ts` - Type declarations
- `dist/index.js.map` - Source map for debugging

### Step 9: Bonus Challenges

1. Add more methods to the Student class
2. Create a Teacher class that inherits from a base Person class
3. Add error handling with try-catch blocks
4. Create a separate file for the Person interface and import it
5. Add JSDoc comments to document your functions
6. Set up ESLint and Prettier for code formatting

## 🧠 Reflection

What does `tsconfig.json` control?

**Think about:**

- Why is TypeScript configuration important?
- What are the benefits of having a separate configuration file?
- How does the compiler know what to do with your TypeScript files?
- What happens when you change the `target` option in `tsconfig.json`?

**Write your answer here:**

```
[Your reflection goes here - just a few sentences about what you learned]
```

## 📖 Additional Reading

- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [TypeScript Configuration](https://www.typescriptlang.org/tsconfig)
- [VS Code TypeScript Support](https://code.visualstudio.com/docs/languages/typescript)

## ✅ Success Criteria

- [ ] I understand what TypeScript is and why it's useful
- [ ] I can install TypeScript globally and in projects
- [ ] I can create and configure `tsconfig.json`
- [ ] I understand the basic TypeScript project structure
- [ ] I can compile TypeScript to JavaScript
- [ ] I can run TypeScript code using different methods
- [ ] I successfully set up a TypeScript development environment
- [ ] I can debug TypeScript compilation issues
- [ ] I understand the relationship between TypeScript and JavaScript

## 🎉 Congratulations!

You've set up your TypeScript development environment! You now have the tools to write type-safe JavaScript code. Tomorrow we'll learn about basic types in TypeScript - how to specify what kind of data your variables should hold!
