# Module 2: JSX Deep Dive
## Mastering React's Template Language

**Estimated Time:** 4-5 hours  
**Difficulty:** Beginner to Intermediate  
**Prerequisites:** Module 1 completed, JavaScript ES6+ knowledge

---

## 🎯 Learning Objectives

By the end of this module, you will:

- ✅ Master JSX syntax rules and best practices
- ✅ Understand how JSX differs from Angular templates
- ✅ Learn all conditional rendering patterns
- ✅ Master dynamic styling approaches in React
- ✅ Handle lists and keys effectively
- ✅ Understand JSX performance implications
- ✅ Build complex UI layouts with JSX

---

## 🎨 JSX Fundamentals: Angular Templates vs JSX

### The Core Difference

**Angular Templates** are HTML with special Angular syntax:
```html
<!-- Angular Template -->
<div class="user-card" [ngClass]="getCardClasses()">
  <h2>{{ user.name | titlecase }}</h2>
  <p *ngIf="user.email">Email: {{ user.email }}</p>
  <button (click)="editUser()" [disabled]="isLoading">
    {{ isLoading ? 'Saving...' : 'Edit' }}
  </button>
</div>
```

**JSX** is JavaScript that returns a virtual DOM structure:
```jsx
// React JSX - This is JavaScript!
function UserCard({ user, isLoading, onEdit }) {
  const getCardClasses = () => `user-card ${user.isVip ? 'vip' : 'regular'}`;
  
  return (
    <div className={getCardClasses()}>
      <h2>{user.name.charAt(0).toUpperCase() + user.name.slice(1)}</h2>
      {user.email && <p>Email: {user.email}</p>}
      <button onClick={onEdit} disabled={isLoading}>
        {isLoading ? 'Saving...' : 'Edit'}
      </button>
    </div>
  );
}
```

### JSX Compilation

JSX compiles to JavaScript function calls:

```jsx
// What you write:
<div className="container">
  <h1>Hello World</h1>
</div>

// What it compiles to:
React.createElement(
  'div',
  { className: 'container' },
  React.createElement('h1', null, 'Hello World')
);
```

---

## 📐 JSX Syntax Rules

### Rule 1: Return Single Root Element (React 17 and earlier)

```jsx
// ❌ Wrong - Multiple root elements
function WrongComponent() {
  return (
    <h1>Title</h1>
    <p>Content</p>
  );
}

// ✅ Correct - Single root element
function CorrectComponent() {
  return (
    <div>
      <h1>Title</h1>
      <p>Content</p>
    </div>
  );
}

// ✅ Modern solution - React Fragment
function ModernComponent() {
  return (
    <>
      <h1>Title</h1>
      <p>Content</p>
    </>
  );
  // or React.Fragment
}
```

### Rule 2: JavaScript Reserved Words

| HTML Attribute | JSX Attribute | Reason |
|----------------|---------------|---------|
| `class` | `className` | `class` is reserved in JavaScript |
| `for` | `htmlFor` | `for` is reserved for loops |

```jsx
// ❌ Wrong
<div class="container">
  <label for="email">Email</label>
  <input id="email" />
</div>

// ✅ Correct
<div className="container">
  <label htmlFor="email">Email</label>
  <input id="email" />
</div>
```

### Rule 3: Self-Closing Tags

```jsx
// ❌ Wrong - HTML style
<input type="text">
<br>
<img src="image.jpg">

// ✅ Correct - XML/XHTML style
<input type="text" />
<br />
<img src="image.jpg" alt="description" />
```

### Rule 4: Event Handler Naming

```jsx
// Angular style
<button (click)="handleClick()" (mouseenter)="onHover()">

// React style - camelCase
<button onClick={handleClick} onMouseEnter={onHover}>
```

---

## 🎭 Expressions in JSX

### Basic Expressions

```jsx
function UserGreeting({ user, currentTime }) {
  const timeOfDay = currentTime.getHours() < 12 ? 'morning' : 'afternoon';
  
  return (
    <div>
      {/* Variables */}
      <h1>{user.name}</h1>
      
      {/* Expressions */}
      <p>Good {timeOfDay}!</p>
      
      {/* Method calls */}
      <p>Member since: {new Date(user.joinDate).getFullYear()}</p>
      
      {/* Ternary operators */}
      <span className={user.isOnline ? 'online' : 'offline'}>
        {user.isOnline ? '🟢 Online' : '🔴 Offline'}
      </span>
      
      {/* Mathematical operations */}
      <p>Age: {new Date().getFullYear() - user.birthYear}</p>
    </div>
  );
}
```

### Complex Expressions

```jsx
function ProductCard({ product }) {
  return (
    <div className="product-card">
      <h3>{product.name}</h3>
      
      {/* Object property access */}
      <p>Brand: {product.brand?.name || 'Unknown'}</p>
      
      {/* Array method chaining */}
      <div className="tags">
        {product.tags
          .filter(tag => tag.isVisible)
          .map(tag => (
            <span key={tag.id} className="tag">
              {tag.name}
            </span>
          ))
        }
      </div>
      
      {/* Complex conditional */}
      <div className="price">
        {product.salePrice ? (
          <>
            <span className="original-price">${product.price}</span>
            <span className="sale-price">${product.salePrice}</span>
            <span className="discount">
              {Math.round((1 - product.salePrice / product.price) * 100)}% OFF
            </span>
          </>
        ) : (
          <span className="regular-price">${product.price}</span>
        )}
      </div>
    </div>
  );
}
```

---

## 🔀 Conditional Rendering Patterns

### Angular *ngIf vs React Patterns

**Angular:**
```html
<div *ngIf="user.isLoggedIn">Welcome back!</div>
<div *ngIf="!user.isLoggedIn">Please log in</div>

<div [ngSwitch]="userRole">
  <div *ngSwitchCase="'admin'">Admin Panel</div>
  <div *ngSwitchCase="'user'">User Dashboard</div>
  <div *ngSwitchDefault>Access Denied</div>
</div>
```

**React Equivalent:**

### Pattern 1: Logical AND (&&)
```jsx
function Navigation({ user }) {
  return (
    <nav>
      {user.isLoggedIn && <div>Welcome back!</div>}
      {!user.isLoggedIn && <div>Please log in</div>}
      
      {/* More complex conditions */}
      {user.isLoggedIn && user.hasNotifications && (
        <div className="notifications">
          You have {user.notifications.length} new messages
        </div>
      )}
    </nav>
  );
}
```

### Pattern 2: Ternary Operator
```jsx
function UserStatus({ user }) {
  return (
    <div>
      {user.isLoggedIn ? (
        <div className="welcome">
          <h2>Welcome back, {user.name}!</h2>
          <button>Go to Dashboard</button>
        </div>
      ) : (
        <div className="login-prompt">
          <h2>Please log in</h2>
          <button>Login</button>
        </div>
      )}
    </div>
  );
}
```

### Pattern 3: Multiple Conditions (Switch Alternative)
```jsx
function Dashboard({ userRole }) {
  const renderContent = () => {
    switch (userRole) {
      case 'admin':
        return <AdminPanel />;
      case 'user':
        return <UserDashboard />;
      case 'guest':
        return <GuestView />;
      default:
        return <AccessDenied />;
    }
  };

  return (
    <div className="dashboard">
      {renderContent()}
    </div>
  );
}
```

### Pattern 4: Complex Conditional Logic
```jsx
function ProductAvailability({ product }) {
  const renderAvailability = () => {
    if (product.stock === 0) {
      return <span className="out-of-stock">Out of Stock</span>;
    }
    
    if (product.stock < 5) {
      return <span className="low-stock">Only {product.stock} left!</span>;
    }
    
    if (product.isPreorder) {
      return <span className="preorder">Available for Pre-order</span>;
    }
    
    return <span className="in-stock">In Stock</span>;
  };

  return (
    <div className="product-availability">
      {renderAvailability()}
    </div>
  );
}
```

---

## 📝 Lists and Keys: *ngFor to map()

### Angular Lists
```html
<div *ngFor="let item of items; trackBy: trackByFn; index as i">
  {{ i }}: {{ item.name }}
</div>
```

### React Lists
```jsx
function ItemList({ items }) {
  return (
    <div>
      {items.map((item, index) => (
        <div key={item.id}>  {/* Key is crucial! */}
          {index}: {item.name}
        </div>
      ))}
    </div>
  );
}
```

### Keys: The React Way of trackBy

**Why Keys Matter:**
```jsx
// ❌ Without keys - React can't track items efficiently
function BadList({ users }) {
  return (
    <ul>
      {users.map(user => (
        <li>{user.name}</li>  // No key!
      ))}
    </ul>
  );
}

// ✅ With proper keys
function GoodList({ users }) {
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>  // Stable, unique key
      ))}
    </ul>
  );
}
```

### Key Best Practices

```jsx
// ❌ Don't use array index as key (unless list never changes)
{items.map((item, index) => (
  <div key={index}>{item.name}</div>
))}

// ✅ Use stable, unique identifiers
{items.map(item => (
  <div key={item.id}>{item.name}</div>
))}

// ✅ Compound keys when necessary
{users.map(user => 
  user.posts.map(post => (
    <div key={`${user.id}-${post.id}`}>
      {post.title}
    </div>
  ))
)}
```

### Complex List Patterns

```jsx
function ProductList({ products, category, sortBy }) {
  const processedProducts = products
    .filter(product => product.category === category)
    .sort((a, b) => {
      if (sortBy === 'price') return a.price - b.price;
      if (sortBy === 'name') return a.name.localeCompare(b.name);
      return 0;
    });

  return (
    <div className="product-grid">
      {processedProducts.length === 0 ? (
        <div className="no-products">
          No products found in {category}
        </div>
      ) : (
        processedProducts.map(product => (
          <ProductCard key={product.id} product={product} />
        ))
      )}
    </div>
  );
}

// Nested lists with proper keys
function CommentThread({ comments }) {
  return (
    <div className="comment-thread">
      {comments.map(comment => (
        <div key={comment.id} className="comment">
          <p>{comment.text}</p>
          {comment.replies && comment.replies.length > 0 && (
            <div className="replies">
              {comment.replies.map(reply => (
                <div key={reply.id} className="reply">
                  {reply.text}
                </div>
              ))}
            </div>
          )}
        </div>
      ))}
    </div>
  );
}
```

---

## 🎨 Styling in JSX

### 1. CSS Classes (className)

```jsx
// Static classes
<div className="user-card premium">
  
// Dynamic classes - Template literal
<div className={`user-card ${user.isPremium ? 'premium' : 'standard'}`}>

// Dynamic classes - Helper function
function Card({ user, isSelected }) {
  const getCardClasses = () => {
    const classes = ['card'];
    if (user.isPremium) classes.push('premium');
    if (isSelected) classes.push('selected');
    if (user.isOnline) classes.push('online');
    return classes.join(' ');
  };

  return <div className={getCardClasses()}>{/* content */}</div>;
}

// Using external library (classnames)
import classNames from 'classnames';

function Button({ primary, disabled, children }) {
  return (
    <button 
      className={classNames('btn', {
        'btn-primary': primary,
        'btn-disabled': disabled
      })}
    >
      {children}
    </button>
  );
}
```

### 2. Inline Styles

```jsx
function CustomCard({ backgroundColor, isHighlighted }) {
  // Style objects
  const cardStyle = {
    backgroundColor: backgroundColor || '#white',
    border: isHighlighted ? '2px solid blue' : '1px solid gray',
    borderRadius: '8px',
    padding: '16px',
    boxShadow: isHighlighted ? '0 4px 8px rgba(0,0,0,0.1)' : 'none'
  };

  const titleStyle = {
    fontSize: '1.2rem',
    fontWeight: 'bold',
    marginBottom: '8px'
  };

  return (
    <div style={cardStyle}>
      <h3 style={titleStyle}>Card Title</h3>
      <p>Card content</p>
    </div>
  );
}

// Dynamic inline styles
function ProgressBar({ progress, color = '#blue' }) {
  return (
    <div style={{
      width: '100%',
      height: '20px',
      backgroundColor: '#gray',
      borderRadius: '10px'
    }}>
      <div style={{
        width: `${progress}%`,
        height: '100%',
        backgroundColor: color,
        borderRadius: '10px',
        transition: 'width 0.3s ease'
      }} />
    </div>
  );
}
```

### 3. CSS Modules

```jsx
// UserCard.module.css
.card {
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 16px;
}

.cardPremium {
  border-color: gold;
  background: linear-gradient(45deg, #fff, #fffaf0);
}

.title {
  font-size: 1.2rem;
  font-weight: bold;
}

// UserCard.jsx
import styles from './UserCard.module.css';

function UserCard({ user }) {
  return (
    <div className={`${styles.card} ${user.isPremium ? styles.cardPremium : ''}`}>
      <h3 className={styles.title}>{user.name}</h3>
    </div>
  );
}
```

### 4. Styled Components

```jsx
import styled from 'styled-components';

const Card = styled.div`
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 16px;
  background: ${props => props.isPremium ? 'gold' : 'white'};
  
  &:hover {
    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
  }
`;

const Title = styled.h3`
  font-size: 1.2rem;
  font-weight: bold;
  color: ${props => props.isPremium ? 'darkgoldenrod' : 'black'};
`;

function UserCard({ user }) {
  return (
    <Card isPremium={user.isPremium}>
      <Title isPremium={user.isPremium}>{user.name}</Title>
    </Card>
  );
}
```

---

## 🏋️ Hands-On Exercise: Weather Dashboard

Build a weather dashboard that demonstrates all JSX concepts:

### Exercise Requirements:
1. **Conditional rendering** based on weather conditions
2. **Dynamic styling** based on temperature
3. **List rendering** for forecast data
4. **Complex expressions** for calculations

### Starter Code:
```jsx
import React, { useState } from 'react';

const weatherData = {
  current: {
    temperature: 22,
    condition: 'sunny', // sunny, cloudy, rainy, stormy
    humidity: 65,
    windSpeed: 12
  },
  forecast: [
    { day: 'Monday', high: 25, low: 18, condition: 'sunny' },
    { day: 'Tuesday', high: 23, low: 16, condition: 'cloudy' },
    { day: 'Wednesday', high: 20, low: 14, condition: 'rainy' },
    { day: 'Thursday', high: 24, low: 17, condition: 'sunny' },
    { day: 'Friday', high: 21, low: 15, condition: 'stormy' }
  ]
};

function WeatherDashboard() {
  const [unit, setUnit] = useState('celsius'); // celsius or fahrenheit
  const [selectedDay, setSelectedDay] = useState(null);

  // Your implementation here
  return (
    <div className="weather-dashboard">
      {/* Implement weather dashboard */}
    </div>
  );
}
```

<details>
<summary>🔍 Click to see solution</summary>

```jsx
import React, { useState } from 'react';
import './WeatherDashboard.css';

const weatherData = {
  current: {
    temperature: 22,
    condition: 'sunny',
    humidity: 65,
    windSpeed: 12
  },
  forecast: [
    { day: 'Monday', high: 25, low: 18, condition: 'sunny' },
    { day: 'Tuesday', high: 23, low: 16, condition: 'cloudy' },
    { day: 'Wednesday', high: 20, low: 14, condition: 'rainy' },
    { day: 'Thursday', high: 24, low: 17, condition: 'sunny' },
    { day: 'Friday', high: 21, low: 15, condition: 'stormy' }
  ]
};

function WeatherDashboard() {
  const [unit, setUnit] = useState('celsius');
  const [selectedDay, setSelectedDay] = useState(null);

  // Helper functions
  const convertTemp = (temp) => {
    if (unit === 'fahrenheit') {
      return Math.round((temp * 9/5) + 32);
    }
    return temp;
  };

  const getWeatherIcon = (condition) => {
    const icons = {
      sunny: '☀️',
      cloudy: '☁️',
      rainy: '🌧️',
      stormy: '⛈️'
    };
    return icons[condition] || '🌤️';
  };

  const getTemperatureColor = (temp) => {
    if (temp >= 25) return '#ff6b6b'; // Hot - Red
    if (temp >= 20) return '#feca57'; // Warm - Orange  
    if (temp >= 15) return '#48dbfb'; // Cool - Light Blue
    return '#0abde3'; // Cold - Blue
  };

  const getConditionMessage = (condition) => {
    switch (condition) {
      case 'sunny':
        return "Perfect day for outdoor activities!";
      case 'cloudy':
        return "Partly cloudy, still nice outside.";
      case 'rainy':
        return "Don't forget your umbrella!";
      case 'stormy':
        return "Stay indoors, it's stormy out there.";
      default:
        return "Have a great day!";
    }
  };

  return (
    <div className="weather-dashboard">
      <header className="dashboard-header">
        <h1>Weather Dashboard</h1>
        <button 
          onClick={() => setUnit(unit === 'celsius' ? 'fahrenheit' : 'celsius')}
          className="unit-toggle"
        >
          Switch to °{unit === 'celsius' ? 'F' : 'C'}
        </button>
      </header>

      {/* Current Weather Card */}
      <div 
        className="current-weather"
        style={{
          backgroundColor: getTemperatureColor(weatherData.current.temperature),
          color: 'white'
        }}
      >
        <div className="weather-icon">
          {getWeatherIcon(weatherData.current.condition)}
        </div>
        
        <div className="temperature">
          <span className="temp-value">
            {convertTemp(weatherData.current.temperature)}
          </span>
          <span className="temp-unit">°{unit === 'celsius' ? 'C' : 'F'}</span>
        </div>
        
        <div className="condition">
          {weatherData.current.condition.charAt(0).toUpperCase() + 
           weatherData.current.condition.slice(1)}
        </div>
        
        <div className="condition-message">
          {getConditionMessage(weatherData.current.condition)}
        </div>

        <div className="weather-details">
          <div className="detail">
            <span>Humidity: {weatherData.current.humidity}%</span>
          </div>
          <div className="detail">
            <span>Wind: {weatherData.current.windSpeed} km/h</span>
          </div>
        </div>
      </div>

      {/* 5-Day Forecast */}
      <div className="forecast">
        <h2>5-Day Forecast</h2>
        <div className="forecast-grid">
          {weatherData.forecast.map((day, index) => (
            <div 
              key={day.day}
              className={`forecast-card ${selectedDay === index ? 'selected' : ''}`}
              onClick={() => setSelectedDay(selectedDay === index ? null : index)}
            >
              <div className="forecast-day">{day.day}</div>
              <div className="forecast-icon">
                {getWeatherIcon(day.condition)}
              </div>
              <div className="forecast-temps">
                <span className="high" style={{ color: getTemperatureColor(day.high) }}>
                  {convertTemp(day.high)}°
                </span>
                <span className="low" style={{ color: getTemperatureColor(day.low) }}>
                  {convertTemp(day.low)}°
                </span>
              </div>
              
              {/* Detailed view when selected */}
              {selectedDay === index && (
                <div className="forecast-details">
                  <p>{day.condition.charAt(0).toUpperCase() + day.condition.slice(1)}</p>
                  <p>{getConditionMessage(day.condition)}</p>
                </div>
              )}
            </div>
          ))}
        </div>
      </div>

      {/* Temperature Analysis */}
      <div className="temperature-analysis">
        <h2>Temperature Analysis</h2>
        <div className="analysis-stats">
          <div className="stat">
            <span className="stat-label">Average High:</span>
            <span className="stat-value">
              {Math.round(
                weatherData.forecast.reduce((sum, day) => sum + day.high, 0) / 
                weatherData.forecast.length
              )}°{unit === 'celsius' ? 'C' : 'F'}
            </span>
          </div>
          
          <div className="stat">
            <span className="stat-label">Warmest Day:</span>
            <span className="stat-value">
              {weatherData.forecast.reduce((warmest, day) => 
                day.high > warmest.high ? day : warmest
              ).day}
            </span>
          </div>
          
          <div className="stat">
            <span className="stat-label">Coolest Day:</span>
            <span className="stat-value">
              {weatherData.forecast.reduce((coolest, day) => 
                day.low < coolest.low ? day : coolest
              ).day}
            </span>
          </div>
        </div>
      </div>

      {/* Conditions Summary */}
      <div className="conditions-summary">
        <h2>Week Summary</h2>
        {['sunny', 'cloudy', 'rainy', 'stormy'].map(condition => {
          const count = weatherData.forecast.filter(day => day.condition === condition).length;
          return count > 0 && (
            <div key={condition} className="condition-summary">
              <span className="summary-icon">{getWeatherIcon(condition)}</span>
              <span className="summary-text">
                {count} {condition} day{count > 1 ? 's' : ''}
              </span>
            </div>
          );
        })}
      </div>
    </div>
  );
}

export default WeatherDashboard;
```

**CSS (WeatherDashboard.css):**
```css
.weather-dashboard {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Arial', sans-serif;
}

.dashboard-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
}

.unit-toggle {
  padding: 10px 20px;
  background: #3498db;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: background 0.3s;
}

.unit-toggle:hover {
  background: #2980b9;
}

.current-weather {
  text-align: center;
  padding: 40px;
  border-radius: 20px;
  margin-bottom: 30px;
  box-shadow: 0 8px 32px rgba(0,0,0,0.1);
}

.weather-icon {
  font-size: 4rem;
  margin-bottom: 20px;
}

.temperature {
  margin-bottom: 10px;
}

.temp-value {
  font-size: 4rem;
  font-weight: bold;
}

.temp-unit {
  font-size: 2rem;
  opacity: 0.8;
}

.condition {
  font-size: 1.5rem;
  margin-bottom: 10px;
  font-weight: 500;
}

.condition-message {
  font-size: 1.1rem;
  opacity: 0.9;
  margin-bottom: 20px;
}

.weather-details {
  display: flex;
  justify-content: center;
  gap: 30px;
}

.forecast {
  margin-bottom: 30px;
}

.forecast h2 {
  text-align: center;
  margin-bottom: 20px;
  color: #2c3e50;
}

.forecast-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
}

.forecast-card {
  background: white;
  border-radius: 15px;
  padding: 20px;
  text-align: center;
  box-shadow: 0 4px 16px rgba(0,0,0,0.1);
  cursor: pointer;
  transition: all 0.3s ease;
}

.forecast-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(0,0,0,0.15);
}

.forecast-card.selected {
  border: 2px solid #3498db;
  transform: translateY(-5px);
}

.forecast-day {
  font-weight: bold;
  margin-bottom: 10px;
  color: #2c3e50;
}

.forecast-icon {
  font-size: 2rem;
  margin-bottom: 10px;
}

.forecast-temps {
  display: flex;
  justify-content: space-around;
  font-weight: bold;
  margin-bottom: 10px;
}

.forecast-details {
  border-top: 1px solid #ecf0f1;
  padding-top: 15px;
  margin-top: 15px;
  color: #7f8c8d;
}

.temperature-analysis,
.conditions-summary {
  background: white;
  border-radius: 15px;
  padding: 25px;
  margin-bottom: 20px;
  box-shadow: 0 4px 16px rgba(0,0,0,0.1);
}

.analysis-stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
}

.stat {
  text-align: center;
  padding: 20px;
  background: #f8f9fa;
  border-radius: 10px;
}

.stat-label {
  display: block;
  color: #7f8c8d;
  margin-bottom: 10px;
}

.stat-value {
  font-size: 1.5rem;
  font-weight: bold;
  color: #2c3e50;
}

.condition-summary {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 10px;
  margin-bottom: 10px;
  background: #f8f9fa;
  border-radius: 10px;
}

.summary-icon {
  font-size: 1.5rem;
}

.summary-text {
  font-weight: 500;
  color: #2c3e50;
}
```
</details>

---

## ✅ Self-Assessment Quiz

### Question 1
What's wrong with this JSX code?
```jsx
function Component() {
  return (
    <h1>Title</h1>
    <p>Content</p>
  );
}
```

<details>
<summary>Answer</summary>
JSX requires a single root element. You need to wrap multiple elements in a div or React Fragment:
```jsx
return (
  <>
    <h1>Title</h1>
    <p>Content</p>
  </>
);
```
</details>

### Question 2
Which approach is better for conditional rendering and why?
```jsx
// Option A
{user && <div>Welcome {user.name}</div>}

// Option B  
{user ? <div>Welcome {user.name}</div> : null}
```

<details>
<summary>Answer</summary>
Option B is generally safer. Option A can render `false` or `0` if user is falsy but not null/undefined. Option B is more explicit about rendering nothing when the condition isn't met.
</details>

### Question 3
What's the problem with using array index as a key?
```jsx
{items.map((item, index) => <div key={index}>{item.name}</div>)}
```

<details>
<summary>Answer</summary>
Using index as key can cause performance issues and bugs when the list order changes. React may not properly update components, leading to incorrect state preservation or poor performance. Always use stable, unique identifiers when possible.
</details>

---

## 🚀 Mini-Project: Interactive Product Gallery

Create a product gallery with:

1. **Filter buttons** (All, Electronics, Clothing, Books)
2. **Search functionality**
3. **Grid/List view toggle**
4. **Sort options** (Name, Price, Rating)
5. **Product cards** with conditional styling

**Requirements:**
- Use all JSX patterns learned
- Implement proper key usage
- Add conditional styling
- Include complex expressions for calculations

**Bonus Features:**
- Add to favorites functionality
- Price range filter
- Responsive design

---

## 📝 Key Takeaways

**JSX Mastery:**
- ✅ JSX is JavaScript, not a template language
- ✅ Single root element rule (or use fragments)
- ✅ className and htmlFor instead of class and for
- ✅ Expressions go in curly braces {}

**Conditional Rendering:**
- ✅ Use logical AND for simple conditions
- ✅ Use ternary for either/or scenarios
- ✅ Use functions for complex logic
- ✅ Consider performance implications

**Lists and Keys:**
- ✅ map() replaces *ngFor
- ✅ Keys are crucial for performance
- ✅ Use stable, unique identifiers
- ✅ Avoid array index when possible

**Styling Strategies:**
- ✅ CSS classes with className
- ✅ Inline styles for dynamic values
- ✅ CSS Modules for component isolation
- ✅ Styled Components for CSS-in-JS

---

## 🔄 What's Next?

In **Module 3: Components and Composition**, you'll learn:
- Building reusable component libraries
- Component composition patterns
- Higher-order components and render props
- Component design principles

**Before proceeding:**
- ✅ Master all conditional rendering patterns
- ✅ Practice list rendering with proper keys
- ✅ Experiment with different styling approaches
- ✅ Complete the product gallery project

Remember: JSX is your new superpower - it combines the best of JavaScript logic with HTML-like syntax! 🎨✨