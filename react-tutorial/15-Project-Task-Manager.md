# Module 15: Project - Task Manager Application

## Project Overview
Build a comprehensive Task Manager application that demonstrates all React concepts learned throughout the course. This project will serve as a portfolio piece showcasing modern React development practices.

## Features We'll Build
- ✅ User authentication and authorization
- ✅ Task CRUD operations with categories and priorities
- ✅ Real-time collaboration features
- ✅ Advanced filtering and search
- ✅ Drag-and-drop task management
- ✅ Responsive design with dark/light theme
- ✅ Offline functionality with sync
- ✅ Performance optimizations
- ✅ Comprehensive testing
- ✅ Production deployment

## Learning Objectives
By building this project, you will:
- Apply all React concepts in a real-world application
- Implement complex state management patterns
- Build reusable components and custom hooks
- Handle real-time data and offline scenarios
- Create a production-ready application
- Practice modern development workflows

## Project Structure

```
task-manager/
├── public/
│   ├── index.html
│   ├── manifest.json
│   └── service-worker.js
├── src/
│   ├── components/
│   │   ├── common/
│   │   │   ├── Button/
│   │   │   ├── Input/
│   │   │   ├── Modal/
│   │   │   └── Loading/
│   │   ├── auth/
│   │   │   ├── LoginForm/
│   │   │   ├── RegisterForm/
│   │   │   └── ProtectedRoute/
│   │   ├── tasks/
│   │   │   ├── TaskList/
│   │   │   ├── TaskCard/
│   │   │   ├── TaskForm/
│   │   │   └── TaskFilters/
│   │   └── layout/
│   │       ├── Header/
│   │       ├── Sidebar/
│   │       └── Layout/
│   ├── contexts/
│   │   ├── AuthContext.js
│   │   ├── ThemeContext.js
│   │   └── TaskContext.js
│   ├── hooks/
│   │   ├── useAuth.js
│   │   ├── useTasks.js
│   │   ├── useLocalStorage.js
│   │   ├── useDebounce.js
│   │   └── useWebSocket.js
│   ├── services/
│   │   ├── api.js
│   │   ├── auth.js
│   │   ├── tasks.js
│   │   └── storage.js
│   ├── utils/
│   │   ├── constants.js
│   │   ├── helpers.js
│   │   └── validation.js
│   ├── styles/
│   │   ├── globals.css
│   │   ├── themes.css
│   │   └── components/
│   ├── tests/
│   │   ├── __mocks__/
│   │   ├── components/
│   │   ├── hooks/
│   │   └── utils/
│   ├── App.js
│   └── index.js
├── package.json
├── README.md
└── .env.example
```

## Phase 1: Project Setup and Foundation

### Initial Setup
```bash
# Create the project
npx create-react-app task-manager
cd task-manager

# Install additional dependencies
npm install \
  @reduxjs/toolkit react-redux \
  react-router-dom \
  react-hook-form \
  react-dnd react-dnd-html5-backend \
  date-fns \
  uuid \
  axios \
  socket.io-client \
  dexie \
  react-hot-toast \
  framer-motion \
  @testing-library/react \
  @testing-library/jest-dom \
  @testing-library/user-event

# Development dependencies
npm install -D \
  tailwindcss \
  @types/react \
  @types/react-dom \
  eslint-plugin-testing-library \
  msw
```

### Project Configuration
```javascript
// src/config/index.js
const config = {
  // API Configuration
  apiUrl: process.env.REACT_APP_API_URL || 'http://localhost:3001/api',
  socketUrl: process.env.REACT_APP_SOCKET_URL || 'http://localhost:3001',
  
  // App Configuration
  appName: 'TaskMaster Pro',
  version: process.env.REACT_APP_VERSION || '1.0.0',
  
  // Feature Flags
  features: {
    realTimeSync: process.env.REACT_APP_REALTIME_SYNC !== 'false',
    offlineMode: process.env.REACT_APP_OFFLINE_MODE !== 'false',
    darkMode: process.env.REACT_APP_DARK_MODE !== 'false',
    collaboration: process.env.REACT_APP_COLLABORATION === 'true'
  },
  
  // Local Storage Keys
  storageKeys: {
    auth: 'taskmaster_auth',
    tasks: 'taskmaster_tasks',
    preferences: 'taskmaster_preferences'
  },
  
  // Task Configuration
  taskPriorities: ['low', 'medium', 'high', 'urgent'],
  taskStatuses: ['todo', 'in-progress', 'review', 'done'],
  taskCategories: ['work', 'personal', 'shopping', 'health', 'other'],
  
  // Pagination
  pageSize: 20,
  
  // Debounce delays
  searchDelay: 300,
  autoSaveDelay: 1000
};

export default config;
```

### Theme System Setup
```javascript
// src/contexts/ThemeContext.js
import React, { createContext, useContext, useReducer, useEffect } from 'react';
import { useLocalStorage } from '../hooks/useLocalStorage';

const ThemeContext = createContext();

const themes = {
  light: {
    name: 'light',
    colors: {
      primary: '#3B82F6',
      primaryHover: '#2563EB',
      secondary: '#64748B',
      accent: '#06B6D4',
      background: '#FFFFFF',
      backgroundSecondary: '#F8FAFC',
      surface: '#FFFFFF',
      text: '#1E293B',
      textSecondary: '#64748B',
      border: '#E2E8F0',
      success: '#10B981',
      warning: '#F59E0B',
      error: '#EF4444',
      shadow: 'rgba(0, 0, 0, 0.1)'
    }
  },
  dark: {
    name: 'dark',
    colors: {
      primary: '#3B82F6',
      primaryHover: '#2563EB',
      secondary: '#64748B',
      accent: '#06B6D4',
      background: '#0F172A',
      backgroundSecondary: '#1E293B',
      surface: '#334155',
      text: '#F8FAFC',
      textSecondary: '#CBD5E1',
      border: '#475569',
      success: '#10B981',
      warning: '#F59E0B',
      error: '#EF4444',
      shadow: 'rgba(0, 0, 0, 0.3)'
    }
  }
};

const themeReducer = (state, action) => {
  switch (action.type) {
    case 'SET_THEME':
      return {
        ...state,
        currentTheme: action.payload,
        theme: themes[action.payload]
      };
    case 'TOGGLE_THEME':
      const newTheme = state.currentTheme === 'light' ? 'dark' : 'light';
      return {
        ...state,
        currentTheme: newTheme,
        theme: themes[newTheme]
      };
    default:
      return state;
  }
};

export function ThemeProvider({ children }) {
  const [storedTheme, setStoredTheme] = useLocalStorage('theme', 'light');
  
  const [state, dispatch] = useReducer(themeReducer, {
    currentTheme: storedTheme,
    theme: themes[storedTheme],
    themes
  });

  useEffect(() => {
    setStoredTheme(state.currentTheme);
    
    // Apply CSS custom properties
    const root = document.documentElement;
    Object.entries(state.theme.colors).forEach(([key, value]) => {
      root.style.setProperty(`--color-${key}`, value);
    });
  }, [state.currentTheme, state.theme, setStoredTheme]);

  const setTheme = (theme) => {
    dispatch({ type: 'SET_THEME', payload: theme });
  };

  const toggleTheme = () => {
    dispatch({ type: 'TOGGLE_THEME' });
  };

  return (
    <ThemeContext.Provider value={{ ...state, setTheme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export const useTheme = () => {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within a ThemeProvider');
  }
  return context;
};
```

## Phase 2: Authentication System

### Auth Context and Service
```javascript
// src/contexts/AuthContext.js
import React, { createContext, useContext, useReducer, useEffect } from 'react';
import { authService } from '../services/auth';
import { useLocalStorage } from '../hooks/useLocalStorage';
import toast from 'react-hot-toast';

const AuthContext = createContext();

const authReducer = (state, action) => {
  switch (action.type) {
    case 'AUTH_LOADING':
      return { ...state, isLoading: action.payload };
    case 'AUTH_SUCCESS':
      return {
        ...state,
        user: action.payload.user,
        token: action.payload.token,
        isAuthenticated: true,
        isLoading: false,
        error: null
      };
    case 'AUTH_ERROR':
      return {
        ...state,
        user: null,
        token: null,
        isAuthenticated: false,
        isLoading: false,
        error: action.payload
      };
    case 'AUTH_LOGOUT':
      return {
        ...state,
        user: null,
        token: null,
        isAuthenticated: false,
        isLoading: false,
        error: null
      };
    case 'UPDATE_USER':
      return {
        ...state,
        user: { ...state.user, ...action.payload }
      };
    default:
      return state;
  }
};

const initialState = {
  user: null,
  token: null,
  isAuthenticated: false,
  isLoading: true,
  error: null
};

export function AuthProvider({ children }) {
  const [state, dispatch] = useReducer(authReducer, initialState);
  const [storedAuth, setStoredAuth] = useLocalStorage('auth', null);

  useEffect(() => {
    const initializeAuth = async () => {
      if (storedAuth?.token) {
        try {
          authService.setAuthToken(storedAuth.token);
          const user = await authService.verifyToken();
          dispatch({
            type: 'AUTH_SUCCESS',
            payload: { user, token: storedAuth.token }
          });
        } catch (error) {
          console.error('Token verification failed:', error);
          setStoredAuth(null);
          dispatch({ type: 'AUTH_ERROR', payload: 'Session expired' });
        }
      } else {
        dispatch({ type: 'AUTH_LOADING', payload: false });
      }
    };

    initializeAuth();
  }, [storedAuth, setStoredAuth]);

  const login = async (credentials) => {
    dispatch({ type: 'AUTH_LOADING', payload: true });
    
    try {
      const response = await authService.login(credentials);
      
      setStoredAuth({
        token: response.token,
        user: response.user
      });
      
      dispatch({
        type: 'AUTH_SUCCESS',
        payload: response
      });
      
      toast.success(`Welcome back, ${response.user.name}!`);
      return response;
    } catch (error) {
      dispatch({
        type: 'AUTH_ERROR',
        payload: error.message || 'Login failed'
      });
      toast.error(error.message || 'Login failed');
      throw error;
    }
  };

  const register = async (userData) => {
    dispatch({ type: 'AUTH_LOADING', payload: true });
    
    try {
      const response = await authService.register(userData);
      
      setStoredAuth({
        token: response.token,
        user: response.user
      });
      
      dispatch({
        type: 'AUTH_SUCCESS',
        payload: response
      });
      
      toast.success(`Welcome to TaskMaster, ${response.user.name}!`);
      return response;
    } catch (error) {
      dispatch({
        type: 'AUTH_ERROR',
        payload: error.message || 'Registration failed'
      });
      toast.error(error.message || 'Registration failed');
      throw error;
    }
  };

  const logout = async () => {
    try {
      await authService.logout();
    } catch (error) {
      console.warn('Logout API call failed:', error);
    }
    
    setStoredAuth(null);
    authService.clearAuthToken();
    dispatch({ type: 'AUTH_LOGOUT' });
    toast.success('Logged out successfully');
  };

  const updateUser = (userData) => {
    dispatch({ type: 'UPDATE_USER', payload: userData });
    
    if (storedAuth) {
      setStoredAuth({
        ...storedAuth,
        user: { ...storedAuth.user, ...userData }
      });
    }
  };

  const value = {
    ...state,
    login,
    register,
    logout,
    updateUser
  };

  return (
    <AuthContext.Provider value={value}>
      {children}
    </AuthContext.Provider>
  );
}

export const useAuth = () => {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within an AuthProvider');
  }
  return context;
};
```

### Authentication Service
```javascript
// src/services/auth.js
import axios from 'axios';
import config from '../config';

class AuthService {
  constructor() {
    this.api = axios.create({
      baseURL: config.apiUrl,
      timeout: 10000,
    });
    
    this.setupInterceptors();
  }

  setupInterceptors() {
    // Request interceptor to add auth token
    this.api.interceptors.request.use(
      (config) => {
        const token = this.getAuthToken();
        if (token) {
          config.headers.Authorization = `Bearer ${token}`;
        }
        return config;
      },
      (error) => Promise.reject(error)
    );

    // Response interceptor for error handling
    this.api.interceptors.response.use(
      (response) => response,
      (error) => {
        if (error.response?.status === 401) {
          this.clearAuthToken();
          window.location.href = '/login';
        }
        return Promise.reject(error);
      }
    );
  }

  setAuthToken(token) {
    localStorage.setItem('auth_token', token);
  }

  getAuthToken() {
    return localStorage.getItem('auth_token');
  }

  clearAuthToken() {
    localStorage.removeItem('auth_token');
  }

  async login(credentials) {
    try {
      const response = await this.api.post('/auth/login', credentials);
      
      if (response.data.token) {
        this.setAuthToken(response.data.token);
      }
      
      return response.data;
    } catch (error) {
      throw this.handleError(error);
    }
  }

  async register(userData) {
    try {
      const response = await this.api.post('/auth/register', userData);
      
      if (response.data.token) {
        this.setAuthToken(response.data.token);
      }
      
      return response.data;
    } catch (error) {
      throw this.handleError(error);
    }
  }

  async logout() {
    try {
      await this.api.post('/auth/logout');
    } catch (error) {
      console.warn('Logout API call failed:', error);
    } finally {
      this.clearAuthToken();
    }
  }

  async verifyToken() {
    try {
      const response = await this.api.get('/auth/me');
      return response.data.user;
    } catch (error) {
      throw this.handleError(error);
    }
  }

  async updateProfile(userData) {
    try {
      const response = await this.api.patch('/auth/profile', userData);
      return response.data.user;
    } catch (error) {
      throw this.handleError(error);
    }
  }

  async changePassword(passwordData) {
    try {
      const response = await this.api.patch('/auth/password', passwordData);
      return response.data;
    } catch (error) {
      throw this.handleError(error);
    }
  }

  handleError(error) {
    if (error.response) {
      // Server responded with error status
      const message = error.response.data?.message || 'Server error';
      return new Error(message);
    } else if (error.request) {
      // Network error
      return new Error('Network error. Please check your connection.');
    } else {
      // Other error
      return new Error('An unexpected error occurred');
    }
  }
}

export const authService = new AuthService();
```

### Login Form Component
```jsx
// src/components/auth/LoginForm/LoginForm.jsx
import React, { useState } from 'react';
import { Link, useNavigate, useLocation } from 'react-router-dom';
import { useAuth } from '../../../contexts/AuthContext';
import { Button } from '../../common/Button';
import { Input } from '../../common/Input';
import { validateEmail } from '../../../utils/validation';
import './LoginForm.css';

const LoginForm = () => {
  const [formData, setFormData] = useState({
    email: '',
    password: ''
  });
  const [errors, setErrors] = useState({});
  const [isSubmitting, setIsSubmitting] = useState(false);
  
  const { login, isLoading } = useAuth();
  const navigate = useNavigate();
  const location = useLocation();
  
  const from = location.state?.from?.pathname || '/dashboard';

  const validateForm = () => {
    const newErrors = {};
    
    if (!formData.email) {
      newErrors.email = 'Email is required';
    } else if (!validateEmail(formData.email)) {
      newErrors.email = 'Please enter a valid email';
    }
    
    if (!formData.password) {
      newErrors.password = 'Password is required';
    } else if (formData.password.length < 6) {
      newErrors.password = 'Password must be at least 6 characters';
    }
    
    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({ ...prev, [name]: value }));
    
    // Clear error when user starts typing
    if (errors[name]) {
      setErrors(prev => ({ ...prev, [name]: '' }));
    }
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    
    if (!validateForm()) return;
    
    setIsSubmitting(true);
    
    try {
      await login(formData);
      navigate(from, { replace: true });
    } catch (error) {
      // Error is handled by AuthContext
    } finally {
      setIsSubmitting(false);
    }
  };

  const isFormDisabled = isLoading || isSubmitting;

  return (
    <div className="login-form">
      <div className="login-form__header">
        <h1>Welcome Back</h1>
        <p>Sign in to your TaskMaster account</p>
      </div>
      
      <form onSubmit={handleSubmit} className="login-form__form">
        <div className="form-group">
          <Input
            type="email"
            name="email"
            placeholder="Enter your email"
            value={formData.email}
            onChange={handleChange}
            error={errors.email}
            disabled={isFormDisabled}
            autoComplete="email"
            autoFocus
          />
        </div>
        
        <div className="form-group">
          <Input
            type="password"
            name="password"
            placeholder="Enter your password"
            value={formData.password}
            onChange={handleChange}
            error={errors.password}
            disabled={isFormDisabled}
            autoComplete="current-password"
          />
        </div>
        
        <div className="form-actions">
          <Button
            type="submit"
            variant="primary"
            size="large"
            loading={isFormDisabled}
            fullWidth
          >
            Sign In
          </Button>
        </div>
        
        <div className="login-form__footer">
          <Link to="/forgot-password" className="forgot-password-link">
            Forgot your password?
          </Link>
          
          <p className="signup-prompt">
            Don't have an account?{' '}
            <Link to="/register" className="signup-link">
              Sign up here
            </Link>
          </p>
        </div>
      </form>
    </div>
  );
};

export default LoginForm;
```

## Phase 3: Task Management System

### Task Context and Reducer
```javascript
// src/contexts/TaskContext.js
import React, { createContext, useContext, useReducer, useEffect } from 'react';
import { taskService } from '../services/tasks';
import { useAuth } from './AuthContext';
import { useLocalStorage } from '../hooks/useLocalStorage';
import toast from 'react-hot-toast';

const TaskContext = createContext();

const taskReducer = (state, action) => {
  switch (action.type) {
    case 'SET_LOADING':
      return { ...state, isLoading: action.payload };
    
    case 'SET_TASKS':
      return {
        ...state,
        tasks: action.payload,
        isLoading: false,
        error: null
      };
    
    case 'ADD_TASK':
      return {
        ...state,
        tasks: [action.payload, ...state.tasks],
        totalCount: state.totalCount + 1
      };
    
    case 'UPDATE_TASK':
      return {
        ...state,
        tasks: state.tasks.map(task =>
          task.id === action.payload.id ? { ...task, ...action.payload } : task
        )
      };
    
    case 'DELETE_TASK':
      return {
        ...state,
        tasks: state.tasks.filter(task => task.id !== action.payload),
        totalCount: state.totalCount - 1
      };
    
    case 'SET_FILTERS':
      return {
        ...state,
        filters: { ...state.filters, ...action.payload }
      };
    
    case 'SET_SEARCH':
      return {
        ...state,
        searchQuery: action.payload
      };
    
    case 'SET_SORT':
      return {
        ...state,
        sortBy: action.payload.sortBy,
        sortOrder: action.payload.sortOrder
      };
    
    case 'SET_VIEW':
      return {
        ...state,
        viewMode: action.payload
      };
    
    case 'SET_ERROR':
      return {
        ...state,
        error: action.payload,
        isLoading: false
      };
    
    case 'BULK_UPDATE':
      return {
        ...state,
        tasks: state.tasks.map(task =>
          action.payload.taskIds.includes(task.id)
            ? { ...task, ...action.payload.updates }
            : task
        )
      };
    
    case 'SET_SELECTED':
      return {
        ...state,
        selectedTasks: action.payload
      };
    
    default:
      return state;
  }
};

const initialState = {
  tasks: [],
  isLoading: false,
  error: null,
  filters: {
    status: 'all',
    priority: 'all',
    category: 'all',
    assignee: 'all',
    dueDate: 'all'
  },
  searchQuery: '',
  sortBy: 'createdAt',
  sortOrder: 'desc',
  viewMode: 'list',
  selectedTasks: [],
  totalCount: 0,
  currentPage: 1,
  hasMore: true
};

export function TaskProvider({ children }) {
  const [state, dispatch] = useReducer(taskReducer, initialState);
  const { user } = useAuth();
  const [cachedTasks, setCachedTasks] = useLocalStorage('tasks', []);

  // Load tasks on mount and when filters change
  useEffect(() => {
    if (user) {
      loadTasks();
    }
  }, [user, state.filters, state.searchQuery, state.sortBy, state.sortOrder]);

  const loadTasks = async (page = 1, append = false) => {
    if (!append) {
      dispatch({ type: 'SET_LOADING', payload: true });
    }

    try {
      const params = {
        page,
        limit: 20,
        ...state.filters,
        search: state.searchQuery,
        sortBy: state.sortBy,
        sortOrder: state.sortOrder
      };

      const response = await taskService.getTasks(params);
      
      const tasks = append 
        ? [...state.tasks, ...response.tasks]
        : response.tasks;

      dispatch({ type: 'SET_TASKS', payload: tasks });
      
      // Cache tasks for offline access
      setCachedTasks(tasks);
      
      return response;
    } catch (error) {
      console.error('Failed to load tasks:', error);
      
      // Fallback to cached tasks if available
      if (!append && cachedTasks.length > 0) {
        dispatch({ type: 'SET_TASKS', payload: cachedTasks });
        toast.error('Using offline data. Some tasks may be outdated.');
      } else {
        dispatch({ type: 'SET_ERROR', payload: error.message });
        toast.error('Failed to load tasks');
      }
    }
  };

  const createTask = async (taskData) => {
    try {
      const newTask = await taskService.createTask(taskData);
      dispatch({ type: 'ADD_TASK', payload: newTask });
      toast.success('Task created successfully');
      return newTask;
    } catch (error) {
      console.error('Failed to create task:', error);
      toast.error('Failed to create task');
      throw error;
    }
  };

  const updateTask = async (taskId, updates) => {
    try {
      const updatedTask = await taskService.updateTask(taskId, updates);
      dispatch({ type: 'UPDATE_TASK', payload: updatedTask });
      toast.success('Task updated successfully');
      return updatedTask;
    } catch (error) {
      console.error('Failed to update task:', error);
      toast.error('Failed to update task');
      throw error;
    }
  };

  const deleteTask = async (taskId) => {
    try {
      await taskService.deleteTask(taskId);
      dispatch({ type: 'DELETE_TASK', payload: taskId });
      toast.success('Task deleted successfully');
    } catch (error) {
      console.error('Failed to delete task:', error);
      toast.error('Failed to delete task');
      throw error;
    }
  };

  const bulkUpdateTasks = async (taskIds, updates) => {
    try {
      await taskService.bulkUpdate(taskIds, updates);
      dispatch({
        type: 'BULK_UPDATE',
        payload: { taskIds, updates }
      });
      toast.success(`${taskIds.length} tasks updated`);
    } catch (error) {
      console.error('Failed to bulk update tasks:', error);
      toast.error('Failed to update tasks');
      throw error;
    }
  };

  const setFilters = (filters) => {
    dispatch({ type: 'SET_FILTERS', payload: filters });
  };

  const setSearch = (query) => {
    dispatch({ type: 'SET_SEARCH', payload: query });
  };

  const setSort = (sortBy, sortOrder = 'desc') => {
    dispatch({ type: 'SET_SORT', payload: { sortBy, sortOrder } });
  };

  const setViewMode = (mode) => {
    dispatch({ type: 'SET_VIEW', payload: mode });
  };

  const setSelectedTasks = (taskIds) => {
    dispatch({ type: 'SET_SELECTED', payload: taskIds });
  };

  const loadMoreTasks = async () => {
    if (state.hasMore && !state.isLoading) {
      await loadTasks(state.currentPage + 1, true);
    }
  };

  const refreshTasks = async () => {
    await loadTasks(1, false);
  };

  const value = {
    ...state,
    loadTasks,
    createTask,
    updateTask,
    deleteTask,
    bulkUpdateTasks,
    setFilters,
    setSearch,
    setSort,
    setViewMode,
    setSelectedTasks,
    loadMoreTasks,
    refreshTasks
  };

  return (
    <TaskContext.Provider value={value}>
      {children}
    </TaskContext.Provider>
  );
}

export const useTasks = () => {
  const context = useContext(TaskContext);
  if (!context) {
    throw new Error('useTasks must be used within a TaskProvider');
  }
  return context;
};
```

This is just the beginning of our comprehensive Task Manager project. The full implementation continues with:

## Upcoming Sections (Preview)

### Phase 4: Component Development
- Reusable UI components (Button, Input, Modal, etc.)
- Task-specific components (TaskCard, TaskForm, TaskList)
- Layout components (Header, Sidebar, Layout)

### Phase 5: Advanced Features
- Drag and drop functionality
- Real-time collaboration with WebSockets
- Offline support with IndexedDB
- Advanced filtering and search
- File attachments and comments

### Phase 6: Performance Optimization
- Component memoization
- Virtual scrolling for large lists
- Code splitting and lazy loading
- Bundle optimization

### Phase 7: Testing
- Unit tests for components and hooks
- Integration tests for user flows
- E2E tests with Cypress
- Performance testing

### Phase 8: Deployment
- Production build optimization
- CI/CD pipeline setup
- Docker containerization
- Cloud deployment

## Key Takeaways

This project demonstrates:
1. **Real-world Architecture**: Proper folder structure and separation of concerns
2. **State Management**: Complex state with Context API and useReducer
3. **Performance**: Optimizations for large datasets and frequent updates
4. **User Experience**: Responsive design, loading states, and error handling
5. **Modern Practices**: Hooks, functional components, and modern React patterns

## Next Steps

Continue implementing each phase of the Task Manager to build a production-ready React application that showcases all the skills learned throughout this course.

This project serves as a comprehensive example of modern React development and can be used as a portfolio piece to demonstrate your React expertise.