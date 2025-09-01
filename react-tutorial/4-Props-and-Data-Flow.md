# Module 4: Props and Data Flow
## Mastering Unidirectional Data Flow in React

**Estimated Time:** 3-4 hours  
**Difficulty:** Intermediate  
**Prerequisites:** Modules 1-3 completed, Component composition understanding

---

## 🎯 Learning Objectives

By the end of this module, you will:

- ✅ Master React's unidirectional data flow concept
- ✅ Understand prop drilling and its solutions
- ✅ Learn advanced prop patterns and validation
- ✅ Handle callback props for child-to-parent communication
- ✅ Implement prop destructuring and spreading patterns
- ✅ Build type-safe prop interfaces with TypeScript
- ✅ Design clean component APIs

---

## 🔄 Data Flow: Angular vs React

### Angular Two-Way Data Binding

```typescript
// Angular Parent Component
@Component({
  template: `
    <app-user-form 
      [(userData)]="user" 
      (save)="saveUser($event)">
    </app-user-form>
  `
})
export class ParentComponent {
  user: User = { name: '', email: '' };
  
  saveUser(user: User) {
    // Handle save
  }
}

// Angular Child Component
@Component({
  template: `
    <input [(ngModel)]="userData.name" />
    <input [(ngModel)]="userData.email" />
    <button (click)="save.emit(userData)">Save</button>
  `
})
export class UserFormComponent {
  @Input() userData: User;
  @Output() userDataChange = new EventEmitter<User>();
  @Output() save = new EventEmitter<User>();
}
```

### React Unidirectional Data Flow

```jsx
// React Parent Component
function ParentComponent() {
  const [user, setUser] = useState({ name: '', email: '' });

  const handleUserChange = (updatedUser) => {
    setUser(updatedUser);
  };

  const handleSave = (userData) => {
    // Handle save
    console.log('Saving:', userData);
  };

  return (
    <UserForm 
      userData={user}
      onUserChange={handleUserChange}
      onSave={handleSave}
    />
  );
}

// React Child Component
function UserForm({ userData, onUserChange, onSave }) {
  const handleInputChange = (field, value) => {
    onUserChange({
      ...userData,
      [field]: value
    });
  };

  return (
    <div>
      <input 
        value={userData.name}
        onChange={(e) => handleInputChange('name', e.target.value)}
      />
      <input 
        value={userData.email}
        onChange={(e) => handleInputChange('email', e.target.value)}
      />
      <button onClick={() => onSave(userData)}>Save</button>
    </div>
  );
}
```

**Key Differences:**
- React has **explicit** data flow (props down, callbacks up)
- Angular allows **implicit** two-way binding
- React requires **intentional** state updates
- Angular can have **automatic** synchronization

---

## 📊 Understanding Props in Depth

### 1. Basic Props Patterns

```jsx
// Simple props
function UserCard({ name, email, avatar }) {
  return (
    <div className="user-card">
      <img src={avatar} alt={name} />
      <h3>{name}</h3>
      <p>{email}</p>
    </div>
  );
}

// Object props
function UserCard({ user }) {
  return (
    <div className="user-card">
      <img src={user.avatar} alt={user.name} />
      <h3>{user.name}</h3>
      <p>{user.email}</p>
    </div>
  );
}

// Mixed props with defaults
function UserCard({ 
  user, 
  showEmail = true, 
  size = 'medium',
  onClick,
  className = ''
}) {
  return (
    <div 
      className={`user-card user-card--${size} ${className}`}
      onClick={() => onClick?.(user)}
    >
      <img src={user.avatar} alt={user.name} />
      <h3>{user.name}</h3>
      {showEmail && <p>{user.email}</p>}
    </div>
  );
}
```

### 2. Props Destructuring Patterns

```jsx
// Basic destructuring
function UserProfile({ user: { name, email, avatar } }) {
  return (
    <div>
      <img src={avatar} alt={name} />
      <h1>{name}</h1>
      <p>{email}</p>
    </div>
  );
}

// Destructuring with rest parameters
function Button({ children, className, ...otherProps }) {
  return (
    <button 
      className={`btn ${className || ''}`}
      {...otherProps}  // Spread remaining props
    >
      {children}
    </button>
  );
}

// Conditional destructuring
function ProductCard({ product, isEditable, onEdit, onDelete }) {
  const { name, price, image, description } = product;
  
  return (
    <div className="product-card">
      <img src={image} alt={name} />
      <h3>{name}</h3>
      <p>{description}</p>
      <span className="price">${price}</span>
      
      {isEditable && (
        <div className="actions">
          <button onClick={() => onEdit(product)}>Edit</button>
          <button onClick={() => onDelete(product.id)}>Delete</button>
        </div>
      )}
    </div>
  );
}
```

### 3. Advanced Props Patterns

```jsx
// Function as children (render props)
function DataLoader({ children, data, loading, error }) {
  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;
  
  return children(data);
}

// Usage
<DataLoader data={users} loading={isLoading} error={error}>
  {(userData) => (
    <div>
      <h2>Users ({userData.length})</h2>
      {userData.map(user => <UserCard key={user.id} user={user} />)}
    </div>
  )}
</DataLoader>

// Compound component props
function Tabs({ children, defaultTab = 0 }) {
  const [activeTab, setActiveTab] = useState(defaultTab);
  
  return (
    <div className="tabs">
      {React.Children.map(children, (child, index) =>
        React.cloneElement(child, { 
          isActive: index === activeTab,
          onActivate: () => setActiveTab(index),
          index
        })
      )}
    </div>
  );
}

// Polymorphic components (as prop)
function Text({ as: Component = 'p', children, ...props }) {
  return <Component {...props}>{children}</Component>;
}

// Usage
<Text as="h1">This is a heading</Text>
<Text as="span" className="highlight">This is a span</Text>
<Text>This is a paragraph (default)</Text>
```

---

## 🔗 Prop Drilling and Solutions

### The Prop Drilling Problem

```jsx
// Deep component tree with prop drilling
function App() {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState('light');

  return (
    <Layout user={user} theme={theme} onThemeChange={setTheme}>
      <Dashboard user={user} theme={theme} />
    </Layout>
  );
}

function Layout({ user, theme, onThemeChange, children }) {
  return (
    <div className={`layout theme-${theme}`}>
      <Header user={user} theme={theme} onThemeChange={onThemeChange} />
      <main>{children}</main>
    </div>
  );
}

function Header({ user, theme, onThemeChange }) {
  return (
    <header>
      <Navigation user={user} />
      <ThemeToggle theme={theme} onThemeChange={onThemeChange} />
    </header>
  );
}

function Navigation({ user }) {
  return (
    <nav>
      <UserMenu user={user} />  {/* Finally used here! */}
    </nav>
  );
}
```

### Solution 1: Component Composition

```jsx
// Avoid prop drilling with composition
function App() {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState('light');

  return (
    <Layout theme={theme}>
      <Header>
        <Navigation>
          <UserMenu user={user} />
        </Navigation>
        <ThemeToggle theme={theme} onThemeChange={setTheme} />
      </Header>
      <Dashboard user={user} />
    </Layout>
  );
}

function Layout({ theme, children }) {
  return (
    <div className={`layout theme-${theme}`}>
      {children}
    </div>
  );
}

function Header({ children }) {
  return <header>{children}</header>;
}
```

### Solution 2: Specialized Props

```jsx
// Group related props into objects
function App() {
  const userProps = { user, onUserUpdate: setUser };
  const themeProps = { theme, onThemeChange: setTheme };

  return (
    <Layout {...themeProps}>
      <Header {...userProps} {...themeProps} />
      <Dashboard {...userProps} />
    </Layout>
  );
}

// Or use render props to avoid drilling
function App() {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState('light');

  return (
    <Layout theme={theme}>
      {({ theme }) => (
        <>
          <Header theme={theme}>
            {({ theme }) => (
              <>
                <Navigation user={user} />
                <ThemeToggle theme={theme} onThemeChange={setTheme} />
              </>
            )}
          </Header>
          <Dashboard user={user} />
        </>
      )}
    </Layout>
  );
}
```

---

## 📝 Prop Validation with PropTypes

### Basic PropTypes

```jsx
import PropTypes from 'prop-types';

function UserCard({ user, isEditable, onEdit, className }) {
  return (
    <div className={`user-card ${className}`}>
      <h3>{user.name}</h3>
      <p>{user.email}</p>
      {isEditable && (
        <button onClick={() => onEdit(user)}>Edit</button>
      )}
    </div>
  );
}

UserCard.propTypes = {
  user: PropTypes.shape({
    id: PropTypes.oneOfType([PropTypes.string, PropTypes.number]).isRequired,
    name: PropTypes.string.isRequired,
    email: PropTypes.string.isRequired,
    avatar: PropTypes.string
  }).isRequired,
  isEditable: PropTypes.bool,
  onEdit: PropTypes.func,
  className: PropTypes.string
};

UserCard.defaultProps = {
  isEditable: false,
  className: ''
};
```

### Advanced PropTypes

```jsx
function DataTable({ columns, data, onSort, renderRow }) {
  return (
    <table>
      <thead>
        <tr>
          {columns.map(col => (
            <th key={col.key} onClick={() => onSort(col.key)}>
              {col.title}
            </th>
          ))}
        </tr>
      </thead>
      <tbody>
        {data.map(row => renderRow(row))}
      </tbody>
    </table>
  );
}

DataTable.propTypes = {
  // Array of specific shape
  columns: PropTypes.arrayOf(
    PropTypes.shape({
      key: PropTypes.string.isRequired,
      title: PropTypes.string.isRequired,
      sortable: PropTypes.bool
    })
  ).isRequired,
  
  // Array of any objects
  data: PropTypes.arrayOf(PropTypes.object).isRequired,
  
  // Function with specific signature
  onSort: PropTypes.func,
  
  // Function that returns JSX
  renderRow: PropTypes.func.isRequired
};

// Custom validator
function validateEmail(props, propName, componentName) {
  const value = props[propName];
  if (value && !/\S+@\S+\.\S+/.test(value)) {
    return new Error(
      `Invalid email address in ${componentName}. Got '${value}'.`
    );
  }
}

function ContactForm({ email, onSubmit }) {
  return (
    <form onSubmit={onSubmit}>
      <input type="email" value={email} />
    </form>
  );
}

ContactForm.propTypes = {
  email: validateEmail,
  onSubmit: PropTypes.func.isRequired
};
```

---

## 🔧 TypeScript for Type Safety

### Basic TypeScript Props

```typescript
interface User {
  id: number | string;
  name: string;
  email: string;
  avatar?: string;
}

interface UserCardProps {
  user: User;
  isEditable?: boolean;
  className?: string;
  onEdit?: (user: User) => void;
  onDelete?: (userId: User['id']) => void;
}

function UserCard({ 
  user, 
  isEditable = false, 
  className = '',
  onEdit,
  onDelete 
}: UserCardProps) {
  return (
    <div className={`user-card ${className}`}>
      <h3>{user.name}</h3>
      <p>{user.email}</p>
      {isEditable && (
        <div>
          <button onClick={() => onEdit?.(user)}>Edit</button>
          <button onClick={() => onDelete?.(user.id)}>Delete</button>
        </div>
      )}
    </div>
  );
}
```

### Advanced TypeScript Patterns

```typescript
// Generic component props
interface DataListProps<T> {
  data: T[];
  renderItem: (item: T, index: number) => React.ReactNode;
  keyExtractor: (item: T) => string | number;
  emptyMessage?: string;
}

function DataList<T>({ 
  data, 
  renderItem, 
  keyExtractor, 
  emptyMessage = 'No data available' 
}: DataListProps<T>) {
  if (data.length === 0) {
    return <div className="empty-state">{emptyMessage}</div>;
  }

  return (
    <div className="data-list">
      {data.map((item, index) => (
        <div key={keyExtractor(item)}>
          {renderItem(item, index)}
        </div>
      ))}
    </div>
  );
}

// Usage with type inference
interface Product {
  id: number;
  name: string;
  price: number;
}

function ProductCatalog({ products }: { products: Product[] }) {
  return (
    <DataList
      data={products}
      keyExtractor={(product) => product.id}
      renderItem={(product) => (
        <div>
          <h3>{product.name}</h3>
          <p>${product.price}</p>
        </div>
      )}
    />
  );
}

// Conditional props with discriminated unions
type ButtonProps = {
  children: React.ReactNode;
  disabled?: boolean;
} & (
  | { variant: 'primary'; onClick: () => void }
  | { variant: 'link'; href: string }
  | { variant: 'submit'; type: 'submit' }
);

function Button(props: ButtonProps) {
  const { children, disabled = false, variant, ...restProps } = props;

  if (variant === 'link') {
    return (
      <a 
        className="btn btn-link" 
        href={props.href}
        {...restProps}
      >
        {children}
      </a>
    );
  }

  return (
    <button
      className={`btn btn-${variant}`}
      disabled={disabled}
      {...restProps}
    >
      {children}
    </button>
  );
}
```

---

## 🏋️ Hands-On Exercise: Shopping Cart System

Build a shopping cart with proper data flow:

### Requirements:
1. **Product Catalog** with add to cart functionality
2. **Shopping Cart** with quantity controls
3. **Cart Summary** with totals
4. **Checkout Form** with validation
5. **Order Confirmation** component

### Starter Code:

```jsx
// Types
const products = [
  { id: 1, name: 'Laptop', price: 999, image: 'laptop.jpg' },
  { id: 2, name: 'Phone', price: 599, image: 'phone.jpg' },
  { id: 3, name: 'Tablet', price: 399, image: 'tablet.jpg' }
];

// Main App
function ShoppingApp() {
  const [cartItems, setCartItems] = useState([]);
  const [isCheckingOut, setIsCheckingOut] = useState(false);
  
  // Your implementation here
  
  return (
    <div className="shopping-app">
      {!isCheckingOut ? (
        <>
          <ProductCatalog products={products} onAddToCart={addToCart} />
          <ShoppingCart items={cartItems} onUpdateQuantity={updateQuantity} />
        </>
      ) : (
        <CheckoutForm items={cartItems} onComplete={completeOrder} />
      )}
    </div>
  );
}
```

<details>
<summary>🔍 Click to see solution</summary>

```jsx
import React, { useState } from 'react';

const products = [
  { id: 1, name: 'Laptop', price: 999, image: 'laptop.jpg', description: 'High-performance laptop' },
  { id: 2, name: 'Phone', price: 599, image: 'phone.jpg', description: 'Latest smartphone' },
  { id: 3, name: 'Tablet', price: 399, image: 'tablet.jpg', description: 'Versatile tablet' }
];

function ShoppingApp() {
  const [cartItems, setCartItems] = useState([]);
  const [isCheckingOut, setIsCheckingOut] = useState(false);
  const [orderComplete, setOrderComplete] = useState(false);

  const addToCart = (product) => {
    setCartItems(prevItems => {
      const existingItem = prevItems.find(item => item.id === product.id);
      
      if (existingItem) {
        return prevItems.map(item =>
          item.id === product.id
            ? { ...item, quantity: item.quantity + 1 }
            : item
        );
      }
      
      return [...prevItems, { ...product, quantity: 1 }];
    });
  };

  const updateQuantity = (productId, newQuantity) => {
    if (newQuantity <= 0) {
      setCartItems(prevItems => prevItems.filter(item => item.id !== productId));
    } else {
      setCartItems(prevItems =>
        prevItems.map(item =>
          item.id === productId
            ? { ...item, quantity: newQuantity }
            : item
        )
      );
    }
  };

  const removeFromCart = (productId) => {
    setCartItems(prevItems => prevItems.filter(item => item.id !== productId));
  };

  const completeOrder = (orderData) => {
    console.log('Order completed:', { items: cartItems, customer: orderData });
    setCartItems([]);
    setIsCheckingOut(false);
    setOrderComplete(true);
    
    // Reset after 3 seconds
    setTimeout(() => setOrderComplete(false), 3000);
  };

  const totalItems = cartItems.reduce((sum, item) => sum + item.quantity, 0);
  const totalAmount = cartItems.reduce((sum, item) => sum + (item.price * item.quantity), 0);

  if (orderComplete) {
    return <OrderConfirmation />;
  }

  return (
    <div className="shopping-app">
      <header className="app-header">
        <h1>Tech Store</h1>
        <CartSummary 
          itemCount={totalItems}
          total={totalAmount}
          onViewCart={() => setIsCheckingOut(!isCheckingOut)}
        />
      </header>

      {!isCheckingOut ? (
        <div className="main-content">
          <ProductCatalog products={products} onAddToCart={addToCart} />
          {cartItems.length > 0 && (
            <ShoppingCart 
              items={cartItems} 
              onUpdateQuantity={updateQuantity}
              onRemoveItem={removeFromCart}
              onCheckout={() => setIsCheckingOut(true)}
            />
          )}
        </div>
      ) : (
        <CheckoutForm 
          items={cartItems} 
          total={totalAmount}
          onComplete={completeOrder}
          onBack={() => setIsCheckingOut(false)}
        />
      )}
    </div>
  );
}

function ProductCatalog({ products, onAddToCart }) {
  return (
    <div className="product-catalog">
      <h2>Products</h2>
      <div className="product-grid">
        {products.map(product => (
          <ProductCard 
            key={product.id} 
            product={product} 
            onAddToCart={onAddToCart}
          />
        ))}
      </div>
    </div>
  );
}

function ProductCard({ product, onAddToCart }) {
  const [isAdding, setIsAdding] = useState(false);

  const handleAddToCart = async () => {
    setIsAdding(true);
    // Simulate async operation
    await new Promise(resolve => setTimeout(resolve, 300));
    onAddToCart(product);
    setIsAdding(false);
  };

  return (
    <div className="product-card">
      <img src={product.image} alt={product.name} />
      <div className="product-info">
        <h3>{product.name}</h3>
        <p>{product.description}</p>
        <div className="product-price">${product.price}</div>
        <button 
          onClick={handleAddToCart}
          disabled={isAdding}
          className="add-to-cart-btn"
        >
          {isAdding ? 'Adding...' : 'Add to Cart'}
        </button>
      </div>
    </div>
  );
}

function CartSummary({ itemCount, total, onViewCart }) {
  return (
    <div className="cart-summary" onClick={onViewCart}>
      <span className="cart-icon">🛒</span>
      <span className="item-count">{itemCount}</span>
      <span className="total">${total.toFixed(2)}</span>
    </div>
  );
}

function ShoppingCart({ items, onUpdateQuantity, onRemoveItem, onCheckout }) {
  if (items.length === 0) {
    return <div className="empty-cart">Your cart is empty</div>;
  }

  const total = items.reduce((sum, item) => sum + (item.price * item.quantity), 0);

  return (
    <div className="shopping-cart">
      <h2>Shopping Cart</h2>
      <div className="cart-items">
        {items.map(item => (
          <CartItem
            key={item.id}
            item={item}
            onUpdateQuantity={onUpdateQuantity}
            onRemove={onRemoveItem}
          />
        ))}
      </div>
      <div className="cart-footer">
        <div className="cart-total">
          Total: ${total.toFixed(2)}
        </div>
        <button onClick={onCheckout} className="checkout-btn">
          Proceed to Checkout
        </button>
      </div>
    </div>
  );
}

function CartItem({ item, onUpdateQuantity, onRemove }) {
  const subtotal = item.price * item.quantity;

  return (
    <div className="cart-item">
      <img src={item.image} alt={item.name} className="item-image" />
      <div className="item-details">
        <h4>{item.name}</h4>
        <div className="item-price">${item.price}</div>
      </div>
      <div className="quantity-controls">
        <button 
          onClick={() => onUpdateQuantity(item.id, item.quantity - 1)}
          disabled={item.quantity <= 1}
        >
          -
        </button>
        <span className="quantity">{item.quantity}</span>
        <button onClick={() => onUpdateQuantity(item.id, item.quantity + 1)}>
          +
        </button>
      </div>
      <div className="item-subtotal">${subtotal.toFixed(2)}</div>
      <button 
        onClick={() => onRemove(item.id)}
        className="remove-btn"
      >
        Remove
      </button>
    </div>
  );
}

function CheckoutForm({ items, total, onComplete, onBack }) {
  const [formData, setFormData] = useState({
    email: '',
    name: '',
    address: '',
    city: '',
    zipCode: '',
    cardNumber: '',
    expiryDate: '',
    cvv: ''
  });
  const [errors, setErrors] = useState({});
  const [isSubmitting, setIsSubmitting] = useState(false);

  const handleInputChange = (field, value) => {
    setFormData(prev => ({ ...prev, [field]: value }));
    // Clear error when user starts typing
    if (errors[field]) {
      setErrors(prev => ({ ...prev, [field]: '' }));
    }
  };

  const validateForm = () => {
    const newErrors = {};

    if (!formData.email) newErrors.email = 'Email is required';
    else if (!/\S+@\S+\.\S+/.test(formData.email)) newErrors.email = 'Email is invalid';

    if (!formData.name) newErrors.name = 'Name is required';
    if (!formData.address) newErrors.address = 'Address is required';
    if (!formData.city) newErrors.city = 'City is required';
    if (!formData.zipCode) newErrors.zipCode = 'Zip code is required';
    if (!formData.cardNumber) newErrors.cardNumber = 'Card number is required';
    if (!formData.expiryDate) newErrors.expiryDate = 'Expiry date is required';
    if (!formData.cvv) newErrors.cvv = 'CVV is required';

    return newErrors;
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    
    const formErrors = validateForm();
    if (Object.keys(formErrors).length > 0) {
      setErrors(formErrors);
      return;
    }

    setIsSubmitting(true);
    // Simulate API call
    await new Promise(resolve => setTimeout(resolve, 2000));
    onComplete(formData);
    setIsSubmitting(false);
  };

  return (
    <div className="checkout-form">
      <div className="checkout-header">
        <button onClick={onBack} className="back-btn">← Back to Cart</button>
        <h2>Checkout</h2>
      </div>

      <div className="checkout-content">
        <div className="order-summary">
          <h3>Order Summary</h3>
          {items.map(item => (
            <div key={item.id} className="summary-item">
              <span>{item.name} x {item.quantity}</span>
              <span>${(item.price * item.quantity).toFixed(2)}</span>
            </div>
          ))}
          <div className="summary-total">
            <strong>Total: ${total.toFixed(2)}</strong>
          </div>
        </div>

        <form onSubmit={handleSubmit} className="payment-form">
          <div className="form-section">
            <h3>Contact Information</h3>
            <div className="form-field">
              <label>Email</label>
              <input
                type="email"
                value={formData.email}
                onChange={(e) => handleInputChange('email', e.target.value)}
                className={errors.email ? 'error' : ''}
              />
              {errors.email && <span className="error-message">{errors.email}</span>}
            </div>
            <div className="form-field">
              <label>Full Name</label>
              <input
                type="text"
                value={formData.name}
                onChange={(e) => handleInputChange('name', e.target.value)}
                className={errors.name ? 'error' : ''}
              />
              {errors.name && <span className="error-message">{errors.name}</span>}
            </div>
          </div>

          <div className="form-section">
            <h3>Shipping Address</h3>
            <div className="form-field">
              <label>Address</label>
              <input
                type="text"
                value={formData.address}
                onChange={(e) => handleInputChange('address', e.target.value)}
                className={errors.address ? 'error' : ''}
              />
              {errors.address && <span className="error-message">{errors.address}</span>}
            </div>
            <div className="form-row">
              <div className="form-field">
                <label>City</label>
                <input
                  type="text"
                  value={formData.city}
                  onChange={(e) => handleInputChange('city', e.target.value)}
                  className={errors.city ? 'error' : ''}
                />
                {errors.city && <span className="error-message">{errors.city}</span>}
              </div>
              <div className="form-field">
                <label>Zip Code</label>
                <input
                  type="text"
                  value={formData.zipCode}
                  onChange={(e) => handleInputChange('zipCode', e.target.value)}
                  className={errors.zipCode ? 'error' : ''}
                />
                {errors.zipCode && <span className="error-message">{errors.zipCode}</span>}
              </div>
            </div>
          </div>

          <div className="form-section">
            <h3>Payment Information</h3>
            <div className="form-field">
              <label>Card Number</label>
              <input
                type="text"
                value={formData.cardNumber}
                onChange={(e) => handleInputChange('cardNumber', e.target.value)}
                className={errors.cardNumber ? 'error' : ''}
                placeholder="1234 5678 9012 3456"
              />
              {errors.cardNumber && <span className="error-message">{errors.cardNumber}</span>}
            </div>
            <div className="form-row">
              <div className="form-field">
                <label>Expiry Date</label>
                <input
                  type="text"
                  value={formData.expiryDate}
                  onChange={(e) => handleInputChange('expiryDate', e.target.value)}
                  className={errors.expiryDate ? 'error' : ''}
                  placeholder="MM/YY"
                />
                {errors.expiryDate && <span className="error-message">{errors.expiryDate}</span>}
              </div>
              <div className="form-field">
                <label>CVV</label>
                <input
                  type="text"
                  value={formData.cvv}
                  onChange={(e) => handleInputChange('cvv', e.target.value)}
                  className={errors.cvv ? 'error' : ''}
                  placeholder="123"
                />
                {errors.cvv && <span className="error-message">{errors.cvv}</span>}
              </div>
            </div>
          </div>

          <button 
            type="submit" 
            disabled={isSubmitting}
            className="complete-order-btn"
          >
            {isSubmitting ? 'Processing...' : `Complete Order - $${total.toFixed(2)}`}
          </button>
        </form>
      </div>
    </div>
  );
}

function OrderConfirmation() {
  return (
    <div className="order-confirmation">
      <div className="success-icon">✓</div>
      <h2>Order Completed!</h2>
      <p>Thank you for your purchase. You will receive a confirmation email shortly.</p>
    </div>
  );
}

export default ShoppingApp;
```
</details>

---

## ✅ Self-Assessment Quiz

### Question 1
What's the main benefit of React's unidirectional data flow compared to two-way binding?

<details>
<summary>Answer</summary>
Unidirectional data flow makes applications more predictable and easier to debug because:
- Data flows in one direction (top-down)
- State changes are explicit and intentional
- You can trace exactly how data changes through your component tree
- Reduces unexpected side effects and circular dependencies
</details>

### Question 2
When is prop drilling a problem and what are the solutions?

<details>
<summary>Answer</summary>
Prop drilling becomes problematic when:
- Props pass through many intermediate components that don't use them
- Component tree becomes tightly coupled
- Adding new props requires changing multiple components

Solutions:
- **Context API** for global state
- **Component composition** to avoid deep nesting
- **Render props** or custom hooks to share logic
- **State management libraries** like Redux for complex apps
</details>

### Question 3
Why should you use PropTypes or TypeScript for prop validation?

<details>
<summary>Answer</summary>
Prop validation provides:
- **Early error detection** during development
- **Clear component APIs** - documents expected props
- **Better developer experience** with IDE support
- **Prevents runtime errors** from incorrect prop types
- **Makes refactoring safer** by catching breaking changes
</details>

---

## 🚀 Mini-Project: Multi-Step Form with Data Flow

Create a multi-step form system:

### Features:
1. **Step Navigation** - Previous/Next buttons with progress indicator
2. **Form Validation** - Real-time validation with error display
3. **Data Persistence** - Form data persists across steps
4. **Step Dependencies** - Some steps depend on previous step data
5. **Summary Review** - Final review before submission

### Steps:
1. **Personal Information** (Name, email, phone)
2. **Address Information** (Street, city, country)
3. **Preferences** (Newsletter, notifications, themes)
4. **Review & Submit** (Summary of all data)

### Requirements:
- Implement proper data flow patterns
- Use prop validation
- Handle error states gracefully
- Make components reusable
- Add loading states for submission

---

## 📝 Key Takeaways

**Data Flow Principles:**
- ✅ Props flow down, callbacks flow up
- ✅ State lives at the lowest common ancestor
- ✅ Data changes are explicit and intentional
- ✅ Avoid unnecessary prop drilling

**Props Best Practices:**
- ✅ Use destructuring for cleaner code
- ✅ Provide sensible default values
- ✅ Group related props into objects
- ✅ Use rest/spread for flexible APIs

**Type Safety:**
- ✅ Always validate props in development
- ✅ Use PropTypes for JavaScript projects
- ✅ Consider TypeScript for larger applications
- ✅ Document component APIs clearly

**Architecture Patterns:**
- ✅ Composition over prop drilling
- ✅ Callback props for child-parent communication
- ✅ Render props for logic sharing
- ✅ Context for global state

---

## 🔄 What's Next?

In **Module 5: State Management Basics**, you'll learn:
- The useState hook in depth
- State update patterns and immutability
- Managing complex state with useReducer
- State lifting and sharing strategies

**Before proceeding:**
- ✅ Master prop patterns and destructuring
- ✅ Practice building component APIs
- ✅ Implement prop validation consistently
- ✅ Complete the multi-step form project

Understanding data flow is crucial for building maintainable React applications! 🚀📊