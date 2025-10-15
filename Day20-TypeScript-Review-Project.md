# Day 20 — TypeScript Review & Project

## 🎯 What You'll Learn Today

- How to apply all TypeScript concepts to a real-world project
- How to build a comprehensive application with proper typing
- How to implement best practices and patterns
- How to create a production-ready TypeScript application
- How to review and refactor TypeScript code

## 📚 The Big Picture

Yesterday you learned about TypeScript configuration and build tools. Today you'll learn about TypeScript review and project - how to apply everything you've learned to build a real-world application. Think of this as your final exam: you'll demonstrate your understanding of TypeScript by building a complete, production-ready application.

## 🔍 Step-by-Step Learning

### What Is a TypeScript Review Project?

A TypeScript review project is a comprehensive application that demonstrates your understanding of TypeScript concepts, best practices, and real-world development patterns. It should showcase proper typing, error handling, and code organization.

**Real-world analogy:** A portfolio project

- It demonstrates your skills and knowledge
- It shows how you apply concepts in practice
- It serves as a reference for future development

## 🏗️ Project Overview

We'll build a **Task Management System** with the following features:

- User authentication and authorization
- Task creation, editing, and deletion
- Task categorization and filtering
- Real-time updates
- Data persistence
- Error handling and validation
- Responsive design

## 🎯 Project Structure

```
task-manager/
├── src/
│   ├── components/
│   │   ├── auth/
│   │   ├── tasks/
│   │   └── common/
│   ├── services/
│   ├── utils/
│   ├── types/
│   ├── hooks/
│   └── index.ts
├── tests/
├── dist/
├── public/
├── tsconfig.json
├── package.json
└── README.md
```

## 💻 Task: Build a Task Management System

Create a comprehensive task management system using TypeScript with all the concepts you've learned.

### Step 1: Understanding the Task

We want to:

1. Build a complete task management application
2. Implement proper TypeScript typing throughout
3. Use advanced TypeScript features and patterns
4. Create a production-ready application
5. Demonstrate best practices and code organization

### Step 2: Create the Type Definitions

Create `src/types/index.ts`:

```typescript
// src/types/index.ts

// User types
export interface User {
  id: string;
  email: string;
  name: string;
  avatar?: string;
  createdAt: Date;
  updatedAt: Date;
}

export interface UserProfile extends User {
  preferences: UserPreferences;
  settings: UserSettings;
}

export interface UserPreferences {
  theme: "light" | "dark" | "auto";
  language: string;
  notifications: NotificationSettings;
}

export interface UserSettings {
  emailNotifications: boolean;
  pushNotifications: boolean;
  weeklyReports: boolean;
}

export interface NotificationSettings {
  taskReminders: boolean;
  deadlineAlerts: boolean;
  teamUpdates: boolean;
  systemMessages: boolean;
}

// Task types
export interface Task {
  id: string;
  title: string;
  description: string;
  status: TaskStatus;
  priority: TaskPriority;
  category: TaskCategory;
  assigneeId?: string;
  creatorId: string;
  dueDate?: Date;
  completedAt?: Date;
  createdAt: Date;
  updatedAt: Date;
  tags: string[];
  attachments: TaskAttachment[];
  comments: TaskComment[];
}

export type TaskStatus = "todo" | "in-progress" | "review" | "done";
export type TaskPriority = "low" | "medium" | "high" | "urgent";
export type TaskCategory =
  | "work"
  | "personal"
  | "shopping"
  | "health"
  | "other";

export interface TaskAttachment {
  id: string;
  name: string;
  url: string;
  size: number;
  type: string;
  uploadedAt: Date;
}

export interface TaskComment {
  id: string;
  taskId: string;
  userId: string;
  content: string;
  createdAt: Date;
  updatedAt: Date;
}

// Project types
export interface Project {
  id: string;
  name: string;
  description: string;
  ownerId: string;
  members: ProjectMember[];
  tasks: Task[];
  createdAt: Date;
  updatedAt: Date;
  settings: ProjectSettings;
}

export interface ProjectMember {
  userId: string;
  role: ProjectRole;
  joinedAt: Date;
  permissions: ProjectPermission[];
}

export type ProjectRole = "owner" | "admin" | "member" | "viewer";
export type ProjectPermission =
  | "read"
  | "write"
  | "delete"
  | "manage"
  | "invite";

export interface ProjectSettings {
  isPublic: boolean;
  allowMemberInvites: boolean;
  defaultTaskStatus: TaskStatus;
  defaultTaskPriority: TaskPriority;
}

// API types
export interface ApiResponse<T> {
  data: T;
  success: boolean;
  message: string;
  timestamp: string;
}

export interface ApiError {
  error: string;
  code: number;
  details?: any;
  timestamp: string;
}

export interface PaginationParams {
  page: number;
  limit: number;
  sortBy?: string;
  sortOrder?: "asc" | "desc";
}

export interface PaginatedResponse<T> {
  data: T[];
  pagination: {
    page: number;
    limit: number;
    total: number;
    totalPages: number;
    hasNext: boolean;
    hasPrev: boolean;
  };
}

// Filter types
export interface TaskFilters {
  status?: TaskStatus[];
  priority?: TaskPriority[];
  category?: TaskCategory[];
  assigneeId?: string;
  creatorId?: string;
  dueDate?: {
    from?: Date;
    to?: Date;
  };
  tags?: string[];
  search?: string;
}

export interface ProjectFilters {
  ownerId?: string;
  memberId?: string;
  isPublic?: boolean;
  search?: string;
}

// Form types
export interface CreateTaskForm {
  title: string;
  description: string;
  priority: TaskPriority;
  category: TaskCategory;
  assigneeId?: string;
  dueDate?: Date;
  tags: string[];
}

export interface UpdateTaskForm extends Partial<CreateTaskForm> {
  status?: TaskStatus;
}

export interface CreateProjectForm {
  name: string;
  description: string;
  isPublic: boolean;
  settings: Partial<ProjectSettings>;
}

export interface UpdateProjectForm extends Partial<CreateProjectForm> {
  members?: ProjectMember[];
}

// Event types
export interface TaskEvent {
  type:
    | "created"
    | "updated"
    | "deleted"
    | "status-changed"
    | "assigned"
    | "commented";
  taskId: string;
  userId: string;
  timestamp: Date;
  data?: any;
}

export interface ProjectEvent {
  type:
    | "created"
    | "updated"
    | "deleted"
    | "member-added"
    | "member-removed"
    | "member-role-changed";
  projectId: string;
  userId: string;
  timestamp: Date;
  data?: any;
}

// State types
export interface AppState {
  user: User | null;
  currentProject: Project | null;
  tasks: Task[];
  projects: Project[];
  loading: boolean;
  error: string | null;
}

export interface TaskState {
  tasks: Task[];
  filters: TaskFilters;
  selectedTask: Task | null;
  loading: boolean;
  error: string | null;
}

export interface ProjectState {
  projects: Project[];
  currentProject: Project | null;
  filters: ProjectFilters;
  loading: boolean;
  error: string | null;
}
```

### Step 3: Create the Service Layer

Create `src/services/api.ts`:

```typescript
// src/services/api.ts
import {
  User,
  Task,
  Project,
  ApiResponse,
  ApiError,
  PaginationParams,
  PaginatedResponse,
  TaskFilters,
  ProjectFilters,
  CreateTaskForm,
  UpdateTaskForm,
  CreateProjectForm,
  UpdateProjectForm,
} from "@/types";

export class ApiService {
  private baseUrl: string;
  private token: string | null = null;

  constructor(baseUrl: string = "/api") {
    this.baseUrl = baseUrl;
  }

  setToken(token: string): void {
    this.token = token;
  }

  private async request<T>(
    endpoint: string,
    options: RequestInit = {}
  ): Promise<ApiResponse<T>> {
    const url = `${this.baseUrl}${endpoint}`;
    const headers: HeadersInit = {
      "Content-Type": "application/json",
      ...options.headers,
    };

    if (this.token) {
      headers.Authorization = `Bearer ${this.token}`;
    }

    try {
      const response = await fetch(url, {
        ...options,
        headers,
      });

      if (!response.ok) {
        const error: ApiError = await response.json();
        throw new Error(error.error || `HTTP ${response.status}`);
      }

      return await response.json();
    } catch (error) {
      throw new Error(
        error instanceof Error ? error.message : "Unknown error occurred"
      );
    }
  }

  // User methods
  async getCurrentUser(): Promise<User> {
    const response = await this.request<User>("/user/me");
    return response.data;
  }

  async updateUser(userId: string, updates: Partial<User>): Promise<User> {
    const response = await this.request<User>(`/user/${userId}`, {
      method: "PUT",
      body: JSON.stringify(updates),
    });
    return response.data;
  }

  // Task methods
  async getTasks(
    projectId: string,
    filters?: TaskFilters,
    pagination?: PaginationParams
  ): Promise<PaginatedResponse<Task>> {
    const params = new URLSearchParams();

    if (filters) {
      Object.entries(filters).forEach(([key, value]) => {
        if (value !== undefined && value !== null) {
          if (Array.isArray(value)) {
            value.forEach((v) => params.append(key, v.toString()));
          } else if (value instanceof Date) {
            params.append(key, value.toISOString());
          } else {
            params.append(key, value.toString());
          }
        }
      });
    }

    if (pagination) {
      params.append("page", pagination.page.toString());
      params.append("limit", pagination.limit.toString());
      if (pagination.sortBy) params.append("sortBy", pagination.sortBy);
      if (pagination.sortOrder)
        params.append("sortOrder", pagination.sortOrder);
    }

    const response = await this.request<PaginatedResponse<Task>>(
      `/projects/${projectId}/tasks?${params.toString()}`
    );
    return response.data;
  }

  async getTask(projectId: string, taskId: string): Promise<Task> {
    const response = await this.request<Task>(
      `/projects/${projectId}/tasks/${taskId}`
    );
    return response.data;
  }

  async createTask(projectId: string, task: CreateTaskForm): Promise<Task> {
    const response = await this.request<Task>(`/projects/${projectId}/tasks`, {
      method: "POST",
      body: JSON.stringify(task),
    });
    return response.data;
  }

  async updateTask(
    projectId: string,
    taskId: string,
    updates: UpdateTaskForm
  ): Promise<Task> {
    const response = await this.request<Task>(
      `/projects/${projectId}/tasks/${taskId}`,
      {
        method: "PUT",
        body: JSON.stringify(updates),
      }
    );
    return response.data;
  }

  async deleteTask(projectId: string, taskId: string): Promise<void> {
    await this.request<void>(`/projects/${projectId}/tasks/${taskId}`, {
      method: "DELETE",
    });
  }

  // Project methods
  async getProjects(filters?: ProjectFilters): Promise<Project[]> {
    const params = new URLSearchParams();

    if (filters) {
      Object.entries(filters).forEach(([key, value]) => {
        if (value !== undefined && value !== null) {
          params.append(key, value.toString());
        }
      });
    }

    const response = await this.request<Project[]>(
      `/projects?${params.toString()}`
    );
    return response.data;
  }

  async getProject(projectId: string): Promise<Project> {
    const response = await this.request<Project>(`/projects/${projectId}`);
    return response.data;
  }

  async createProject(project: CreateProjectForm): Promise<Project> {
    const response = await this.request<Project>("/projects", {
      method: "POST",
      body: JSON.stringify(project),
    });
    return response.data;
  }

  async updateProject(
    projectId: string,
    updates: UpdateProjectForm
  ): Promise<Project> {
    const response = await this.request<Project>(`/projects/${projectId}`, {
      method: "PUT",
      body: JSON.stringify(updates),
    });
    return response.data;
  }

  async deleteProject(projectId: string): Promise<void> {
    await this.request<void>(`/projects/${projectId}`, {
      method: "DELETE",
    });
  }

  // Comment methods
  async addTaskComment(
    projectId: string,
    taskId: string,
    content: string
  ): Promise<Task> {
    const response = await this.request<Task>(
      `/projects/${projectId}/tasks/${taskId}/comments`,
      {
        method: "POST",
        body: JSON.stringify({ content }),
      }
    );
    return response.data;
  }

  // File upload
  async uploadTaskAttachment(
    projectId: string,
    taskId: string,
    file: File
  ): Promise<Task> {
    const formData = new FormData();
    formData.append("file", file);

    const response = await this.request<Task>(
      `/projects/${projectId}/tasks/${taskId}/attachments`,
      {
        method: "POST",
        body: formData,
        headers: {}, // Let browser set Content-Type for FormData
      }
    );
    return response.data;
  }
}
```

### Step 4: Create the State Management

Create `src/services/state.ts`:

```typescript
// src/services/state.ts
import {
  AppState,
  TaskState,
  ProjectState,
  Task,
  Project,
  User,
} from "@/types";

export class StateManager {
  private state: AppState;
  private listeners: Set<(state: AppState) => void> = new Set();

  constructor() {
    this.state = {
      user: null,
      currentProject: null,
      tasks: [],
      projects: [],
      loading: false,
      error: null,
    };
  }

  // State getters
  getState(): AppState {
    return { ...this.state };
  }

  getUser(): User | null {
    return this.state.user;
  }

  getCurrentProject(): Project | null {
    return this.state.currentProject;
  }

  getTasks(): Task[] {
    return [...this.state.tasks];
  }

  getProjects(): Project[] {
    return [...this.state.projects];
  }

  isLoading(): boolean {
    return this.state.loading;
  }

  getError(): string | null {
    return this.state.error;
  }

  // State setters
  setUser(user: User | null): void {
    this.state = { ...this.state, user };
    this.notifyListeners();
  }

  setCurrentProject(project: Project | null): void {
    this.state = { ...this.state, currentProject: project };
    this.notifyListeners();
  }

  setTasks(tasks: Task[]): void {
    this.state = { ...this.state, tasks };
    this.notifyListeners();
  }

  setProjects(projects: Project[]): void {
    this.state = { ...this.state, projects };
    this.notifyListeners();
  }

  setLoading(loading: boolean): void {
    this.state = { ...this.state, loading };
    this.notifyListeners();
  }

  setError(error: string | null): void {
    this.state = { ...this.state, error };
    this.notifyListeners();
  }

  // Task operations
  addTask(task: Task): void {
    this.state = {
      ...this.state,
      tasks: [...this.state.tasks, task],
    };
    this.notifyListeners();
  }

  updateTask(updatedTask: Task): void {
    this.state = {
      ...this.state,
      tasks: this.state.tasks.map((task) =>
        task.id === updatedTask.id ? updatedTask : task
      ),
    };
    this.notifyListeners();
  }

  removeTask(taskId: string): void {
    this.state = {
      ...this.state,
      tasks: this.state.tasks.filter((task) => task.id !== taskId),
    };
    this.notifyListeners();
  }

  // Project operations
  addProject(project: Project): void {
    this.state = {
      ...this.state,
      projects: [...this.state.projects, project],
    };
    this.notifyListeners();
  }

  updateProject(updatedProject: Project): void {
    this.state = {
      ...this.state,
      projects: this.state.projects.map((project) =>
        project.id === updatedProject.id ? updatedProject : project
      ),
    };
    this.notifyListeners();
  }

  removeProject(projectId: string): void {
    this.state = {
      ...this.state,
      projects: this.state.projects.filter(
        (project) => project.id !== projectId
      ),
    };
    this.notifyListeners();
  }

  // Event listeners
  subscribe(listener: (state: AppState) => void): () => void {
    this.listeners.add(listener);
    return () => this.listeners.delete(listener);
  }

  private notifyListeners(): void {
    this.listeners.forEach((listener) => listener(this.state));
  }

  // Utility methods
  clearError(): void {
    this.setError(null);
  }

  reset(): void {
    this.state = {
      user: null,
      currentProject: null,
      tasks: [],
      projects: [],
      loading: false,
      error: null,
    };
    this.notifyListeners();
  }
}
```

### Step 5: Create the Utility Functions

Create `src/utils/helpers.ts`:

```typescript
// src/utils/helpers.ts
import { Task, TaskStatus, TaskPriority, TaskCategory, User } from "@/types";

// Date utilities
export function formatDate(date: Date): string {
  return new Intl.DateTimeFormat("en-US", {
    year: "numeric",
    month: "short",
    day: "numeric",
  }).format(date);
}

export function formatDateTime(date: Date): string {
  return new Intl.DateTimeFormat("en-US", {
    year: "numeric",
    month: "short",
    day: "numeric",
    hour: "2-digit",
    minute: "2-digit",
  }).format(date);
}

export function isOverdue(date: Date): boolean {
  return date < new Date();
}

export function getDaysUntilDue(date: Date): number {
  const now = new Date();
  const diffTime = date.getTime() - now.getTime();
  return Math.ceil(diffTime / (1000 * 60 * 60 * 24));
}

// Task utilities
export function getTaskStatusColor(status: TaskStatus): string {
  const colors = {
    todo: "#6b7280",
    "in-progress": "#3b82f6",
    review: "#f59e0b",
    done: "#10b981",
  };
  return colors[status];
}

export function getTaskPriorityColor(priority: TaskPriority): string {
  const colors = {
    low: "#10b981",
    medium: "#f59e0b",
    high: "#ef4444",
    urgent: "#dc2626",
  };
  return colors[priority];
}

export function getTaskCategoryIcon(category: TaskCategory): string {
  const icons = {
    work: "💼",
    personal: "🏠",
    shopping: "🛒",
    health: "🏥",
    other: "📝",
  };
  return icons[category];
}

export function filterTasks(
  tasks: Task[],
  filters: {
    status?: TaskStatus[];
    priority?: TaskPriority[];
    category?: TaskCategory[];
    assigneeId?: string;
    search?: string;
  }
): Task[] {
  return tasks.filter((task) => {
    if (filters.status && !filters.status.includes(task.status)) {
      return false;
    }
    if (filters.priority && !filters.priority.includes(task.priority)) {
      return false;
    }
    if (filters.category && !filters.category.includes(task.category)) {
      return false;
    }
    if (filters.assigneeId && task.assigneeId !== filters.assigneeId) {
      return false;
    }
    if (filters.search) {
      const searchLower = filters.search.toLowerCase();
      const matchesTitle = task.title.toLowerCase().includes(searchLower);
      const matchesDescription = task.description
        .toLowerCase()
        .includes(searchLower);
      const matchesTags = task.tags.some((tag) =>
        tag.toLowerCase().includes(searchLower)
      );
      if (!matchesTitle && !matchesDescription && !matchesTags) {
        return false;
      }
    }
    return true;
  });
}

export function sortTasks(
  tasks: Task[],
  sortBy: string,
  sortOrder: "asc" | "desc" = "asc"
): Task[] {
  return [...tasks].sort((a, b) => {
    let aValue: any;
    let bValue: any;

    switch (sortBy) {
      case "title":
        aValue = a.title.toLowerCase();
        bValue = b.title.toLowerCase();
        break;
      case "priority":
        const priorityOrder = { urgent: 4, high: 3, medium: 2, low: 1 };
        aValue = priorityOrder[a.priority];
        bValue = priorityOrder[b.priority];
        break;
      case "dueDate":
        aValue = a.dueDate?.getTime() || 0;
        bValue = b.dueDate?.getTime() || 0;
        break;
      case "createdAt":
        aValue = a.createdAt.getTime();
        bValue = b.createdAt.getTime();
        break;
      default:
        return 0;
    }

    if (aValue < bValue) return sortOrder === "asc" ? -1 : 1;
    if (aValue > bValue) return sortOrder === "asc" ? 1 : -1;
    return 0;
  });
}

// User utilities
export function getUserInitials(user: User): string {
  return user.name
    .split(" ")
    .map((name) => name[0])
    .join("")
    .toUpperCase()
    .slice(0, 2);
}

export function getUserDisplayName(user: User): string {
  return user.name || user.email;
}

// Validation utilities
export function validateEmail(email: string): boolean {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return emailRegex.test(email);
}

export function validateTaskForm(form: {
  title: string;
  description: string;
  priority: TaskPriority;
  category: TaskCategory;
}): { isValid: boolean; errors: string[] } {
  const errors: string[] = [];

  if (!form.title.trim()) {
    errors.push("Title is required");
  }

  if (form.title.length > 100) {
    errors.push("Title must be less than 100 characters");
  }

  if (!form.description.trim()) {
    errors.push("Description is required");
  }

  if (form.description.length > 1000) {
    errors.push("Description must be less than 1000 characters");
  }

  return {
    isValid: errors.length === 0,
    errors,
  };
}

// Local storage utilities
export function saveToLocalStorage<T>(key: string, value: T): void {
  try {
    localStorage.setItem(key, JSON.stringify(value));
  } catch (error) {
    console.error("Failed to save to localStorage:", error);
  }
}

export function loadFromLocalStorage<T>(key: string, defaultValue: T): T {
  try {
    const item = localStorage.getItem(key);
    return item ? JSON.parse(item) : defaultValue;
  } catch (error) {
    console.error("Failed to load from localStorage:", error);
    return defaultValue;
  }
}

// Debounce and throttle utilities
export function debounce<T extends (...args: any[]) => any>(
  func: T,
  delay: number
): (...args: Parameters<T>) => void {
  let timeoutId: NodeJS.Timeout;

  return (...args: Parameters<T>) => {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => func(...args), delay);
  };
}

export function throttle<T extends (...args: any[]) => any>(
  func: T,
  delay: number
): (...args: Parameters<T>) => void {
  let lastCall = 0;

  return (...args: Parameters<T>) => {
    const now = Date.now();
    if (now - lastCall >= delay) {
      lastCall = now;
      func(...args);
    }
  };
}

// Error handling utilities
export function handleApiError(error: any): string {
  if (error instanceof Error) {
    return error.message;
  }
  if (typeof error === "string") {
    return error;
  }
  return "An unexpected error occurred";
}

export function isNetworkError(error: any): boolean {
  return error instanceof TypeError && error.message.includes("fetch");
}

export function isAuthError(error: any): boolean {
  return (
    error.message?.includes("401") || error.message?.includes("unauthorized")
  );
}
```

### Step 6: Create the Main Application

Create `src/index.ts`:

```typescript
// src/index.ts
import { ApiService } from "@/services/api";
import { StateManager } from "@/services/state";
import { TaskManager } from "@/components/tasks/TaskManager";
import { ProjectManager } from "@/components/projects/ProjectManager";
import { AuthManager } from "@/components/auth/AuthManager";
import { AppState, User, Task, Project } from "@/types";

class TaskManagementApp {
  private apiService: ApiService;
  private stateManager: StateManager;
  private taskManager: TaskManager;
  private projectManager: ProjectManager;
  private authManager: AuthManager;

  constructor() {
    this.apiService = new ApiService();
    this.stateManager = new StateManager();
    this.taskManager = new TaskManager(this.apiService, this.stateManager);
    this.projectManager = new ProjectManager(
      this.apiService,
      this.stateManager
    );
    this.authManager = new AuthManager(this.apiService, this.stateManager);

    this.initializeApp();
  }

  private async initializeApp(): Promise<void> {
    try {
      // Check for existing authentication
      const token = localStorage.getItem("authToken");
      if (token) {
        this.apiService.setToken(token);
        await this.loadUserData();
      }

      // Set up event listeners
      this.setupEventListeners();

      // Initialize UI
      this.initializeUI();

      console.log("Task Management App initialized successfully");
    } catch (error) {
      console.error("Failed to initialize app:", error);
      this.stateManager.setError("Failed to initialize application");
    }
  }

  private async loadUserData(): Promise<void> {
    try {
      this.stateManager.setLoading(true);

      const [user, projects] = await Promise.all([
        this.apiService.getCurrentUser(),
        this.apiService.getProjects(),
      ]);

      this.stateManager.setUser(user);
      this.stateManager.setProjects(projects);

      // Load tasks for the first project if available
      if (projects.length > 0) {
        const currentProject = projects[0];
        this.stateManager.setCurrentProject(currentProject);
        await this.loadProjectTasks(currentProject.id);
      }
    } catch (error) {
      console.error("Failed to load user data:", error);
      this.stateManager.setError("Failed to load user data");
    } finally {
      this.stateManager.setLoading(false);
    }
  }

  private async loadProjectTasks(projectId: string): Promise<void> {
    try {
      const tasks = await this.apiService.getTasks(projectId);
      this.stateManager.setTasks(tasks.data);
    } catch (error) {
      console.error("Failed to load project tasks:", error);
      this.stateManager.setError("Failed to load project tasks");
    }
  }

  private setupEventListeners(): void {
    // Listen for state changes
    this.stateManager.subscribe((state: AppState) => {
      this.renderApp(state);
    });

    // Listen for authentication events
    this.authManager.on("login", async (user: User) => {
      await this.loadUserData();
    });

    this.authManager.on("logout", () => {
      this.stateManager.reset();
      localStorage.removeItem("authToken");
    });

    // Listen for project changes
    this.projectManager.on("projectSelected", async (project: Project) => {
      this.stateManager.setCurrentProject(project);
      await this.loadProjectTasks(project.id);
    });

    // Listen for task changes
    this.taskManager.on("taskCreated", (task: Task) => {
      this.stateManager.addTask(task);
    });

    this.taskManager.on("taskUpdated", (task: Task) => {
      this.stateManager.updateTask(task);
    });

    this.taskManager.on("taskDeleted", (taskId: string) => {
      this.stateManager.removeTask(taskId);
    });
  }

  private initializeUI(): void {
    const appContainer = document.getElementById("app");
    if (!appContainer) {
      throw new Error("App container not found");
    }

    // Create main layout
    appContainer.innerHTML = `
      <div class="app-layout">
        <header class="app-header">
          <h1>Task Manager</h1>
          <div class="user-info" id="user-info"></div>
        </header>
        <main class="app-main">
          <aside class="sidebar" id="sidebar"></aside>
          <section class="content" id="content"></section>
        </main>
        <footer class="app-footer">
          <p>&copy; 2024 Task Manager. All rights reserved.</p>
        </footer>
      </div>
    `;

    // Initialize components
    this.authManager.initialize(document.getElementById("user-info"));
    this.projectManager.initialize(document.getElementById("sidebar"));
    this.taskManager.initialize(document.getElementById("content"));
  }

  private renderApp(state: AppState): void {
    // Update loading state
    const loadingElement = document.getElementById("loading");
    if (loadingElement) {
      loadingElement.style.display = state.loading ? "block" : "none";
    }

    // Update error state
    const errorElement = document.getElementById("error");
    if (errorElement) {
      if (state.error) {
        errorElement.textContent = state.error;
        errorElement.style.display = "block";
      } else {
        errorElement.style.display = "none";
      }
    }

    // Update content based on authentication state
    const contentElement = document.getElementById("content");
    if (contentElement) {
      if (!state.user) {
        contentElement.innerHTML = `
          <div class="welcome-screen">
            <h2>Welcome to Task Manager</h2>
            <p>Please sign in to continue</p>
          </div>
        `;
      } else if (!state.currentProject) {
        contentElement.innerHTML = `
          <div class="no-project">
            <h2>No Project Selected</h2>
            <p>Please select a project to view tasks</p>
          </div>
        `;
      }
    }
  }

  // Public methods
  public async createTask(taskData: any): Promise<void> {
    const currentProject = this.stateManager.getCurrentProject();
    if (!currentProject) {
      throw new Error("No project selected");
    }

    await this.taskManager.createTask(currentProject.id, taskData);
  }

  public async updateTask(taskId: string, updates: any): Promise<void> {
    const currentProject = this.stateManager.getCurrentProject();
    if (!currentProject) {
      throw new Error("No project selected");
    }

    await this.taskManager.updateTask(currentProject.id, taskId, updates);
  }

  public async deleteTask(taskId: string): Promise<void> {
    const currentProject = this.stateManager.getCurrentProject();
    if (!currentProject) {
      throw new Error("No project selected");
    }

    await this.taskManager.deleteTask(currentProject.id, taskId);
  }

  public async createProject(projectData: any): Promise<void> {
    await this.projectManager.createProject(projectData);
  }

  public async updateProject(projectId: string, updates: any): Promise<void> {
    await this.projectManager.updateProject(projectId, updates);
  }

  public async deleteProject(projectId: string): Promise<void> {
    await this.projectManager.deleteProject(projectId);
  }
}

// Initialize the app when DOM is loaded
document.addEventListener("DOMContentLoaded", () => {
  const app = new TaskManagementApp();

  // Make app available globally for debugging
  (window as any).taskManagerApp = app;
});

// Export for testing
export { TaskManagementApp };
```

### Step 7: Create the HTML File

Create `public/index.html`:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Task Manager</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <div id="app">
      <div id="loading" class="loading" style="display: none;">
        <div class="spinner"></div>
        <p>Loading...</p>
      </div>
      <div id="error" class="error" style="display: none;"></div>
    </div>
    <script src="dist/index.js"></script>
  </body>
</html>
```

### Step 8: Create the CSS File

Create `public/styles.css`:

```css
/* public/styles.css */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  line-height: 1.6;
  color: #333;
  background-color: #f5f5f5;
}

.app-layout {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.app-header {
  background: #fff;
  padding: 1rem 2rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.app-header h1 {
  color: #2563eb;
  font-size: 1.5rem;
}

.app-main {
  display: flex;
  flex: 1;
}

.sidebar {
  width: 250px;
  background: #fff;
  padding: 1rem;
  box-shadow: 2px 0 4px rgba(0, 0, 0, 0.1);
}

.content {
  flex: 1;
  padding: 2rem;
  background: #f5f5f5;
}

.app-footer {
  background: #333;
  color: #fff;
  text-align: center;
  padding: 1rem;
}

.loading {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(255, 255, 255, 0.9);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.spinner {
  width: 40px;
  height: 40px;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #2563eb;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}

.error {
  background: #fee;
  color: #c33;
  padding: 1rem;
  margin: 1rem;
  border-radius: 4px;
  border: 1px solid #fcc;
}

.welcome-screen,
.no-project {
  text-align: center;
  padding: 4rem 2rem;
}

.welcome-screen h2,
.no-project h2 {
  color: #2563eb;
  margin-bottom: 1rem;
}

.welcome-screen p,
.no-project p {
  color: #666;
  font-size: 1.1rem;
}

/* Task styles */
.task-list {
  display: grid;
  gap: 1rem;
}

.task-card {
  background: #fff;
  padding: 1.5rem;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  border-left: 4px solid #e5e7eb;
}

.task-card.high-priority {
  border-left-color: #ef4444;
}

.task-card.medium-priority {
  border-left-color: #f59e0b;
}

.task-card.low-priority {
  border-left-color: #10b981;
}

.task-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1rem;
}

.task-title {
  font-size: 1.2rem;
  font-weight: 600;
  color: #111;
  margin-bottom: 0.5rem;
}

.task-meta {
  display: flex;
  gap: 1rem;
  font-size: 0.9rem;
  color: #666;
}

.task-description {
  color: #555;
  margin-bottom: 1rem;
}

.task-tags {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.task-tag {
  background: #e5e7eb;
  color: #374151;
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
  font-size: 0.8rem;
}

/* Form styles */
.form-group {
  margin-bottom: 1rem;
}

.form-label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: #374151;
}

.form-input,
.form-select,
.form-textarea {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #d1d5db;
  border-radius: 4px;
  font-size: 1rem;
}

.form-textarea {
  resize: vertical;
  min-height: 100px;
}

.form-button {
  background: #2563eb;
  color: #fff;
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  cursor: pointer;
  transition: background-color 0.2s;
}

.form-button:hover {
  background: #1d4ed8;
}

.form-button:disabled {
  background: #9ca3af;
  cursor: not-allowed;
}

/* Responsive design */
@media (max-width: 768px) {
  .app-main {
    flex-direction: column;
  }

  .sidebar {
    width: 100%;
    order: 2;
  }

  .content {
    order: 1;
  }

  .app-header {
    padding: 1rem;
  }

  .app-header h1 {
    font-size: 1.2rem;
  }
}
```

### Step 9: Test Your Application

```bash
# Install dependencies
npm install

# Build the project
npm run build

# Start development server
npm run serve

# Run tests
npm run test

# Run linter
npm run lint
```

## 🧠 Reflection

How does TS improve code quality?

**Think about:**

- What are the benefits of using TypeScript in a real-world project?
- How does proper typing help with code maintainability?
- What patterns and practices make TypeScript code more robust?
- How does TypeScript help with team collaboration?

**Write your answer here:**

```
[Your reflection goes here - just a few sentences about what you learned]
```

## 📖 Additional Reading

- [TypeScript Best Practices](https://typescript-eslint.io/docs/linting/typed-linting/)
- [TypeScript Design Patterns](https://www.typescriptlang.org/docs/handbook/2/classes.html)
- [TypeScript Performance](https://www.typescriptlang.org/docs/handbook/2/template-literal-types.html)

## ✅ Success Criteria

- [ ] I can apply all TypeScript concepts to a real-world project
- [ ] I can build a comprehensive application with proper typing
- [ ] I can implement best practices and patterns
- [ ] I can create a production-ready TypeScript application
- [ ] I can review and refactor TypeScript code
- [ ] I understand how TypeScript improves code quality
- [ ] I successfully built a complete task management system
- [ ] I can debug complex TypeScript applications
- [ ] I understand how to maintain large TypeScript codebases

## 🎉 Congratulations!

You've completed the Advanced TypeScript section! You now have a comprehensive understanding of TypeScript and can build production-ready applications. You've learned:

- **TypeScript Setup & Configuration**: How to set up professional development environments
- **Basic Types & Interfaces**: How to create type-safe code
- **Function Typing & Generics**: How to build reusable, flexible code
- **Enums & Literal Types**: How to create type-safe constants
- **DOM Manipulation**: How to safely work with web APIs
- **Async/Await**: How to handle asynchronous operations
- **Build Tools & Configuration**: How to set up professional workflows
- **Real-World Projects**: How to apply everything in practice

Tomorrow we'll start learning React fundamentals - how to build modern user interfaces with React and TypeScript!
