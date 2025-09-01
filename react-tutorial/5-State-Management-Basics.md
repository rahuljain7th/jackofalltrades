# Module 5: State Management Basics
## Mastering React State with useState and useReducer

**Estimated Time:** 5-6 hours  
**Difficulty:** Intermediate  
**Prerequisites:** Modules 1-4 completed, Props and data flow understanding

---

## 🎯 Learning Objectives

By the end of this module, you will:

- ✅ Master the useState hook for local component state
- ✅ Understand React's state immutability principles
- ✅ Learn complex state patterns with useReducer
- ✅ Implement state lifting and sharing strategies
- ✅ Handle async state updates correctly
- ✅ Build optimized state update patterns
- ✅ Debug common state management issues

---

## 🔄 State Management: Angular vs React

### Angular Component State

```typescript
// Angular: Property-based state
@Component({
  template: `
    <div>
      <input [(ngModel)]="searchTerm" />
      <p>Items: {{ filteredItems.length }}</p>
      <ul>
        <li *ngFor="let item of filteredItems">{{ item.name }}</li>
      </ul>
    </div>
  `
})
export class SearchComponent implements OnInit {
  searchTerm: string = '';
  items: Item[] = [];
  filteredItems: Item[] = [];

  ngOnInit() {
    this.loadItems();
  }

  ngDoCheck() {
    // React to changes
    this.filteredItems = this.items.filter(item =>
      item.name.toLowerCase().includes(this.searchTerm.toLowerCase())
    );
  }

  addItem(newItem: Item) {
    this.items.push(newItem); // Direct mutation
  }

  updateItem(id: number, updates: Partial<Item>) {
    const item = this.items.find(i => i.id === id);
    if (item) {
      Object.assign(item, updates); // Direct mutation
    }
  }
}
```

### React Functional State

```jsx
// React: Hook-based state with immutability
function SearchComponent() {
  const [searchTerm, setSearchTerm] = useState('');
  const [items, setItems] = useState([]);

  // Derived state - computed on each render
  const filteredItems = useMemo(() =>
    items.filter(item =>
      item.name.toLowerCase().includes(searchTerm.toLowerCase())
    ), [items, searchTerm]
  );

  useEffect(() => {
    loadItems();
  }, []);

  const addItem = (newItem) => {
    setItems(prevItems => [...prevItems, newItem]); // Immutable update
  };

  const updateItem = (id, updates) => {
    setItems(prevItems =>
      prevItems.map(item =>
        item.id === id ? { ...item, ...updates } : item // Immutable update
      )
    );
  };

  return (
    <div>
      <input 
        value={searchTerm}
        onChange={(e) => setSearchTerm(e.target.value)}
      />
      <p>Items: {filteredItems.length}</p>
      <ul>
        {filteredItems.map(item => (
          <li key={item.id}>{item.name}</li>
        ))}
      </ul>
    </div>
  );
}
```

**Key Differences:**
- React requires **immutable updates**
- State changes trigger **re-renders**
- **Functional updates** for state that depends on previous state
- **Derived state** computed from other state values

---

## 🪝 useState Hook Deep Dive

### Basic useState Patterns

```jsx
// Simple state
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <button onClick={() => setCount(count - 1)}>Decrement</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}

// Object state
function UserProfile() {
  const [user, setUser] = useState({
    name: '',
    email: '',
    age: 0
  });

  const updateUser = (field, value) => {
    setUser(prevUser => ({
      ...prevUser,
      [field]: value
    }));
  };

  return (
    <form>
      <input
        value={user.name}
        onChange={(e) => updateUser('name', e.target.value)}
        placeholder="Name"
      />
      <input
        value={user.email}
        onChange={(e) => updateUser('email', e.target.value)}
        placeholder="Email"
      />
      <input
        type="number"
        value={user.age}
        onChange={(e) => updateUser('age', parseInt(e.target.value))}
        placeholder="Age"
      />
    </form>
  );
}

// Array state
function TodoList() {
  const [todos, setTodos] = useState([]);
  const [inputValue, setInputValue] = useState('');

  const addTodo = () => {
    if (inputValue.trim()) {
      setTodos(prevTodos => [
        ...prevTodos,
        {
          id: Date.now(),
          text: inputValue,
          completed: false
        }
      ]);
      setInputValue('');
    }
  };

  const toggleTodo = (id) => {
    setTodos(prevTodos =>
      prevTodos.map(todo =>
        todo.id === id
          ? { ...todo, completed: !todo.completed }
          : todo
      )
    );
  };

  const deleteTodo = (id) => {
    setTodos(prevTodos => prevTodos.filter(todo => todo.id !== id));
  };

  return (
    <div>
      <div>
        <input
          value={inputValue}
          onChange={(e) => setInputValue(e.target.value)}
          onKeyPress={(e) => e.key === 'Enter' && addTodo()}
        />
        <button onClick={addTodo}>Add</button>
      </div>
      <ul>
        {todos.map(todo => (
          <li key={todo.id}>
            <input
              type="checkbox"
              checked={todo.completed}
              onChange={() => toggleTodo(todo.id)}
            />
            <span style={{
              textDecoration: todo.completed ? 'line-through' : 'none'
            }}>
              {todo.text}
            </span>
            <button onClick={() => deleteTodo(todo.id)}>Delete</button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### Advanced useState Patterns

```jsx
// Functional updates (when new state depends on previous state)
function Counter() {
  const [count, setCount] = useState(0);

  // ❌ Incorrect - may cause bugs in concurrent updates
  const incrementWrong = () => {
    setCount(count + 1);
    setCount(count + 1); // Still count + 1, not count + 2
  };

  // ✅ Correct - functional update
  const incrementCorrect = () => {
    setCount(prevCount => prevCount + 1);
    setCount(prevCount => prevCount + 1); // Now properly count + 2
  };

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={incrementCorrect}>Increment by 2</button>
    </div>
  );
}

// Lazy initial state (expensive computation)
function ExpensiveComponent({ userId }) {
  // ❌ Runs on every render
  const [userData, setUserData] = useState(computeExpensiveValue(userId));

  // ✅ Runs only on initial render
  const [userData, setUserData] = useState(() => computeExpensiveValue(userId));

  return <div>{userData.name}</div>;
}

// Custom state hook for complex logic
function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);

  const toggle = useCallback(() => setValue(prev => !prev), []);
  const setTrue = useCallback(() => setValue(true), []);
  const setFalse = useCallback(() => setValue(false), []);

  return [value, { toggle, setTrue, setFalse }];
}

// Usage
function ToggleComponent() {
  const [isVisible, { toggle, setTrue, setFalse }] = useToggle(false);

  return (
    <div>
      <button onClick={toggle}>Toggle</button>
      <button onClick={setTrue}>Show</button>
      <button onClick={setFalse}>Hide</button>
      {isVisible && <div>Visible content!</div>}
    </div>
  );
}
```

---

## 🧮 useReducer for Complex State

When you have complex state logic, useReducer can be more appropriate:

### Basic useReducer Pattern

```jsx
// Define reducer function
function counterReducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    case 'incrementBy':
      return { count: state.count + action.payload };
    case 'reset':
      return { count: 0 };
    default:
      throw new Error(`Unknown action type: ${action.type}`);
  }
}

function Counter() {
  const [state, dispatch] = useReducer(counterReducer, { count: 0 });

  return (
    <div>
      <p>Count: {state.count}</p>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <button onClick={() => dispatch({ type: 'incrementBy', payload: 5 })}>+5</button>
      <button onClick={() => dispatch({ type: 'reset' })}>Reset</button>
    </div>
  );
}
```

### Complex useReducer Example: Shopping Cart

```jsx
// Shopping cart reducer
function cartReducer(state, action) {
  switch (action.type) {
    case 'ADD_ITEM':
      const existingItem = state.items.find(item => item.id === action.payload.id);
      
      if (existingItem) {
        return {
          ...state,
          items: state.items.map(item =>
            item.id === action.payload.id
              ? { ...item, quantity: item.quantity + 1 }
              : item
          )
        };
      }
      
      return {
        ...state,
        items: [...state.items, { ...action.payload, quantity: 1 }]
      };

    case 'REMOVE_ITEM':
      return {
        ...state,
        items: state.items.filter(item => item.id !== action.payload)
      };

    case 'UPDATE_QUANTITY':
      return {
        ...state,
        items: state.items.map(item =>
          item.id === action.payload.id
            ? { ...item, quantity: Math.max(0, action.payload.quantity) }
            : item
        ).filter(item => item.quantity > 0)
      };

    case 'CLEAR_CART':
      return {
        ...state,
        items: []
      };

    case 'APPLY_DISCOUNT':
      return {
        ...state,
        discount: action.payload
      };

    case 'SET_LOADING':
      return {
        ...state,
        loading: action.payload
      };

    default:
      return state;
  }
}

function ShoppingCart() {
  const [cart, dispatch] = useReducer(cartReducer, {
    items: [],
    discount: 0,
    loading: false
  });

  // Derived state
  const subtotal = cart.items.reduce((sum, item) => sum + (item.price * item.quantity), 0);
  const discountAmount = subtotal * cart.discount;
  const total = subtotal - discountAmount;

  const addItem = (product) => {
    dispatch({ type: 'ADD_ITEM', payload: product });
  };

  const removeItem = (productId) => {
    dispatch({ type: 'REMOVE_ITEM', payload: productId });
  };

  const updateQuantity = (productId, quantity) => {
    dispatch({ 
      type: 'UPDATE_QUANTITY', 
      payload: { id: productId, quantity } 
    });
  };

  return (
    <div className="shopping-cart">
      <h2>Shopping Cart</h2>
      
      {cart.loading && <div>Processing...</div>}
      
      <div className="cart-items">
        {cart.items.map(item => (
          <div key={item.id} className="cart-item">
            <span>{item.name}</span>
            <span>${item.price}</span>
            <input
              type="number"
              value={item.quantity}
              onChange={(e) => updateQuantity(item.id, parseInt(e.target.value))}
            />
            <button onClick={() => removeItem(item.id)}>Remove</button>
          </div>
        ))}
      </div>

      <div className="cart-summary">
        <div>Subtotal: ${subtotal.toFixed(2)}</div>
        {cart.discount > 0 && (
          <div>Discount ({(cart.discount * 100).toFixed(0)}%): -${discountAmount.toFixed(2)}</div>
        )}
        <div><strong>Total: ${total.toFixed(2)}</strong></div>
      </div>

      <button onClick={() => dispatch({ type: 'CLEAR_CART' })}>
        Clear Cart
      </button>
    </div>
  );
}
```

### useReducer with Middleware Pattern

```jsx
// Logger middleware
function withLogger(reducer) {
  return (state, action) => {
    console.group(`Action: ${action.type}`);
    console.log('Previous State:', state);
    console.log('Action:', action);
    
    const nextState = reducer(state, action);
    
    console.log('Next State:', nextState);
    console.groupEnd();
    
    return nextState;
  };
}

// Usage with middleware
function useCartWithLogger() {
  return useReducer(withLogger(cartReducer), {
    items: [],
    discount: 0,
    loading: false
  });
}
```

---

## ⚡ State Update Patterns

### Immutability Patterns

```jsx
// Arrays
const [items, setItems] = useState([]);

// Add item
setItems(prev => [...prev, newItem]);

// Update item by index
setItems(prev => prev.map((item, index) => 
  index === targetIndex ? { ...item, ...updates } : item
));

// Update item by property
setItems(prev => prev.map(item =>
  item.id === targetId ? { ...item, ...updates } : item
));

// Remove item
setItems(prev => prev.filter(item => item.id !== targetId));

// Sort items
setItems(prev => [...prev].sort((a, b) => a.name.localeCompare(b.name)));

// Objects
const [user, setUser] = useState({});

// Update single property
setUser(prev => ({ ...prev, name: 'New Name' }));

// Update nested property
setUser(prev => ({
  ...prev,
  address: {
    ...prev.address,
    street: 'New Street'
  }
}));

// Complex nested update with Immer (recommended for deep nesting)
import { produce } from 'immer';

const [complexState, setComplexState] = useState(initialState);

setComplexState(produce(draft => {
  draft.users[0].profile.address.street = 'New Street';
}));
```

### Batched Updates

```jsx
// React 18+ automatically batches updates
function handleClick() {
  setCount(c => c + 1);
  setName('New name');
  setItems(prev => [...prev, newItem]);
  // All three updates batched together -> single re-render
}

// Force synchronous update (rarely needed)
import { flushSync } from 'react-dom';

function handleUrgentUpdate() {
  flushSync(() => {
    setCount(c => c + 1);
  });
  // Re-render happens immediately
  setName('New name'); // This will cause another re-render
}
```

### Async State Updates

```jsx
function AsyncComponent() {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  const fetchData = async () => {
    setLoading(true);
    setError(null);
    
    try {
      const response = await api.getData();
      setData(response.data);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  // Handle race conditions
  const fetchDataSafe = useCallback(async () => {
    const controller = new AbortController();
    
    setLoading(true);
    setError(null);
    
    try {
      const response = await api.getData({
        signal: controller.signal
      });
      
      if (!controller.signal.aborted) {
        setData(response.data);
      }
    } catch (err) {
      if (err.name !== 'AbortError') {
        setError(err.message);
      }
    } finally {
      if (!controller.signal.aborted) {
        setLoading(false);
      }
    }

    return () => controller.abort();
  }, []);
}
```

---

## 📈 State Lifting Patterns

### Basic State Lifting

```jsx
// Before: State in child components
function TodoApp() {
  return (
    <div>
      <TodoList />  {/* Has its own todos state */}
      <TodoStats /> {/* Has its own todos state - not in sync! */}
    </div>
  );
}

// After: Lifted state to common ancestor
function TodoApp() {
  const [todos, setTodos] = useState([]);

  const addTodo = (text) => {
    setTodos(prev => [...prev, {
      id: Date.now(),
      text,
      completed: false
    }]);
  };

  const toggleTodo = (id) => {
    setTodos(prev => prev.map(todo =>
      todo.id === id ? { ...todo, completed: !todo.completed } : todo
    ));
  };

  return (
    <div>
      <TodoInput onAdd={addTodo} />
      <TodoList todos={todos} onToggle={toggleTodo} />
      <TodoStats todos={todos} />
    </div>
  );
}
```

### Advanced State Lifting with useReducer

```jsx
// Complex app state management
function appReducer(state, action) {
  switch (action.type) {
    case 'LOGIN':
      return {
        ...state,
        user: action.payload,
        isAuthenticated: true
      };
    
    case 'LOGOUT':
      return {
        ...state,
        user: null,
        isAuthenticated: false,
        todos: [] // Clear user-specific data
      };
    
    case 'ADD_TODO':
      return {
        ...state,
        todos: [...state.todos, {
          id: Date.now(),
          ...action.payload,
          userId: state.user?.id
        }]
      };
    
    case 'SET_THEME':
      return {
        ...state,
        theme: action.payload
      };
    
    default:
      return state;
  }
}

function App() {
  const [state, dispatch] = useReducer(appReducer, {
    user: null,
    isAuthenticated: false,
    todos: [],
    theme: 'light'
  });

  return (
    <div className={`app theme-${state.theme}`}>
      {state.isAuthenticated ? (
        <>
          <Header 
            user={state.user} 
            theme={state.theme}
            onThemeChange={(theme) => dispatch({ type: 'SET_THEME', payload: theme })}
            onLogout={() => dispatch({ type: 'LOGOUT' })}
          />
          <TodoApp 
            todos={state.todos}
            onAddTodo={(todo) => dispatch({ type: 'ADD_TODO', payload: todo })}
          />
        </>
      ) : (
        <LoginForm 
          onLogin={(user) => dispatch({ type: 'LOGIN', payload: user })}
        />
      )}
    </div>
  );
}
```

---

## 🏋️ Hands-On Exercise: Task Management System

Build a comprehensive task management system with complex state:

### Requirements:
1. **Multiple task lists** (Personal, Work, Shopping)
2. **Task filtering** (All, Completed, Pending)
3. **Task priorities** (High, Medium, Low)
4. **Due dates** and overdue detection
5. **Task categories** and color coding
6. **Search functionality**
7. **Bulk operations** (mark all complete, delete completed)
8. **Undo/Redo** functionality

### Starter Code:

```jsx
// Task management system with complex state
const initialState = {
  lists: {
    personal: { id: 'personal', name: 'Personal', color: '#blue' },
    work: { id: 'work', name: 'Work', color: '#green' },
    shopping: { id: 'shopping', name: 'Shopping', color: '#orange' }
  },
  tasks: [],
  activeList: 'personal',
  filter: 'all', // all, completed, pending
  searchTerm: '',
  history: []
};

function TaskManager() {
  // Your implementation here
  
  return (
    <div className="task-manager">
      {/* Task manager UI */}
    </div>
  );
}
```

<details>
<summary>🔍 Click to see solution</summary>

```jsx
import React, { useReducer, useMemo, useCallback } from 'react';

const initialState = {
  lists: {
    personal: { id: 'personal', name: 'Personal', color: '#3498db' },
    work: { id: 'work', name: 'Work', color: '#2ecc71' },
    shopping: { id: 'shopping', name: 'Shopping', color: '#e67e22' }
  },
  tasks: [],
  activeList: 'personal',
  filter: 'all',
  searchTerm: '',
  history: [],
  maxHistory: 10
};

function taskReducer(state, action) {
  const saveToHistory = (currentState) => ({
    ...currentState,
    history: [
      currentState,
      ...currentState.history.slice(0, currentState.maxHistory - 1)
    ]
  });

  switch (action.type) {
    case 'ADD_TASK':
      return saveToHistory({
        ...state,
        tasks: [...state.tasks, {
          id: Date.now(),
          text: action.payload.text,
          listId: action.payload.listId,
          priority: action.payload.priority || 'medium',
          dueDate: action.payload.dueDate,
          completed: false,
          createdAt: new Date().toISOString()
        }]
      });

    case 'TOGGLE_TASK':
      return saveToHistory({
        ...state,
        tasks: state.tasks.map(task =>
          task.id === action.payload
            ? { ...task, completed: !task.completed }
            : task
        )
      });

    case 'DELETE_TASK':
      return saveToHistory({
        ...state,
        tasks: state.tasks.filter(task => task.id !== action.payload)
      });

    case 'UPDATE_TASK':
      return saveToHistory({
        ...state,
        tasks: state.tasks.map(task =>
          task.id === action.payload.id
            ? { ...task, ...action.payload.updates }
            : task
        )
      });

    case 'BULK_COMPLETE':
      return saveToHistory({
        ...state,
        tasks: state.tasks.map(task =>
          task.listId === action.payload
            ? { ...task, completed: true }
            : task
        )
      });

    case 'DELETE_COMPLETED':
      return saveToHistory({
        ...state,
        tasks: state.tasks.filter(task =>
          !(task.listId === action.payload && task.completed)
        )
      });

    case 'SET_ACTIVE_LIST':
      return {
        ...state,
        activeList: action.payload
      };

    case 'SET_FILTER':
      return {
        ...state,
        filter: action.payload
      };

    case 'SET_SEARCH_TERM':
      return {
        ...state,
        searchTerm: action.payload
      };

    case 'UNDO':
      if (state.history.length === 0) return state;
      
      const [previousState, ...remainingHistory] = state.history;
      return {
        ...previousState,
        history: remainingHistory
      };

    default:
      return state;
  }
}

function TaskManager() {
  const [state, dispatch] = useReducer(taskReducer, initialState);

  // Filtered and searched tasks
  const filteredTasks = useMemo(() => {
    let tasks = state.tasks.filter(task => task.listId === state.activeList);

    // Apply filter
    if (state.filter === 'completed') {
      tasks = tasks.filter(task => task.completed);
    } else if (state.filter === 'pending') {
      tasks = tasks.filter(task => !task.completed);
    }

    // Apply search
    if (state.searchTerm) {
      tasks = tasks.filter(task =>
        task.text.toLowerCase().includes(state.searchTerm.toLowerCase())
      );
    }

    // Sort by priority and due date
    return tasks.sort((a, b) => {
      const priorityOrder = { high: 3, medium: 2, low: 1 };
      
      if (a.priority !== b.priority) {
        return priorityOrder[b.priority] - priorityOrder[a.priority];
      }
      
      if (a.dueDate && b.dueDate) {
        return new Date(a.dueDate) - new Date(b.dueDate);
      }
      
      return new Date(a.createdAt) - new Date(b.createdAt);
    });
  }, [state.tasks, state.activeList, state.filter, state.searchTerm]);

  const taskStats = useMemo(() => {
    const listTasks = state.tasks.filter(task => task.listId === state.activeList);
    return {
      total: listTasks.length,
      completed: listTasks.filter(task => task.completed).length,
      pending: listTasks.filter(task => !task.completed).length,
      overdue: listTasks.filter(task =>
        !task.completed && 
        task.dueDate && 
        new Date(task.dueDate) < new Date()
      ).length
    };
  }, [state.tasks, state.activeList]);

  const addTask = useCallback((taskData) => {
    dispatch({
      type: 'ADD_TASK',
      payload: { ...taskData, listId: state.activeList }
    });
  }, [state.activeList]);

  return (
    <div className="task-manager">
      <div className="task-manager__header">
        <h1>Task Manager</h1>
        <div className="task-stats">
          <span>Total: {taskStats.total}</span>
          <span>Completed: {taskStats.completed}</span>
          <span>Pending: {taskStats.pending}</span>
          {taskStats.overdue > 0 && (
            <span className="overdue">Overdue: {taskStats.overdue}</span>
          )}
        </div>
      </div>

      <div className="task-manager__controls">
        {/* List Selection */}
        <div className="list-tabs">
          {Object.values(state.lists).map(list => (
            <button
              key={list.id}
              className={`list-tab ${state.activeList === list.id ? 'active' : ''}`}
              style={{ borderColor: list.color }}
              onClick={() => dispatch({ type: 'SET_ACTIVE_LIST', payload: list.id })}
            >
              {list.name}
            </button>
          ))}
        </div>

        {/* Search */}
        <div className="search-bar">
          <input
            type="text"
            placeholder="Search tasks..."
            value={state.searchTerm}
            onChange={(e) => dispatch({ type: 'SET_SEARCH_TERM', payload: e.target.value })}
          />
        </div>

        {/* Filter */}
        <div className="filter-controls">
          {['all', 'pending', 'completed'].map(filter => (
            <button
              key={filter}
              className={state.filter === filter ? 'active' : ''}
              onClick={() => dispatch({ type: 'SET_FILTER', payload: filter })}
            >
              {filter.charAt(0).toUpperCase() + filter.slice(1)}
            </button>
          ))}
        </div>

        {/* Actions */}
        <div className="bulk-actions">
          <button
            onClick={() => dispatch({ type: 'BULK_COMPLETE', payload: state.activeList })}
            disabled={taskStats.pending === 0}
          >
            Complete All
          </button>
          <button
            onClick={() => dispatch({ type: 'DELETE_COMPLETED', payload: state.activeList })}
            disabled={taskStats.completed === 0}
          >
            Delete Completed
          </button>
          <button
            onClick={() => dispatch({ type: 'UNDO' })}
            disabled={state.history.length === 0}
          >
            Undo
          </button>
        </div>
      </div>

      <TaskForm onAddTask={addTask} />

      <div className="task-list">
        {filteredTasks.length === 0 ? (
          <div className="empty-state">
            {state.searchTerm ? 'No tasks match your search' : 'No tasks yet'}
          </div>
        ) : (
          filteredTasks.map(task => (
            <TaskItem
              key={task.id}
              task={task}
              onToggle={(id) => dispatch({ type: 'TOGGLE_TASK', payload: id })}
              onDelete={(id) => dispatch({ type: 'DELETE_TASK', payload: id })}
              onUpdate={(id, updates) => dispatch({
                type: 'UPDATE_TASK',
                payload: { id, updates }
              })}
            />
          ))
        )}
      </div>
    </div>
  );
}

function TaskForm({ onAddTask }) {
  const [formData, setFormData] = useState({
    text: '',
    priority: 'medium',
    dueDate: ''
  });

  const handleSubmit = (e) => {
    e.preventDefault();
    if (formData.text.trim()) {
      onAddTask(formData);
      setFormData({ text: '', priority: 'medium', dueDate: '' });
    }
  };

  return (
    <form onSubmit={handleSubmit} className="task-form">
      <input
        type="text"
        placeholder="Add a new task..."
        value={formData.text}
        onChange={(e) => setFormData(prev => ({ ...prev, text: e.target.value }))}
        required
      />
      
      <select
        value={formData.priority}
        onChange={(e) => setFormData(prev => ({ ...prev, priority: e.target.value }))}
      >
        <option value="low">Low Priority</option>
        <option value="medium">Medium Priority</option>
        <option value="high">High Priority</option>
      </select>
      
      <input
        type="date"
        value={formData.dueDate}
        onChange={(e) => setFormData(prev => ({ ...prev, dueDate: e.target.value }))}
      />
      
      <button type="submit">Add Task</button>
    </form>
  );
}

function TaskItem({ task, onToggle, onDelete, onUpdate }) {
  const [isEditing, setIsEditing] = useState(false);
  const [editText, setEditText] = useState(task.text);

  const isOverdue = task.dueDate && !task.completed && new Date(task.dueDate) < new Date();

  const handleEdit = () => {
    if (isEditing && editText.trim() !== task.text) {
      onUpdate(task.id, { text: editText.trim() });
    }
    setIsEditing(!isEditing);
  };

  const handleKeyPress = (e) => {
    if (e.key === 'Enter') {
      handleEdit();
    } else if (e.key === 'Escape') {
      setEditText(task.text);
      setIsEditing(false);
    }
  };

  return (
    <div className={`task-item ${task.completed ? 'completed' : ''} ${isOverdue ? 'overdue' : ''}`}>
      <input
        type="checkbox"
        checked={task.completed}
        onChange={() => onToggle(task.id)}
      />
      
      <div className={`priority-indicator priority-${task.priority}`}></div>
      
      <div className="task-content">
        {isEditing ? (
          <input
            type="text"
            value={editText}
            onChange={(e) => setEditText(e.target.value)}
            onBlur={handleEdit}
            onKeyDown={handleKeyPress}
            autoFocus
          />
        ) : (
          <span onClick={() => setIsEditing(true)}>{task.text}</span>
        )}
        
        {task.dueDate && (
          <span className={`due-date ${isOverdue ? 'overdue' : ''}`}>
            Due: {new Date(task.dueDate).toLocaleDateString()}
          </span>
        )}
      </div>
      
      <div className="task-actions">
        <button onClick={handleEdit}>
          {isEditing ? 'Save' : 'Edit'}
        </button>
        <button onClick={() => onDelete(task.id)} className="delete">
          Delete
        </button>
      </div>
    </div>
  );
}

export default TaskManager;
```
</details>

---

## ✅ Self-Assessment Quiz

### Question 1
When should you use useReducer instead of useState?

<details>
<summary>Answer</summary>
Use useReducer when:
- **Complex state logic** with multiple sub-values
- **Related state updates** that should happen together
- **State depends on previous state** in complex ways
- **Multiple components** need to dispatch the same actions
- You want **predictable state updates** with action types
- You need **middleware** like logging or undo/redo functionality
</details>

### Question 2
Why is immutability important in React state updates?

<details>
<summary>Answer</summary>
Immutability is crucial because:
- **React uses Object.is()** to compare state values for re-renders
- **Mutating state directly** won't trigger re-renders
- **Enables time-travel debugging** and undo functionality
- **Prevents unexpected side effects** from shared object references
- **Optimizes performance** with React's reconciliation algorithm
- **Makes state changes predictable** and easier to debug
</details>

### Question 3
What's the difference between these two approaches?

```jsx
// Approach A
setCount(count + 1);

// Approach B
setCount(prevCount => prevCount + 1);
```

<details>
<summary>Answer</summary>
**Approach A** uses the current value directly, which can cause issues:
- Stale closure problems in async operations
- Race conditions with multiple rapid updates
- Doesn't work correctly with React 18's automatic batching

**Approach B** uses functional updates, which:
- Always gets the latest state value
- Works correctly with concurrent features
- Is safer for async operations and multiple updates
- Is the recommended pattern when new state depends on previous state
</details>

---

## 🚀 Mini-Project: Personal Finance Tracker

Create a comprehensive finance tracking app:

### Features:
1. **Multiple account types** (Checking, Savings, Credit Card)
2. **Transaction management** (Income, Expenses, Transfers)
3. **Category system** with custom categories
4. **Budget tracking** with alerts
5. **Monthly/yearly summaries**
6. **Search and filtering**
7. **Data export** functionality
8. **Undo/Redo** for all operations

### State Requirements:
- Complex nested state structure
- Multiple related state updates
- Derived state calculations
- History management
- Optimistic updates for better UX

---

## 📝 Key Takeaways

**State Management Principles:**
- ✅ Keep state as simple as possible
- ✅ Use immutable updates always
- ✅ Lift state to the lowest common ancestor
- ✅ Prefer useState for simple state, useReducer for complex

**Update Patterns:**
- ✅ Use functional updates when depending on previous state
- ✅ Batch related state updates together
- ✅ Handle async state updates carefully
- ✅ Consider using libraries like Immer for deep updates

**Performance Considerations:**
- ✅ Minimize unnecessary re-renders
- ✅ Use derived state instead of storing computed values
- ✅ Consider memoization for expensive calculations
- ✅ Optimize state structure for your use case

**Debugging:**
- ✅ Use React DevTools to inspect state
- ✅ Add logging to reducers for complex state
- ✅ Consider state normalization for complex data
- ✅ Use TypeScript for better type safety

---

## 🔄 What's Next?

In **Module 6: Events and Forms**, you'll learn:
- Advanced event handling patterns
- Building controlled and uncontrolled forms
- Form validation strategies
- Custom form hooks and libraries

**Before proceeding:**
- ✅ Master useState and useReducer patterns
- ✅ Practice immutable update techniques
- ✅ Build complex state management systems
- ✅ Complete the finance tracker project

State management is the foundation of React applications - master it well! 📊⚡