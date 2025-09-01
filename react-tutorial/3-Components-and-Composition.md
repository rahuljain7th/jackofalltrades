# Module 3: Components and Composition
## Building Reusable Component Architecture

**Estimated Time:** 4-5 hours  
**Difficulty:** Intermediate  
**Prerequisites:** Modules 1-2 completed, JSX proficiency

---

## 🎯 Learning Objectives

By the end of this module, you will:

- ✅ Master functional vs class components
- ✅ Understand React's composition over inheritance philosophy
- ✅ Build reusable component libraries
- ✅ Learn advanced component patterns (HOCs, Render Props, Compound Components)
- ✅ Implement proper component architecture
- ✅ Handle component lifecycle in functional components
- ✅ Create flexible and maintainable component APIs

---

## 🏗️ Component Architecture: Angular vs React

### Angular Component Architecture

```typescript
// Angular: Class-based with decorators
@Component({
  selector: 'app-user-card',
  template: `
    <div class="card">
      <ng-content select="[slot=header]"></ng-content>
      <div class="content">
        <ng-content></ng-content>
      </div>
      <ng-content select="[slot=footer]"></ng-content>
    </div>
  `
})
export class UserCardComponent {
  @Input() user: User;
  @Input() showActions: boolean = true;
  @Output() edit = new EventEmitter<User>();
  
  ngOnInit() {
    // Lifecycle hook
  }
}

// Usage
<app-user-card [user]="user" (edit)="handleEdit($event)">
  <h2 slot="header">{{user.name}}</h2>
  <p>{{user.email}}</p>
  <button slot="footer" (click)="edit.emit(user)">Edit</button>
</app-user-card>
```

### React Component Architecture

```jsx
// React: Function-based with hooks
function UserCard({ user, showActions, onEdit, children, header, footer }) {
  useEffect(() => {
    // Lifecycle logic
  }, []);

  return (
    <div className="card">
      {header && <div className="card-header">{header}</div>}
      <div className="card-content">
        {children}
      </div>
      {footer && <div className="card-footer">{footer}</div>}
    </div>
  );
}

// Usage
<UserCard 
  user={user} 
  onEdit={handleEdit}
  header={<h2>{user.name}</h2>}
  footer={<button onClick={() => onEdit(user)}>Edit</button>}
>
  <p>{user.email}</p>
</UserCard>
```

**Key Differences:**
- React uses **composition** over inheritance
- Props replace Angular's Input/Output system
- Functions replace classes (modern React)
- JSX content goes through `children` prop
- No separate template files

---

## 🔧 Functional vs Class Components

### Class Components (Legacy, but still important to understand)

```jsx
import React, { Component } from 'react';

class UserProfileClass extends Component {
  constructor(props) {
    super(props);
    this.state = {
      loading: false,
      user: null,
      error: null
    };
  }

  componentDidMount() {
    this.loadUser();
  }

  componentDidUpdate(prevProps) {
    if (prevProps.userId !== this.props.userId) {
      this.loadUser();
    }
  }

  loadUser = async () => {
    this.setState({ loading: true, error: null });
    try {
      const user = await fetchUser(this.props.userId);
      this.setState({ user, loading: false });
    } catch (error) {
      this.setState({ error: error.message, loading: false });
    }
  };

  render() {
    const { loading, user, error } = this.state;
    
    if (loading) return <div>Loading...</div>;
    if (error) return <div>Error: {error}</div>;
    if (!user) return null;

    return (
      <div className="user-profile">
        <h1>{user.name}</h1>
        <p>{user.email}</p>
      </div>
    );
  }
}
```

### Functional Components with Hooks (Modern React)

```jsx
import React, { useState, useEffect } from 'react';

function UserProfileFunction({ userId }) {
  const [loading, setLoading] = useState(false);
  const [user, setUser] = useState(null);
  const [error, setError] = useState(null);

  const loadUser = async () => {
    setLoading(true);
    setError(null);
    try {
      const userData = await fetchUser(userId);
      setUser(userData);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    loadUser();
  }, [userId]); // Re-run when userId changes

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error}</div>;
  if (!user) return null;

  return (
    <div className="user-profile">
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}
```

**Why Functions Are Better:**
- ✅ Less boilerplate code
- ✅ Easier to test and reason about
- ✅ Better performance optimizations
- ✅ Hooks provide more flexible state and side effects
- ✅ Encouraged by React team for new development

---

## 🧩 Composition Patterns

### 1. Children Prop Pattern

The most fundamental composition pattern in React:

```jsx
// Basic wrapper component
function Card({ children, className = '' }) {
  return (
    <div className={`card ${className}`}>
      {children}
    </div>
  );
}

// Usage - anything inside Card tags becomes children
function App() {
  return (
    <Card className="user-card">
      <h2>John Doe</h2>
      <p>Software Engineer</p>
      <button>Contact</button>
    </Card>
  );
}
```

### 2. Multiple Slots Pattern

When you need multiple content areas:

```jsx
function Modal({ title, children, actions, isOpen, onClose }) {
  if (!isOpen) return null;

  return (
    <div className="modal-overlay" onClick={onClose}>
      <div className="modal" onClick={e => e.stopPropagation()}>
        {/* Title slot */}
        <div className="modal-header">
          {title && <h2>{title}</h2>}
          <button onClick={onClose}>×</button>
        </div>
        
        {/* Main content slot */}
        <div className="modal-body">
          {children}
        </div>
        
        {/* Actions slot */}
        {actions && (
          <div className="modal-footer">
            {actions}
          </div>
        )}
      </div>
    </div>
  );
}

// Usage
function App() {
  const [showModal, setShowModal] = useState(false);

  return (
    <>
      <button onClick={() => setShowModal(true)}>Open Modal</button>
      
      <Modal 
        title="Confirm Delete"
        isOpen={showModal}
        onClose={() => setShowModal(false)}
        actions={
          <>
            <button onClick={() => setShowModal(false)}>Cancel</button>
            <button onClick={handleDelete} className="danger">Delete</button>
          </>
        }
      >
        <p>Are you sure you want to delete this item?</p>
      </Modal>
    </>
  );
}
```

### 3. Render Props Pattern

Pass a function as a prop to share logic:

```jsx
// Data fetcher with render prop
function DataFetcher({ url, children }) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetchData();
  }, [url]);

  const fetchData = async () => {
    setLoading(true);
    try {
      const response = await fetch(url);
      const result = await response.json();
      setData(result);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  // Call children as a function, passing state
  return children({ data, loading, error, refetch: fetchData });
}

// Usage
function UserList() {
  return (
    <DataFetcher url="/api/users">
      {({ data, loading, error, refetch }) => {
        if (loading) return <div>Loading users...</div>;
        if (error) return <div>Error: {error}</div>;
        
        return (
          <div>
            <button onClick={refetch}>Refresh</button>
            <ul>
              {data?.map(user => (
                <li key={user.id}>{user.name}</li>
              ))}
            </ul>
          </div>
        );
      }}
    </DataFetcher>
  );
}
```

### 4. Compound Components Pattern

Components that work together as a family:

```jsx
// Tabs compound component
const Tabs = ({ children, defaultTab = 0 }) => {
  const [activeTab, setActiveTab] = useState(defaultTab);
  
  return (
    <div className="tabs">
      {React.Children.map(children, (child, index) => 
        React.cloneElement(child, { 
          activeTab, 
          setActiveTab, 
          index 
        })
      )}
    </div>
  );
};

const TabList = ({ children, activeTab, setActiveTab }) => (
  <div className="tab-list">
    {React.Children.map(children, (child, index) =>
      React.cloneElement(child, { 
        isActive: activeTab === index,
        onClick: () => setActiveTab(index),
        index
      })
    )}
  </div>
);

const Tab = ({ children, isActive, onClick }) => (
  <button 
    className={`tab ${isActive ? 'active' : ''}`}
    onClick={onClick}
  >
    {children}
  </button>
);

const TabPanels = ({ children, activeTab }) => (
  <div className="tab-panels">
    {React.Children.toArray(children)[activeTab]}
  </div>
);

const TabPanel = ({ children }) => (
  <div className="tab-panel">
    {children}
  </div>
);

// Export as compound component
Tabs.List = TabList;
Tabs.Tab = Tab;
Tabs.Panels = TabPanels;
Tabs.Panel = TabPanel;

// Usage
function App() {
  return (
    <Tabs defaultTab={0}>
      <Tabs.List>
        <Tabs.Tab>Profile</Tabs.Tab>
        <Tabs.Tab>Settings</Tabs.Tab>
        <Tabs.Tab>Help</Tabs.Tab>
      </Tabs.List>
      
      <Tabs.Panels>
        <Tabs.Panel>
          <h2>Profile Information</h2>
          <p>Your profile details...</p>
        </Tabs.Panel>
        <Tabs.Panel>
          <h2>Settings</h2>
          <p>Configure your preferences...</p>
        </Tabs.Panel>
        <Tabs.Panel>
          <h2>Help & Support</h2>
          <p>Get help with your account...</p>
        </Tabs.Panel>
      </Tabs.Panels>
    </Tabs>
  );
}
```

---

## 🎨 Building a Component Library

Let's create a comprehensive component library:

### 1. Base Button Component

```jsx
// Button.jsx
import React from 'react';
import PropTypes from 'prop-types';
import './Button.css';

const Button = ({
  children,
  variant = 'primary',
  size = 'medium',
  disabled = false,
  loading = false,
  onClick,
  type = 'button',
  className = '',
  ...props
}) => {
  const handleClick = (e) => {
    if (disabled || loading) {
      e.preventDefault();
      return;
    }
    onClick?.(e);
  };

  const buttonClasses = [
    'btn',
    `btn--${variant}`,
    `btn--${size}`,
    disabled && 'btn--disabled',
    loading && 'btn--loading',
    className
  ].filter(Boolean).join(' ');

  return (
    <button
      type={type}
      className={buttonClasses}
      onClick={handleClick}
      disabled={disabled}
      {...props}
    >
      {loading && <span className="btn__spinner">⏳</span>}
      <span className="btn__content">{children}</span>
    </button>
  );
};

Button.propTypes = {
  children: PropTypes.node.isRequired,
  variant: PropTypes.oneOf(['primary', 'secondary', 'danger', 'ghost']),
  size: PropTypes.oneOf(['small', 'medium', 'large']),
  disabled: PropTypes.bool,
  loading: PropTypes.bool,
  onClick: PropTypes.func,
  type: PropTypes.oneOf(['button', 'submit', 'reset']),
  className: PropTypes.string
};

export default Button;
```

### 2. Flexible Input Component

```jsx
// Input.jsx
import React, { forwardRef, useState } from 'react';
import PropTypes from 'prop-types';
import './Input.css';

const Input = forwardRef(({
  label,
  error,
  helpText,
  leftIcon,
  rightIcon,
  onRightIconClick,
  className = '',
  ...props
}, ref) => {
  const [focused, setFocused] = useState(false);

  const inputClasses = [
    'input-wrapper',
    focused && 'input-wrapper--focused',
    error && 'input-wrapper--error',
    props.disabled && 'input-wrapper--disabled',
    className
  ].filter(Boolean).join(' ');

  return (
    <div className={inputClasses}>
      {label && (
        <label className="input__label" htmlFor={props.id}>
          {label}
        </label>
      )}
      
      <div className="input__container">
        {leftIcon && (
          <span className="input__icon input__icon--left">
            {leftIcon}
          </span>
        )}
        
        <input
          ref={ref}
          className="input__field"
          onFocus={() => setFocused(true)}
          onBlur={() => setFocused(false)}
          {...props}
        />
        
        {rightIcon && (
          <span 
            className="input__icon input__icon--right"
            onClick={onRightIconClick}
          >
            {rightIcon}
          </span>
        )}
      </div>
      
      {error && (
        <span className="input__error">{error}</span>
      )}
      
      {helpText && !error && (
        <span className="input__help">{helpText}</span>
      )}
    </div>
  );
});

Input.displayName = 'Input';

Input.propTypes = {
  label: PropTypes.string,
  error: PropTypes.string,
  helpText: PropTypes.string,
  leftIcon: PropTypes.node,
  rightIcon: PropTypes.node,
  onRightIconClick: PropTypes.func,
  className: PropTypes.string
};

export default Input;
```

### 3. Flexible Card Component

```jsx
// Card.jsx
import React from 'react';
import PropTypes from 'prop-types';
import './Card.css';

const Card = ({ 
  children, 
  header, 
  footer, 
  image,
  variant = 'default',
  elevated = false,
  clickable = false,
  onClick,
  className = '',
  ...props 
}) => {
  const cardClasses = [
    'card',
    `card--${variant}`,
    elevated && 'card--elevated',
    clickable && 'card--clickable',
    className
  ].filter(Boolean).join(' ');

  const handleClick = (e) => {
    if (clickable && onClick) {
      onClick(e);
    }
  };

  return (
    <div 
      className={cardClasses}
      onClick={handleClick}
      role={clickable ? 'button' : undefined}
      tabIndex={clickable ? 0 : undefined}
      {...props}
    >
      {image && (
        <div className="card__image">
          {typeof image === 'string' ? (
            <img src={image} alt="" />
          ) : (
            image
          )}
        </div>
      )}
      
      {header && (
        <div className="card__header">
          {header}
        </div>
      )}
      
      <div className="card__body">
        {children}
      </div>
      
      {footer && (
        <div className="card__footer">
          {footer}
        </div>
      )}
    </div>
  );
};

Card.propTypes = {
  children: PropTypes.node.isRequired,
  header: PropTypes.node,
  footer: PropTypes.node,
  image: PropTypes.oneOfType([PropTypes.string, PropTypes.node]),
  variant: PropTypes.oneOf(['default', 'outlined', 'filled']),
  elevated: PropTypes.bool,
  clickable: PropTypes.bool,
  onClick: PropTypes.func,
  className: PropTypes.string
};

export default Card;
```

---

## 🔄 Higher-Order Components (HOCs)

HOCs are functions that take a component and return a new component with additional props or behavior:

```jsx
// withAuth HOC - adds authentication logic
function withAuth(WrappedComponent) {
  return function AuthenticatedComponent(props) {
    const [user, setUser] = useState(null);
    const [loading, setLoading] = useState(true);
    
    useEffect(() => {
      checkAuth();
    }, []);
    
    const checkAuth = async () => {
      try {
        const userData = await getCurrentUser();
        setUser(userData);
      } catch (error) {
        setUser(null);
      } finally {
        setLoading(false);
      }
    };
    
    if (loading) {
      return <div>Checking authentication...</div>;
    }
    
    if (!user) {
      return <div>Please log in to access this page.</div>;
    }
    
    // Pass all original props plus user data
    return <WrappedComponent {...props} user={user} />;
  };
}

// withLoading HOC - adds loading state
function withLoading(WrappedComponent) {
  return function LoadingComponent({ isLoading, loadingText = 'Loading...', ...props }) {
    if (isLoading) {
      return <div className="loading">{loadingText}</div>;
    }
    
    return <WrappedComponent {...props} />;
  };
}

// Usage
const Dashboard = ({ user }) => (
  <div>
    <h1>Welcome, {user.name}!</h1>
    <p>Your dashboard content...</p>
  </div>
);

const AuthenticatedDashboard = withAuth(Dashboard);
const LoadableDashboard = withLoading(AuthenticatedDashboard);

// Multiple HOCs
function App() {
  return (
    <LoadableDashboard 
      isLoading={false}
      loadingText="Loading dashboard..."
    />
  );
}
```

---

## 🏋️ Hands-On Exercise: Build a Data Table Component

Create a reusable data table with the following features:

### Requirements:
1. **Sortable columns**
2. **Filtering capabilities**  
3. **Pagination**
4. **Row selection**
5. **Custom cell rendering**
6. **Loading states**

### Starter Code:

```jsx
// DataTable.jsx
import React, { useState, useMemo } from 'react';

function DataTable({ 
  data, 
  columns, 
  loading = false,
  onRowSelect,
  onSort,
  onFilter,
  pageSize = 10 
}) {
  // Your implementation here
  
  return (
    <div className="data-table">
      {/* Table implementation */}
    </div>
  );
}

// Usage example
const users = [
  { id: 1, name: 'John Doe', email: 'john@example.com', role: 'Admin' },
  { id: 2, name: 'Jane Smith', email: 'jane@example.com', role: 'User' },
  // ... more data
];

const columns = [
  { 
    key: 'name', 
    title: 'Name', 
    sortable: true,
    render: (value, row) => <strong>{value}</strong>
  },
  { 
    key: 'email', 
    title: 'Email',
    sortable: true 
  },
  { 
    key: 'role', 
    title: 'Role',
    filterable: true,
    filterOptions: ['Admin', 'User', 'Guest']
  },
  {
    key: 'actions',
    title: 'Actions',
    render: (_, row) => (
      <div>
        <button onClick={() => editUser(row)}>Edit</button>
        <button onClick={() => deleteUser(row)}>Delete</button>
      </div>
    )
  }
];

function App() {
  return (
    <DataTable 
      data={users}
      columns={columns}
      onRowSelect={(selectedRows) => console.log(selectedRows)}
    />
  );
}
```

<details>
<summary>🔍 Click to see solution</summary>

```jsx
import React, { useState, useMemo } from 'react';
import './DataTable.css';

function DataTable({ 
  data = [], 
  columns = [], 
  loading = false,
  onRowSelect,
  pageSize = 10,
  className = ''
}) {
  const [sortConfig, setSortConfig] = useState({ key: null, direction: 'asc' });
  const [filters, setFilters] = useState({});
  const [currentPage, setCurrentPage] = useState(1);
  const [selectedRows, setSelectedRows] = useState(new Set());

  // Sort data
  const sortedData = useMemo(() => {
    let sortableData = [...data];
    
    if (sortConfig.key) {
      sortableData.sort((a, b) => {
        const aValue = a[sortConfig.key];
        const bValue = b[sortConfig.key];
        
        if (aValue < bValue) return sortConfig.direction === 'asc' ? -1 : 1;
        if (aValue > bValue) return sortConfig.direction === 'asc' ? 1 : -1;
        return 0;
      });
    }
    
    return sortableData;
  }, [data, sortConfig]);

  // Filter data
  const filteredData = useMemo(() => {
    return sortedData.filter(row => {
      return Object.entries(filters).every(([key, value]) => {
        if (!value) return true;
        return row[key]?.toString().toLowerCase().includes(value.toLowerCase());
      });
    });
  }, [sortedData, filters]);

  // Paginate data
  const paginatedData = useMemo(() => {
    const startIndex = (currentPage - 1) * pageSize;
    return filteredData.slice(startIndex, startIndex + pageSize);
  }, [filteredData, currentPage, pageSize]);

  const totalPages = Math.ceil(filteredData.length / pageSize);

  const handleSort = (columnKey) => {
    setSortConfig(prevSort => ({
      key: columnKey,
      direction: prevSort.key === columnKey && prevSort.direction === 'asc' ? 'desc' : 'asc'
    }));
  };

  const handleFilter = (columnKey, value) => {
    setFilters(prev => ({
      ...prev,
      [columnKey]: value
    }));
    setCurrentPage(1); // Reset to first page when filtering
  };

  const handleRowSelect = (rowId) => {
    const newSelected = new Set(selectedRows);
    if (newSelected.has(rowId)) {
      newSelected.delete(rowId);
    } else {
      newSelected.add(rowId);
    }
    setSelectedRows(newSelected);
    onRowSelect?.(Array.from(newSelected));
  };

  const handleSelectAll = () => {
    if (selectedRows.size === paginatedData.length) {
      setSelectedRows(new Set());
      onRowSelect?.([]);
    } else {
      const allIds = new Set(paginatedData.map(row => row.id));
      setSelectedRows(allIds);
      onRowSelect?.(Array.from(allIds));
    }
  };

  if (loading) {
    return <div className="data-table-loading">Loading data...</div>;
  }

  return (
    <div className={`data-table ${className}`}>
      {/* Filters */}
      <div className="data-table__filters">
        {columns.filter(col => col.filterable).map(column => (
          <div key={column.key} className="filter-group">
            <label>{column.title} Filter:</label>
            {column.filterOptions ? (
              <select
                value={filters[column.key] || ''}
                onChange={(e) => handleFilter(column.key, e.target.value)}
              >
                <option value="">All</option>
                {column.filterOptions.map(option => (
                  <option key={option} value={option}>{option}</option>
                ))}
              </select>
            ) : (
              <input
                type="text"
                placeholder={`Filter by ${column.title.toLowerCase()}`}
                value={filters[column.key] || ''}
                onChange={(e) => handleFilter(column.key, e.target.value)}
              />
            )}
          </div>
        ))}
      </div>

      {/* Table */}
      <table className="data-table__table">
        <thead>
          <tr>
            <th>
              <input
                type="checkbox"
                checked={selectedRows.size === paginatedData.length && paginatedData.length > 0}
                onChange={handleSelectAll}
              />
            </th>
            {columns.map(column => (
              <th key={column.key} className={column.sortable ? 'sortable' : ''}>
                {column.sortable ? (
                  <button 
                    onClick={() => handleSort(column.key)}
                    className="sort-button"
                  >
                    {column.title}
                    {sortConfig.key === column.key && (
                      <span className="sort-indicator">
                        {sortConfig.direction === 'asc' ? '↑' : '↓'}
                      </span>
                    )}
                  </button>
                ) : (
                  column.title
                )}
              </th>
            ))}
          </tr>
        </thead>
        <tbody>
          {paginatedData.map(row => (
            <tr 
              key={row.id} 
              className={selectedRows.has(row.id) ? 'selected' : ''}
            >
              <td>
                <input
                  type="checkbox"
                  checked={selectedRows.has(row.id)}
                  onChange={() => handleRowSelect(row.id)}
                />
              </td>
              {columns.map(column => (
                <td key={column.key}>
                  {column.render ? 
                    column.render(row[column.key], row) : 
                    row[column.key]
                  }
                </td>
              ))}
            </tr>
          ))}
        </tbody>
      </table>

      {/* Pagination */}
      <div className="data-table__pagination">
        <div className="pagination-info">
          Showing {((currentPage - 1) * pageSize) + 1} to {Math.min(currentPage * pageSize, filteredData.length)} of {filteredData.length} entries
        </div>
        
        <div className="pagination-controls">
          <button
            onClick={() => setCurrentPage(prev => Math.max(prev - 1, 1))}
            disabled={currentPage === 1}
          >
            Previous
          </button>
          
          {Array.from({ length: Math.min(5, totalPages) }, (_, i) => {
            const page = i + 1;
            return (
              <button
                key={page}
                onClick={() => setCurrentPage(page)}
                className={currentPage === page ? 'active' : ''}
              >
                {page}
              </button>
            );
          })}
          
          <button
            onClick={() => setCurrentPage(prev => Math.min(prev + 1, totalPages))}
            disabled={currentPage === totalPages}
          >
            Next
          </button>
        </div>
      </div>
    </div>
  );
}

export default DataTable;
```
</details>

---

## ✅ Self-Assessment Quiz

### Question 1
What's the main difference between composition and inheritance in React?

<details>
<summary>Answer</summary>
Composition builds components by combining smaller components through props and children, while inheritance extends classes. React favors composition because it's more flexible and avoids the problems of deep inheritance hierarchies. You compose functionality by passing components as props rather than extending base classes.
</details>

### Question 2
When would you use a Higher-Order Component vs a custom hook?

<details>
<summary>Answer</summary>
**HOCs** are better for:
- Adding visual elements or wrapping components
- Legacy codebases that need class component support
- When you need to modify the component tree

**Custom hooks** are better for:
- Sharing stateful logic without visual elements
- Modern React applications using functional components
- When logic doesn't need to wrap components
</details>

### Question 3
What are the benefits of using PropTypes?

<details>
<summary>Answer</summary>
PropTypes provide:
- **Type checking** at runtime in development
- **Documentation** for component APIs
- **Early error detection** for incorrect prop usage
- **Better developer experience** with clear error messages

They help catch bugs early and make components more maintainable.
</details>

---

## 🚀 Mini-Project: Admin Dashboard Components

Build a complete admin dashboard component library:

### Components to Build:
1. **Sidebar Navigation** with nested menus
2. **Stats Cards** with different variants
3. **Charts Component** (basic bar/line charts)
4. **User Management Table** with actions
5. **Modal System** for forms and confirmations
6. **Notification System** with different types

### Requirements:
- Use composition patterns throughout
- Implement proper prop validation
- Create reusable, flexible components
- Add loading and error states
- Include accessibility features

### Project Structure:
```
src/
├── components/
│   ├── ui/
│   │   ├── Button/
│   │   ├── Card/
│   │   ├── Input/
│   │   └── Modal/
│   ├── layout/
│   │   ├── Sidebar/
│   │   ├── Header/
│   │   └── Dashboard/
│   └── features/
│       ├── UserTable/
│       ├── StatsCards/
│       └── Charts/
└── App.jsx
```

---

## 📝 Key Takeaways

**Component Architecture:**
- ✅ Prefer functional components with hooks
- ✅ Use composition over inheritance
- ✅ Build flexible, reusable component APIs
- ✅ Implement proper prop validation

**Composition Patterns:**
- ✅ Children prop for simple composition
- ✅ Multiple slots for complex layouts
- ✅ Render props for logic sharing
- ✅ Compound components for related functionality

**Advanced Patterns:**
- ✅ HOCs for cross-cutting concerns
- ✅ Forward refs for component library integration
- ✅ React.Children utilities for flexible composition
- ✅ PropTypes for development-time validation

**Best Practices:**
- ✅ Keep components focused and single-purpose
- ✅ Use meaningful prop names and defaults
- ✅ Handle edge cases and error states
- ✅ Design for accessibility from the start

---

## 🔄 What's Next?

In **Module 4: Props and Data Flow**, you'll learn:
- Advanced prop patterns and validation
- Prop drilling solutions
- Component communication strategies
- Building scalable data flow patterns

**Before proceeding:**
- ✅ Build several components using different composition patterns
- ✅ Practice prop validation with PropTypes
- ✅ Experiment with render props and compound components
- ✅ Complete the admin dashboard project

React's component model is incredibly powerful once you master composition! 🚀✨