# Module 6: Events and Forms
## Building Interactive User Interfaces

**Estimated Time:** 4-5 hours  
**Difficulty:** Intermediate  
**Prerequisites:** Modules 1-5 completed, State management understanding

---

## 🎯 Learning Objectives

By the end of this module, you will:

- ✅ Master React event handling patterns
- ✅ Build controlled and uncontrolled forms
- ✅ Implement form validation strategies
- ✅ Create reusable form components
- ✅ Handle file uploads and complex inputs
- ✅ Build custom form hooks
- ✅ Optimize form performance

---

## 🖱️ Event Handling: Angular vs React

### Angular Event Binding

```typescript
// Angular: Template-based event binding
@Component({
  template: `
    <div>
      <button (click)="handleClick($event)">Click me</button>
      <input (input)="handleInput($event)" [(ngModel)]="inputValue">
      <form (submit)="handleSubmit($event)">
        <input [(ngModel)]="formData.name" name="name">
        <button type="submit">Submit</button>
      </form>
    </div>
  `
})
export class MyComponent {
  inputValue = '';
  formData = { name: '' };

  handleClick(event: Event) {
    event.preventDefault();
    console.log('Button clicked');
  }

  handleInput(event: Event) {
    const target = event.target as HTMLInputElement;
    console.log('Input:', target.value);
  }

  handleSubmit(event: Event) {
    event.preventDefault();
    console.log('Form submitted:', this.formData);
  }
}
```

### React Event Handling

```jsx
// React: JSX-based event handling
function MyComponent() {
  const [inputValue, setInputValue] = useState('');
  const [formData, setFormData] = useState({ name: '' });

  const handleClick = (event) => {
    event.preventDefault();
    console.log('Button clicked');
  };

  const handleInput = (event) => {
    const value = event.target.value;
    setInputValue(value);
    console.log('Input:', value);
  };

  const handleSubmit = (event) => {
    event.preventDefault();
    console.log('Form submitted:', formData);
  };

  return (
    <div>
      <button onClick={handleClick}>Click me</button>
      <input 
        value={inputValue}
        onChange={handleInput}
      />
      <form onSubmit={handleSubmit}>
        <input 
          value={formData.name}
          onChange={(e) => setFormData(prev => ({ ...prev, name: e.target.value }))}
          name="name"
        />
        <button type="submit">Submit</button>
      </form>
    </div>
  );
}
```

**Key Differences:**
- React uses **SyntheticEvent** objects
- Event handlers are **camelCase** (onClick, onChange)
- **Controlled components** pattern for form inputs
- Events are **automatically bound** to component instance

---

## ⚡ React Event System

### SyntheticEvent Wrapper

```jsx
function EventExample() {
  const handleEvent = (event) => {
    // SyntheticEvent provides cross-browser compatibility
    console.log('Event type:', event.type);
    console.log('Target element:', event.target);
    console.log('Current target:', event.currentTarget);
    console.log('Native event:', event.nativeEvent);
    
    // Prevent default behavior
    event.preventDefault();
    
    // Stop event propagation
    event.stopPropagation();
  };

  return (
    <div onClick={handleEvent}>
      <button onClick={handleEvent}>Click me</button>
    </div>
  );
}
```

### Event Handler Patterns

```jsx
function EventPatterns() {
  const [message, setMessage] = useState('');

  // Basic event handler
  const handleBasicClick = () => {
    setMessage('Basic click handled');
  };

  // Event handler with parameters
  const handleParameterizedClick = (customMessage) => {
    setMessage(customMessage);
  };

  // Event handler with event object
  const handleEventClick = (event) => {
    setMessage(`Clicked ${event.target.tagName}`);
  };

  // Combined event and parameters
  const handleCombinedClick = (customMessage, event) => {
    event.preventDefault();
    setMessage(`${customMessage} from ${event.target.tagName}`);
  };

  return (
    <div>
      <p>{message}</p>
      
      {/* Basic handler */}
      <button onClick={handleBasicClick}>
        Basic Click
      </button>
      
      {/* Handler with parameters */}
      <button onClick={() => handleParameterizedClick('Parameterized click')}>
        Parameterized Click
      </button>
      
      {/* Handler with event */}
      <button onClick={handleEventClick}>
        Event Click
      </button>
      
      {/* Combined */}
      <button onClick={(e) => handleCombinedClick('Combined', e)}>
        Combined Click
      </button>
    </div>
  );
}
```

### Event Delegation and Performance

```jsx
// ❌ Avoid creating handlers in render
function BadEventExample({ items }) {
  return (
    <div>
      {items.map(item => (
        <button 
          key={item.id} 
          onClick={() => console.log(item.id)} // New function each render!
        >
          {item.name}
        </button>
      ))}
    </div>
  );
}

// ✅ Use event delegation or memoized handlers
function GoodEventExample({ items, onItemClick }) {
  const handleClick = useCallback((event) => {
    const itemId = event.target.dataset.itemId;
    onItemClick(itemId);
  }, [onItemClick]);

  return (
    <div onClick={handleClick}>
      {items.map(item => (
        <button 
          key={item.id} 
          data-item-id={item.id}
        >
          {item.name}
        </button>
      ))}
    </div>
  );
}

// Alternative: Memoized individual handlers
function MemoizedEventExample({ items, onItemClick }) {
  return (
    <div>
      {items.map(item => (
        <MemoizedButton 
          key={item.id} 
          item={item} 
          onClick={onItemClick} 
        />
      ))}
    </div>
  );
}

const MemoizedButton = memo(({ item, onClick }) => {
  const handleClick = useCallback(() => {
    onClick(item.id);
  }, [item.id, onClick]);

  return <button onClick={handleClick}>{item.name}</button>;
});
```

---

## 📝 Controlled vs Uncontrolled Components

### Controlled Components (Recommended)

```jsx
function ControlledForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    age: '',
    country: '',
    interests: [],
    newsletter: false
  });

  const handleInputChange = (field) => (event) => {
    const value = event.target.type === 'checkbox' 
      ? event.target.checked 
      : event.target.value;
    
    setFormData(prev => ({ ...prev, [field]: value }));
  };

  const handleInterestChange = (interest) => {
    setFormData(prev => ({
      ...prev,
      interests: prev.interests.includes(interest)
        ? prev.interests.filter(i => i !== interest)
        : [...prev.interests, interest]
    }));
  };

  const handleSubmit = (event) => {
    event.preventDefault();
    console.log('Form submitted:', formData);
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label>Name:</label>
        <input
          type="text"
          value={formData.name}
          onChange={handleInputChange('name')}
          required
        />
      </div>

      <div>
        <label>Email:</label>
        <input
          type="email"
          value={formData.email}
          onChange={handleInputChange('email')}
          required
        />
      </div>

      <div>
        <label>Age:</label>
        <input
          type="number"
          value={formData.age}
          onChange={handleInputChange('age')}
        />
      </div>

      <div>
        <label>Country:</label>
        <select 
          value={formData.country} 
          onChange={handleInputChange('country')}
        >
          <option value="">Select a country</option>
          <option value="us">United States</option>
          <option value="uk">United Kingdom</option>
          <option value="ca">Canada</option>
        </select>
      </div>

      <div>
        <label>Interests:</label>
        {['Technology', 'Sports', 'Music', 'Travel'].map(interest => (
          <label key={interest}>
            <input
              type="checkbox"
              checked={formData.interests.includes(interest)}
              onChange={() => handleInterestChange(interest)}
            />
            {interest}
          </label>
        ))}
      </div>

      <div>
        <label>
          <input
            type="checkbox"
            checked={formData.newsletter}
            onChange={handleInputChange('newsletter')}
          />
          Subscribe to newsletter
        </label>
      </div>

      <button type="submit">Submit</button>
    </form>
  );
}
```

### Uncontrolled Components (Use Sparingly)

```jsx
function UncontrolledForm() {
  const nameRef = useRef();
  const emailRef = useRef();
  const fileRef = useRef();

  const handleSubmit = (event) => {
    event.preventDefault();
    
    const formData = {
      name: nameRef.current.value,
      email: emailRef.current.value,
      file: fileRef.current.files[0]
    };
    
    console.log('Form submitted:', formData);
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label>Name:</label>
        <input
          ref={nameRef}
          type="text"
          defaultValue="John Doe"
          required
        />
      </div>

      <div>
        <label>Email:</label>
        <input
          ref={emailRef}
          type="email"
          required
        />
      </div>

      <div>
        <label>File:</label>
        <input
          ref={fileRef}
          type="file"
        />
      </div>

      <button type="submit">Submit</button>
    </form>
  );
}
```

---

## ✅ Form Validation Strategies

### Basic Validation with useState

```jsx
function ValidatedForm() {
  const [formData, setFormData] = useState({
    username: '',
    email: '',
    password: '',
    confirmPassword: ''
  });
  
  const [errors, setErrors] = useState({});
  const [touched, setTouched] = useState({});

  const validateField = (field, value) => {
    switch (field) {
      case 'username':
        if (!value) return 'Username is required';
        if (value.length < 3) return 'Username must be at least 3 characters';
        if (!/^[a-zA-Z0-9_]+$/.test(value)) return 'Username can only contain letters, numbers, and underscores';
        return '';
      
      case 'email':
        if (!value) return 'Email is required';
        if (!/\S+@\S+\.\S+/.test(value)) return 'Email is invalid';
        return '';
      
      case 'password':
        if (!value) return 'Password is required';
        if (value.length < 8) return 'Password must be at least 8 characters';
        if (!/(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/.test(value)) {
          return 'Password must contain at least one uppercase letter, one lowercase letter, and one number';
        }
        return '';
      
      case 'confirmPassword':
        if (!value) return 'Please confirm your password';
        if (value !== formData.password) return 'Passwords do not match';
        return '';
      
      default:
        return '';
    }
  };

  const handleInputChange = (field) => (event) => {
    const value = event.target.value;
    setFormData(prev => ({ ...prev, [field]: value }));
    
    // Validate on change if field has been touched
    if (touched[field]) {
      const error = validateField(field, value);
      setErrors(prev => ({ ...prev, [field]: error }));
    }
  };

  const handleBlur = (field) => () => {
    setTouched(prev => ({ ...prev, [field]: true }));
    const error = validateField(field, formData[field]);
    setErrors(prev => ({ ...prev, [field]: error }));
  };

  const handleSubmit = (event) => {
    event.preventDefault();
    
    // Validate all fields
    const newErrors = {};
    Object.keys(formData).forEach(field => {
      const error = validateField(field, formData[field]);
      if (error) newErrors[field] = error;
    });
    
    setErrors(newErrors);
    setTouched(Object.keys(formData).reduce((acc, field) => {
      acc[field] = true;
      return acc;
    }, {}));
    
    if (Object.keys(newErrors).length === 0) {
      console.log('Form is valid:', formData);
      // Submit form
    }
  };

  return (
    <form onSubmit={handleSubmit} noValidate>
      <div className="form-field">
        <label>Username:</label>
        <input
          type="text"
          value={formData.username}
          onChange={handleInputChange('username')}
          onBlur={handleBlur('username')}
          className={errors.username ? 'error' : ''}
        />
        {touched.username && errors.username && (
          <span className="error-message">{errors.username}</span>
        )}
      </div>

      <div className="form-field">
        <label>Email:</label>
        <input
          type="email"
          value={formData.email}
          onChange={handleInputChange('email')}
          onBlur={handleBlur('email')}
          className={errors.email ? 'error' : ''}
        />
        {touched.email && errors.email && (
          <span className="error-message">{errors.email}</span>
        )}
      </div>

      <div className="form-field">
        <label>Password:</label>
        <input
          type="password"
          value={formData.password}
          onChange={handleInputChange('password')}
          onBlur={handleBlur('password')}
          className={errors.password ? 'error' : ''}
        />
        {touched.password && errors.password && (
          <span className="error-message">{errors.password}</span>
        )}
      </div>

      <div className="form-field">
        <label>Confirm Password:</label>
        <input
          type="password"
          value={formData.confirmPassword}
          onChange={handleInputChange('confirmPassword')}
          onBlur={handleBlur('confirmPassword')}
          className={errors.confirmPassword ? 'error' : ''}
        />
        {touched.confirmPassword && errors.confirmPassword && (
          <span className="error-message">{errors.confirmPassword}</span>
        )}
      </div>

      <button type="submit">Register</button>
    </form>
  );
}
```

### Custom useForm Hook

```jsx
// Custom hook for form handling
function useForm(initialValues, validationRules) {
  const [values, setValues] = useState(initialValues);
  const [errors, setErrors] = useState({});
  const [touched, setTouched] = useState({});
  const [isSubmitting, setIsSubmitting] = useState(false);

  const validate = useCallback((fieldName, value) => {
    const rules = validationRules[fieldName];
    if (!rules) return '';

    for (const rule of rules) {
      const error = rule(value, values);
      if (error) return error;
    }
    return '';
  }, [validationRules, values]);

  const handleChange = (fieldName) => (event) => {
    const value = event.target.type === 'checkbox' 
      ? event.target.checked 
      : event.target.value;
    
    setValues(prev => ({ ...prev, [fieldName]: value }));
    
    if (touched[fieldName]) {
      const error = validate(fieldName, value);
      setErrors(prev => ({ ...prev, [fieldName]: error }));
    }
  };

  const handleBlur = (fieldName) => () => {
    setTouched(prev => ({ ...prev, [fieldName]: true }));
    const error = validate(fieldName, values[fieldName]);
    setErrors(prev => ({ ...prev, [fieldName]: error }));
  };

  const handleSubmit = (onSubmit) => async (event) => {
    event.preventDefault();
    setIsSubmitting(true);
    
    // Validate all fields
    const newErrors = {};
    const newTouched = {};
    
    Object.keys(values).forEach(fieldName => {
      newTouched[fieldName] = true;
      const error = validate(fieldName, values[fieldName]);
      if (error) newErrors[fieldName] = error;
    });
    
    setTouched(newTouched);
    setErrors(newErrors);
    
    if (Object.keys(newErrors).length === 0) {
      try {
        await onSubmit(values);
      } catch (error) {
        console.error('Form submission error:', error);
      }
    }
    
    setIsSubmitting(false);
  };

  const reset = () => {
    setValues(initialValues);
    setErrors({});
    setTouched({});
    setIsSubmitting(false);
  };

  return {
    values,
    errors,
    touched,
    isSubmitting,
    handleChange,
    handleBlur,
    handleSubmit,
    reset
  };
}

// Validation rules
const required = (message = 'This field is required') => (value) => {
  return value ? '' : message;
};

const minLength = (min, message) => (value) => {
  return value && value.length >= min ? '' : message || `Must be at least ${min} characters`;
};

const email = (message = 'Invalid email address') => (value) => {
  return /\S+@\S+\.\S+/.test(value) ? '' : message;
};

const matchField = (fieldName, message) => (value, allValues) => {
  return value === allValues[fieldName] ? '' : message || `Must match ${fieldName}`;
};

// Usage
function RegistrationForm() {
  const validationRules = {
    username: [required(), minLength(3)],
    email: [required(), email()],
    password: [required(), minLength(8)],
    confirmPassword: [required(), matchField('password', 'Passwords must match')]
  };

  const {
    values,
    errors,
    touched,
    isSubmitting,
    handleChange,
    handleBlur,
    handleSubmit,
    reset
  } = useForm(
    { username: '', email: '', password: '', confirmPassword: '' },
    validationRules
  );

  const onSubmit = async (formData) => {
    // Simulate API call
    await new Promise(resolve => setTimeout(resolve, 1000));
    console.log('Registration successful:', formData);
    reset();
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <FormField
        label="Username"
        name="username"
        value={values.username}
        onChange={handleChange('username')}
        onBlur={handleBlur('username')}
        error={touched.username ? errors.username : ''}
      />
      
      <FormField
        label="Email"
        name="email"
        type="email"
        value={values.email}
        onChange={handleChange('email')}
        onBlur={handleBlur('email')}
        error={touched.email ? errors.email : ''}
      />
      
      <FormField
        label="Password"
        name="password"
        type="password"
        value={values.password}
        onChange={handleChange('password')}
        onBlur={handleBlur('password')}
        error={touched.password ? errors.password : ''}
      />
      
      <FormField
        label="Confirm Password"
        name="confirmPassword"
        type="password"
        value={values.confirmPassword}
        onChange={handleChange('confirmPassword')}
        onBlur={handleBlur('confirmPassword')}
        error={touched.confirmPassword ? errors.confirmPassword : ''}
      />
      
      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Registering...' : 'Register'}
      </button>
    </form>
  );
}

// Reusable FormField component
function FormField({ label, error, ...inputProps }) {
  return (
    <div className="form-field">
      <label>{label}:</label>
      <input
        {...inputProps}
        className={error ? 'error' : ''}
      />
      {error && <span className="error-message">{error}</span>}
    </div>
  );
}
```

---

## 📁 File Upload Handling

```jsx
function FileUploadForm() {
  const [files, setFiles] = useState([]);
  const [uploading, setUploading] = useState(false);
  const [uploadProgress, setUploadProgress] = useState({});

  const handleFileChange = (event) => {
    const selectedFiles = Array.from(event.target.files);
    setFiles(prev => [...prev, ...selectedFiles]);
  };

  const handleDrop = (event) => {
    event.preventDefault();
    const droppedFiles = Array.from(event.dataTransfer.files);
    setFiles(prev => [...prev, ...droppedFiles]);
  };

  const handleDragOver = (event) => {
    event.preventDefault();
  };

  const removeFile = (index) => {
    setFiles(prev => prev.filter((_, i) => i !== index));
  };

  const uploadFile = async (file, index) => {
    const formData = new FormData();
    formData.append('file', file);

    try {
      const response = await fetch('/api/upload', {
        method: 'POST',
        body: formData,
        onUploadProgress: (progressEvent) => {
          const progress = Math.round(
            (progressEvent.loaded * 100) / progressEvent.total
          );
          setUploadProgress(prev => ({ ...prev, [index]: progress }));
        }
      });

      if (response.ok) {
        console.log(`${file.name} uploaded successfully`);
      }
    } catch (error) {
      console.error(`Error uploading ${file.name}:`, error);
    }
  };

  const handleUpload = async () => {
    setUploading(true);
    
    const uploadPromises = files.map((file, index) => 
      uploadFile(file, index)
    );
    
    await Promise.all(uploadPromises);
    
    setUploading(false);
    setFiles([]);
    setUploadProgress({});
  };

  return (
    <div className="file-upload">
      <div
        className="drop-zone"
        onDrop={handleDrop}
        onDragOver={handleDragOver}
      >
        <p>Drag and drop files here or</p>
        <input
          type="file"
          multiple
          onChange={handleFileChange}
          style={{ display: 'none' }}
          id="file-input"
        />
        <label htmlFor="file-input" className="file-input-label">
          Choose Files
        </label>
      </div>

      {files.length > 0 && (
        <div className="file-list">
          <h3>Selected Files:</h3>
          {files.map((file, index) => (
            <div key={index} className="file-item">
              <span>{file.name}</span>
              <span>({(file.size / 1024 / 1024).toFixed(2)} MB)</span>
              {uploadProgress[index] && (
                <div className="progress-bar">
                  <div 
                    className="progress" 
                    style={{ width: `${uploadProgress[index]}%` }}
                  >
                    {uploadProgress[index]}%
                  </div>
                </div>
              )}
              <button onClick={() => removeFile(index)}>Remove</button>
            </div>
          ))}
          
          <button 
            onClick={handleUpload} 
            disabled={uploading || files.length === 0}
          >
            {uploading ? 'Uploading...' : 'Upload Files'}
          </button>
        </div>
      )}
    </div>
  );
}
```

---

## 🚀 Mini-Project: Dynamic Survey Builder

Build a survey creation and completion system:

### Features:
1. **Question Types:** Text, Multiple Choice, Checkboxes, Rating, Date
2. **Dynamic Question Addition/Removal**
3. **Conditional Logic** (show questions based on answers)
4. **Form Validation** with custom rules
5. **Progress Tracking**
6. **Data Export** functionality
7. **Response Analytics**

### Requirements:
- Use controlled components throughout
- Implement comprehensive validation
- Handle complex nested state
- Add drag-and-drop reordering
- Include file upload questions

---

## 📝 Key Takeaways

**Event Handling:**
- ✅ React uses SyntheticEvent for cross-browser compatibility
- ✅ Avoid creating handlers in render for performance
- ✅ Use event delegation for large lists
- ✅ Event handlers are automatically bound in functional components

**Form Management:**
- ✅ Prefer controlled components for better control
- ✅ Use uncontrolled components sparingly (mainly for files)
- ✅ Implement validation at field and form levels
- ✅ Create reusable form hooks and components

**Best Practices:**
- ✅ Validate on blur and change for good UX
- ✅ Show errors only after user interaction
- ✅ Handle async operations with loading states
- ✅ Use proper accessibility attributes

---

## 🔄 What's Next?

In **Module 7: useEffect and Lifecycle**, you'll learn:
- Component lifecycle in functional components
- Side effect management with useEffect
- Data fetching patterns
- Cleanup and memory leak prevention

**Before proceeding:**
- ✅ Master controlled component patterns
- ✅ Build complex forms with validation
- ✅ Practice file upload handling
- ✅ Complete the survey builder project

Forms are the backbone of user interaction - make them smooth and reliable! 📝✨