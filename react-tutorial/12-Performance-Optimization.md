# Module 12: Performance Optimization

## Learning Objectives
By the end of this module, you will understand:
- React's rendering process and optimization strategies
- Memoization techniques (React.memo, useMemo, useCallback)
- Virtual DOM and reconciliation process
- Code splitting and lazy loading
- Performance profiling and debugging
- Bundle optimization strategies

## Angular vs React: Performance Comparison

### Angular Performance Features
```typescript
// Angular: OnPush change detection
@Component({
  selector: 'app-user',
  changeDetection: ChangeDetectionStrategy.OnPush
})

// Angular: TrackBy functions
trackByUserId(index: number, user: User): number {
  return user.id;
}

// Angular: Lazy loading modules
const routes: Routes = [
  {
    path: 'users',
    loadChildren: () => import('./users/users.module').then(m => m.UsersModule)
  }
];
```

### React Performance Concepts
```jsx
// React: Memoization and optimization
const UserComponent = React.memo(({ user, onUpdate }) => {
  return <div>{user.name}</div>;
});

// React: Lazy loading components
const LazyUserList = React.lazy(() => import('./UserList'));
```

## Understanding React's Rendering Process

### Virtual DOM and Reconciliation
```jsx
// React creates a virtual representation of the DOM
function App() {
  const [count, setCount] = useState(0);
  
  // Every state change triggers a re-render
  // React compares virtual DOM trees to find differences
  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

### Render Phase vs Commit Phase
```jsx
function ExpensiveComponent({ data }) {
  console.log('Render phase - calculating expensive value');
  const expensiveValue = data.reduce((sum, item) => sum + item.value, 0);
  
  useEffect(() => {
    console.log('Commit phase - DOM updates complete');
  });
  
  return <div>Total: {expensiveValue}</div>;
}
```

## React.memo for Component Memoization

### Basic React.memo Usage
```jsx
// Without memo - re-renders every time parent renders
function UserCard({ user, theme }) {
  console.log('UserCard rendering');
  return (
    <div className={`user-card ${theme}`}>
      <h3>{user.name}</h3>
      <p>{user.email}</p>
    </div>
  );
}

// With memo - only re-renders when props change
const MemoizedUserCard = React.memo(function UserCard({ user, theme }) {
  console.log('MemoizedUserCard rendering');
  return (
    <div className={`user-card ${theme}`}>
      <h3>{user.name}</h3>
      <p>{user.email}</p>
    </div>
  );
});
```

### Custom Comparison Function
```jsx
// Custom comparison for complex props
const UserList = React.memo(function UserList({ users, sortBy, filterBy }) {
  return (
    <ul>
      {users
        .filter(user => user.status === filterBy)
        .sort((a, b) => a[sortBy] - b[sortBy])
        .map(user => (
          <li key={user.id}>
            <UserCard user={user} />
          </li>
        ))
      }
    </ul>
  );
}, (prevProps, nextProps) => {
  // Custom comparison logic
  return (
    prevProps.users.length === nextProps.users.length &&
    prevProps.sortBy === nextProps.sortBy &&
    prevProps.filterBy === nextProps.filterBy &&
    prevProps.users.every((user, index) => 
      user.id === nextProps.users[index].id &&
      user.name === nextProps.users[index].name
    )
  );
});
```

## useMemo for Expensive Calculations

### Basic useMemo Usage
```jsx
function ProductList({ products, searchTerm, sortBy }) {
  // Without useMemo - recalculates every render
  // const filteredProducts = products
  //   .filter(product => product.name.includes(searchTerm))
  //   .sort((a, b) => a[sortBy] - b[sortBy]);
  
  // With useMemo - only recalculates when dependencies change
  const filteredProducts = useMemo(() => {
    console.log('Calculating filtered products');
    return products
      .filter(product => 
        product.name.toLowerCase().includes(searchTerm.toLowerCase())
      )
      .sort((a, b) => {
        if (sortBy === 'price') return a.price - b.price;
        if (sortBy === 'name') return a.name.localeCompare(b.name);
        return 0;
      });
  }, [products, searchTerm, sortBy]);
  
  return (
    <div>
      <p>Found {filteredProducts.length} products</p>
      {filteredProducts.map(product => (
        <ProductCard key={product.id} product={product} />
      ))}
    </div>
  );
}
```

### Advanced useMemo Patterns
```jsx
function DataAnalytics({ rawData, filters, groupBy }) {
  // Multiple memoized calculations
  const cleanedData = useMemo(() => {
    console.log('Cleaning data');
    return rawData.filter(item => item.isValid);
  }, [rawData]);
  
  const filteredData = useMemo(() => {
    console.log('Applying filters');
    return cleanedData.filter(item => {
      return Object.entries(filters).every(([key, value]) => {
        return !value || item[key] === value;
      });
    });
  }, [cleanedData, filters]);
  
  const groupedData = useMemo(() => {
    console.log('Grouping data');
    return filteredData.reduce((groups, item) => {
      const key = item[groupBy];
      if (!groups[key]) groups[key] = [];
      groups[key].push(item);
      return groups;
    }, {});
  }, [filteredData, groupBy]);
  
  const analytics = useMemo(() => {
    console.log('Calculating analytics');
    return Object.entries(groupedData).map(([key, items]) => ({
      group: key,
      count: items.length,
      total: items.reduce((sum, item) => sum + item.value, 0),
      average: items.reduce((sum, item) => sum + item.value, 0) / items.length
    }));
  }, [groupedData]);
  
  return (
    <div>
      {analytics.map(stat => (
        <div key={stat.group}>
          <h3>{stat.group}</h3>
          <p>Count: {stat.count}</p>
          <p>Total: {stat.total}</p>
          <p>Average: {stat.average.toFixed(2)}</p>
        </div>
      ))}
    </div>
  );
}
```

## useCallback for Function Memoization

### Preventing Unnecessary Re-renders
```jsx
function TodoApp() {
  const [todos, setTodos] = useState([]);
  const [filter, setFilter] = useState('all');
  
  // Without useCallback - new function every render
  // const handleToggle = (id) => {
  //   setTodos(todos => todos.map(todo =>
  //     todo.id === id ? { ...todo, completed: !todo.completed } : todo
  //   ));
  // };
  
  // With useCallback - function only changes when dependencies change
  const handleToggle = useCallback((id) => {
    setTodos(todos => todos.map(todo =>
      todo.id === id ? { ...todo, completed: !todo.completed } : todo
    ));
  }, []); // Empty dependency array since we use functional update
  
  const handleDelete = useCallback((id) => {
    setTodos(todos => todos.filter(todo => todo.id !== id));
  }, []);
  
  const filteredTodos = useMemo(() => {
    switch (filter) {
      case 'active': return todos.filter(todo => !todo.completed);
      case 'completed': return todos.filter(todo => todo.completed);
      default: return todos;
    }
  }, [todos, filter]);
  
  return (
    <div>
      <TodoFilters filter={filter} onFilterChange={setFilter} />
      <TodoList 
        todos={filteredTodos}
        onToggle={handleToggle}
        onDelete={handleDelete}
      />
    </div>
  );
}

// Memoized child component that benefits from useCallback
const TodoList = React.memo(function TodoList({ todos, onToggle, onDelete }) {
  console.log('TodoList rendering');
  return (
    <ul>
      {todos.map(todo => (
        <TodoItem
          key={todo.id}
          todo={todo}
          onToggle={onToggle}
          onDelete={onDelete}
        />
      ))}
    </ul>
  );
});
```

### Complex Event Handlers
```jsx
function SearchableProductList({ products, onAddToCart, onCompare }) {
  const [searchTerm, setSearchTerm] = useState('');
  const [selectedProducts, setSelectedProducts] = useState([]);
  
  const handleSearch = useCallback((term) => {
    setSearchTerm(term);
    // Reset selection when searching
    setSelectedProducts([]);
  }, []);
  
  const handleProductSelect = useCallback((productId, isSelected) => {
    setSelectedProducts(current => {
      if (isSelected) {
        return [...current, productId];
      } else {
        return current.filter(id => id !== productId);
      }
    });
  }, []);
  
  const handleBulkAddToCart = useCallback(() => {
    const selectedItems = products.filter(p => selectedProducts.includes(p.id));
    selectedItems.forEach(product => onAddToCart(product));
    setSelectedProducts([]);
  }, [products, selectedProducts, onAddToCart]);
  
  const handleCompareSelected = useCallback(() => {
    const selectedItems = products.filter(p => selectedProducts.includes(p.id));
    onCompare(selectedItems);
  }, [products, selectedProducts, onCompare]);
  
  const filteredProducts = useMemo(() => {
    return products.filter(product =>
      product.name.toLowerCase().includes(searchTerm.toLowerCase())
    );
  }, [products, searchTerm]);
  
  return (
    <div>
      <SearchBar onSearch={handleSearch} />
      {selectedProducts.length > 0 && (
        <BulkActions
          selectedCount={selectedProducts.length}
          onBulkAddToCart={handleBulkAddToCart}
          onCompare={handleCompareSelected}
        />
      )}
      <ProductGrid
        products={filteredProducts}
        selectedProducts={selectedProducts}
        onProductSelect={handleProductSelect}
        onAddToCart={onAddToCart}
      />
    </div>
  );
}
```

## Code Splitting and Lazy Loading

### Component-Level Code Splitting
```jsx
import { Suspense, lazy } from 'react';

// Lazy load components
const UserProfile = lazy(() => import('./UserProfile'));
const Dashboard = lazy(() => import('./Dashboard'));
const Analytics = lazy(() => import('./Analytics'));

// Route-based code splitting
function App() {
  const [currentView, setCurrentView] = useState('dashboard');
  
  const renderView = () => {
    switch (currentView) {
      case 'profile':
        return <UserProfile />;
      case 'dashboard':
        return <Dashboard />;
      case 'analytics':
        return <Analytics />;
      default:
        return <Dashboard />;
    }
  };
  
  return (
    <div>
      <Navigation onViewChange={setCurrentView} />
      <Suspense fallback={<LoadingSpinner />}>
        {renderView()}
      </Suspense>
    </div>
  );
}

// Loading component
function LoadingSpinner() {
  return (
    <div className="flex justify-center items-center h-64">
      <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600"></div>
    </div>
  );
}
```

### Dynamic Imports with Error Boundaries
```jsx
// Enhanced lazy loading with error handling
const LazyComponent = lazy(() => 
  import('./HeavyComponent').catch(() => {
    // Return a fallback component if import fails
    return { default: () => <div>Failed to load component</div> };
  })
);

// Error boundary for lazy components
class LazyLoadErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }
  
  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }
  
  componentDidCatch(error, errorInfo) {
    console.error('Lazy loading error:', error, errorInfo);
  }
  
  render() {
    if (this.state.hasError) {
      return (
        <div className="error-boundary">
          <h2>Something went wrong loading this component</h2>
          <button onClick={() => window.location.reload()}>
            Reload Page
          </button>
        </div>
      );
    }
    
    return this.props.children;
  }
}

// Usage
function App() {
  return (
    <LazyLoadErrorBoundary>
      <Suspense fallback={<LoadingSpinner />}>
        <LazyComponent />
      </Suspense>
    </LazyLoadErrorBoundary>
  );
}
```

## Performance Profiling and Debugging

### React DevTools Profiler
```jsx
// Component to profile
function ExpensiveList({ items, filter, sortBy }) {
  const processedItems = useMemo(() => {
    // Simulate expensive processing
    const filtered = items.filter(item => 
      filter === 'all' || item.category === filter
    );
    
    return filtered.sort((a, b) => {
      if (sortBy === 'name') return a.name.localeCompare(b.name);
      if (sortBy === 'price') return a.price - b.price;
      if (sortBy === 'rating') return b.rating - a.rating;
      return 0;
    });
  }, [items, filter, sortBy]);
  
  return (
    <div>
      {processedItems.map(item => (
        <ExpensiveListItem key={item.id} item={item} />
      ))}
    </div>
  );
}

// Profiling wrapper for development
function ProfilerWrapper({ id, children }) {
  if (process.env.NODE_ENV === 'development') {
    return (
      <Profiler
        id={id}
        onRender={(id, phase, actualDuration, baseDuration, startTime, commitTime) => {
          console.log('Profiler:', {
            id,
            phase,
            actualDuration,
            baseDuration,
            startTime,
            commitTime
          });
        }}
      >
        {children}
      </Profiler>
    );
  }
  
  return children;
}
```

### Performance Monitoring Hook
```jsx
// Custom hook for performance monitoring
function usePerformanceMonitor(componentName) {
  const renderCount = useRef(0);
  const startTime = useRef(performance.now());
  
  useEffect(() => {
    renderCount.current += 1;
    const endTime = performance.now();
    const renderTime = endTime - startTime.current;
    
    console.log(`${componentName} render #${renderCount.current}: ${renderTime.toFixed(2)}ms`);
    
    startTime.current = performance.now();
  });
  
  useEffect(() => {
    return () => {
      console.log(`${componentName} total renders: ${renderCount.current}`);
    };
  }, [componentName]);
}

// Usage
function MonitoredComponent({ data }) {
  usePerformanceMonitor('MonitoredComponent');
  
  return (
    <div>
      <h2>Monitored Component</h2>
      <p>Data length: {data.length}</p>
    </div>
  );
}
```

## Bundle Optimization Strategies

### Tree Shaking and Dead Code Elimination
```jsx
// Good: Import only what you need
import { debounce } from 'lodash';
import { format } from 'date-fns';

// Bad: Imports entire library
// import _ from 'lodash';
// import dateFns from 'date-fns';

// Custom utility functions to reduce bundle size
const customDebounce = (func, delay) => {
  let timeoutId;
  return (...args) => {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => func.apply(null, args), delay);
  };
};
```

### Webpack Bundle Analyzer Integration
```javascript
// webpack.config.js additions for bundle analysis
const BundleAnalyzerPlugin = require('webpack-bundle-analyzer').BundleAnalyzerPlugin;

module.exports = {
  // ... other config
  plugins: [
    // Only in analysis mode
    process.env.ANALYZE && new BundleAnalyzerPlugin({
      analyzerMode: 'static',
      openAnalyzer: false,
    })
  ].filter(Boolean)
};

// package.json scripts
{
  "scripts": {
    "analyze": "ANALYZE=true npm run build"
  }
}
```

## Hands-on Exercise: Performance Optimization Challenge

Create a performance-optimized data visualization component:

```jsx
// Exercise: Optimize this component
function DataVisualization({ data, filters, chartType, refreshRate }) {
  const [isLoading, setIsLoading] = useState(false);
  const [processedData, setProcessedData] = useState([]);
  
  // TODO: Add proper memoization
  // TODO: Optimize re-renders
  // TODO: Add lazy loading for chart libraries
  // TODO: Implement virtual scrolling for large datasets
  
  const filterData = () => {
    return data.filter(item => {
      return Object.entries(filters).every(([key, value]) => {
        return !value || item[key] === value;
      });
    });
  };
  
  const processData = () => {
    const filtered = filterData();
    // Expensive processing simulation
    return filtered.map(item => ({
      ...item,
      processed: true,
      calculatedValue: item.values.reduce((sum, val) => sum + val, 0)
    }));
  };
  
  useEffect(() => {
    const interval = setInterval(() => {
      setIsLoading(true);
      setTimeout(() => {
        setProcessedData(processData());
        setIsLoading(false);
      }, 100);
    }, refreshRate);
    
    return () => clearInterval(interval);
  }, [data, filters, refreshRate]);
  
  return (
    <div>
      {isLoading && <div>Loading...</div>}
      <ChartComponent data={processedData} type={chartType} />
      <DataTable data={processedData} />
    </div>
  );
}

// Solution hints:
// 1. Use useMemo for filterData and processData
// 2. Use useCallback for event handlers
// 3. Memoize ChartComponent and DataTable
// 4. Add React.lazy for chart components
// 5. Implement virtual scrolling for DataTable
```

## Mini-Project: Performance Dashboard

Build a performance monitoring dashboard:

```jsx
// Project structure
src/
├── components/
│   ├── PerformanceDashboard.jsx
│   ├── MetricsChart.jsx
│   ├── AlertsPanel.jsx
│   └── SystemStatus.jsx
├── hooks/
│   ├── usePerformanceMonitor.js
│   ├── useVirtualScroll.js
│   └── useDebounce.js
└── utils/
    ├── performanceUtils.js
    └── chartUtils.js

// Key features to implement:
// 1. Real-time performance metrics
// 2. Lazy-loaded chart components
// 3. Virtual scrolling for large datasets
// 4. Memoized calculations
// 5. Optimized re-rendering
```

## Self-Assessment Quiz

1. **When should you use React.memo?**
   - a) For all components
   - b) For components that receive complex props
   - c) For components that re-render frequently with the same props
   - d) Never, it's always an optimization

2. **What's the difference between useMemo and useCallback?**
   - a) No difference, they're aliases
   - b) useMemo memoizes values, useCallback memoizes functions
   - c) useMemo is for objects, useCallback is for primitives
   - d) useCallback is deprecated

3. **When does React.lazy load a component?**
   - a) At application startup
   - b) When the component is first rendered
   - c) When imported
   - d) After 1 second delay

4. **What causes React to re-render a component?**
   - a) Only state changes
   - b) Only prop changes
   - c) State changes, prop changes, or parent re-renders
   - d) Only context changes

5. **How do you optimize bundle size?**
   - a) Use tree shaking
   - b) Import only needed modules
   - c) Use code splitting
   - d) All of the above

## Key Takeaways

1. **Measure First**: Always profile before optimizing
2. **Memoization Strategy**: Use React.memo, useMemo, and useCallback strategically
3. **Code Splitting**: Implement lazy loading for better initial load times
4. **Bundle Analysis**: Regularly analyze and optimize your bundle size
5. **Virtual Scrolling**: Handle large datasets efficiently
6. **Performance Monitoring**: Implement monitoring in production

## Next Steps

In Module 13, we'll dive deep into testing strategies, covering unit tests, integration tests, and end-to-end testing with modern tools like Jest, React Testing Library, and Cypress.

Remember: Performance optimization is about finding the right balance between development speed and runtime performance. Don't optimize prematurely, but do optimize strategically based on real performance data.