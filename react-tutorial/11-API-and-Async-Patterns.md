# Module 11: API and Async Patterns
## Mastering Data Fetching and Asynchronous Operations

**Estimated Time:** 5-6 hours  
**Difficulty:** Advanced  
**Prerequisites:** Modules 1-10 completed, useEffect mastery

---

## 🎯 Learning Objectives

By the end of this module, you will:

- ✅ Master advanced data fetching patterns in React
- ✅ Implement robust error handling and retry logic
- ✅ Build caching and synchronization strategies
- ✅ Handle real-time data with WebSockets
- ✅ Create optimistic UI updates
- ✅ Manage loading states and user feedback
- ✅ Build custom data fetching hooks and libraries

---

## 🔄 API Integration: Angular vs React

### Angular HTTP Client

```typescript
// Angular: Built-in HTTP client with observables
@Injectable()
export class UserService {
  constructor(private http: HttpClient) {}

  // Get users with caching
  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users').pipe(
      retry(3),
      catchError(this.handleError),
      shareReplay(1) // Cache result
    );
  }

  // Create user with loading state
  createUser(user: CreateUserDto): Observable<User> {
    return this.http.post<User>('/api/users', user).pipe(
      retry(2),
      catchError(this.handleError)
    );
  }

  private handleError(error: HttpErrorResponse) {
    console.error('API Error:', error);
    return throwError('Something went wrong');
  }
}

// Component usage
@Component({
  template: `
    <div *ngIf="loading">Loading...</div>
    <div *ngIf="error">Error: {{ error }}</div>
    <div *ngFor="let user of users$ | async">{{ user.name }}</div>
  `
})
export class UserListComponent implements OnInit {
  users$ = this.userService.getUsers();
  loading = false;
  error: string | null = null;

  constructor(private userService: UserService) {}

  ngOnInit() {
    this.loading = true;
    this.users$.subscribe({
      next: () => this.loading = false,
      error: (err) => {
        this.loading = false;
        this.error = err;
      }
    });
  }
}
```

### React Data Fetching

```jsx
// React: Custom hooks with fetch API and error handling
function useUsers() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  const fetchUsers = useCallback(async (retries = 3) => {
    setLoading(true);
    setError(null);

    for (let i = 0; i <= retries; i++) {
      try {
        const response = await fetch('/api/users');
        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`);
        }
        
        const userData = await response.json();
        setUsers(userData);
        setLoading(false);
        return; // Success, exit retry loop
      } catch (err) {
        if (i === retries) {
          setError(err.message);
          setLoading(false);
        } else {
          // Wait before retrying
          await new Promise(resolve => setTimeout(resolve, 1000 * (i + 1)));
        }
      }
    }
  }, []);

  const createUser = useCallback(async (userData) => {
    try {
      const response = await fetch('/api/users', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(userData)
      });

      if (!response.ok) throw new Error('Failed to create user');
      
      const newUser = await response.json();
      setUsers(prev => [...prev, newUser]);
      return newUser;
    } catch (err) {
      setError(err.message);
      throw err;
    }
  }, []);

  useEffect(() => {
    fetchUsers();
  }, [fetchUsers]);

  return {
    users,
    loading,
    error,
    refetch: fetchUsers,
    createUser
  };
}

// Component usage
function UserList() {
  const { users, loading, error, refetch, createUser } = useUsers();

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error} <button onClick={refetch}>Retry</button></div>;

  return (
    <div>
      {users.map(user => (
        <div key={user.id}>{user.name}</div>
      ))}
    </div>
  );
}
```

**Key Differences:**
- React requires **manual loading/error state management**
- **Custom hooks** replace Angular services
- **Async/await** patterns instead of observables
- **Manual retry logic** and caching implementation

---

## 🌐 Advanced Data Fetching Patterns

### Generic API Hook with Type Safety

```jsx
// Generic API hook with TypeScript support
function useApi(url, options = {}) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  const execute = useCallback(async (customUrl = url, customOptions = {}) => {
    const controller = new AbortController();
    setLoading(true);
    setError(null);

    try {
      const response = await fetch(customUrl, {
        ...options,
        ...customOptions,
        signal: controller.signal,
        headers: {
          'Content-Type': 'application/json',
          ...options.headers,
          ...customOptions.headers
        }
      });

      if (!response.ok) {
        const errorData = await response.json().catch(() => ({}));
        throw new ApiError(response.status, errorData.message || 'Request failed', errorData);
      }

      const result = await response.json();
      setData(result);
      return result;
    } catch (err) {
      if (err.name !== 'AbortError') {
        setError(err);
        throw err;
      }
    } finally {
      setLoading(false);
    }

    return () => controller.abort();
  }, [url, options]);

  useEffect(() => {
    if (url) {
      execute();
    }
  }, [execute, url]);

  return { data, loading, error, execute };
}

// Custom API Error class
class ApiError extends Error {
  constructor(status, message, data = {}) {
    super(message);
    this.name = 'ApiError';
    this.status = status;
    this.data = data;
  }
}

// Usage with specific endpoints
function useUserDetail(userId) {
  const { data: user, loading, error, execute } = useApi(
    userId ? `/api/users/${userId}` : null
  );

  const updateUser = useCallback(async (updates) => {
    return execute(`/api/users/${userId}`, {
      method: 'PUT',
      body: JSON.stringify(updates)
    });
  }, [userId, execute]);

  const deleteUser = useCallback(async () => {
    return execute(`/api/users/${userId}`, {
      method: 'DELETE'
    });
  }, [userId, execute]);

  return {
    user,
    loading,
    error,
    updateUser,
    deleteUser,
    refetch: () => execute()
  };
}
```

### Caching Strategy with React Query Pattern

```jsx
// Simple cache implementation
class ApiCache {
  constructor(ttl = 5 * 60 * 1000) { // 5 minutes default TTL
    this.cache = new Map();
    this.ttl = ttl;
  }

  get(key) {
    const item = this.cache.get(key);
    if (item && Date.now() - item.timestamp < this.ttl) {
      return item.data;
    }
    this.cache.delete(key);
    return null;
  }

  set(key, data) {
    this.cache.set(key, {
      data,
      timestamp: Date.now()
    });
  }

  invalidate(pattern) {
    if (typeof pattern === 'string') {
      this.cache.delete(pattern);
    } else {
      // Pattern matching for bulk invalidation
      for (const key of this.cache.keys()) {
        if (pattern.test(key)) {
          this.cache.delete(key);
        }
      }
    }
  }

  clear() {
    this.cache.clear();
  }
}

const apiCache = new ApiCache();

// Cached API hook
function useCachedApi(url, options = {}) {
  const [data, setData] = useState(() => apiCache.get(url));
  const [loading, setLoading] = useState(!data);
  const [error, setError] = useState(null);

  const execute = useCallback(async (customUrl = url, customOptions = {}) => {
    const cacheKey = customUrl;
    
    // Return cached data if available
    const cachedData = apiCache.get(cacheKey);
    if (cachedData && !customOptions.force) {
      setData(cachedData);
      setLoading(false);
      return cachedData;
    }

    setLoading(true);
    setError(null);

    try {
      const response = await fetch(customUrl, {
        ...options,
        ...customOptions,
        headers: {
          'Content-Type': 'application/json',
          ...options.headers,
          ...customOptions.headers
        }
      });

      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`);
      }

      const result = await response.json();
      
      // Cache successful responses
      apiCache.set(cacheKey, result);
      setData(result);
      
      return result;
    } catch (err) {
      setError(err);
      throw err;
    } finally {
      setLoading(false);
    }
  }, [url, options]);

  useEffect(() => {
    if (url && !data) {
      execute();
    }
  }, [url, data, execute]);

  const invalidateCache = useCallback((pattern = url) => {
    apiCache.invalidate(pattern);
    setData(null);
  }, [url]);

  return {
    data,
    loading,
    error,
    execute,
    invalidateCache
  };
}

// Usage
function UserProfile({ userId }) {
  const { 
    data: user, 
    loading, 
    error, 
    execute: refetch,
    invalidateCache 
  } = useCachedApi(`/api/users/${userId}`);

  const handleUpdate = async (updates) => {
    try {
      await fetch(`/api/users/${userId}`, {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(updates)
      });
      
      // Invalidate cache and refetch
      invalidateCache();
      refetch();
    } catch (error) {
      console.error('Update failed:', error);
    }
  };

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
      <button onClick={() => handleUpdate({ lastSeen: new Date() })}>
        Update Last Seen
      </button>
    </div>
  );
}
```

---

## 🔄 Error Handling and Retry Logic

### Comprehensive Error Handling

```jsx
// Error types for different scenarios
const ErrorTypes = {
  NETWORK: 'network',
  VALIDATION: 'validation', 
  AUTHORIZATION: 'authorization',
  NOT_FOUND: 'not_found',
  SERVER: 'server',
  TIMEOUT: 'timeout'
};

// Error classification utility
function classifyError(error, response) {
  if (!navigator.onLine) {
    return { type: ErrorTypes.NETWORK, message: 'No internet connection' };
  }

  if (error.name === 'AbortError') {
    return { type: ErrorTypes.TIMEOUT, message: 'Request timed out' };
  }

  if (!response) {
    return { type: ErrorTypes.NETWORK, message: 'Network error occurred' };
  }

  switch (response.status) {
    case 400:
      return { type: ErrorTypes.VALIDATION, message: 'Invalid request data' };
    case 401:
      return { type: ErrorTypes.AUTHORIZATION, message: 'Authentication required' };
    case 403:
      return { type: ErrorTypes.AUTHORIZATION, message: 'Access denied' };
    case 404:
      return { type: ErrorTypes.NOT_FOUND, message: 'Resource not found' };
    case 408:
      return { type: ErrorTypes.TIMEOUT, message: 'Request timeout' };
    case 429:
      return { type: ErrorTypes.VALIDATION, message: 'Too many requests' };
    default:
      if (response.status >= 500) {
        return { type: ErrorTypes.SERVER, message: 'Server error occurred' };
      }
      return { type: ErrorTypes.NETWORK, message: 'Unknown error occurred' };
  }
}

// Advanced retry hook with exponential backoff
function useRetryableApi(url, options = {}) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  const [retryCount, setRetryCount] = useState(0);

  const {
    maxRetries = 3,
    retryDelay = 1000,
    retryCondition = (error) => error.type === ErrorTypes.NETWORK || error.type === ErrorTypes.SERVER,
    timeout = 10000
  } = options;

  const executeWithRetry = useCallback(async (customUrl = url, customOptions = {}) => {
    setLoading(true);
    setError(null);
    setRetryCount(0);

    for (let attempt = 0; attempt <= maxRetries; attempt++) {
      try {
        const controller = new AbortController();
        const timeoutId = setTimeout(() => controller.abort(), timeout);

        const response = await fetch(customUrl, {
          ...options,
          ...customOptions,
          signal: controller.signal,
          headers: {
            'Content-Type': 'application/json',
            ...options.headers,
            ...customOptions.headers
          }
        });

        clearTimeout(timeoutId);

        if (!response.ok) {
          const errorData = await response.json().catch(() => ({}));
          const classifiedError = classifyError(new Error(errorData.message), response);
          throw { ...classifiedError, status: response.status, data: errorData };
        }

        const result = await response.json();
        setData(result);
        setLoading(false);
        setRetryCount(0);
        return result;

      } catch (err) {
        const classifiedError = classifyError(err);
        
        if (attempt < maxRetries && retryCondition(classifiedError)) {
          setRetryCount(attempt + 1);
          
          // Exponential backoff: 1s, 2s, 4s, 8s...
          const delay = retryDelay * Math.pow(2, attempt);
          await new Promise(resolve => setTimeout(resolve, delay));
          continue;
        }

        setError(classifiedError);
        setLoading(false);
        throw classifiedError;
      }
    }
  }, [url, options, maxRetries, retryDelay, retryCondition, timeout]);

  useEffect(() => {
    if (url) {
      executeWithRetry();
    }
  }, [executeWithRetry, url]);

  return {
    data,
    loading,
    error,
    retryCount,
    execute: executeWithRetry
  };
}

// Error boundary for API errors
class ApiErrorBoundary extends Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  componentDidCatch(error, errorInfo) {
    console.error('API Error caught by boundary:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="error-boundary">
          <h2>Something went wrong</h2>
          <details>
            <summary>Error details</summary>
            <pre>{this.state.error?.message}</pre>
          </details>
          <button onClick={() => this.setState({ hasError: false, error: null })}>
            Try again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}
```

### Smart Error Recovery

```jsx
// Hook for handling different error recovery strategies
function useApiWithRecovery(url, options = {}) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  const {
    enableOfflineSupport = true,
    enableRetry = true,
    enableFallback = false,
    fallbackData = null
  } = options;

  // Offline detection
  const [isOnline, setIsOnline] = useState(navigator.onLine);

  useEffect(() => {
    const handleOnline = () => setIsOnline(true);
    const handleOffline = () => setIsOnline(false);

    window.addEventListener('online', handleOnline);
    window.addEventListener('offline', handleOffline);

    return () => {
      window.removeEventListener('online', handleOnline);
      window.removeEventListener('offline', handleOffline);
    };
  }, []);

  const executeWithRecovery = useCallback(async () => {
    // Check offline status
    if (!isOnline && enableOfflineSupport) {
      const cachedData = apiCache.get(url);
      if (cachedData) {
        setData(cachedData);
        setLoading(false);
        setError({ 
          type: ErrorTypes.NETWORK, 
          message: 'Using cached data (offline)',
          isRecoverable: true 
        });
        return cachedData;
      }
    }

    setLoading(true);
    setError(null);

    try {
      const response = await fetch(url, {
        ...options,
        headers: {
          'Content-Type': 'application/json',
          ...options.headers
        }
      });

      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`);
      }

      const result = await response.json();
      setData(result);
      
      // Cache successful response
      if (enableOfflineSupport) {
        apiCache.set(url, result);
      }

    } catch (err) {
      const classifiedError = classifyError(err);
      
      // Try fallback strategies
      if (enableFallback && fallbackData) {
        setData(fallbackData);
        setError({ 
          ...classifiedError, 
          message: 'Using fallback data',
          isRecoverable: true 
        });
      } else {
        setError(classifiedError);
      }
    } finally {
      setLoading(false);
    }
  }, [url, options, isOnline, enableOfflineSupport, enableFallback, fallbackData]);

  // Auto-retry when coming back online
  useEffect(() => {
    if (isOnline && error?.type === ErrorTypes.NETWORK) {
      executeWithRecovery();
    }
  }, [isOnline, error, executeWithRecovery]);

  useEffect(() => {
    executeWithRecovery();
  }, [executeWithRecovery]);

  return {
    data,
    loading,
    error,
    isOnline,
    retry: executeWithRecovery
  };
}
```

---

## ⚡ Real-time Data with WebSockets

### WebSocket Hook with Reconnection

```jsx
// WebSocket management hook
function useWebSocket(url, options = {}) {
  const [socket, setSocket] = useState(null);
  const [lastMessage, setLastMessage] = useState(null);
  const [connectionStatus, setConnectionStatus] = useState('Connecting');
  const [messageHistory, setMessageHistory] = useState([]);

  const {
    reconnectAttempts = 5,
    reconnectInterval = 3000,
    protocols = []
  } = options;

  const reconnectTimeoutRef = useRef();
  const reconnectAttemptsRef = useRef(0);

  const connect = useCallback(() => {
    try {
      const ws = new WebSocket(url, protocols);
      
      ws.onopen = () => {
        console.log('WebSocket connected');
        setConnectionStatus('Connected');
        reconnectAttemptsRef.current = 0;
      };

      ws.onmessage = (event) => {
        const message = JSON.parse(event.data);
        setLastMessage(message);
        setMessageHistory(prev => [...prev, message].slice(-100)); // Keep last 100 messages
      };

      ws.onclose = (event) => {
        console.log('WebSocket disconnected:', event);
        setConnectionStatus('Disconnected');
        
        // Attempt reconnection
        if (reconnectAttemptsRef.current < reconnectAttempts) {
          reconnectAttemptsRef.current += 1;
          setConnectionStatus(`Reconnecting... (${reconnectAttemptsRef.current}/${reconnectAttempts})`);
          
          reconnectTimeoutRef.current = setTimeout(() => {
            connect();
          }, reconnectInterval);
        } else {
          setConnectionStatus('Connection Failed');
        }
      };

      ws.onerror = (error) => {
        console.error('WebSocket error:', error);
        setConnectionStatus('Error');
      };

      setSocket(ws);
    } catch (error) {
      console.error('Failed to create WebSocket:', error);
      setConnectionStatus('Connection Failed');
    }
  }, [url, protocols, reconnectAttempts, reconnectInterval]);

  useEffect(() => {
    connect();

    return () => {
      if (reconnectTimeoutRef.current) {
        clearTimeout(reconnectTimeoutRef.current);
      }
      if (socket) {
        socket.close();
      }
    };
  }, [connect]);

  const sendMessage = useCallback((message) => {
    if (socket && socket.readyState === WebSocket.OPEN) {
      socket.send(JSON.stringify(message));
    } else {
      console.warn('WebSocket is not connected');
    }
  }, [socket]);

  const disconnect = useCallback(() => {
    if (reconnectTimeoutRef.current) {
      clearTimeout(reconnectTimeoutRef.current);
    }
    if (socket) {
      socket.close();
    }
  }, [socket]);

  return {
    socket,
    lastMessage,
    messageHistory,
    connectionStatus,
    sendMessage,
    disconnect,
    reconnect: connect
  };
}

// Real-time data synchronization
function useRealTimeData(endpoint, wsEndpoint) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  // Initial data fetch
  const { data: initialData, loading: initialLoading, error: initialError } = useApi(endpoint);
  
  // WebSocket for real-time updates
  const { lastMessage, connectionStatus, sendMessage } = useWebSocket(wsEndpoint);

  // Set initial data
  useEffect(() => {
    if (initialData) {
      setData(initialData);
      setLoading(false);
    }
    if (initialError) {
      setError(initialError);
      setLoading(false);
    }
  }, [initialData, initialError]);

  // Handle real-time updates
  useEffect(() => {
    if (lastMessage && data) {
      const { type, payload } = lastMessage;
      
      switch (type) {
        case 'CREATE':
          setData(prev => ({
            ...prev,
            items: [...prev.items, payload]
          }));
          break;
          
        case 'UPDATE':
          setData(prev => ({
            ...prev,
            items: prev.items.map(item =>
              item.id === payload.id ? { ...item, ...payload } : item
            )
          }));
          break;
          
        case 'DELETE':
          setData(prev => ({
            ...prev,
            items: prev.items.filter(item => item.id !== payload.id)
          }));
          break;
          
        case 'BULK_UPDATE':
          setData(prev => ({
            ...prev,
            ...payload
          }));
          break;
          
        default:
          console.warn('Unknown message type:', type);
      }
    }
  }, [lastMessage, data]);

  return {
    data,
    loading: initialLoading,
    error: initialError,
    connectionStatus,
    sendMessage
  };
}

// Usage example
function RealTimeUserList() {
  const {
    data,
    loading,
    error,
    connectionStatus,
    sendMessage
  } = useRealTimeData('/api/users', 'ws://localhost:8080/users');

  const handleUserAction = (action, userId) => {
    sendMessage({
      type: action,
      userId,
      timestamp: Date.now()
    });
  };

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;

  return (
    <div>
      <div className="connection-status">
        Status: <span className={connectionStatus.toLowerCase()}>{connectionStatus}</span>
      </div>
      
      <h2>Users ({data?.items?.length || 0})</h2>
      
      {data?.items?.map(user => (
        <div key={user.id} className="user-card">
          <h3>{user.name}</h3>
          <p>{user.email}</p>
          <button onClick={() => handleUserAction('VIEW_PROFILE', user.id)}>
            View Profile
          </button>
        </div>
      ))}
    </div>
  );
}
```

---

## 🎯 Optimistic Updates

### Optimistic UI Pattern

```jsx
// Hook for optimistic updates
function useOptimisticMutation(mutationFn, options = {}) {\n  const [isOptimistic, setIsOptimistic] = useState(false);\n  const [error, setError] = useState(null);\n\n  const {\n    onOptimisticUpdate,\n    onSuccess,\n    onError,\n    rollbackDelay = 5000\n  } = options;\n\n  const mutate = useCallback(async (optimisticData, actualData) => {\n    setIsOptimistic(true);\n    setError(null);\n    \n    // Apply optimistic update immediately\n    if (onOptimisticUpdate) {\n      onOptimisticUpdate(optimisticData);\n    }\n\n    try {\n      // Perform actual mutation\n      const result = await mutationFn(actualData || optimisticData);\n      \n      // Confirm optimistic update with real data\n      if (onSuccess) {\n        onSuccess(result, optimisticData);\n      }\n      \n    } catch (err) {\n      setError(err);\n      \n      // Rollback optimistic update\n      if (onError) {\n        onError(err, optimisticData);\n      }\n      \n      // Auto-rollback after delay\n      setTimeout(() => {\n        setError(null);\n      }, rollbackDelay);\n      \n    } finally {\n      setIsOptimistic(false);\n    }\n  }, [mutationFn, onOptimisticUpdate, onSuccess, onError, rollbackDelay]);\n\n  return {\n    mutate,\n    isOptimistic,\n    error\n  };\n}\n\n// Todo list with optimistic updates\nfunction OptimisticTodoList() {\n  const [todos, setTodos] = useState([]);\n  const [newTodoText, setNewTodoText] = useState('');\n\n  // Load initial todos\n  const { data: initialTodos } = useApi('/api/todos');\n  \n  useEffect(() => {\n    if (initialTodos) {\n      setTodos(initialTodos);\n    }\n  }, [initialTodos]);\n\n  // Optimistic create todo\n  const createTodoMutation = useOptimisticMutation(\n    async (todoData) => {\n      const response = await fetch('/api/todos', {\n        method: 'POST',\n        headers: { 'Content-Type': 'application/json' },\n        body: JSON.stringify(todoData)\n      });\n      \n      if (!response.ok) throw new Error('Failed to create todo');\n      return response.json();\n    },\n    {\n      onOptimisticUpdate: (optimisticTodo) => {\n        setTodos(prev => [...prev, optimisticTodo]);\n      },\n      onSuccess: (realTodo, optimisticTodo) => {\n        setTodos(prev => prev.map(todo => \n          todo.tempId === optimisticTodo.tempId ? realTodo : todo\n        ));\n      },\n      onError: (error, optimisticTodo) => {\n        setTodos(prev => prev.filter(todo => todo.tempId !== optimisticTodo.tempId));\n      }\n    }\n  );\n\n  // Optimistic toggle todo\n  const toggleTodoMutation = useOptimisticMutation(\n    async ({ id, completed }) => {\n      const response = await fetch(`/api/todos/${id}`, {\n        method: 'PATCH',\n        headers: { 'Content-Type': 'application/json' },\n        body: JSON.stringify({ completed })\n      });\n      \n      if (!response.ok) throw new Error('Failed to update todo');\n      return response.json();\n    },\n    {\n      onOptimisticUpdate: ({ id, completed }) => {\n        setTodos(prev => prev.map(todo => \n          todo.id === id ? { ...todo, completed } : todo\n        ));\n      },\n      onError: (error, { id, completed }) => {\n        // Rollback\n        setTodos(prev => prev.map(todo => \n          todo.id === id ? { ...todo, completed: !completed } : todo\n        ));\n      }\n    }\n  );\n\n  const handleCreateTodo = () => {\n    if (!newTodoText.trim()) return;\n    \n    const optimisticTodo = {\n      tempId: Date.now(), // Temporary ID for optimistic update\n      text: newTodoText,\n      completed: false,\n      createdAt: new Date().toISOString()\n    };\n\n    createTodoMutation.mutate(optimisticTodo, {\n      text: newTodoText,\n      completed: false\n    });\n    \n    setNewTodoText('');\n  };\n\n  const handleToggleTodo = (todo) => {\n    toggleTodoMutation.mutate({\n      id: todo.id,\n      completed: !todo.completed\n    });\n  };\n\n  return (\n    <div className=\"todo-list\">\n      <div className=\"todo-input\">\n        <input\n          value={newTodoText}\n          onChange={(e) => setNewTodoText(e.target.value)}\n          placeholder=\"Add new todo...\"\n          onKeyPress={(e) => e.key === 'Enter' && handleCreateTodo()}\n        />\n        <button \n          onClick={handleCreateTodo} \n          disabled={createTodoMutation.isOptimistic}\n        >\n          {createTodoMutation.isOptimistic ? 'Adding...' : 'Add'}\n        </button>\n      </div>\n\n      {createTodoMutation.error && (\n        <div className=\"error-message\">\n          Failed to add todo: {createTodoMutation.error.message}\n        </div>\n      )}\n\n      <div className=\"todos\">\n        {todos.map(todo => (\n          <div \n            key={todo.id || todo.tempId} \n            className={`todo ${todo.completed ? 'completed' : ''} ${todo.tempId ? 'optimistic' : ''}`}\n          >\n            <input\n              type=\"checkbox\"\n              checked={todo.completed}\n              onChange={() => handleToggleTodo(todo)}\n            />\n            <span>{todo.text}</span>\n            {todo.tempId && <span className=\"optimistic-indicator\">Saving...</span>}\n          </div>\n        ))}\n      </div>\n      \n      {toggleTodoMutation.error && (\n        <div className=\"error-message\">\n          Failed to update todo: {toggleTodoMutation.error.message}\n        </div>\n      )}\n    </div>\n  );\n}\n```\n\n---\n\n## 🏋️ Hands-On Exercise: Build Advanced Data Layer\n\nCreate a comprehensive data management layer for a social media app:\n\n### Requirements:\n1. **User management** with caching and real-time updates\n2. **Post feed** with infinite scroll and optimistic updates\n3. **Real-time comments** via WebSocket\n4. **Offline support** with sync when online\n5. **Error recovery** with retry strategies\n6. **Background sync** for actions performed offline\n7. **Cache invalidation** patterns\n\n### Starter Code:\n\n```jsx\n// Build a complete data layer\nfunction useSocialMediaData() {\n  // Implement:\n  // - User management with auth\n  // - Post CRUD operations\n  // - Real-time comment system\n  // - Offline queue management\n  // - Cache synchronization\n  // - Error handling\n  \n  return {\n    users,\n    posts,\n    comments,\n    // ... methods\n  };\n}\n```\n\n---\n\n## ✅ Self-Assessment Quiz\n\n### Question 1\nWhat's the difference between optimistic updates and regular API updates?\n\n<details>\n<summary>Answer</summary>\n**Optimistic Updates:**\n- Update UI **immediately** before API call\n- Assume operation will succeed\n- **Rollback** if operation fails\n- Better **user experience** with instant feedback\n- More **complex** to implement correctly\n\n**Regular Updates:**\n- Wait for API response before updating UI\n- **Simpler** to implement\n- **Slower** perceived performance\n- **Guaranteed consistency** with server state\n</details>\n\n### Question 2\nHow should you handle WebSocket reconnection in React?\n\n<details>\n<summary>Answer</summary>\n**Best practices for WebSocket reconnection:**\n- **Exponential backoff** for retry delays\n- **Limited retry attempts** to avoid infinite loops\n- **Connection state management** with user feedback\n- **Message queuing** during disconnection\n- **Automatic reconnection** when network returns\n- **Cleanup** on component unmount\n- **Error boundaries** for connection failures\n</details>\n\n### Question 3\nWhat caching strategies work best in React applications?\n\n<details>\n<summary>Answer</summary>\n**Effective caching strategies:**\n- **Time-based expiration** (TTL) for freshness\n- **Cache invalidation** on mutations\n- **Stale-while-revalidate** for better UX\n- **Selective caching** based on data types\n- **Memory management** to prevent leaks\n- **Offline-first** with cache as primary source\n- **Background sync** when connection restored\n</details>\n\n---\n\n## 🚀 Mini-Project: Real-time Collaborative Editor\n\nBuild a real-time collaborative text editor:\n\n### Features:\n1. **Real-time text synchronization** between users\n2. **Conflict resolution** for simultaneous edits\n3. **Cursor positions** of other users\n4. **Offline editing** with sync when online\n5. **Undo/redo** with operational transforms\n6. **User presence** indicators\n7. **Document versioning** and history\n8. **Auto-save** with debounced updates\n\n### Technical Requirements:\n- Implement operational transformation algorithm\n- Handle WebSocket connection management\n- Build conflict resolution strategies\n- Add optimistic text updates\n- Include comprehensive error handling\n\n---\n\n## 📝 Key Takeaways\n\n**Data Fetching Best Practices:**\n- ✅ Implement proper loading and error states\n- ✅ Use AbortController for request cancellation\n- ✅ Add retry logic with exponential backoff\n- ✅ Cache responses appropriately\n\n**Error Handling:**\n- ✅ Classify errors by type for better handling\n- ✅ Implement fallback strategies\n- ✅ Provide user-friendly error messages\n- ✅ Add error boundaries for graceful degradation\n\n**Real-time Data:**\n- ✅ Manage WebSocket connections properly\n- ✅ Handle reconnection with backoff\n- ✅ Sync real-time updates with local state\n- ✅ Queue messages during disconnection\n\n**Performance:**\n- ✅ Implement caching strategies\n- ✅ Use optimistic updates for better UX\n- ✅ Debounce frequent operations\n- ✅ Handle offline scenarios gracefully\n\n---\n\n## 🔄 What's Next?\n\nIn **Module 12: Performance Optimization**, you'll learn:\n- React performance profiling and debugging\n- Memoization techniques (React.memo, useMemo, useCallback)\n- Code splitting and lazy loading strategies\n- Bundle optimization and analysis\n\n**Before proceeding:**\n- ✅ Master async data patterns with custom hooks\n- ✅ Implement robust error handling strategies\n- ✅ Practice real-time data synchronization\n- ✅ Complete the collaborative editor project\n\nAPI integration is crucial for modern apps - build it right for great UX! 🌐⚡"}