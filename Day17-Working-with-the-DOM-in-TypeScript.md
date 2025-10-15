# Day 17 — Working with the DOM in TypeScript

## 🎯 What You'll Learn Today

- How to safely access DOM elements with TypeScript
- How to type DOM events and event handlers
- How to work with HTML forms in a type-safe way
- How to create typed DOM manipulation utilities
- How to handle DOM errors and edge cases

## 📚 The Big Picture

Yesterday you learned about enums and literal types. Today you'll learn about working with the DOM in TypeScript - how to safely interact with HTML elements using TypeScript's type system. Think of TypeScript as a safety net for DOM manipulation: it catches errors before they happen and helps you write more reliable web applications.

## 🔍 Step-by-Step Learning

### What Is DOM Typing?

DOM typing in TypeScript provides type safety for HTML elements, events, and DOM operations. It helps you catch errors at compile time and provides better IntelliSense support.

**Real-world analogy:** A safety checklist

- Before flying, pilots use checklists to ensure everything is safe
- TypeScript provides a "checklist" for DOM operations
- It catches potential problems before your code runs

## 🎯 Basic DOM Element Typing

### Element Selection with Types

```typescript
// Basic element selection with proper typing
const button = document.getElementById("myButton") as HTMLButtonElement;
const input = document.getElementById("myInput") as HTMLInputElement;
const div = document.getElementById("myDiv") as HTMLDivElement;

// Using querySelector with types
const form = document.querySelector("form") as HTMLFormElement;
const link = document.querySelector("a") as HTMLAnchorElement;
const image = document.querySelector("img") as HTMLImageElement;

// Type-safe element creation
const newButton = document.createElement("button") as HTMLButtonElement;
const newInput = document.createElement("input") as HTMLInputElement;
const newDiv = document.createElement("div") as HTMLDivElement;
```

### Null Safety for DOM Elements

```typescript
// Safe element selection with null checking
function getElementByIdSafe<T extends HTMLElement>(id: string): T | null {
  return document.getElementById(id) as T | null;
}

// Using the safe function
const button = getElementByIdSafe<HTMLButtonElement>("myButton");
if (button) {
  button.textContent = "Click me!";
  button.disabled = false;
} else {
  console.error("Button not found!");
}

// Alternative with assertion
function getElementByIdRequired<T extends HTMLElement>(id: string): T {
  const element = document.getElementById(id) as T | null;
  if (!element) {
    throw new Error(`Element with id "${id}" not found`);
  }
  return element;
}
```

## 🎪 Event Handling with Types

### Typed Event Handlers

```typescript
// Typed event handlers
function handleClick(event: MouseEvent): void {
  const target = event.target as HTMLButtonElement;
  console.log("Button clicked:", target.textContent);
}

function handleInput(event: Event): void {
  const target = event.target as HTMLInputElement;
  console.log("Input value:", target.value);
}

function handleSubmit(event: SubmitEvent): void {
  event.preventDefault();
  const form = event.target as HTMLFormElement;
  console.log("Form submitted:", form);
}

// Adding event listeners with types
const button = document.getElementById("myButton") as HTMLButtonElement;
const input = document.getElementById("myInput") as HTMLInputElement;
const form = document.getElementById("myForm") as HTMLFormElement;

button.addEventListener("click", handleClick);
input.addEventListener("input", handleInput);
form.addEventListener("submit", handleSubmit);
```

### Generic Event Handler

```typescript
// Generic event handler function
function createEventHandler<T extends HTMLElement, E extends Event>(
  element: T,
  eventType: string,
  handler: (event: E, element: T) => void
): void {
  element.addEventListener(eventType, (event) => {
    handler(event as E, element);
  });
}

// Using the generic event handler
const button = document.getElementById("myButton") as HTMLButtonElement;
const input = document.getElementById("myInput") as HTMLInputElement;

createEventHandler(
  button,
  "click",
  (event: MouseEvent, element: HTMLButtonElement) => {
    console.log("Button clicked:", element.textContent);
  }
);

createEventHandler(
  input,
  "input",
  (event: Event, element: HTMLInputElement) => {
    console.log("Input changed:", element.value);
  }
);
```

## 📝 Form Handling with Types

### Typed Form Elements

```typescript
// Form data interface
interface FormData {
  name: string;
  email: string;
  age: number;
  newsletter: boolean;
}

// Typed form handler
function handleFormSubmit(event: SubmitEvent): void {
  event.preventDefault();

  const form = event.target as HTMLFormElement;
  const formData = new FormData(form);

  // Extract form data with type safety
  const data: FormData = {
    name: formData.get("name") as string,
    email: formData.get("email") as string,
    age: parseInt(formData.get("age") as string),
    newsletter: formData.get("newsletter") === "on",
  };

  console.log("Form data:", data);
  validateAndSubmit(data);
}

// Form validation with types
function validateAndSubmit(data: FormData): boolean {
  const errors: string[] = [];

  if (!data.name || data.name.trim().length < 2) {
    errors.push("Name must be at least 2 characters long");
  }

  if (!data.email || !isValidEmail(data.email)) {
    errors.push("Please enter a valid email address");
  }

  if (!data.age || data.age < 18 || data.age > 120) {
    errors.push("Age must be between 18 and 120");
  }

  if (errors.length > 0) {
    displayErrors(errors);
    return false;
  }

  submitData(data);
  return true;
}

// Email validation
function isValidEmail(email: string): boolean {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return emailRegex.test(email);
}

// Error display
function displayErrors(errors: string[]): void {
  const errorContainer = document.getElementById("errors") as HTMLDivElement;
  if (errorContainer) {
    errorContainer.innerHTML = errors
      .map((error) => `<p class="error">${error}</p>`)
      .join("");
  }
}

// Data submission
function submitData(data: FormData): void {
  console.log("Submitting data:", data);
  // Here you would typically send data to a server
}
```

## 🛠️ DOM Utility Functions

### Type-Safe DOM Utilities

```typescript
// DOM utility class with type safety
class DOMUtils {
  // Safe element selection
  static getElement<T extends HTMLElement>(selector: string): T | null {
    return document.querySelector(selector) as T | null;
  }

  static getElementById<T extends HTMLElement>(id: string): T | null {
    return document.getElementById(id) as T | null;
  }

  static getElementsByClass<T extends HTMLElement>(className: string): T[] {
    return Array.from(document.getElementsByClassName(className)) as T[];
  }

  // Element creation with types
  static createElement<T extends HTMLElement>(tagName: string): T {
    return document.createElement(tagName) as T;
  }

  // Safe attribute setting
  static setAttribute(element: HTMLElement, name: string, value: string): void {
    element.setAttribute(name, value);
  }

  static getAttribute(element: HTMLElement, name: string): string | null {
    return element.getAttribute(name);
  }

  // Safe content manipulation
  static setTextContent(element: HTMLElement, text: string): void {
    element.textContent = text;
  }

  static setInnerHTML(element: HTMLElement, html: string): void {
    element.innerHTML = html;
  }

  // Event listener management
  static addEventListener<T extends HTMLElement, E extends Event>(
    element: T,
    eventType: string,
    handler: (event: E) => void
  ): void {
    element.addEventListener(eventType, handler as EventListener);
  }

  static removeEventListener<T extends HTMLElement, E extends Event>(
    element: T,
    eventType: string,
    handler: (event: E) => void
  ): void {
    element.removeEventListener(eventType, handler as EventListener);
  }

  // Form utilities
  static getFormData(form: HTMLFormElement): Record<string, string> {
    const formData = new FormData(form);
    const data: Record<string, string> = {};

    for (const [key, value] of formData.entries()) {
      data[key] = value.toString();
    }

    return data;
  }

  // Validation utilities
  static validateRequired(element: HTMLInputElement): boolean {
    return element.value.trim().length > 0;
  }

  static validateEmail(element: HTMLInputElement): boolean {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(element.value);
  }

  static validateNumber(
    element: HTMLInputElement,
    min?: number,
    max?: number
  ): boolean {
    const value = parseFloat(element.value);
    if (isNaN(value)) return false;
    if (min !== undefined && value < min) return false;
    if (max !== undefined && value > max) return false;
    return true;
  }
}
```

## 💻 Task: Typed Form Validation System

Build a typed form validation script with comprehensive error handling and user feedback.

### Step 1: Understanding the Task

We want to:

1. Create a type-safe form validation system
2. Handle different input types with proper typing
3. Provide real-time validation feedback
4. Demonstrate DOM manipulation with TypeScript

### Step 2: Create the Form Types

Create `src/form-types.ts`:

```typescript
// src/form-types.ts

// Form field types
export type FieldType =
  | "text"
  | "email"
  | "password"
  | "number"
  | "tel"
  | "url"
  | "date"
  | "checkbox"
  | "select";

// Validation rule types
export interface ValidationRule {
  required?: boolean;
  minLength?: number;
  maxLength?: number;
  min?: number;
  max?: number;
  pattern?: RegExp;
  custom?: (value: string) => string | null;
}

// Form field configuration
export interface FormField {
  name: string;
  type: FieldType;
  label: string;
  placeholder?: string;
  validation: ValidationRule;
  options?: string[]; // For select fields
}

// Form configuration
export interface FormConfig {
  fields: FormField[];
  submitText: string;
  onSubmit: (data: Record<string, string>) => void;
}

// Validation result
export interface ValidationResult {
  isValid: boolean;
  errors: Record<string, string>;
}

// Form state
export interface FormState {
  values: Record<string, string>;
  errors: Record<string, string>;
  touched: Record<string, boolean>;
  isSubmitting: boolean;
}
```

### Step 3: Create the Form Validation System

Create `src/form-validator.ts`:

```typescript
// src/form-validator.ts
import { ValidationRule, ValidationResult, FormField } from "./form-types";

export class FormValidator {
  // Validate a single field
  static validateField(value: string, rules: ValidationRule): string | null {
    // Required validation
    if (rules.required && (!value || value.trim().length === 0)) {
      return "This field is required";
    }

    // Skip other validations if value is empty and not required
    if (!value || value.trim().length === 0) {
      return null;
    }

    // Length validations
    if (rules.minLength && value.length < rules.minLength) {
      return `Minimum length is ${rules.minLength} characters`;
    }

    if (rules.maxLength && value.length > rules.maxLength) {
      return `Maximum length is ${rules.maxLength} characters`;
    }

    // Numeric validations
    if (rules.min !== undefined || rules.max !== undefined) {
      const numValue = parseFloat(value);
      if (isNaN(numValue)) {
        return "Must be a valid number";
      }

      if (rules.min !== undefined && numValue < rules.min) {
        return `Minimum value is ${rules.min}`;
      }

      if (rules.max !== undefined && numValue > rules.max) {
        return `Maximum value is ${rules.max}`;
      }
    }

    // Pattern validation
    if (rules.pattern && !rules.pattern.test(value)) {
      return "Invalid format";
    }

    // Custom validation
    if (rules.custom) {
      return rules.custom(value);
    }

    return null;
  }

  // Validate all fields
  static validateForm(
    values: Record<string, string>,
    fields: FormField[]
  ): ValidationResult {
    const errors: Record<string, string> = {};
    let isValid = true;

    fields.forEach((field) => {
      const value = values[field.name] || "";
      const error = this.validateField(value, field.validation);

      if (error) {
        errors[field.name] = error;
        isValid = false;
      }
    });

    return { isValid, errors };
  }

  // Common validation rules
  static rules = {
    required: { required: true },
    email: {
      required: true,
      pattern: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
      custom: (value: string) => {
        const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
        return emailRegex.test(value)
          ? null
          : "Please enter a valid email address";
      },
    },
    password: {
      required: true,
      minLength: 8,
      custom: (value: string) => {
        if (value.length < 8) return "Password must be at least 8 characters";
        if (!/[A-Z]/.test(value))
          return "Password must contain at least one uppercase letter";
        if (!/[a-z]/.test(value))
          return "Password must contain at least one lowercase letter";
        if (!/\d/.test(value))
          return "Password must contain at least one number";
        return null;
      },
    },
    phone: {
      pattern: /^[\+]?[1-9][\d]{0,15}$/,
      custom: (value: string) => {
        const phoneRegex = /^[\+]?[1-9][\d]{0,15}$/;
        return phoneRegex.test(value)
          ? null
          : "Please enter a valid phone number";
      },
    },
    url: {
      pattern: /^https?:\/\/.+/,
      custom: (value: string) => {
        const urlRegex = /^https?:\/\/.+/;
        return urlRegex.test(value)
          ? null
          : "Please enter a valid URL (starting with http:// or https://)";
      },
    },
    age: {
      required: true,
      min: 18,
      max: 120,
      custom: (value: string) => {
        const age = parseInt(value);
        if (isNaN(age)) return "Please enter a valid age";
        if (age < 18) return "You must be at least 18 years old";
        if (age > 120) return "Please enter a realistic age";
        return null;
      },
    },
  };
}
```

### Step 4: Create the Form Builder

Create `src/form-builder.ts`:

```typescript
// src/form-builder.ts
import { FormConfig, FormField, FormState } from "./form-types";
import { FormValidator } from "./form-validator";

export class FormBuilder {
  private form: HTMLFormElement;
  private state: FormState;
  private config: FormConfig;

  constructor(container: HTMLElement, config: FormConfig) {
    this.config = config;
    this.state = {
      values: {},
      errors: {},
      touched: {},
      isSubmitting: false,
    };

    this.form = this.createForm();
    container.appendChild(this.form);

    this.setupEventListeners();
  }

  private createForm(): HTMLFormElement {
    const form = document.createElement("form") as HTMLFormElement;
    form.className = "typed-form";

    // Create form fields
    this.config.fields.forEach((field) => {
      const fieldContainer = this.createFieldContainer(field);
      form.appendChild(fieldContainer);
    });

    // Create submit button
    const submitButton = this.createSubmitButton();
    form.appendChild(submitButton);

    return form;
  }

  private createFieldContainer(field: FormField): HTMLDivElement {
    const container = document.createElement("div") as HTMLDivElement;
    container.className = "form-field";

    // Create label
    const label = document.createElement("label") as HTMLLabelElement;
    label.textContent = field.label;
    label.htmlFor = field.name;
    container.appendChild(label);

    // Create input element
    const input = this.createInput(field);
    container.appendChild(input);

    // Create error message container
    const errorContainer = document.createElement("div") as HTMLDivElement;
    errorContainer.className = "error-message";
    errorContainer.id = `${field.name}-error`;
    container.appendChild(errorContainer);

    return container;
  }

  private createInput(field: FormField): HTMLElement {
    let input: HTMLElement;

    if (field.type === "select") {
      input = document.createElement("select") as HTMLSelectElement;
      const select = input as HTMLSelectElement;

      // Add default option
      const defaultOption = document.createElement(
        "option"
      ) as HTMLOptionElement;
      defaultOption.value = "";
      defaultOption.textContent = `Select ${field.label}`;
      select.appendChild(defaultOption);

      // Add field options
      field.options?.forEach((option) => {
        const optionElement = document.createElement(
          "option"
        ) as HTMLOptionElement;
        optionElement.value = option;
        optionElement.textContent = option;
        select.appendChild(optionElement);
      });
    } else if (field.type === "checkbox") {
      input = document.createElement("input") as HTMLInputElement;
      (input as HTMLInputElement).type = "checkbox";
    } else {
      input = document.createElement("input") as HTMLInputElement;
      (input as HTMLInputElement).type = field.type;
    }

    input.id = field.name;
    input.setAttribute("name", field.name);

    if (field.placeholder && field.type !== "checkbox") {
      (input as HTMLInputElement).placeholder = field.placeholder;
    }

    if (field.validation.required) {
      input.setAttribute("required", "true");
    }

    return input;
  }

  private createSubmitButton(): HTMLButtonElement {
    const button = document.createElement("button") as HTMLButtonElement;
    button.type = "submit";
    button.textContent = this.config.submitText;
    button.className = "submit-button";
    return button;
  }

  private setupEventListeners(): void {
    // Form submit handler
    this.form.addEventListener("submit", (event: SubmitEvent) => {
      event.preventDefault();
      this.handleSubmit();
    });

    // Real-time validation
    this.config.fields.forEach((field) => {
      const input = this.form.querySelector(`#${field.name}`) as HTMLElement;

      if (input) {
        // Handle different input types
        if (field.type === "checkbox") {
          input.addEventListener("change", () => {
            this.handleFieldChange(field.name);
          });
        } else {
          input.addEventListener("input", () => {
            this.handleFieldChange(field.name);
          });

          input.addEventListener("blur", () => {
            this.handleFieldBlur(field.name);
          });
        }
      }
    });
  }

  private handleFieldChange(fieldName: string): void {
    const input = this.form.querySelector(`#${fieldName}`) as HTMLElement;
    if (!input) return;

    // Update value
    if (input instanceof HTMLInputElement) {
      this.state.values[fieldName] =
        input.type === "checkbox" ? input.checked.toString() : input.value;
    } else if (input instanceof HTMLSelectElement) {
      this.state.values[fieldName] = input.value;
    }

    // Validate if field has been touched
    if (this.state.touched[fieldName]) {
      this.validateField(fieldName);
    }
  }

  private handleFieldBlur(fieldName: string): void {
    this.state.touched[fieldName] = true;
    this.validateField(fieldName);
  }

  private validateField(fieldName: string): void {
    const field = this.config.fields.find((f) => f.name === fieldName);
    if (!field) return;

    const value = this.state.values[fieldName] || "";
    const error = FormValidator.validateField(value, field.validation);

    if (error) {
      this.state.errors[fieldName] = error;
    } else {
      delete this.state.errors[fieldName];
    }

    this.updateFieldError(fieldName);
  }

  private updateFieldError(fieldName: string): void {
    const errorContainer = document.getElementById(
      `${fieldName}-error`
    ) as HTMLDivElement;
    const input = this.form.querySelector(`#${fieldName}`) as HTMLElement;

    if (errorContainer) {
      const error = this.state.errors[fieldName];
      errorContainer.textContent = error || "";
      errorContainer.style.display = error ? "block" : "none";
    }

    if (input) {
      input.classList.toggle("error", !!this.state.errors[fieldName]);
    }
  }

  private handleSubmit(): void {
    if (this.state.isSubmitting) return;

    // Mark all fields as touched
    this.config.fields.forEach((field) => {
      this.state.touched[field.name] = true;
    });

    // Validate all fields
    const validation = FormValidator.validateForm(
      this.state.values,
      this.config.fields
    );
    this.state.errors = validation.errors;

    // Update error displays
    this.config.fields.forEach((field) => {
      this.updateFieldError(field.name);
    });

    if (validation.isValid) {
      this.state.isSubmitting = true;
      this.config.onSubmit(this.state.values);
      this.state.isSubmitting = false;
    }
  }

  // Public methods
  public getFormState(): FormState {
    return { ...this.state };
  }

  public resetForm(): void {
    this.form.reset();
    this.state = {
      values: {},
      errors: {},
      touched: {},
      isSubmitting: false,
    };

    // Clear error displays
    this.config.fields.forEach((field) => {
      this.updateFieldError(field.name);
    });
  }

  public setFieldValue(fieldName: string, value: string): void {
    const input = this.form.querySelector(`#${fieldName}`) as HTMLElement;
    if (input) {
      if (input instanceof HTMLInputElement) {
        if (input.type === "checkbox") {
          input.checked = value === "true";
        } else {
          input.value = value;
        }
      } else if (input instanceof HTMLSelectElement) {
        input.value = value;
      }

      this.state.values[fieldName] = value;
      this.validateField(fieldName);
    }
  }
}
```

### Step 5: Create the Main Application

Create `src/index.ts`:

```typescript
// src/index.ts
import { FormConfig } from "./form-types";
import { FormValidator } from "./form-validator";
import { FormBuilder } from "./form-builder";

console.log("=== Typed Form Validation System Demo ===\n");

// Create form configuration
const formConfig: FormConfig = {
  fields: [
    {
      name: "name",
      type: "text",
      label: "Full Name",
      placeholder: "Enter your full name",
      validation: FormValidator.rules.required,
    },
    {
      name: "email",
      type: "email",
      label: "Email Address",
      placeholder: "Enter your email",
      validation: FormValidator.rules.email,
    },
    {
      name: "password",
      type: "password",
      label: "Password",
      placeholder: "Enter your password",
      validation: FormValidator.rules.password,
    },
    {
      name: "age",
      type: "number",
      label: "Age",
      placeholder: "Enter your age",
      validation: FormValidator.rules.age,
    },
    {
      name: "phone",
      type: "tel",
      label: "Phone Number",
      placeholder: "Enter your phone number",
      validation: FormValidator.rules.phone,
    },
    {
      name: "website",
      type: "url",
      label: "Website",
      placeholder: "Enter your website URL",
      validation: FormValidator.rules.url,
    },
    {
      name: "country",
      type: "select",
      label: "Country",
      validation: FormValidator.rules.required,
      options: [
        "United States",
        "Canada",
        "United Kingdom",
        "Germany",
        "France",
        "Japan",
        "Australia",
      ],
    },
    {
      name: "newsletter",
      type: "checkbox",
      label: "Subscribe to newsletter",
      validation: {},
    },
  ],
  submitText: "Create Account",
  onSubmit: (data) => {
    console.log("Form submitted with data:", data);
    alert("Form submitted successfully! Check the console for data.");
  },
};

// Create form when DOM is loaded
document.addEventListener("DOMContentLoaded", () => {
  const container = document.getElementById("form-container");
  if (container) {
    const formBuilder = new FormBuilder(container, formConfig);

    // Add some demo functionality
    const demoButton = document.createElement("button");
    demoButton.textContent = "Fill Demo Data";
    demoButton.type = "button";
    demoButton.style.marginTop = "20px";
    demoButton.addEventListener("click", () => {
      formBuilder.setFieldValue("name", "John Doe");
      formBuilder.setFieldValue("email", "john.doe@example.com");
      formBuilder.setFieldValue("password", "SecurePass123");
      formBuilder.setFieldValue("age", "25");
      formBuilder.setFieldValue("phone", "+1234567890");
      formBuilder.setFieldValue("website", "https://johndoe.com");
      formBuilder.setFieldValue("country", "United States");
      formBuilder.setFieldValue("newsletter", "true");
    });

    container.appendChild(demoButton);

    const resetButton = document.createElement("button");
    resetButton.textContent = "Reset Form";
    resetButton.type = "button";
    resetButton.style.marginTop = "10px";
    resetButton.style.marginLeft = "10px";
    resetButton.addEventListener("click", () => {
      formBuilder.resetForm();
    });

    container.appendChild(resetButton);
  }
});

// Add some basic styling
const style = document.createElement("style");
style.textContent = `
  .typed-form {
    max-width: 500px;
    margin: 20px auto;
    padding: 20px;
    border: 1px solid #ddd;
    border-radius: 8px;
    font-family: Arial, sans-serif;
  }
  
  .form-field {
    margin-bottom: 20px;
  }
  
  .form-field label {
    display: block;
    margin-bottom: 5px;
    font-weight: bold;
    color: #333;
  }
  
  .form-field input,
  .form-field select {
    width: 100%;
    padding: 10px;
    border: 1px solid #ccc;
    border-radius: 4px;
    font-size: 16px;
    box-sizing: border-box;
  }
  
  .form-field input.error,
  .form-field select.error {
    border-color: #e74c3c;
  }
  
  .error-message {
    color: #e74c3c;
    font-size: 14px;
    margin-top: 5px;
    display: none;
  }
  
  .submit-button {
    background-color: #3498db;
    color: white;
    padding: 12px 24px;
    border: none;
    border-radius: 4px;
    font-size: 16px;
    cursor: pointer;
    width: 100%;
  }
  
  .submit-button:hover {
    background-color: #2980b9;
  }
  
  .submit-button:disabled {
    background-color: #bdc3c7;
    cursor: not-allowed;
  }
  
  button[type="button"] {
    background-color: #95a5a6;
    color: white;
    padding: 8px 16px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
  }
  
  button[type="button"]:hover {
    background-color: #7f8c8d;
  }
`;

document.head.appendChild(style);

// Demonstrate DOM typing benefits
console.log("=== DOM Typing Benefits Demo ===");

// Type-safe element selection
function demonstrateDOMTyping(): void {
  // This would cause a TypeScript error if the element doesn't exist
  const form = document.querySelector("form") as HTMLFormElement;
  if (form) {
    console.log("Form found:", form.tagName);

    // Type-safe event handling
    form.addEventListener("submit", (event: SubmitEvent) => {
      event.preventDefault();
      console.log("Form submitted via typed event handler");
    });
  }

  // Type-safe input handling
  const inputs = document.querySelectorAll(
    "input"
  ) as NodeListOf<HTMLInputElement>;
  inputs.forEach((input, index) => {
    console.log(`Input ${index}:`, input.type, input.name);

    input.addEventListener("input", (event: Event) => {
      const target = event.target as HTMLInputElement;
      console.log(`Input ${target.name} changed to:`, target.value);
    });
  });
}

// Run demonstration
setTimeout(demonstrateDOMTyping, 1000);
```

### Step 6: Create the HTML File

Create `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Typed Form Validation</title>
  </head>
  <body>
    <div id="form-container"></div>
    <script type="module" src="dist/index.js"></script>
  </body>
</html>
```

### Step 7: Test Your Application

```bash
# Compile and run
npm run build

# Open index.html in your browser
```

### Step 8: Expected Output

You should see a fully functional form with:

- Real-time validation
- Type-safe DOM manipulation
- Proper error handling
- Demo data filling
- Form reset functionality

## 🧠 Reflection

What's the type for an `input` element in TS?

**Think about:**

- How does TypeScript help prevent DOM-related errors?
- What are the benefits of typing DOM elements and events?
- How does type safety improve form handling?
- When would you use type assertions vs null checking?

**Write your answer here:**

```
[Your reflection goes here - just a few sentences about what you learned]
```

## 📖 Additional Reading

- [TypeScript DOM Types](https://www.typescriptlang.org/docs/handbook/dom-manipulation.html)
- [MDN: Document Object Model](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model)
- [TypeScript: Working with the DOM](https://www.typescriptlang.org/docs/handbook/dom-manipulation.html)

## ✅ Success Criteria

- [ ] I understand how to safely access DOM elements with TypeScript
- [ ] I can type DOM events and event handlers
- [ ] I can work with HTML forms in a type-safe way
- [ ] I can create typed DOM manipulation utilities
- [ ] I can handle DOM errors and edge cases
- [ ] I understand the benefits of DOM typing
- [ ] I successfully created a typed form validation system
- [ ] I can debug DOM-related TypeScript issues
- [ ] I understand when to use type assertions vs null checking

## 🎉 Congratulations!

You've learned how to work with the DOM in TypeScript! DOM typing makes your web applications more reliable and helps catch errors before they happen. Tomorrow we'll learn about async/await in TypeScript - how to handle asynchronous operations with proper typing!
