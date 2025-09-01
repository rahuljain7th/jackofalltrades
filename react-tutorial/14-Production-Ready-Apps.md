# Module 14: Production Ready Apps

## Learning Objectives
By the end of this module, you will understand:
- Production deployment strategies and considerations
- Environment configuration and secrets management
- Error handling and monitoring in production
- Security best practices for React applications
- Performance monitoring and analytics
- CI/CD pipelines for React apps
- Infrastructure as Code and scaling strategies

## Angular vs React: Production Considerations

### Angular Production Features
```typescript
// Angular: Built-in production optimizations
ng build --prod
// - Ahead-of-Time (AOT) compilation
// - Tree shaking
// - Minification
// - Bundle optimization

// Angular: Environment configuration
export const environment = {
  production: true,
  apiUrl: 'https://api.production.com',
  enableAnalytics: true
};

// Angular: Error handling
export class GlobalErrorHandler implements ErrorHandler {
  handleError(error: any): void {
    console.error('Global error:', error);
    // Send to monitoring service
  }
}
```

### React Production Setup
```jsx
// React: Production build optimization
npm run build
// - Code splitting
// - Tree shaking via webpack
// - Minification and compression
// - Asset optimization

// React: Environment variables
const API_URL = process.env.REACT_APP_API_URL;
const ENABLE_ANALYTICS = process.env.REACT_APP_ENABLE_ANALYTICS === 'true';

// React: Error boundaries for production
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }
  
  static getDerivedStateFromError(error) {
    return { hasError: true };
  }
  
  componentDidCatch(error, errorInfo) {
    // Log to monitoring service
    console.error('Error caught by boundary:', error, errorInfo);
  }
  
  render() {
    if (this.state.hasError) {
      return <FallbackComponent />;
    }
    return this.props.children;
  }
}
```

## Environment Configuration

### Environment Variables Setup
```bash
# .env.development
REACT_APP_API_URL=http://localhost:3001/api
REACT_APP_ENVIRONMENT=development
REACT_APP_ENABLE_ANALYTICS=false
REACT_APP_LOG_LEVEL=debug

# .env.staging
REACT_APP_API_URL=https://api.staging.myapp.com
REACT_APP_ENVIRONMENT=staging
REACT_APP_ENABLE_ANALYTICS=true
REACT_APP_LOG_LEVEL=warn

# .env.production
REACT_APP_API_URL=https://api.myapp.com
REACT_APP_ENVIRONMENT=production
REACT_APP_ENABLE_ANALYTICS=true
REACT_APP_LOG_LEVEL=error
```

### Configuration Management
```jsx
// src/config/index.js
const config = {
  apiUrl: process.env.REACT_APP_API_URL || 'http://localhost:3001/api',
  environment: process.env.REACT_APP_ENVIRONMENT || 'development',
  enableAnalytics: process.env.REACT_APP_ENABLE_ANALYTICS === 'true',
  logLevel: process.env.REACT_APP_LOG_LEVEL || 'info',
  
  // Feature flags
  features: {
    newDashboard: process.env.REACT_APP_FEATURE_NEW_DASHBOARD === 'true',
    betaFeatures: process.env.REACT_APP_FEATURE_BETA === 'true',
    maintenance: process.env.REACT_APP_MAINTENANCE_MODE === 'true'
  },
  
  // Third-party service keys
  analytics: {
    googleAnalytics: process.env.REACT_APP_GA_TRACKING_ID,
    mixpanel: process.env.REACT_APP_MIXPANEL_TOKEN
  },
  
  // Application settings
  app: {
    name: process.env.REACT_APP_NAME || 'My React App',
    version: process.env.REACT_APP_VERSION || '1.0.0',
    supportEmail: process.env.REACT_APP_SUPPORT_EMAIL || 'support@myapp.com'
  }
};

export default config;

// src/hooks/useConfig.js
import { useContext, createContext } from 'react';
import config from '../config';

const ConfigContext = createContext(config);

export function ConfigProvider({ children }) {
  return (
    <ConfigContext.Provider value={config}>
      {children}
    </ConfigContext.Provider>
  );
}

export function useConfig() {
  return useContext(ConfigContext);
}
```

### Feature Flags Implementation
```jsx
// src/components/FeatureFlag.jsx
import { useConfig } from '../hooks/useConfig';

function FeatureFlag({ feature, children, fallback = null }) {
  const config = useConfig();
  
  const isEnabled = config.features[feature];
  
  if (!isEnabled) {
    return fallback;
  }
  
  return children;
}

// Usage
function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>
      <FeatureFlag 
        feature="newDashboard"
        fallback={<OldDashboard />}
      >
        <NewDashboard />
      </FeatureFlag>
    </div>
  );
}
```

## Error Handling and Monitoring

### Comprehensive Error Boundary
```jsx
// src/components/ErrorBoundary.jsx
import React from 'react';
import { logError } from '../services/monitoring';

class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      hasError: false,
      error: null,
      errorInfo: null,
      eventId: null
    };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true };
  }

  componentDidCatch(error, errorInfo) {
    const errorDetails = {
      error: error.toString(),
      errorInfo,
      url: window.location.href,
      userAgent: navigator.userAgent,
      timestamp: new Date().toISOString(),
      userId: this.props.userId,
      componentStack: errorInfo.componentStack
    };

    // Log to monitoring service
    const eventId = logError(errorDetails);
    
    this.setState({
      error,
      errorInfo,
      eventId
    });
  }

  handleReload = () => {
    window.location.reload();
  };

  handleReportIssue = () => {
    const { error, errorInfo, eventId } = this.state;
    const subject = encodeURIComponent(`Error Report - ${error?.message || 'Unknown Error'}`);
    const body = encodeURIComponent(`
      Error ID: ${eventId}
      Error: ${error?.toString()}
      Component Stack: ${errorInfo?.componentStack}
      URL: ${window.location.href}
      Time: ${new Date().toISOString()}
    `);
    
    window.open(`mailto:support@myapp.com?subject=${subject}&body=${body}`);
  };

  render() {
    if (this.state.hasError) {
      if (this.props.fallback) {
        return this.props.fallback;
      }

      return (
        <div className="error-boundary">
          <div className="error-content">
            <h2>Oops! Something went wrong</h2>
            <p>
              We're sorry, but something unexpected happened. 
              Our team has been notified and is working on a fix.
            </p>
            
            {process.env.NODE_ENV === 'development' && (
              <details className="error-details">
                <summary>Error Details (Development Only)</summary>
                <pre>{this.state.error && this.state.error.toString()}</pre>
                <pre>{this.state.errorInfo.componentStack}</pre>
              </details>
            )}
            
            <div className="error-actions">
              <button onClick={this.handleReload} className="btn btn-primary">
                Reload Page
              </button>
              <button onClick={this.handleReportIssue} className="btn btn-secondary">
                Report Issue
              </button>
            </div>
            
            {this.state.eventId && (
              <p className="error-id">
                Error ID: {this.state.eventId}
              </p>
            )}
          </div>
        </div>
      );
    }

    return this.props.children;
  }
}

export default ErrorBoundary;
```

### Global Error Handler
```jsx
// src/services/errorHandler.js
import { logError } from './monitoring';

class ErrorHandler {
  constructor() {
    this.setupGlobalHandlers();
  }

  setupGlobalHandlers() {
    // Handle unhandled promise rejections
    window.addEventListener('unhandledrejection', (event) => {
      console.error('Unhandled promise rejection:', event.reason);
      this.handleError(event.reason, 'unhandledrejection');
      event.preventDefault();
    });

    // Handle global JavaScript errors
    window.addEventListener('error', (event) => {
      console.error('Global error:', event.error);
      this.handleError(event.error, 'javascript');
    });

    // Handle resource loading errors
    window.addEventListener('error', (event) => {
      if (event.target !== window) {
        console.error('Resource loading error:', event.target.src || event.target.href);
        this.handleError({
          message: 'Resource failed to load',
          source: event.target.src || event.target.href,
          type: 'resource'
        }, 'resource');
      }
    }, true);
  }

  handleError(error, context = 'unknown') {
    const errorInfo = {
      message: error.message || 'Unknown error',
      stack: error.stack,
      context,
      url: window.location.href,
      userAgent: navigator.userAgent,
      timestamp: new Date().toISOString()
    };

    // Log to console in development
    if (process.env.NODE_ENV === 'development') {
      console.error('Error Handler:', errorInfo);
    }

    // Send to monitoring service
    logError(errorInfo);

    // Show user-friendly notification for certain errors
    if (this.shouldNotifyUser(error, context)) {
      this.showErrorNotification(error);
    }
  }

  shouldNotifyUser(error, context) {
    // Don't notify for certain types of errors
    const silentErrors = [
      'Script error.',
      'Non-Error promise rejection captured',
      'ResizeObserver loop limit exceeded'
    ];

    return !silentErrors.some(silent => 
      error.message && error.message.includes(silent)
    );
  }

  showErrorNotification(error) {
    // Show a toast notification or similar
    // This depends on your notification system
    console.log('Would show notification for:', error.message);
  }
}

// Initialize global error handler
export const errorHandler = new ErrorHandler();
export { ErrorHandler };
```

### Monitoring Service Integration
```jsx
// src/services/monitoring.js
import config from '../config';

class MonitoringService {
  constructor() {
    this.isEnabled = config.environment === 'production' || config.environment === 'staging';
    this.initialize();
  }

  initialize() {
    if (!this.isEnabled) return;

    // Initialize Sentry, LogRocket, or similar service
    // Example with Sentry:
    /*
    import * as Sentry from "@sentry/react";
    
    Sentry.init({
      dsn: process.env.REACT_APP_SENTRY_DSN,
      environment: config.environment,
      release: config.app.version,
      beforeSend(event) {
        // Filter out certain errors
        if (event.exception) {
          const error = event.exception.values[0];
          if (error.value && error.value.includes('Script error')) {
            return null;
          }
        }
        return event;
      }
    });
    */
  }

  logError(error, context = {}) {
    if (!this.isEnabled) {
      console.error('Error (monitoring disabled):', error, context);
      return null;
    }

    try {
      // Log to monitoring service
      // Example with Sentry:
      /*
      return Sentry.captureException(error, {
        tags: {
          component: context.component,
          action: context.action
        },
        extra: context
      });
      */
      
      // Fallback logging
      console.error('Error:', error, context);
      return `error_${Date.now()}`;
    } catch (monitoringError) {
      console.error('Failed to log error to monitoring service:', monitoringError);
      return null;
    }
  }

  logEvent(eventName, properties = {}) {
    if (!this.isEnabled) return;

    try {
      // Log custom events for analytics
      // Example with analytics service
      if (config.enableAnalytics && window.gtag) {
        window.gtag('event', eventName, properties);
      }
    } catch (error) {
      console.error('Failed to log event:', error);
    }
  }

  setUserContext(user) {
    if (!this.isEnabled) return;

    try {
      // Set user context for debugging
      /*
      Sentry.setUser({
        id: user.id,
        email: user.email,
        username: user.username
      });
      */
    } catch (error) {
      console.error('Failed to set user context:', error);
    }
  }

  addBreadcrumb(message, category = 'custom', level = 'info') {
    if (!this.isEnabled) return;

    try {
      /*
      Sentry.addBreadcrumb({
        message,
        category,
        level,
        timestamp: Date.now() / 1000
      });
      */
    } catch (error) {
      console.error('Failed to add breadcrumb:', error);
    }
  }
}

export const monitoringService = new MonitoringService();
export const logError = (error, context) => monitoringService.logError(error, context);
export const logEvent = (event, properties) => monitoringService.logEvent(event, properties);
```

## Security Best Practices

### Content Security Policy (CSP)
```html
<!-- public/index.html -->
<meta http-equiv="Content-Security-Policy" 
      content="default-src 'self'; 
               script-src 'self' 'unsafe-inline' https://www.google-analytics.com; 
               style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; 
               font-src 'self' https://fonts.gstatic.com; 
               img-src 'self' data: https:; 
               connect-src 'self' https://api.myapp.com;">
```

### Input Sanitization
```jsx
// src/utils/sanitization.js
import DOMPurify from 'dompurify';

export function sanitizeHtml(dirty) {
  return DOMPurify.sanitize(dirty, {
    ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a', 'p', 'br'],
    ALLOWED_ATTR: ['href']
  });
}

export function escapeString(str) {
  if (typeof str !== 'string') return str;
  
  return str
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#x27;');
}

// Usage in components
function UserContent({ content }) {
  const sanitizedContent = useMemo(() => {
    return sanitizeHtml(content);
  }, [content]);
  
  return (
    <div 
      dangerouslySetInnerHTML={{ __html: sanitizedContent }}
    />
  );
}
```

### Authentication and Authorization
```jsx
// src/contexts/AuthContext.jsx
import React, { createContext, useContext, useReducer, useEffect } from 'react';
import { authService } from '../services/auth';
import { monitoringService } from '../services/monitoring';

const AuthContext = createContext();

const authReducer = (state, action) => {
  switch (action.type) {
    case 'INITIALIZE':
      return {
        ...state,
        user: action.payload.user,
        isAuthenticated: !!action.payload.user,
        isLoading: false
      };
    case 'LOGIN_SUCCESS':
      return {
        ...state,
        user: action.payload.user,
        isAuthenticated: true,
        isLoading: false
      };
    case 'LOGOUT':
      return {
        ...state,
        user: null,
        isAuthenticated: false,
        isLoading: false
      };
    case 'SET_LOADING':
      return {
        ...state,
        isLoading: action.payload
      };
    default:
      return state;
  }
};

export function AuthProvider({ children }) {
  const [state, dispatch] = useReducer(authReducer, {
    user: null,
    isAuthenticated: false,
    isLoading: true
  });

  useEffect(() => {
    const initializeAuth = async () => {
      try {
        const user = await authService.getCurrentUser();
        
        if (user) {
          monitoringService.setUserContext(user);
        }
        
        dispatch({
          type: 'INITIALIZE',
          payload: { user }
        });
      } catch (error) {
        console.error('Failed to initialize auth:', error);
        dispatch({
          type: 'INITIALIZE',
          payload: { user: null }
        });
      }
    };

    initializeAuth();
  }, []);

  const login = async (credentials) => {
    dispatch({ type: 'SET_LOADING', payload: true });
    
    try {
      const user = await authService.login(credentials);
      
      monitoringService.setUserContext(user);
      monitoringService.logEvent('user_login', {
        method: 'email',
        userId: user.id
      });
      
      dispatch({
        type: 'LOGIN_SUCCESS',
        payload: { user }
      });
      
      return user;
    } catch (error) {
      dispatch({ type: 'SET_LOADING', payload: false });
      throw error;
    }
  };

  const logout = async () => {
    try {
      await authService.logout();
      
      monitoringService.logEvent('user_logout');
      
      dispatch({ type: 'LOGOUT' });
    } catch (error) {
      console.error('Logout error:', error);
      // Still clear local state even if server logout fails
      dispatch({ type: 'LOGOUT' });
    }
  };

  const value = {
    ...state,
    login,
    logout
  };

  return (
    <AuthContext.Provider value={value}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within an AuthProvider');
  }
  return context;
}

// Protected Route Component
export function ProtectedRoute({ children, requiredRole, fallback }) {
  const { isAuthenticated, user, isLoading } = useAuth();

  if (isLoading) {
    return <div>Loading...</div>;
  }

  if (!isAuthenticated) {
    return fallback || <Navigate to="/login" />;
  }

  if (requiredRole && !user.roles.includes(requiredRole)) {
    return <div>Access denied. Insufficient permissions.</div>;
  }

  return children;
}
```

## Performance Monitoring

### Performance Metrics Collection
```jsx
// src/utils/performance.js
class PerformanceMonitor {
  constructor() {
    this.isEnabled = process.env.NODE_ENV === 'production';
    this.metrics = new Map();
    this.setupObservers();
  }

  setupObservers() {
    if (!this.isEnabled || typeof window === 'undefined') return;

    // Core Web Vitals
    this.observeCLS();
    this.observeFID();
    this.observeLCP();
    this.observeFCP();
    this.observeTTFB();
  }

  observeCLS() {
    if ('LayoutShiftAttribution' in window) {
      new PerformanceObserver((list) => {
        for (const entry of list.getEntries()) {
          if (!entry.hadRecentInput) {
            this.recordMetric('CLS', entry.value);
          }
        }
      }).observe({ type: 'layout-shift', buffered: true });
    }
  }

  observeFID() {
    new PerformanceObserver((list) => {
      for (const entry of list.getEntries()) {
        this.recordMetric('FID', entry.processingStart - entry.startTime);
      }
    }).observe({ type: 'first-input', buffered: true });
  }

  observeLCP() {
    new PerformanceObserver((list) => {
      const entries = list.getEntries();
      const lastEntry = entries[entries.length - 1];
      this.recordMetric('LCP', lastEntry.startTime);
    }).observe({ type: 'largest-contentful-paint', buffered: true });
  }

  observeFCP() {
    new PerformanceObserver((list) => {
      for (const entry of list.getEntries()) {
        if (entry.name === 'first-contentful-paint') {
          this.recordMetric('FCP', entry.startTime);
        }
      }
    }).observe({ type: 'paint', buffered: true });
  }

  observeTTFB() {
    new PerformanceObserver((list) => {
      for (const entry of list.getEntries()) {
        this.recordMetric('TTFB', entry.responseStart - entry.requestStart);
      }
    }).observe({ type: 'navigation', buffered: true });
  }

  recordMetric(name, value) {
    this.metrics.set(name, value);
    
    // Send to analytics service
    if (window.gtag) {
      window.gtag('event', name, {
        custom_parameter_1: value,
        event_category: 'Web Vitals',
        value: Math.round(value),
        non_interaction: true
      });
    }

    console.log(`Performance Metric - ${name}: ${value}`);
  }

  // Custom timing for React components
  startTiming(label) {
    performance.mark(`${label}-start`);
  }

  endTiming(label) {
    performance.mark(`${label}-end`);
    performance.measure(label, `${label}-start`, `${label}-end`);
    
    const measure = performance.getEntriesByName(label)[0];
    this.recordMetric(label, measure.duration);
    
    // Clean up marks
    performance.clearMarks(`${label}-start`);
    performance.clearMarks(`${label}-end`);
    performance.clearMeasures(label);
  }

  // Bundle size tracking
  trackBundleSize() {
    if (process.env.NODE_ENV === 'production') {
      const scripts = document.querySelectorAll('script[src]');
      let totalSize = 0;

      scripts.forEach(script => {
        if (script.src.includes('static/js/')) {
          // Estimate size based on filename patterns or make HEAD requests
          this.getBundleSize(script.src).then(size => {
            totalSize += size;
            this.recordMetric('bundle-size-js', totalSize);
          });
        }
      });
    }
  }

  async getBundleSize(url) {
    try {
      const response = await fetch(url, { method: 'HEAD' });
      const size = parseInt(response.headers.get('content-length') || '0');
      return size;
    } catch (error) {
      console.warn('Failed to get bundle size:', error);
      return 0;
    }
  }

  getMetrics() {
    return Object.fromEntries(this.metrics);
  }
}

export const performanceMonitor = new PerformanceMonitor();
```

### React Component Performance Tracking
```jsx
// src/hooks/usePerformanceTracker.js
import { useEffect, useRef } from 'react';
import { performanceMonitor } from '../utils/performance';

export function usePerformanceTracker(componentName, dependencies = []) {
  const renderCount = useRef(0);
  const lastRenderTime = useRef(performance.now());

  useEffect(() => {
    renderCount.current += 1;
    const currentTime = performance.now();
    const renderDuration = currentTime - lastRenderTime.current;

    if (renderCount.current > 1) {
      performanceMonitor.recordMetric(
        `${componentName}-render-time`,
        renderDuration
      );
    }

    lastRenderTime.current = currentTime;

    // Track re-render frequency
    if (renderCount.current > 10) {
      performanceMonitor.recordMetric(
        `${componentName}-render-count`,
        renderCount.current
      );
    }
  }, dependencies);

  return {
    renderCount: renderCount.current
  };
}

// Usage
function ExpensiveComponent({ data }) {
  usePerformanceTracker('ExpensiveComponent', [data]);

  const processedData = useMemo(() => {
    performanceMonitor.startTiming('data-processing');
    const result = processExpensiveData(data);
    performanceMonitor.endTiming('data-processing');
    return result;
  }, [data]);

  return <div>{/* Component content */}</div>;
}
```

## CI/CD Pipeline Setup

### GitHub Actions Workflow
```yaml
# .github/workflows/deploy.yml
name: Build and Deploy

on:
  push:
    branches: [ main, staging ]
  pull_request:
    branches: [ main ]

env:
  NODE_VERSION: '18'
  CACHE_KEY: v1

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
          
      - name: Install dependencies
        run: npm ci
        
      - name: Run linting
        run: npm run lint
        
      - name: Run type checking
        run: npm run type-check
        
      - name: Run tests
        run: npm run test:coverage
        
      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3
        
  build:
    needs: test
    runs-on: ubuntu-latest
    strategy:
      matrix:
        environment: [staging, production]
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
          
      - name: Install dependencies
        run: npm ci
        
      - name: Build for ${{ matrix.environment }}
        run: npm run build
        env:
          REACT_APP_ENVIRONMENT: ${{ matrix.environment }}
          REACT_APP_API_URL: ${{ matrix.environment == 'production' && secrets.PROD_API_URL || secrets.STAGING_API_URL }}
          REACT_APP_SENTRY_DSN: ${{ secrets.SENTRY_DSN }}
          
      - name: Run bundle analysis
        run: npm run analyze
        
      - name: Upload build artifacts
        uses: actions/upload-artifact@v3
        with:
          name: build-${{ matrix.environment }}
          path: build/
          
  deploy-staging:
    if: github.ref == 'refs/heads/staging'
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - name: Download build artifacts
        uses: actions/download-artifact@v3
        with:
          name: build-staging
          
      - name: Deploy to staging
        run: |
          # Deploy to staging environment
          # Example: AWS S3 + CloudFront
          aws s3 sync . s3://${{ secrets.STAGING_S3_BUCKET }} --delete
          aws cloudfront create-invalidation --distribution-id ${{ secrets.STAGING_CF_DISTRIBUTION }} --paths "/*"
          
  deploy-production:
    if: github.ref == 'refs/heads/main'
    needs: build
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Download build artifacts
        uses: actions/download-artifact@v3
        with:
          name: build-production
          
      - name: Deploy to production
        run: |
          # Deploy to production environment
          aws s3 sync . s3://${{ secrets.PROD_S3_BUCKET }} --delete
          aws cloudfront create-invalidation --distribution-id ${{ secrets.PROD_CF_DISTRIBUTION }} --paths "/*"
          
      - name: Health check
        run: |
          # Verify deployment
          curl -f ${{ secrets.PROD_URL }}/health || exit 1
          
      - name: Notify deployment
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          text: 'Production deployment completed successfully!'
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}
```

### Docker Configuration
```dockerfile
# Dockerfile
# Build stage
FROM node:18-alpine as builder

WORKDIR /app

# Copy package files
COPY package*.json ./
RUN npm ci --only=production

# Copy source code
COPY . .

# Build the app
RUN npm run build

# Production stage
FROM nginx:alpine

# Copy custom nginx config
COPY nginx.conf /etc/nginx/nginx.conf

# Copy built app
COPY --from=builder /app/build /usr/share/nginx/html

# Add health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost || exit 1

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

```nginx
# nginx.conf
events {
    worker_connections 1024;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;
    
    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_comp_level 6;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/javascript
        application/xml+rss
        application/json;

    server {
        listen 80;
        server_name localhost;
        root /usr/share/nginx/html;
        index index.html;

        # Security headers
        add_header X-Frame-Options DENY;
        add_header X-Content-Type-Options nosniff;
        add_header X-XSS-Protection "1; mode=block";
        add_header Referrer-Policy "strict-origin-when-cross-origin";

        # Cache static assets
        location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }

        # Handle React Router
        location / {
            try_files $uri $uri/ /index.html;
        }

        # Health check endpoint
        location /health {
            access_log off;
            return 200 "healthy\n";
            add_header Content-Type text/plain;
        }
    }
}
```

## Deployment Strategies

### Infrastructure as Code (Terraform)
```hcl
# infrastructure/main.tf
provider "aws" {
  region = var.aws_region
}

# S3 bucket for hosting
resource "aws_s3_bucket" "app_bucket" {
  bucket = "${var.app_name}-${var.environment}"
}

resource "aws_s3_bucket_versioning" "app_bucket_versioning" {
  bucket = aws_s3_bucket.app_bucket.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_public_access_block" "app_bucket_pab" {
  bucket = aws_s3_bucket.app_bucket.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# CloudFront distribution
resource "aws_cloudfront_distribution" "app_distribution" {
  origin {
    domain_name = aws_s3_bucket.app_bucket.bucket_regional_domain_name
    origin_id   = "S3-${aws_s3_bucket.app_bucket.id}"

    s3_origin_config {
      origin_access_identity = aws_cloudfront_origin_access_identity.app_oai.cloudfront_access_identity_path
    }
  }

  enabled             = true
  is_ipv6_enabled     = true
  default_root_object = "index.html"

  default_cache_behavior {
    allowed_methods        = ["DELETE", "GET", "HEAD", "OPTIONS", "PATCH", "POST", "PUT"]
    cached_methods         = ["GET", "HEAD"]
    target_origin_id       = "S3-${aws_s3_bucket.app_bucket.id}"
    compress               = true
    viewer_protocol_policy = "redirect-to-https"

    forwarded_values {
      query_string = false
      cookies {
        forward = "none"
      }
    }

    min_ttl     = 0
    default_ttl = 3600
    max_ttl     = 86400
  }

  # Cache behavior for static assets
  ordered_cache_behavior {
    path_pattern           = "/static/*"
    allowed_methods        = ["GET", "HEAD", "OPTIONS"]
    cached_methods         = ["GET", "HEAD"]
    target_origin_id       = "S3-${aws_s3_bucket.app_bucket.id}"
    compress               = true
    viewer_protocol_policy = "redirect-to-https"

    forwarded_values {
      query_string = false
      cookies {
        forward = "none"
      }
    }

    min_ttl     = 31536000
    default_ttl = 31536000
    max_ttl     = 31536000
  }

  custom_error_response {
    error_code         = 404
    response_code      = 200
    response_page_path = "/index.html"
  }

  restrictions {
    geo_restriction {
      restriction_type = "none"
    }
  }

  viewer_certificate {
    cloudfront_default_certificate = true
  }

  tags = {
    Environment = var.environment
    Application = var.app_name
  }
}
```

## Self-Assessment Quiz

1. **What are the key differences between development and production builds?**
2. **How do you implement proper error boundaries in a React app?**
3. **What security headers should be set for a production React app?**
4. **How do you monitor performance in production?**
5. **What are the essential components of a CI/CD pipeline for React?**

## Key Takeaways

1. **Environment Management**: Use proper environment configuration and secrets management
2. **Error Handling**: Implement comprehensive error boundaries and monitoring
3. **Security**: Follow security best practices and use CSP headers
4. **Performance**: Monitor Core Web Vitals and user experience metrics
5. **Deployment**: Automate deployments with CI/CD pipelines
6. **Infrastructure**: Use Infrastructure as Code for reproducible deployments

## Next Steps

In Module 15, we'll build our first complete project - a Task Manager application that demonstrates all the concepts we've learned in a real-world application.

Remember: Production readiness is not just about the code - it's about the entire system including monitoring, security, deployment, and user experience.