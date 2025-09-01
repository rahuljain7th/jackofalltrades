# Module 17: Migration Guide - From Angular to React

## Overview
This comprehensive guide will help Angular developers transition smoothly to React by mapping Angular concepts to their React equivalents, providing migration strategies, and offering practical examples for common scenarios.

## Learning Objectives
By the end of this module, you will:
- Understand the fundamental differences between Angular and React
- Map Angular concepts to React equivalents
- Plan and execute migration strategies
- Handle common migration challenges
- Optimize migrated applications for React patterns
- Implement gradual migration approaches

## Conceptual Mapping: Angular to React

### Framework Philosophy

| Aspect | Angular | React |
|--------|---------|-------|
| Philosophy | Full framework, opinionated | Library, flexible |
| Architecture | MVC/MVVM | Component-based |
| Data Flow | Two-way binding | Unidirectional |
| Templates | HTML with Angular syntax | JSX |
| Styling | CSS/SCSS + ViewEncapsulation | CSS-in-JS or CSS Modules |
| Testing | Jasmine/Karma built-in | Jest + Testing Library |
| CLI | Angular CLI | Create React App + tools |

### Core Concepts Mapping

```typescript
// ANGULAR: Component
@Component({
  selector: 'app-user-profile',
  template: `
    <div class="user-profile">
      <h1>{{user.name}}</h1>
      <p>{{user.email}}</p>
      <button (click)="updateProfile()">Update</button>
    </div>
  `,
  styleUrls: ['./user-profile.component.css']
})
export class UserProfileComponent implements OnInit {
  @Input() user: User;
  @Output() profileUpdated = new EventEmitter<User>();

  ngOnInit() {
    // Component initialization
  }

  updateProfile() {
    this.profileUpdated.emit(this.user);
  }
}
```

```jsx
// REACT: Functional Component
import React, { useEffect } from 'react';
import './UserProfile.css';

function UserProfile({ user, onProfileUpdated }) {
  // Equivalent to ngOnInit
  useEffect(() => {
    // Component initialization
  }, []);

  const handleUpdateProfile = () => {
    onProfileUpdated(user);
  };

  return (
    <div className="user-profile">
      <h1>{user.name}</h1>
      <p>{user.email}</p>
      <button onClick={handleUpdateProfile}>Update</button>
    </div>
  );
}

export default UserProfile;
```

### Lifecycle Methods Mapping

```typescript
// ANGULAR: Lifecycle Hooks
export class MyComponent implements OnInit, OnDestroy, OnChanges {
  ngOnInit() {
    // Component initialized
  }

  ngOnChanges(changes: SimpleChanges) {
    // Props changed
  }

  ngOnDestroy() {
    // Component cleanup
  }
}
```

```jsx
// REACT: useEffect Hook
import { useEffect } from 'react';

function MyComponent({ prop1, prop2 }) {
  // ngOnInit equivalent
  useEffect(() => {
    // Component initialized
    
    // ngOnDestroy equivalent
    return () => {
      // Component cleanup
    };
  }, []);

  // ngOnChanges equivalent
  useEffect(() => {
    // Props changed
  }, [prop1, prop2]);

  return <div>Component content</div>;
}
```

### State Management Mapping

```typescript
// ANGULAR: Service with RxJS
@Injectable({
  providedIn: 'root'
})
export class UserService {
  private userSubject = new BehaviorSubject<User | null>(null);
  public user$ = this.userSubject.asObservable();

  updateUser(user: User) {
    this.userSubject.next(user);
  }

  getUser(): Observable<User> {
    return this.http.get<User>('/api/user');
  }
}

// Component usage
export class UserComponent {
  user$ = this.userService.user$;
  
  constructor(private userService: UserService) {}
}
```

```jsx
// REACT: Context + useReducer
import React, { createContext, useContext, useReducer } from 'react';

const UserContext = createContext();

function userReducer(state, action) {
  switch (action.type) {
    case 'SET_USER':
      return { ...state, user: action.payload };
    case 'UPDATE_USER':
      return { ...state, user: { ...state.user, ...action.payload } };
    default:
      return state;
  }
}

export function UserProvider({ children }) {
  const [state, dispatch] = useReducer(userReducer, { user: null });

  const updateUser = (user) => {
    dispatch({ type: 'SET_USER', payload: user });
  };

  const getUser = async () => {
    const response = await fetch('/api/user');
    const user = await response.json();
    dispatch({ type: 'SET_USER', payload: user });
    return user;
  };

  return (
    <UserContext.Provider value={{ ...state, updateUser, getUser }}>
      {children}
    </UserContext.Provider>
  );
}

// Component usage
function UserComponent() {
  const { user, updateUser } = useContext(UserContext);
  
  return <div>{user?.name}</div>;
}
```

## Forms Migration

### Template-Driven Forms

```typescript
// ANGULAR: Template-driven form
@Component({
  template: `
    <form #userForm="ngForm" (ngSubmit)="onSubmit(userForm)">
      <input 
        name="name" 
        [(ngModel)]="user.name" 
        required 
        minlength="2"
        #name="ngModel">
      <div *ngIf="name.invalid && name.touched">
        Name is required and must be at least 2 characters
      </div>
      
      <input 
        name="email" 
        [(ngModel)]="user.email" 
        required 
        email
        #email="ngModel">
      <div *ngIf="email.invalid && email.touched">
        Valid email is required
      </div>
      
      <button [disabled]="userForm.invalid">Submit</button>
    </form>
  `
})
export class UserFormComponent {
  user = { name: '', email: '' };

  onSubmit(form: NgForm) {
    if (form.valid) {
      console.log(this.user);
    }
  }
}
```

```jsx
// REACT: Controlled components with validation
import React, { useState } from 'react';

function UserForm() {
  const [user, setUser] = useState({ name: '', email: '' });
  const [errors, setErrors] = useState({});
  const [touched, setTouched] = useState({});

  const validateField = (name, value) => {
    switch (name) {
      case 'name':
        return value.length < 2 ? 'Name must be at least 2 characters' : '';
      case 'email':
        return !/\S+@\S+\.\S+/.test(value) ? 'Valid email is required' : '';
      default:
        return '';
    }
  };

  const handleChange = (e) => {
    const { name, value } = e.target;
    setUser(prev => ({ ...prev, [name]: value }));
    
    const error = validateField(name, value);
    setErrors(prev => ({ ...prev, [name]: error }));
  };

  const handleBlur = (e) => {
    const { name } = e.target;
    setTouched(prev => ({ ...prev, [name]: true }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    
    // Validate all fields
    const newErrors = {};
    Object.keys(user).forEach(key => {
      const error = validateField(key, user[key]);
      if (error) newErrors[key] = error;
    });

    setErrors(newErrors);
    setTouched({ name: true, email: true });

    if (Object.keys(newErrors).length === 0) {
      console.log(user);
    }
  };

  const isFormValid = Object.values(errors).every(error => !error) &&
                     Object.values(user).every(value => value.trim() !== '');

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="name"
        value={user.name}
        onChange={handleChange}
        onBlur={handleBlur}
        placeholder="Name"
      />
      {errors.name && touched.name && (
        <div className="error">{errors.name}</div>
      )}

      <input
        name="email"
        type="email"
        value={user.email}
        onChange={handleChange}
        onBlur={handleBlur}
        placeholder="Email"
      />
      {errors.email && touched.email && (
        <div className="error">{errors.email}</div>
      )}

      <button disabled={!isFormValid}>Submit</button>
    </form>
  );
}
```

### Reactive Forms

```typescript
// ANGULAR: Reactive forms
export class UserFormComponent implements OnInit {
  userForm: FormGroup;

  constructor(private fb: FormBuilder) {}

  ngOnInit() {
    this.userForm = this.fb.group({
      name: ['', [Validators.required, Validators.minLength(2)]],
      email: ['', [Validators.required, Validators.email]],
      profile: this.fb.group({
        bio: [''],
        age: [null, [Validators.min(18)]]
      })
    });
  }

  onSubmit() {
    if (this.userForm.valid) {
      console.log(this.userForm.value);
    }
  }

  get name() { return this.userForm.get('name'); }
  get email() { return this.userForm.get('email'); }
}
```

```jsx
// REACT: react-hook-form (closest equivalent)
import React from 'react';
import { useForm } from 'react-hook-form';

function UserForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isValid },
    watch
  } = useForm({
    mode: 'onChange',
    defaultValues: {
      name: '',
      email: '',
      profile: {
        bio: '',
        age: null
      }
    }
  });

  const onSubmit = (data) => {
    console.log(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input
        {...register('name', {
          required: 'Name is required',
          minLength: {
            value: 2,
            message: 'Name must be at least 2 characters'
          }
        })}
        placeholder="Name"
      />
      {errors.name && <div className="error">{errors.name.message}</div>}

      <input
        type="email"
        {...register('email', {
          required: 'Email is required',
          pattern: {
            value: /\S+@\S+\.\S+/,
            message: 'Valid email is required'
          }
        })}
        placeholder="Email"
      />
      {errors.email && <div className="error">{errors.email.message}</div>}

      <textarea
        {...register('profile.bio')}
        placeholder="Bio"
      />

      <input
        type="number"
        {...register('profile.age', {
          min: {
            value: 18,
            message: 'Must be at least 18 years old'
          }
        })}
        placeholder="Age"
      />
      {errors.profile?.age && (
        <div className="error">{errors.profile.age.message}</div>
      )}

      <button disabled={!isValid}>Submit</button>
    </form>
  );
}
```

## HTTP Client Migration

```typescript
// ANGULAR: HttpClient
@Injectable()
export class ApiService {
  constructor(private http: HttpClient) {}

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users')
      .pipe(
        catchError(this.handleError),
        retry(3)
      );
  }

  createUser(user: User): Observable<User> {
    return this.http.post<User>('/api/users', user)
      .pipe(
        catchError(this.handleError)
      );
  }

  private handleError(error: HttpErrorResponse) {
    console.error('API Error:', error);
    return throwError(error);
  }
}
```

```jsx
// REACT: Custom API service
class ApiService {
  constructor() {
    this.baseURL = '/api';
    this.defaultHeaders = {
      'Content-Type': 'application/json'
    };
  }

  async request(endpoint, options = {}) {
    const url = `${this.baseURL}${endpoint}`;
    const config = {
      headers: { ...this.defaultHeaders, ...options.headers },
      ...options
    };

    let retries = 3;
    while (retries > 0) {
      try {
        const response = await fetch(url, config);
        
        if (!response.ok) {
          throw new Error(`HTTP ${response.status}: ${response.statusText}`);
        }
        
        return await response.json();
      } catch (error) {
        retries--;
        if (retries === 0) {
          console.error('API Error:', error);
          throw error;
        }
        
        // Wait before retry
        await new Promise(resolve => setTimeout(resolve, 1000));
      }
    }
  }

  async getUsers() {
    return this.request('/users');
  }

  async createUser(user) {
    return this.request('/users', {
      method: 'POST',
      body: JSON.stringify(user)
    });
  }
}

// Custom hook for API calls
function useApi() {
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  const apiService = useMemo(() => new ApiService(), []);

  const execute = useCallback(async (apiCall) => {
    setLoading(true);
    setError(null);
    
    try {
      const result = await apiCall();
      return result;
    } catch (err) {
      setError(err.message);
      throw err;
    } finally {
      setLoading(false);
    }
  }, []);

  return { execute, loading, error, apiService };
}

// Usage in component
function UserList() {
  const [users, setUsers] = useState([]);
  const { execute, loading, error, apiService } = useApi();

  useEffect(() => {
    const loadUsers = async () => {
      try {
        const usersData = await execute(() => apiService.getUsers());
        setUsers(usersData);
      } catch (error) {
        // Error is handled by the hook
      }
    };

    loadUsers();
  }, [execute, apiService]);

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error}</div>;

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

## Routing Migration

```typescript
// ANGULAR: Router configuration
const routes: Routes = [
  { path: '', redirectTo: '/dashboard', pathMatch: 'full' },
  { path: 'dashboard', component: DashboardComponent },
  { 
    path: 'users', 
    component: UsersComponent,
    children: [
      { path: ':id', component: UserDetailComponent },
      { path: ':id/edit', component: UserEditComponent }
    ]
  },
  { 
    path: 'admin', 
    loadChildren: () => import('./admin/admin.module').then(m => m.AdminModule),
    canActivate: [AuthGuard]
  }
];

// Component with routing
export class UsersComponent {
  constructor(
    private route: ActivatedRoute,
    private router: Router
  ) {}

  ngOnInit() {
    this.route.params.subscribe(params => {
      const userId = params['id'];
    });
  }

  navigateToUser(userId: string) {
    this.router.navigate(['/users', userId]);
  }
}
```

```jsx
// REACT: React Router v6
import { 
  BrowserRouter, 
  Routes, 
  Route, 
  Navigate, 
  useParams,
  useNavigate,
  Outlet
} from 'react-router-dom';
import { lazy, Suspense } from 'react';

// Lazy load components
const AdminRoutes = lazy(() => import('./components/admin/AdminRoutes'));

// Protected Route component
function ProtectedRoute({ children }) {
  const { user } = useAuth();
  
  if (!user) {
    return <Navigate to="/login" replace />;
  }
  
  return children;
}

// Main App routing
function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Navigate to="/dashboard" replace />} />
        <Route path="/dashboard" element={<Dashboard />} />
        
        <Route path="/users" element={<UsersLayout />}>
          <Route index element={<UsersList />} />
          <Route path=":id" element={<UserDetail />} />
          <Route path=":id/edit" element={<UserEdit />} />
        </Route>
        
        <Route 
          path="/admin/*" 
          element={
            <ProtectedRoute>
              <Suspense fallback={<div>Loading Admin...</div>}>
                <AdminRoutes />
              </Suspense>
            </ProtectedRoute>
          } 
        />
      </Routes>
    </BrowserRouter>
  );
}

// Users layout component
function UsersLayout() {
  return (
    <div className="users-layout">
      <div className="users-sidebar">
        <Navigation />
      </div>
      <div className="users-content">
        <Outlet />
      </div>
    </div>
  );
}

// Component with routing hooks
function UserDetail() {
  const { id } = useParams();
  const navigate = useNavigate();
  const [user, setUser] = useState(null);

  useEffect(() => {
    // Load user data using the id parameter
    loadUser(id).then(setUser);
  }, [id]);

  const handleEdit = () => {
    navigate(`/users/${id}/edit`);
  };

  return (
    <div>
      <h1>{user?.name}</h1>
      <button onClick={handleEdit}>Edit User</button>
    </div>
  );
}
```

## Dependency Injection Migration

```typescript
// ANGULAR: Dependency Injection
@Injectable({
  providedIn: 'root'
})
export class LoggerService {
  log(message: string) {
    console.log(`[LOG]: ${message}`);
  }
}

@Injectable()
export class UserService {
  constructor(
    private http: HttpClient,
    private logger: LoggerService
  ) {}

  getUsers() {
    this.logger.log('Fetching users');
    return this.http.get<User[]>('/api/users');
  }
}

@Component({
  providers: [UserService]
})
export class UserComponent {
  constructor(private userService: UserService) {}
}
```

```jsx
// REACT: Context-based Dependency Injection
import React, { createContext, useContext, useMemo } from 'react';

// Service classes
class LoggerService {
  log(message) {
    console.log(`[LOG]: ${message}`);
  }
}

class UserService {
  constructor(httpService, loggerService) {
    this.http = httpService;
    this.logger = loggerService;
  }

  async getUsers() {
    this.logger.log('Fetching users');
    return this.http.get('/api/users');
  }
}

// Dependency Injection Context
const DIContext = createContext();

export function DIProvider({ children }) {
  const services = useMemo(() => {
    // Create service instances
    const logger = new LoggerService();
    const http = new HttpService();
    const userService = new UserService(http, logger);

    return {
      logger,
      http,
      userService
    };
  }, []);

  return (
    <DIContext.Provider value={services}>
      {children}
    </DIContext.Provider>
  );
}

// Hook to inject services
export function useServices() {
  const context = useContext(DIContext);
  if (!context) {
    throw new Error('useServices must be used within DIProvider');
  }
  return context;
}

// Alternative: Custom hooks for specific services
export function useUserService() {
  const { userService } = useServices();
  return userService;
}

// Component usage
function UserComponent() {
  const userService = useUserService();
  const [users, setUsers] = useState([]);

  useEffect(() => {
    userService.getUsers().then(setUsers);
  }, [userService]);

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}

// App setup
function App() {
  return (
    <DIProvider>
      <UserComponent />
    </DIProvider>
  );
}
```

## Migration Strategies

### 1. Big Bang Migration
Complete rewrite of the entire application.

**Pros:**
- Clean slate, can apply React best practices
- No hybrid complexity
- Latest React features

**Cons:**
- High risk, long downtime
- Resource intensive
- All-or-nothing approach

```jsx
// Migration plan for Big Bang approach
const migrationPlan = {
  phase1: {
    duration: '2-4 weeks',
    tasks: [
      'Set up React project structure',
      'Migrate core services to React patterns',
      'Create design system components'
    ]
  },
  phase2: {
    duration: '4-8 weeks',
    tasks: [
      'Migrate all components',
      'Implement routing',
      'Migrate state management'
    ]
  },
  phase3: {
    duration: '2-4 weeks',
    tasks: [
      'Testing and bug fixes',
      'Performance optimization',
      'Deployment and rollback plan'
    ]
  }
};
```

### 2. Gradual Migration (Micro-frontends)
Migrate parts of the application incrementally.

```javascript
// webpack.config.js - Module Federation setup
const ModuleFederationPlugin = require('@module-federation/webpack');

module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: 'shell',
      remotes: {
        reactModule: 'reactModule@http://localhost:3001/remoteEntry.js',
      },
    }),
  ],
};

// React micro-frontend
const ModuleFederationPlugin = require('@module-federation/webpack');

module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: 'reactModule',
      filename: 'remoteEntry.js',
      exposes: {
        './UserManagement': './src/UserManagement',
      },
    }),
  ],
};
```

### 3. Component-by-Component Migration
Use React components within Angular application.

```typescript
// Angular wrapper for React components
import { 
  Component, 
  Input, 
  Output, 
  EventEmitter, 
  OnInit, 
  OnDestroy, 
  ElementRef 
} from '@angular/core';
import React from 'react';
import ReactDOM from 'react-dom';
import { UserProfile } from './react-components/UserProfile';

@Component({
  selector: 'app-react-wrapper',
  template: '<div #reactContainer></div>'
})
export class ReactWrapperComponent implements OnInit, OnDestroy {
  @Input() user: any;
  @Output() userUpdated = new EventEmitter<any>();

  constructor(private elementRef: ElementRef) {}

  ngOnInit() {
    const reactElement = React.createElement(UserProfile, {
      user: this.user,
      onUserUpdated: (user) => this.userUpdated.emit(user)
    });

    ReactDOM.render(reactElement, this.elementRef.nativeElement.firstChild);
  }

  ngOnDestroy() {
    ReactDOM.unmountComponentAtNode(this.elementRef.nativeElement.firstChild);
  }

  ngOnChanges() {
    // Re-render React component when inputs change
    this.ngOnInit();
  }
}
```

## Common Migration Challenges and Solutions

### 1. Two-way Data Binding
**Angular:**
```typescript
// Two-way binding
<input [(ngModel)]="user.name">
```

**React Solution:**
```jsx
// Controlled component pattern
function UserInput({ user, onUserChange }) {
  const handleNameChange = (e) => {
    onUserChange({
      ...user,
      name: e.target.value
    });
  };

  return (
    <input 
      value={user.name} 
      onChange={handleNameChange}
    />
  );
}
```

### 2. Directive Migration
**Angular:**
```typescript
@Directive({
  selector: '[appHighlight]'
})
export class HighlightDirective {
  @Input() highlightColor: string;

  @HostListener('mouseenter') onMouseEnter() {
    this.highlight(this.highlightColor || 'yellow');
  }

  @HostListener('mouseleave') onMouseLeave() {
    this.highlight(null);
  }

  private highlight(color: string) {
    this.el.nativeElement.style.backgroundColor = color;
  }
}
```

**React Solution:**
```jsx
// Custom hook for highlight functionality
function useHighlight(color = 'yellow') {
  const [isHighlighted, setIsHighlighted] = useState(false);

  const highlightProps = {
    style: {
      backgroundColor: isHighlighted ? color : 'transparent'
    },
    onMouseEnter: () => setIsHighlighted(true),
    onMouseLeave: () => setIsHighlighted(false)
  };

  return highlightProps;
}

// Usage
function MyComponent() {
  const highlightProps = useHighlight('yellow');

  return (
    <div {...highlightProps}>
      Hover me to highlight
    </div>
  );
}
```

### 3. Pipe Migration
**Angular:**
```typescript
@Pipe({
  name: 'currency'
})
export class CurrencyPipe implements PipeTransform {
  transform(value: number, currency: string = 'USD'): string {
    return new Intl.NumberFormat('en-US', {
      style: 'currency',
      currency: currency
    }).format(value);
  }
}

// Usage: {{ price | currency:'EUR' }}
```

**React Solution:**
```jsx
// Utility function
export const formatCurrency = (value, currency = 'USD') => {
  return new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: currency
  }).format(value);
};

// Custom hook for formatting
export function useCurrency(currency = 'USD') {
  return useCallback((value) => formatCurrency(value, currency), [currency]);
}

// Usage
function PriceDisplay({ price }) {
  const formatCurrency = useCurrency('EUR');
  
  return <span>{formatCurrency(price)}</span>;
}
```

## Testing Migration

### Angular Testing
```typescript
describe('UserService', () => {
  let service: UserService;
  let httpMock: jasmine.SpyObj<HttpClient>;

  beforeEach(() => {
    const spy = jasmine.createSpyObj('HttpClient', ['get', 'post']);
    
    TestBed.configureTestingModule({
      providers: [
        UserService,
        { provide: HttpClient, useValue: spy }
      ]
    });
    
    service = TestBed.inject(UserService);
    httpMock = TestBed.inject(HttpClient) as jasmine.SpyObj<HttpClient>;
  });

  it('should fetch users', () => {
    const mockUsers = [{ id: 1, name: 'John' }];
    httpMock.get.and.returnValue(of(mockUsers));

    service.getUsers().subscribe(users => {
      expect(users).toEqual(mockUsers);
    });
  });
});
```

### React Testing Migration
```jsx
// React Testing Library approach
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { rest } from 'msw';
import { setupServer } from 'msw/node';
import UserList from './UserList';

// Mock server
const server = setupServer(
  rest.get('/api/users', (req, res, ctx) => {
    return res(
      ctx.json([{ id: 1, name: 'John' }])
    );
  })
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

describe('UserList', () => {
  test('displays users after loading', async () => {
    render(<UserList />);
    
    expect(screen.getByText('Loading...')).toBeInTheDocument();
    
    await waitFor(() => {
      expect(screen.getByText('John')).toBeInTheDocument();
    });
  });

  test('handles user interaction', async () => {
    const user = userEvent.setup();
    const mockOnUserSelect = jest.fn();
    
    render(<UserList onUserSelect={mockOnUserSelect} />);
    
    await waitFor(() => {
      expect(screen.getByText('John')).toBeInTheDocument();
    });
    
    await user.click(screen.getByText('John'));
    
    expect(mockOnUserSelect).toHaveBeenCalledWith({ id: 1, name: 'John' });
  });
});
```

## Performance Considerations

### Bundle Size Optimization
```javascript
// Webpack Bundle Analyzer
const BundleAnalyzerPlugin = require('webpack-bundle-analyzer').BundleAnalyzerPlugin;

module.exports = {
  plugins: [
    new BundleAnalyzerPlugin({
      analyzerMode: 'static',
      openAnalyzer: false,
    })
  ]
};

// Code splitting
const LazyComponent = React.lazy(() => 
  import('./components/LazyComponent')
);

// Tree shaking - import only what you need
import { debounce } from 'lodash'; // ❌ Imports entire lodash
import debounce from 'lodash/debounce'; // ✅ Imports only debounce
```

### Migration Checklist

#### Pre-Migration Planning
- [ ] Audit current Angular application
- [ ] Identify reusable business logic
- [ ] Plan component hierarchy
- [ ] Choose state management solution
- [ ] Set up development environment
- [ ] Create migration timeline

#### During Migration
- [ ] Set up React project structure
- [ ] Migrate shared utilities first
- [ ] Convert components from leaf to root
- [ ] Implement routing
- [ ] Migrate state management
- [ ] Set up testing framework
- [ ] Update build pipeline

#### Post-Migration
- [ ] Performance optimization
- [ ] Bundle analysis and optimization
- [ ] Update documentation
- [ ] Team training on React patterns
- [ ] Monitor application performance
- [ ] Plan for future updates

## Best Practices for Migration

### 1. Start with Shared Code
```javascript
// Migrate utility functions first
export const dateUtils = {
  formatDate: (date, format = 'MM/dd/yyyy') => {
    return new Intl.DateTimeFormat('en-US').format(date);
  },
  
  isExpired: (date) => {
    return new Date(date) < new Date();
  }
};
```

### 2. Maintain API Contracts
```jsx
// Keep the same API interface during migration
class UserApiService {
  // Same methods as Angular service
  async getUsers() { /* ... */ }
  async createUser(user) { /* ... */ }
  async updateUser(id, user) { /* ... */ }
  async deleteUser(id) { /* ... */ }
}
```

### 3. Gradual Type Safety
```typescript
// Start with basic types, enhance gradually
interface User {
  id: number;
  name: string;
  email: string;
}

// Later, add more specific types
interface CreateUserRequest {
  name: string;
  email: string;
  role: 'admin' | 'user' | 'guest';
}
```

## Key Takeaways

1. **Plan Thoroughly**: Understand your current application before starting
2. **Choose the Right Strategy**: Big bang vs gradual migration
3. **Leverage Patterns**: Map Angular concepts to React equivalents
4. **Test Everything**: Maintain test coverage during migration
5. **Optimize Performance**: Take advantage of React's optimization features
6. **Train Your Team**: Ensure everyone understands React patterns

## Next Steps

With this migration guide, you have the knowledge to:
- Plan and execute Angular to React migrations
- Handle common migration challenges
- Implement React best practices from the start
- Maintain application quality during transition

The migration process requires patience and careful planning, but the result is a more flexible and performant React application that leverages modern web development practices.