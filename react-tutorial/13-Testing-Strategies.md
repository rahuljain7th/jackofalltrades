# Module 13: Testing Strategies

## Learning Objectives
By the end of this module, you will understand:
- Testing philosophy and strategies in React
- Unit testing with Jest and React Testing Library
- Integration testing patterns
- End-to-end testing with Cypress/Playwright
- Mocking strategies and best practices
- Test-driven development (TDD) with React
- Testing custom hooks and context

## Angular vs React: Testing Comparison

### Angular Testing Approach
```typescript
// Angular: TestBed and component testing
describe('UserComponent', () => {
  let component: UserComponent;
  let fixture: ComponentFixture<UserComponent>;

  beforeEach(() => {
    TestBed.configureTestingModule({
      declarations: [UserComponent],
      imports: [HttpClientTestingModule]
    });
    fixture = TestBed.createComponent(UserComponent);
    component = fixture.componentInstance;
  });

  it('should display user name', () => {
    component.user = { name: 'John', email: 'john@example.com' };
    fixture.detectChanges();
    expect(fixture.nativeElement.textContent).toContain('John');
  });
});
```

### React Testing Philosophy
```jsx
// React: React Testing Library approach
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

test('displays user name and handles click', async () => {
  const user = userEvent.setup();
  const mockOnClick = jest.fn();
  
  render(<UserCard user={{ name: 'John' }} onClick={mockOnClick} />);
  
  // Test what user sees
  expect(screen.getByText('John')).toBeInTheDocument();
  
  // Test user interaction
  await user.click(screen.getByRole('button'));
  expect(mockOnClick).toHaveBeenCalled();
});
```

## Testing Environment Setup

### Jest Configuration
```javascript
// jest.config.js
module.exports = {
  testEnvironment: 'jsdom',
  setupFilesAfterEnv: ['<rootDir>/src/setupTests.js'],
  moduleNameMapping: {
    '\\.(css|less|scss|sass)$': 'identity-obj-proxy',
    '\\.(jpg|jpeg|png|gif|eot|otf|webp|svg|ttf|woff|woff2)$': 'jest-transform-stub'
  },
  collectCoverageFrom: [
    'src/**/*.{js,jsx}',
    '!src/index.js',
    '!src/serviceWorker.js',
    '!src/**/*.stories.js'
  ],
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80
    }
  }
};
```

### Setup File
```javascript
// src/setupTests.js
import '@testing-library/jest-dom';
import { configure } from '@testing-library/react';

// Configure testing library
configure({ testIdAttribute: 'data-testid' });

// Mock window methods
Object.defineProperty(window, 'matchMedia', {
  writable: true,
  value: jest.fn().mockImplementation(query => ({
    matches: false,
    media: query,
    onchange: null,
    addListener: jest.fn(),
    removeListener: jest.fn(),
    addEventListener: jest.fn(),
    removeEventListener: jest.fn(),
    dispatchEvent: jest.fn(),
  })),
});

// Mock IntersectionObserver
global.IntersectionObserver = jest.fn().mockImplementation(() => ({
  observe: jest.fn(),
  unobserve: jest.fn(),
  disconnect: jest.fn(),
}));
```

## Unit Testing Components

### Basic Component Testing
```jsx
// UserProfile.jsx
function UserProfile({ user, onEdit, isEditing }) {
  if (!user) {
    return <div data-testid="loading">Loading...</div>;
  }

  return (
    <div data-testid="user-profile">
      <h2 data-testid="user-name">{user.name}</h2>
      <p data-testid="user-email">{user.email}</p>
      {isEditing ? (
        <button onClick={onEdit} data-testid="save-button">
          Save
        </button>
      ) : (
        <button onClick={onEdit} data-testid="edit-button">
          Edit
        </button>
      )}
    </div>
  );
}

// UserProfile.test.jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import UserProfile from './UserProfile';

describe('UserProfile', () => {
  const mockUser = {
    name: 'John Doe',
    email: 'john@example.com'
  };

  test('renders loading state when user is null', () => {
    render(<UserProfile user={null} onEdit={jest.fn()} />);
    expect(screen.getByTestId('loading')).toBeInTheDocument();
  });

  test('renders user information', () => {
    render(<UserProfile user={mockUser} onEdit={jest.fn()} />);
    
    expect(screen.getByTestId('user-name')).toHaveTextContent('John Doe');
    expect(screen.getByTestId('user-email')).toHaveTextContent('john@example.com');
  });

  test('shows edit button when not editing', () => {
    render(<UserProfile user={mockUser} onEdit={jest.fn()} isEditing={false} />);
    
    expect(screen.getByTestId('edit-button')).toBeInTheDocument();
    expect(screen.getByText('Edit')).toBeInTheDocument();
  });

  test('shows save button when editing', () => {
    render(<UserProfile user={mockUser} onEdit={jest.fn()} isEditing={true} />);
    
    expect(screen.getByTestId('save-button')).toBeInTheDocument();
    expect(screen.getByText('Save')).toBeInTheDocument();
  });

  test('calls onEdit when button is clicked', async () => {
    const user = userEvent.setup();
    const mockOnEdit = jest.fn();
    
    render(<UserProfile user={mockUser} onEdit={mockOnEdit} isEditing={false} />);
    
    await user.click(screen.getByTestId('edit-button'));
    expect(mockOnEdit).toHaveBeenCalledTimes(1);
  });
});
```

### Testing Forms and Input
```jsx
// LoginForm.jsx
import { useState } from 'react';

function LoginForm({ onSubmit, isLoading }) {
  const [formData, setFormData] = useState({
    email: '',
    password: ''
  });
  const [errors, setErrors] = useState({});

  const validateForm = () => {
    const newErrors = {};
    
    if (!formData.email) {
      newErrors.email = 'Email is required';
    } else if (!/\S+@\S+\.\S+/.test(formData.email)) {
      newErrors.email = 'Email is invalid';
    }
    
    if (!formData.password) {
      newErrors.password = 'Password is required';
    } else if (formData.password.length < 6) {
      newErrors.password = 'Password must be at least 6 characters';
    }
    
    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    if (validateForm()) {
      onSubmit(formData);
    }
  };

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({ ...prev, [name]: value }));
    // Clear error when user starts typing
    if (errors[name]) {
      setErrors(prev => ({ ...prev, [name]: '' }));
    }
  };

  return (
    <form onSubmit={handleSubmit} data-testid="login-form">
      <div>
        <label htmlFor="email">Email</label>
        <input
          id="email"
          name="email"
          type="email"
          value={formData.email}
          onChange={handleChange}
          data-testid="email-input"
        />
        {errors.email && (
          <span data-testid="email-error" role="alert">
            {errors.email}
          </span>
        )}
      </div>
      
      <div>
        <label htmlFor="password">Password</label>
        <input
          id="password"
          name="password"
          type="password"
          value={formData.password}
          onChange={handleChange}
          data-testid="password-input"
        />
        {errors.password && (
          <span data-testid="password-error" role="alert">
            {errors.password}
          </span>
        )}
      </div>
      
      <button 
        type="submit" 
        disabled={isLoading}
        data-testid="submit-button"
      >
        {isLoading ? 'Logging in...' : 'Login'}
      </button>
    </form>
  );
}

// LoginForm.test.jsx
describe('LoginForm', () => {
  test('renders form fields', () => {
    render(<LoginForm onSubmit={jest.fn()} />);
    
    expect(screen.getByLabelText('Email')).toBeInTheDocument();
    expect(screen.getByLabelText('Password')).toBeInTheDocument();
    expect(screen.getByTestId('submit-button')).toBeInTheDocument();
  });

  test('updates input values', async () => {
    const user = userEvent.setup();
    render(<LoginForm onSubmit={jest.fn()} />);
    
    const emailInput = screen.getByTestId('email-input');
    const passwordInput = screen.getByTestId('password-input');
    
    await user.type(emailInput, 'test@example.com');
    await user.type(passwordInput, 'password123');
    
    expect(emailInput).toHaveValue('test@example.com');
    expect(passwordInput).toHaveValue('password123');
  });

  test('shows validation errors for empty fields', async () => {
    const user = userEvent.setup();
    const mockOnSubmit = jest.fn();
    
    render(<LoginForm onSubmit={mockOnSubmit} />);
    
    await user.click(screen.getByTestId('submit-button'));
    
    expect(screen.getByTestId('email-error')).toHaveTextContent('Email is required');
    expect(screen.getByTestId('password-error')).toHaveTextContent('Password is required');
    expect(mockOnSubmit).not.toHaveBeenCalled();
  });

  test('shows validation error for invalid email', async () => {
    const user = userEvent.setup();
    render(<LoginForm onSubmit={jest.fn()} />);
    
    await user.type(screen.getByTestId('email-input'), 'invalid-email');
    await user.click(screen.getByTestId('submit-button'));
    
    expect(screen.getByTestId('email-error')).toHaveTextContent('Email is invalid');
  });

  test('clears error when user starts typing', async () => {
    const user = userEvent.setup();
    render(<LoginForm onSubmit={jest.fn()} />);
    
    // Trigger error
    await user.click(screen.getByTestId('submit-button'));
    expect(screen.getByTestId('email-error')).toBeInTheDocument();
    
    // Start typing
    await user.type(screen.getByTestId('email-input'), 'a');
    expect(screen.queryByTestId('email-error')).not.toBeInTheDocument();
  });

  test('submits form with valid data', async () => {
    const user = userEvent.setup();
    const mockOnSubmit = jest.fn();
    
    render(<LoginForm onSubmit={mockOnSubmit} />);
    
    await user.type(screen.getByTestId('email-input'), 'test@example.com');
    await user.type(screen.getByTestId('password-input'), 'password123');
    await user.click(screen.getByTestId('submit-button'));
    
    expect(mockOnSubmit).toHaveBeenCalledWith({
      email: 'test@example.com',
      password: 'password123'
    });
  });

  test('disables button when loading', () => {
    render(<LoginForm onSubmit={jest.fn()} isLoading={true} />);
    
    const submitButton = screen.getByTestId('submit-button');
    expect(submitButton).toBeDisabled();
    expect(submitButton).toHaveTextContent('Logging in...');
  });
});
```

## Testing Custom Hooks

### Basic Hook Testing
```jsx
// useCounter.js
import { useState, useCallback } from 'react';

function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);

  const increment = useCallback(() => {
    setCount(prev => prev + 1);
  }, []);

  const decrement = useCallback(() => {
    setCount(prev => prev - 1);
  }, []);

  const reset = useCallback(() => {
    setCount(initialValue);
  }, [initialValue]);

  return { count, increment, decrement, reset };
}

// useCounter.test.js
import { renderHook, act } from '@testing-library/react';
import useCounter from './useCounter';

describe('useCounter', () => {
  test('should initialize with default value', () => {
    const { result } = renderHook(() => useCounter());
    expect(result.current.count).toBe(0);
  });

  test('should initialize with custom value', () => {
    const { result } = renderHook(() => useCounter(10));
    expect(result.current.count).toBe(10);
  });

  test('should increment counter', () => {
    const { result } = renderHook(() => useCounter());
    
    act(() => {
      result.current.increment();
    });
    
    expect(result.current.count).toBe(1);
  });

  test('should decrement counter', () => {
    const { result } = renderHook(() => useCounter(5));
    
    act(() => {
      result.current.decrement();
    });
    
    expect(result.current.count).toBe(4);
  });

  test('should reset counter to initial value', () => {
    const { result } = renderHook(() => useCounter(10));
    
    // Change the counter
    act(() => {
      result.current.increment();
      result.current.increment();
    });
    expect(result.current.count).toBe(12);
    
    // Reset
    act(() => {
      result.current.reset();
    });
    expect(result.current.count).toBe(10);
  });
});
```

### Testing Hooks with Dependencies
```jsx
// useApi.js
import { useState, useEffect, useCallback } from 'react';

function useApi(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  const fetchData = useCallback(async () => {
    if (!url) return;
    
    setLoading(true);
    setError(null);
    
    try {
      const response = await fetch(url);
      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`);
      }
      const result = await response.json();
      setData(result);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  }, [url]);

  useEffect(() => {
    fetchData();
  }, [fetchData]);

  const refetch = useCallback(() => {
    fetchData();
  }, [fetchData]);

  return { data, loading, error, refetch };
}

// useApi.test.js
import { renderHook, waitFor } from '@testing-library/react';
import useApi from './useApi';

// Mock fetch
global.fetch = jest.fn();

describe('useApi', () => {
  beforeEach(() => {
    fetch.mockClear();
  });

  test('should fetch data successfully', async () => {
    const mockData = { id: 1, name: 'Test' };
    fetch.mockResolvedValueOnce({
      ok: true,
      json: async () => mockData,
    });

    const { result } = renderHook(() => useApi('/api/test'));

    // Initially loading
    expect(result.current.loading).toBe(true);
    expect(result.current.data).toBe(null);
    expect(result.current.error).toBe(null);

    // Wait for data to load
    await waitFor(() => {
      expect(result.current.loading).toBe(false);
    });

    expect(result.current.data).toEqual(mockData);
    expect(result.current.error).toBe(null);
    expect(fetch).toHaveBeenCalledWith('/api/test');
  });

  test('should handle fetch error', async () => {
    fetch.mockResolvedValueOnce({
      ok: false,
      status: 404,
    });

    const { result } = renderHook(() => useApi('/api/notfound'));

    await waitFor(() => {
      expect(result.current.loading).toBe(false);
    });

    expect(result.current.data).toBe(null);
    expect(result.current.error).toBe('HTTP error! status: 404');
  });

  test('should refetch data', async () => {
    const mockData = { id: 1, name: 'Test' };
    fetch.mockResolvedValue({
      ok: true,
      json: async () => mockData,
    });

    const { result } = renderHook(() => useApi('/api/test'));

    await waitFor(() => {
      expect(result.current.loading).toBe(false);
    });

    // Clear fetch calls
    fetch.mockClear();

    // Refetch
    act(() => {
      result.current.refetch();
    });

    expect(fetch).toHaveBeenCalledWith('/api/test');
  });

  test('should not fetch when url is empty', () => {
    renderHook(() => useApi(''));
    expect(fetch).not.toHaveBeenCalled();
  });
});
```

## Testing Context Providers

### Context Testing Setup
```jsx
// ThemeContext.jsx
import { createContext, useContext, useState } from 'react';

const ThemeContext = createContext();

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  
  const toggleTheme = () => {
    setTheme(prev => prev === 'light' ? 'dark' : 'light');
  };

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within a ThemeProvider');
  }
  return context;
}

// ThemedButton.jsx
function ThemedButton({ children, onClick }) {
  const { theme, toggleTheme } = useTheme();
  
  return (
    <button
      className={`btn btn-${theme}`}
      onClick={onClick || toggleTheme}
      data-testid="themed-button"
    >
      {children} ({theme})
    </button>
  );
}

// ThemeContext.test.jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { ThemeProvider, useTheme } from './ThemeContext';
import ThemedButton from './ThemedButton';

// Test component to access context
function TestComponent() {
  const { theme, toggleTheme } = useTheme();
  return (
    <div>
      <span data-testid="theme-display">{theme}</span>
      <button onClick={toggleTheme} data-testid="toggle-theme">
        Toggle
      </button>
    </div>
  );
}

describe('ThemeContext', () => {
  test('provides default theme', () => {
    render(
      <ThemeProvider>
        <TestComponent />
      </ThemeProvider>
    );

    expect(screen.getByTestId('theme-display')).toHaveTextContent('light');
  });

  test('toggles theme', async () => {
    const user = userEvent.setup();
    
    render(
      <ThemeProvider>
        <TestComponent />
      </ThemeProvider>
    );

    expect(screen.getByTestId('theme-display')).toHaveTextContent('light');

    await user.click(screen.getByTestId('toggle-theme'));
    expect(screen.getByTestId('theme-display')).toHaveTextContent('dark');

    await user.click(screen.getByTestId('toggle-theme'));
    expect(screen.getByTestId('theme-display')).toHaveTextContent('light');
  });

  test('throws error when useTheme is used outside provider', () => {
    // Suppress console.error for this test
    const consoleSpy = jest.spyOn(console, 'error').mockImplementation(() => {});

    expect(() => {
      render(<TestComponent />);
    }).toThrow('useTheme must be used within a ThemeProvider');

    consoleSpy.mockRestore();
  });

  test('themed component receives context', () => {
    render(
      <ThemeProvider>
        <ThemedButton>Click me</ThemedButton>
      </ThemeProvider>
    );

    expect(screen.getByTestId('themed-button')).toHaveTextContent('Click me (light)');
  });
});
```

## Mocking Strategies

### API Mocking with MSW (Mock Service Worker)
```javascript
// src/mocks/handlers.js
import { rest } from 'msw';

export const handlers = [
  rest.get('/api/users', (req, res, ctx) => {
    return res(
      ctx.json([
        { id: 1, name: 'John Doe', email: 'john@example.com' },
        { id: 2, name: 'Jane Smith', email: 'jane@example.com' }
      ])
    );
  }),

  rest.post('/api/users', (req, res, ctx) => {
    return res(
      ctx.json({
        id: 3,
        name: req.body.name,
        email: req.body.email
      })
    );
  }),

  rest.get('/api/users/:id', (req, res, ctx) => {
    const { id } = req.params;
    return res(
      ctx.json({
        id: parseInt(id),
        name: 'John Doe',
        email: 'john@example.com'
      })
    );
  })
];

// src/mocks/server.js
import { setupServer } from 'msw/node';
import { handlers } from './handlers';

export const server = setupServer(...handlers);

// src/setupTests.js
import { server } from './mocks/server';

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

### Component Integration Testing
```jsx
// UserList.jsx
import { useEffect, useState } from 'react';

function UserList() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch('/api/users')
      .then(response => {
        if (!response.ok) throw new Error('Failed to fetch');
        return response.json();
      })
      .then(data => {
        setUsers(data);
        setLoading(false);
      })
      .catch(err => {
        setError(err.message);
        setLoading(false);
      });
  }, []);

  if (loading) return <div data-testid="loading">Loading...</div>;
  if (error) return <div data-testid="error">Error: {error}</div>;

  return (
    <ul data-testid="user-list">
      {users.map(user => (
        <li key={user.id} data-testid={`user-${user.id}`}>
          {user.name} - {user.email}
        </li>
      ))}
    </ul>
  );
}

// UserList.test.jsx
import { render, screen, waitFor } from '@testing-library/react';
import { rest } from 'msw';
import { server } from '../mocks/server';
import UserList from './UserList';

describe('UserList', () => {
  test('displays loading state initially', () => {
    render(<UserList />);
    expect(screen.getByTestId('loading')).toBeInTheDocument();
  });

  test('displays users after successful fetch', async () => {
    render(<UserList />);

    await waitFor(() => {
      expect(screen.getByTestId('user-list')).toBeInTheDocument();
    });

    expect(screen.getByTestId('user-1')).toHaveTextContent('John Doe - john@example.com');
    expect(screen.getByTestId('user-2')).toHaveTextContent('Jane Smith - jane@example.com');
  });

  test('displays error when fetch fails', async () => {
    // Override default handler to return error
    server.use(
      rest.get('/api/users', (req, res, ctx) => {
        return res(ctx.status(500), ctx.json({ message: 'Server error' }));
      })
    );

    render(<UserList />);

    await waitFor(() => {
      expect(screen.getByTestId('error')).toBeInTheDocument();
    });

    expect(screen.getByTestId('error')).toHaveTextContent('Error: Failed to fetch');
  });
});
```

## End-to-End Testing with Cypress

### Cypress Configuration
```javascript
// cypress.config.js
import { defineConfig } from 'cypress';

export default defineConfig({
  e2e: {
    baseUrl: 'http://localhost:3000',
    supportFile: 'cypress/support/e2e.js',
    specPattern: 'cypress/e2e/**/*.cy.{js,jsx,ts,tsx}',
    viewportWidth: 1280,
    viewportHeight: 720,
    video: false,
    screenshotOnRunFailure: true,
    setupNodeEvents(on, config) {
      // implement node event listeners here
    },
  },
});
```

### Basic E2E Test
```javascript
// cypress/e2e/user-flow.cy.js
describe('User Management Flow', () => {
  beforeEach(() => {
    // Mock API responses
    cy.intercept('GET', '/api/users', { fixture: 'users.json' }).as('getUsers');
    cy.intercept('POST', '/api/users', { fixture: 'new-user.json' }).as('createUser');
    
    cy.visit('/');
  });

  it('should display user list', () => {
    cy.wait('@getUsers');
    cy.get('[data-testid="user-list"]').should('be.visible');
    cy.get('[data-testid="user-1"]').should('contain', 'John Doe');
  });

  it('should create new user', () => {
    // Open create form
    cy.get('[data-testid="add-user-button"]').click();
    
    // Fill form
    cy.get('[data-testid="name-input"]').type('New User');
    cy.get('[data-testid="email-input"]').type('newuser@example.com');
    
    // Submit
    cy.get('[data-testid="submit-button"]').click();
    
    // Verify request
    cy.wait('@createUser').its('request.body').should('include', {
      name: 'New User',
      email: 'newuser@example.com'
    });
    
    // Verify UI update
    cy.get('[data-testid="user-list"]').should('contain', 'New User');
  });

  it('should handle form validation', () => {
    cy.get('[data-testid="add-user-button"]').click();
    cy.get('[data-testid="submit-button"]').click();
    
    cy.get('[data-testid="name-error"]').should('be.visible');
    cy.get('[data-testid="email-error"]').should('be.visible');
  });
});
```

## Test-Driven Development (TDD)

### TDD Example: Todo List
```jsx
// Step 1: Write failing test
describe('TodoList', () => {
  test('should add new todo', async () => {
    const user = userEvent.setup();
    render(<TodoList />);
    
    await user.type(screen.getByLabelText('New todo'), 'Buy groceries');
    await user.click(screen.getByText('Add'));
    
    expect(screen.getByText('Buy groceries')).toBeInTheDocument();
  });
});

// Step 2: Write minimal implementation
function TodoList() {
  const [todos, setTodos] = useState([]);
  const [inputValue, setInputValue] = useState('');
  
  const handleAdd = () => {
    if (inputValue.trim()) {
      setTodos(prev => [...prev, { id: Date.now(), text: inputValue }]);
      setInputValue('');
    }
  };
  
  return (
    <div>
      <label>
        New todo:
        <input 
          value={inputValue} 
          onChange={(e) => setInputValue(e.target.value)}
        />
      </label>
      <button onClick={handleAdd}>Add</button>
      <ul>
        {todos.map(todo => (
          <li key={todo.id}>{todo.text}</li>
        ))}
      </ul>
    </div>
  );
}

// Step 3: Refactor and add more tests
test('should toggle todo completion', async () => {
  // Test implementation
});

test('should delete todo', async () => {
  // Test implementation
});
```

## Testing Best Practices

### Custom Testing Utilities
```jsx
// src/test-utils.jsx
import { render } from '@testing-library/react';
import { ThemeProvider } from './contexts/ThemeContext';
import { AuthProvider } from './contexts/AuthContext';

const AllTheProviders = ({ children }) => {
  return (
    <ThemeProvider>
      <AuthProvider>
        {children}
      </AuthProvider>
    </ThemeProvider>
  );
};

const customRender = (ui, options) =>
  render(ui, { wrapper: AllTheProviders, ...options });

// Re-export everything
export * from '@testing-library/react';

// Override render method
export { customRender as render };
```

### Page Object Model for E2E
```javascript
// cypress/support/pages/LoginPage.js
class LoginPage {
  visit() {
    cy.visit('/login');
    return this;
  }
  
  fillEmail(email) {
    cy.get('[data-testid="email-input"]').type(email);
    return this;
  }
  
  fillPassword(password) {
    cy.get('[data-testid="password-input"]').type(password);
    return this;
  }
  
  submit() {
    cy.get('[data-testid="submit-button"]').click();
    return this;
  }
  
  shouldShowError(message) {
    cy.get('[data-testid="error-message"]').should('contain', message);
    return this;
  }
}

export default LoginPage;

// Usage in test
import LoginPage from '../support/pages/LoginPage';

describe('Login', () => {
  it('should show validation error', () => {
    new LoginPage()
      .visit()
      .fillEmail('invalid-email')
      .submit()
      .shouldShowError('Please enter a valid email');
  });
});
```

## Hands-on Exercise: Testing a Complete Feature

Test a search functionality:

```jsx
// Exercise: Write comprehensive tests for this component
function ProductSearch() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  const [loading, setLoading] = useState(false);
  const [filters, setFilters] = useState({
    category: '',
    minPrice: '',
    maxPrice: ''
  });

  // TODO: Test this search functionality
  const handleSearch = async () => {
    // Implementation
  };

  // TODO: Test filter functionality
  const applyFilters = (products) => {
    // Implementation
  };

  return (
    <div>
      {/* Search UI */}
    </div>
  );
}

// Write tests for:
// 1. Search input and submission
// 2. Loading states
// 3. Results display
// 4. Filter application
// 5. Error handling
// 6. Empty states
```

## Self-Assessment Quiz

1. **What's the main difference between unit and integration tests?**
2. **When should you use data-testid attributes?**
3. **How do you test custom hooks?**
4. **What's the purpose of mocking in tests?**
5. **When should you use E2E tests vs unit tests?**

## Key Takeaways

1. **Testing Philosophy**: Test behavior, not implementation
2. **Test Structure**: Arrange, Act, Assert pattern
3. **Mocking Strategy**: Mock external dependencies, not internal logic
4. **TDD Benefits**: Better design, higher confidence
5. **E2E Testing**: Focus on critical user journeys
6. **Accessibility**: Include accessibility tests in your strategy

## Next Steps

In Module 14, we'll focus on creating production-ready React applications, covering deployment strategies, performance monitoring, error handling, and security considerations.

Remember: Good tests are an investment in your application's future. They provide confidence, enable refactoring, and serve as documentation for your code's intended behavior.