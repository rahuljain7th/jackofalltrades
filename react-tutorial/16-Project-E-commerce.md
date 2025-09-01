# Module 16: Project - E-commerce Application

## Project Overview
Build a comprehensive E-commerce application that demonstrates advanced React concepts including complex state management, payment integration, performance optimization, and scalable architecture patterns.

## Features We'll Build
- 🛒 Product catalog with advanced filtering and search
- 👤 User authentication and profile management
- 🛍️ Shopping cart with persistence
- 💳 Checkout process with payment integration
- 📦 Order management and tracking
- ⭐ Product reviews and ratings
- 💝 Wishlist functionality
- 🔍 Advanced product search and recommendations
- 📱 Responsive design with mobile optimization
- 🌐 Multi-language and currency support
- 📊 Admin dashboard for inventory management

## Learning Objectives
By building this project, you will:
- Implement complex e-commerce business logic
- Handle payment processing and security
- Build scalable React architecture
- Optimize for performance with large product catalogs
- Implement advanced state management patterns
- Create reusable component libraries
- Handle internationalization (i18n)
- Implement advanced routing and navigation

## Project Architecture

```
ecommerce-app/
├── public/
│   ├── index.html
│   ├── locales/
│   └── assets/
├── src/
│   ├── components/
│   │   ├── common/
│   │   │   ├── UI/
│   │   │   │   ├── Button/
│   │   │   │   ├── Input/
│   │   │   │   ├── Modal/
│   │   │   │   ├── Loading/
│   │   │   │   └── Pagination/
│   │   │   ├── Layout/
│   │   │   │   ├── Header/
│   │   │   │   ├── Footer/
│   │   │   │   ├── Sidebar/
│   │   │   │   └── Navigation/
│   │   │   └── Forms/
│   │   │       ├── FormField/
│   │   │       ├── FormValidation/
│   │   │       └── FormWizard/
│   │   ├── products/
│   │   │   ├── ProductCard/
│   │   │   ├── ProductList/
│   │   │   ├── ProductDetails/
│   │   │   ├── ProductFilters/
│   │   │   ├── ProductSearch/
│   │   │   └── ProductComparison/
│   │   ├── cart/
│   │   │   ├── CartItem/
│   │   │   ├── CartSummary/
│   │   │   ├── CartDrawer/
│   │   │   └── MiniCart/
│   │   ├── checkout/
│   │   │   ├── CheckoutForm/
│   │   │   ├── PaymentForm/
│   │   │   ├── ShippingForm/
│   │   │   └── OrderSummary/
│   │   ├── user/
│   │   │   ├── Profile/
│   │   │   ├── OrderHistory/
│   │   │   ├── Wishlist/
│   │   │   └── AddressBook/
│   │   └── admin/
│   │       ├── Dashboard/
│   │       ├── ProductManagement/
│   │       ├── OrderManagement/
│   │       └── UserManagement/
│   ├── store/
│   │   ├── slices/
│   │   │   ├── authSlice.js
│   │   │   ├── productsSlice.js
│   │   │   ├── cartSlice.js
│   │   │   ├── ordersSlice.js
│   │   │   └── uiSlice.js
│   │   ├── middleware/
│   │   │   ├── api.js
│   │   │   ├── persistence.js
│   │   │   └── analytics.js
│   │   └── index.js
│   ├── services/
│   │   ├── api/
│   │   │   ├── products.js
│   │   │   ├── auth.js
│   │   │   ├── orders.js
│   │   │   ├── payments.js
│   │   │   └── reviews.js
│   │   ├── storage/
│   │   ├── payments/
│   │   ├── analytics/
│   │   └── notifications/
│   ├── hooks/
│   │   ├── useProducts.js
│   │   ├── useCart.js
│   │   ├── useOrders.js
│   │   ├── usePayments.js
│   │   ├── useWishlist.js
│   │   └── useInfiniteScroll.js
│   ├── utils/
│   │   ├── constants.js
│   │   ├── formatters.js
│   │   ├── validation.js
│   │   ├── helpers.js
│   │   └── pricing.js
│   ├── styles/
│   ├── i18n/
│   ├── tests/
│   ├── App.js
│   └── index.js
├── package.json
└── README.md
```

## Phase 1: Redux Store Setup

### Store Configuration
```javascript
// src/store/index.js
import { configureStore } from '@reduxjs/toolkit';
import { persistStore, persistReducer } from 'redux-persist';
import storage from 'redux-persist/lib/storage';
import { combineReducers } from '@reduxjs/toolkit';

// Import slices
import authSlice from './slices/authSlice';
import productsSlice from './slices/productsSlice';
import cartSlice from './slices/cartSlice';
import ordersSlice from './slices/ordersSlice';
import uiSlice from './slices/uiSlice';
import wishlistSlice from './slices/wishlistSlice';
import reviewsSlice from './slices/reviewsSlice';

// Import middleware
import { apiMiddleware } from './middleware/api';
import { analyticsMiddleware } from './middleware/analytics';
import { persistenceMiddleware } from './middleware/persistence';

// Persist configuration
const persistConfig = {
  key: 'root',
  storage,
  whitelist: ['cart', 'wishlist', 'auth'],
  blacklist: ['ui', 'products'] // Don't persist UI state and products (reload fresh)
};

// Combine reducers
const rootReducer = combineReducers({
  auth: authSlice,
  products: productsSlice,
  cart: cartSlice,
  orders: ordersSlice,
  ui: uiSlice,
  wishlist: wishlistSlice,
  reviews: reviewsSlice
});

// Create persisted reducer
const persistedReducer = persistReducer(persistConfig, rootReducer);

// Configure store
export const store = configureStore({
  reducer: persistedReducer,
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware({
      serializableCheck: {
        ignoredActions: ['persist/PERSIST', 'persist/REHYDRATE']
      }
    })
    .concat(apiMiddleware)
    .concat(analyticsMiddleware)
    .concat(persistenceMiddleware),
  devTools: process.env.NODE_ENV !== 'production'
});

export const persistor = persistStore(store);

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

### Products Slice
```javascript
// src/store/slices/productsSlice.js
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';
import { productsApi } from '../../services/api/products';

// Async thunks
export const fetchProducts = createAsyncThunk(
  'products/fetchProducts',
  async ({ filters, search, sort, page = 1, limit = 20 }, { rejectWithValue }) => {
    try {
      const response = await productsApi.getProducts({
        filters,
        search,
        sort,
        page,
        limit
      });
      return response;
    } catch (error) {
      return rejectWithValue(error.message);
    }
  }
);

export const fetchProductById = createAsyncThunk(
  'products/fetchProductById',
  async (productId, { rejectWithValue }) => {
    try {
      const response = await productsApi.getProductById(productId);
      return response;
    } catch (error) {
      return rejectWithValue(error.message);
    }
  }
);

export const fetchProductRecommendations = createAsyncThunk(
  'products/fetchRecommendations',
  async (productId, { rejectWithValue }) => {
    try {
      const response = await productsApi.getRecommendations(productId);
      return response;
    } catch (error) {
      return rejectWithValue(error.message);
    }
  }
);

export const searchProducts = createAsyncThunk(
  'products/searchProducts',
  async ({ query, filters, sort }, { rejectWithValue }) => {
    try {
      const response = await productsApi.searchProducts({
        query,
        filters,
        sort
      });
      return response;
    } catch (error) {
      return rejectWithValue(error.message);
    }
  }
);

const initialState = {
  // Product lists
  products: [],
  featuredProducts: [],
  recommendedProducts: [],
  searchResults: [],
  
  // Current product
  currentProduct: null,
  productVariants: [],
  
  // Categories and filters
  categories: [],
  brands: [],
  priceRange: { min: 0, max: 1000 },
  
  // Pagination
  totalProducts: 0,
  currentPage: 1,
  totalPages: 1,
  hasMore: false,
  
  // Filters and search
  activeFilters: {
    category: null,
    brand: null,
    priceRange: null,
    rating: null,
    inStock: true
  },
  searchQuery: '',
  sortBy: 'popularity',
  sortOrder: 'desc',
  
  // Loading states
  isLoading: false,
  isLoadingMore: false,
  isSearching: false,
  
  // Error states
  error: null,
  searchError: null
};

const productsSlice = createSlice({
  name: 'products',
  initialState,
  reducers: {
    // Filter actions
    setFilters: (state, action) => {
      state.activeFilters = { ...state.activeFilters, ...action.payload };
      state.currentPage = 1; // Reset pagination
    },
    
    clearFilters: (state) => {
      state.activeFilters = initialState.activeFilters;
      state.currentPage = 1;
    },
    
    // Search actions
    setSearchQuery: (state, action) => {
      state.searchQuery = action.payload;
      state.currentPage = 1;
    },
    
    clearSearch: (state) => {
      state.searchQuery = '';
      state.searchResults = [];
      state.searchError = null;
    },
    
    // Sort actions
    setSorting: (state, action) => {
      state.sortBy = action.payload.sortBy;
      state.sortOrder = action.payload.sortOrder;
      state.currentPage = 1;
    },
    
    // Product actions
    clearCurrentProduct: (state) => {
      state.currentProduct = null;
      state.productVariants = [];
    },
    
    updateProductRating: (state, action) => {
      const { productId, rating, reviewCount } = action.payload;
      
      // Update in products list
      const productIndex = state.products.findIndex(p => p.id === productId);
      if (productIndex !== -1) {
        state.products[productIndex].rating = rating;
        state.products[productIndex].reviewCount = reviewCount;
      }
      
      // Update current product
      if (state.currentProduct?.id === productId) {
        state.currentProduct.rating = rating;
        state.currentProduct.reviewCount = reviewCount;
      }
    },
    
    // Pagination
    setPage: (state, action) => {
      state.currentPage = action.payload;
    },
    
    // Reset state
    resetProductsState: (state) => {
      return { ...initialState, categories: state.categories, brands: state.brands };
    }
  },
  
  extraReducers: (builder) => {
    // Fetch products
    builder
      .addCase(fetchProducts.pending, (state, action) => {
        if (action.meta.arg.page === 1) {
          state.isLoading = true;
        } else {
          state.isLoadingMore = true;
        }
        state.error = null;
      })
      .addCase(fetchProducts.fulfilled, (state, action) => {
        const { products, totalCount, page, totalPages, categories, brands } = action.payload;
        
        if (page === 1) {
          state.products = products;
        } else {
          state.products = [...state.products, ...products];
        }
        
        state.totalProducts = totalCount;
        state.currentPage = page;
        state.totalPages = totalPages;
        state.hasMore = page < totalPages;
        
        // Update categories and brands if provided
        if (categories) state.categories = categories;
        if (brands) state.brands = brands;
        
        state.isLoading = false;
        state.isLoadingMore = false;
      })
      .addCase(fetchProducts.rejected, (state, action) => {
        state.error = action.payload;
        state.isLoading = false;
        state.isLoadingMore = false;
      });
    
    // Fetch product by ID
    builder
      .addCase(fetchProductById.pending, (state) => {
        state.isLoading = true;
        state.error = null;
      })
      .addCase(fetchProductById.fulfilled, (state, action) => {
        state.currentProduct = action.payload.product;
        state.productVariants = action.payload.variants || [];
        state.isLoading = false;
      })
      .addCase(fetchProductById.rejected, (state, action) => {
        state.error = action.payload;
        state.isLoading = false;
      });
    
    // Search products
    builder
      .addCase(searchProducts.pending, (state) => {
        state.isSearching = true;
        state.searchError = null;
      })
      .addCase(searchProducts.fulfilled, (state, action) => {
        state.searchResults = action.payload.products;
        state.isSearching = false;
      })
      .addCase(searchProducts.rejected, (state, action) => {
        state.searchError = action.payload;
        state.isSearching = false;
      });
    
    // Recommendations
    builder
      .addCase(fetchProductRecommendations.fulfilled, (state, action) => {
        state.recommendedProducts = action.payload.products;
      });
  }
});

export const {
  setFilters,
  clearFilters,
  setSearchQuery,
  clearSearch,
  setSorting,
  clearCurrentProduct,
  updateProductRating,
  setPage,
  resetProductsState
} = productsSlice.actions;

export default productsSlice.reducer;

// Selectors
export const selectProducts = (state) => state.products.products;
export const selectCurrentProduct = (state) => state.products.currentProduct;
export const selectSearchResults = (state) => state.products.searchResults;
export const selectRecommendedProducts = (state) => state.products.recommendedProducts;
export const selectCategories = (state) => state.products.categories;
export const selectBrands = (state) => state.products.brands;
export const selectActiveFilters = (state) => state.products.activeFilters;
export const selectIsLoading = (state) => state.products.isLoading;
export const selectHasMore = (state) => state.products.hasMore;

// Complex selectors
export const selectFilteredProducts = (state) => {
  const { products, activeFilters, searchQuery } = state.products;
  
  return products.filter(product => {
    // Apply filters
    if (activeFilters.category && product.category !== activeFilters.category) {
      return false;
    }
    
    if (activeFilters.brand && product.brand !== activeFilters.brand) {
      return false;
    }
    
    if (activeFilters.priceRange) {
      const { min, max } = activeFilters.priceRange;
      if (product.price < min || product.price > max) {
        return false;
      }
    }
    
    if (activeFilters.rating && product.rating < activeFilters.rating) {
      return false;
    }
    
    if (activeFilters.inStock && !product.inStock) {
      return false;
    }
    
    // Apply search
    if (searchQuery) {
      const query = searchQuery.toLowerCase();
      return (
        product.name.toLowerCase().includes(query) ||
        product.description.toLowerCase().includes(query) ||
        product.category.toLowerCase().includes(query) ||
        product.brand.toLowerCase().includes(query)
      );
    }
    
    return true;
  });
};
```

### Cart Slice
```javascript
// src/store/slices/cartSlice.js
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';
import { cartApi } from '../../services/api/cart';
import { calculateCartTotals, validateCartItem } from '../../utils/pricing';

// Async thunks for cart synchronization
export const syncCartWithServer = createAsyncThunk(
  'cart/syncWithServer',
  async (_, { getState, rejectWithValue }) => {
    try {
      const { cart } = getState();
      const response = await cartApi.syncCart(cart.items);
      return response;
    } catch (error) {
      return rejectWithValue(error.message);
    }
  }
);

export const applyCoupon = createAsyncThunk(
  'cart/applyCoupon',
  async (couponCode, { rejectWithValue }) => {
    try {
      const response = await cartApi.applyCoupon(couponCode);
      return response;
    } catch (error) {
      return rejectWithValue(error.message);
    }
  }
);

const initialState = {
  items: [],
  
  // Pricing
  subtotal: 0,
  tax: 0,
  shipping: 0,
  discount: 0,
  total: 0,
  
  // Coupons
  appliedCoupon: null,
  availableCoupons: [],
  
  // Shipping
  shippingMethod: null,
  estimatedDelivery: null,
  
  // States
  isLoading: false,
  isUpdating: false,
  isSyncing: false,
  error: null,
  
  // Preferences
  saveForLater: [],
  recentlyRemoved: []
};

const cartSlice = createSlice({
  name: 'cart',
  initialState,
  reducers: {
    // Item management
    addToCart: (state, action) => {
      const { product, quantity = 1, variant = null } = action.payload;
      
      // Validate the item
      const validationError = validateCartItem(product, quantity, variant);
      if (validationError) {
        state.error = validationError;
        return;
      }
      
      // Check if item already exists
      const existingItemIndex = state.items.findIndex(
        item => item.productId === product.id && 
                 JSON.stringify(item.variant) === JSON.stringify(variant)
      );
      
      if (existingItemIndex !== -1) {
        // Update quantity of existing item
        const existingItem = state.items[existingItemIndex];
        const newQuantity = existingItem.quantity + quantity;
        
        // Check stock availability
        if (newQuantity > product.stock) {
          state.error = 'Not enough stock available';
          return;
        }
        
        state.items[existingItemIndex].quantity = newQuantity;
      } else {
        // Add new item
        const cartItem = {
          id: `${product.id}_${Date.now()}`,
          productId: product.id,
          name: product.name,
          price: variant?.price || product.price,
          originalPrice: product.originalPrice,
          image: variant?.image || product.image,
          quantity,
          variant,
          addedAt: new Date().toISOString()
        };
        
        state.items.push(cartItem);
      }
      
      // Recalculate totals
      cartSlice.caseReducers.calculateTotals(state);
      state.error = null;
    },
    
    removeFromCart: (state, action) => {
      const itemId = action.payload;
      const itemIndex = state.items.findIndex(item => item.id === itemId);
      
      if (itemIndex !== -1) {
        // Store removed item for potential restore
        state.recentlyRemoved.unshift({
          item: state.items[itemIndex],
          removedAt: Date.now()
        });
        
        // Keep only last 5 removed items
        state.recentlyRemoved = state.recentlyRemoved.slice(0, 5);
        
        // Remove item
        state.items.splice(itemIndex, 1);
        cartSlice.caseReducers.calculateTotals(state);
      }
    },
    
    updateQuantity: (state, action) => {
      const { itemId, quantity } = action.payload;
      const itemIndex = state.items.findIndex(item => item.id === itemId);
      
      if (itemIndex !== -1) {
        if (quantity <= 0) {
          // Remove item if quantity is 0 or negative
          cartSlice.caseReducers.removeFromCart(state, { payload: itemId });
        } else {
          // Update quantity
          state.items[itemIndex].quantity = quantity;
          cartSlice.caseReducers.calculateTotals(state);
        }
      }
    },
    
    clearCart: (state) => {
      state.items = [];
      cartSlice.caseReducers.calculateTotals(state);
    },
    
    // Save for later
    moveToSaveForLater: (state, action) => {
      const itemId = action.payload;
      const itemIndex = state.items.findIndex(item => item.id === itemId);
      
      if (itemIndex !== -1) {
        const item = state.items[itemIndex];
        state.saveForLater.push({
          ...item,
          savedAt: Date.now()
        });
        
        state.items.splice(itemIndex, 1);
        cartSlice.caseReducers.calculateTotals(state);
      }
    },
    
    moveToCart: (state, action) => {
      const itemId = action.payload;
      const itemIndex = state.saveForLater.findIndex(item => item.id === itemId);
      
      if (itemIndex !== -1) {
        const item = state.saveForLater[itemIndex];
        delete item.savedAt;
        
        state.items.push(item);
        state.saveForLater.splice(itemIndex, 1);
        cartSlice.caseReducers.calculateTotals(state);
      }
    },
    
    // Restore recently removed item
    restoreRemovedItem: (state, action) => {
      const itemIndex = action.payload;
      
      if (itemIndex < state.recentlyRemoved.length) {
        const { item } = state.recentlyRemoved[itemIndex];
        state.items.push(item);
        state.recentlyRemoved.splice(itemIndex, 1);
        cartSlice.caseReducers.calculateTotals(state);
      }
    },
    
    // Pricing and coupons
    removeCoupon: (state) => {
      state.appliedCoupon = null;
      cartSlice.caseReducers.calculateTotals(state);
    },
    
    setShippingMethod: (state, action) => {
      state.shippingMethod = action.payload;
      cartSlice.caseReducers.calculateTotals(state);
    },
    
    // Helper to calculate totals
    calculateTotals: (state) => {
      const totals = calculateCartTotals(
        state.items,
        state.appliedCoupon,
        state.shippingMethod
      );
      
      state.subtotal = totals.subtotal;
      state.tax = totals.tax;
      state.shipping = totals.shipping;
      state.discount = totals.discount;
      state.total = totals.total;
    },
    
    // Clean up old data
    cleanupRecentlyRemoved: (state) => {
      const oneHourAgo = Date.now() - (60 * 60 * 1000);
      state.recentlyRemoved = state.recentlyRemoved.filter(
        item => item.removedAt > oneHourAgo
      );
    },
    
    // Error handling
    clearError: (state) => {
      state.error = null;
    },
    
    // Loading states
    setLoading: (state, action) => {
      state.isLoading = action.payload;
    },
    
    setUpdating: (state, action) => {
      state.isUpdating = action.payload;
    }
  },
  
  extraReducers: (builder) => {
    // Sync with server
    builder
      .addCase(syncCartWithServer.pending, (state) => {
        state.isSyncing = true;
      })
      .addCase(syncCartWithServer.fulfilled, (state, action) => {
        // Update cart with server response
        const { items, totals } = action.payload;
        state.items = items;
        state.subtotal = totals.subtotal;
        state.tax = totals.tax;
        state.shipping = totals.shipping;
        state.total = totals.total;
        state.isSyncing = false;
      })
      .addCase(syncCartWithServer.rejected, (state, action) => {
        state.error = action.payload;
        state.isSyncing = false;
      });
    
    // Apply coupon
    builder
      .addCase(applyCoupon.pending, (state) => {
        state.isLoading = true;
      })
      .addCase(applyCoupon.fulfilled, (state, action) => {
        state.appliedCoupon = action.payload.coupon;
        state.discount = action.payload.discount;
        cartSlice.caseReducers.calculateTotals(state);
        state.isLoading = false;
      })
      .addCase(applyCoupon.rejected, (state, action) => {
        state.error = action.payload;
        state.isLoading = false;
      });
  }
});

export const {
  addToCart,
  removeFromCart,
  updateQuantity,
  clearCart,
  moveToSaveForLater,
  moveToCart,
  restoreRemovedItem,
  removeCoupon,
  setShippingMethod,
  calculateTotals,
  cleanupRecentlyRemoved,
  clearError,
  setLoading,
  setUpdating
} = cartSlice.actions;

export default cartSlice.reducer;

// Selectors
export const selectCartItems = (state) => state.cart.items;
export const selectCartTotal = (state) => state.cart.total;
export const selectCartSubtotal = (state) => state.cart.subtotal;
export const selectCartItemsCount = (state) => 
  state.cart.items.reduce((total, item) => total + item.quantity, 0);
export const selectSaveForLater = (state) => state.cart.saveForLater;
export const selectAppliedCoupon = (state) => state.cart.appliedCoupon;
export const selectShippingMethod = (state) => state.cart.shippingMethod;
export const selectCartError = (state) => state.cart.error;
export const selectIsCartLoading = (state) => state.cart.isLoading;

// Complex selectors
export const selectCartItemById = (state, itemId) =>
  state.cart.items.find(item => item.id === itemId);

export const selectCartItemByProduct = (state, productId, variant = null) =>
  state.cart.items.find(
    item => item.productId === productId && 
             JSON.stringify(item.variant) === JSON.stringify(variant)
  );
```

## Phase 2: Product Components

### Product Card Component
```jsx
// src/components/products/ProductCard/ProductCard.jsx
import React, { useState, memo } from 'react';
import { Link } from 'react-router-dom';
import { useDispatch, useSelector } from 'react-redux';
import { motion, AnimatePresence } from 'framer-motion';
import { 
  ShoppingCartIcon, 
  HeartIcon, 
  EyeIcon,
  StarIcon
} from '@heroicons/react/24/outline';
import { HeartIcon as HeartSolid } from '@heroicons/react/24/solid';

import { addToCart } from '../../../store/slices/cartSlice';
import { addToWishlist, removeFromWishlist } from '../../../store/slices/wishlistSlice';
import { selectCartItemByProduct } from '../../../store/slices/cartSlice';
import { selectIsInWishlist } from '../../../store/slices/wishlistSlice';
import { formatCurrency, calculateDiscountPercentage } from '../../../utils/formatters';
import { Button } from '../../common/UI/Button';
import { Badge } from '../../common/UI/Badge';
import { Rating } from '../../common/UI/Rating';
import { Image } from '../../common/UI/Image';
import './ProductCard.css';

const ProductCard = memo(({ product, viewMode = 'grid', className = '' }) => {
  const dispatch = useDispatch();
  const [isHovered, setIsHovered] = useState(false);
  const [currentImageIndex, setCurrentImageIndex] = useState(0);
  const [isImageLoading, setIsImageLoading] = useState(true);
  
  // Selectors
  const cartItem = useSelector(state => 
    selectCartItemByProduct(state, product.id)
  );
  const isInWishlist = useSelector(state => 
    selectIsInWishlist(state, product.id)
  );
  
  // Handlers
  const handleAddToCart = (e) => {
    e.preventDefault();
    e.stopPropagation();
    
    dispatch(addToCart({
      product,
      quantity: 1
    }));
  };
  
  const handleToggleWishlist = (e) => {
    e.preventDefault();
    e.stopPropagation();
    
    if (isInWishlist) {
      dispatch(removeFromWishlist(product.id));
    } else {
      dispatch(addToWishlist(product));
    }
  };
  
  const handleImageNext = (e) => {
    e.preventDefault();
    e.stopPropagation();
    
    if (product.images && product.images.length > 1) {
      setCurrentImageIndex((prev) => 
        prev === product.images.length - 1 ? 0 : prev + 1
      );
    }
  };
  
  const handleImagePrev = (e) => {
    e.preventDefault();
    e.stopPropagation();
    
    if (product.images && product.images.length > 1) {
      setCurrentImageIndex((prev) => 
        prev === 0 ? product.images.length - 1 : prev - 1
      );
    }
  };
  
  // Computed values
  const discountPercentage = calculateDiscountPercentage(
    product.originalPrice,
    product.price
  );
  
  const isOnSale = product.originalPrice && product.originalPrice > product.price;
  const isOutOfStock = product.stock <= 0;
  const isLowStock = product.stock > 0 && product.stock <= 5;
  const inCartQuantity = cartItem?.quantity || 0;
  
  const cardVariants = {
    hidden: { opacity: 0, y: 20 },
    visible: { 
      opacity: 1, 
      y: 0,
      transition: { duration: 0.3 }
    }
  };
  
  const imageVariants = {
    hidden: { opacity: 0 },
    visible: { opacity: 1 },
    exit: { opacity: 0 }
  };
  
  if (viewMode === 'list') {
    return (
      <motion.div
        variants={cardVariants}
        initial="hidden"
        animate="visible"
        className={`product-card product-card--list ${className}`}
        onMouseEnter={() => setIsHovered(true)}
        onMouseLeave={() => setIsHovered(false)}
      >
        <Link to={`/products/${product.id}`} className="product-card__link">
          {/* Image Section */}
          <div className="product-card__image-container">
            <div className="product-card__image-wrapper">
              <Image
                src={product.images?.[currentImageIndex] || product.image}
                alt={product.name}
                className="product-card__image"
                loading="lazy"
                onLoad={() => setIsImageLoading(false)}
              />
              
              {/* Image Navigation */}
              {product.images && product.images.length > 1 && isHovered && (
                <div className="product-card__image-nav">
                  <button
                    onClick={handleImagePrev}
                    className="product-card__image-nav-btn product-card__image-nav-btn--prev"
                    aria-label="Previous image"
                  >
                    ‹
                  </button>
                  <button
                    onClick={handleImageNext}
                    className="product-card__image-nav-btn product-card__image-nav-btn--next"
                    aria-label="Next image"
                  >
                    ›
                  </button>
                </div>
              )}
              
              {/* Badges */}
              <div className="product-card__badges">
                {isOnSale && (
                  <Badge variant="sale" className="product-card__badge">
                    -{discountPercentage}%
                  </Badge>
                )}
                {product.isNew && (
                  <Badge variant="new" className="product-card__badge">
                    New
                  </Badge>
                )}
                {isOutOfStock && (
                  <Badge variant="out-of-stock" className="product-card__badge">
                    Out of Stock
                  </Badge>
                )}
              </div>
            </div>
          </div>
          
          {/* Content Section */}
          <div className="product-card__content">
            <div className="product-card__category">
              {product.category}
            </div>
            
            <h3 className="product-card__title">
              {product.name}
            </h3>
            
            <p className="product-card__description">
              {product.description}
            </p>
            
            {/* Rating */}
            <div className="product-card__rating">
              <Rating 
                value={product.rating} 
                readonly
                size="small"
              />
              <span className="product-card__review-count">
                ({product.reviewCount} reviews)
              </span>
            </div>
            
            {/* Price */}
            <div className="product-card__price">
              <span className="product-card__price-current">
                {formatCurrency(product.price)}
              </span>
              {isOnSale && (
                <span className="product-card__price-original">
                  {formatCurrency(product.originalPrice)}
                </span>
              )}
            </div>
            
            {/* Stock Status */}
            {isLowStock && !isOutOfStock && (
              <div className="product-card__stock-warning">
                Only {product.stock} left in stock
              </div>
            )}
          </div>
          
          {/* Actions Section */}
          <div className="product-card__actions">
            <Button
              onClick={handleAddToCart}
              disabled={isOutOfStock}
              variant={inCartQuantity > 0 ? 'success' : 'primary'}
              size="large"
              fullWidth
              className="product-card__add-to-cart"
            >
              <ShoppingCartIcon className="w-5 h-5 mr-2" />
              {inCartQuantity > 0 ? `In Cart (${inCartQuantity})` : 'Add to Cart'}
            </Button>
            
            <Button
              onClick={handleToggleWishlist}
              variant="ghost"
              size="large"
              className="product-card__wishlist"
              aria-label={isInWishlist ? 'Remove from wishlist' : 'Add to wishlist'}
            >
              {isInWishlist ? (
                <HeartSolid className="w-5 h-5 text-red-500" />
              ) : (
                <HeartIcon className="w-5 h-5" />
              )}
            </Button>
          </div>
        </Link>
      </motion.div>
    );
  }
  
  // Grid view (default)
  return (
    <motion.div
      variants={cardVariants}
      initial="hidden"
      animate="visible"
      className={`product-card product-card--grid ${className}`}
      onMouseEnter={() => setIsHovered(true)}
      onMouseLeave={() => setIsHovered(false)}
    >
      <Link to={`/products/${product.id}`} className="product-card__link">
        {/* Image Section */}
        <div className="product-card__image-container">
          <div className="product-card__image-wrapper">
            <AnimatePresence mode="wait">
              <motion.div
                key={currentImageIndex}
                variants={imageVariants}
                initial="hidden"
                animate="visible"
                exit="exit"
                className="product-card__image-slide"
              >
                <Image
                  src={product.images?.[currentImageIndex] || product.image}
                  alt={product.name}
                  className="product-card__image"
                  loading="lazy"
                  onLoad={() => setIsImageLoading(false)}
                />
              </motion.div>
            </AnimatePresence>
            
            {/* Quick Actions Overlay */}
            <AnimatePresence>
              {isHovered && (
                <motion.div
                  initial={{ opacity: 0 }}
                  animate={{ opacity: 1 }}
                  exit={{ opacity: 0 }}
                  className="product-card__overlay"
                >
                  <div className="product-card__quick-actions">
                    <Button
                      onClick={handleToggleWishlist}
                      variant="ghost"
                      size="small"
                      className="product-card__quick-action"
                      aria-label={isInWishlist ? 'Remove from wishlist' : 'Add to wishlist'}
                    >
                      {isInWishlist ? (
                        <HeartSolid className="w-5 h-5 text-red-500" />
                      ) : (
                        <HeartIcon className="w-5 h-5" />
                      )}
                    </Button>
                    
                    <Button
                      variant="ghost"
                      size="small"
                      className="product-card__quick-action"
                      aria-label="Quick view"
                    >
                      <EyeIcon className="w-5 h-5" />
                    </Button>
                  </div>
                </motion.div>
              )}
            </AnimatePresence>
            
            {/* Image Navigation Dots */}
            {product.images && product.images.length > 1 && (
              <div className="product-card__image-dots">
                {product.images.map((_, index) => (
                  <button
                    key={index}
                    onClick={(e) => {
                      e.preventDefault();
                      e.stopPropagation();
                      setCurrentImageIndex(index);
                    }}
                    className={`product-card__image-dot ${
                      index === currentImageIndex ? 'active' : ''
                    }`}
                    aria-label={`View image ${index + 1}`}
                  />
                ))}
              </div>
            )}
            
            {/* Badges */}
            <div className="product-card__badges">
              {isOnSale && (
                <Badge variant="sale" className="product-card__badge">
                  -{discountPercentage}%
                </Badge>
              )}
              {product.isNew && (
                <Badge variant="new" className="product-card__badge">
                  New
                </Badge>
              )}
              {isOutOfStock && (
                <Badge variant="out-of-stock" className="product-card__badge">
                  Out of Stock
                </Badge>
              )}
            </div>
          </div>
        </div>
        
        {/* Content Section */}
        <div className="product-card__content">
          <div className="product-card__category">
            {product.category}
          </div>
          
          <h3 className="product-card__title">
            {product.name}
          </h3>
          
          {/* Rating */}
          <div className="product-card__rating">
            <Rating 
              value={product.rating} 
              readonly
              size="small"
            />
            <span className="product-card__review-count">
              ({product.reviewCount})
            </span>
          </div>
          
          {/* Price */}
          <div className="product-card__price">
            <span className="product-card__price-current">
              {formatCurrency(product.price)}
            </span>
            {isOnSale && (
              <span className="product-card__price-original">
                {formatCurrency(product.originalPrice)}
              </span>
            )}
          </div>
          
          {/* Stock Status */}
          {isLowStock && !isOutOfStock && (
            <div className="product-card__stock-warning">
              Only {product.stock} left
            </div>
          )}
        </div>
      </Link>
      
      {/* Add to Cart Button */}
      <div className="product-card__cart-section">
        <AnimatePresence>
          {isHovered && (
            <motion.div
              initial={{ opacity: 0, y: 10 }}
              animate={{ opacity: 1, y: 0 }}
              exit={{ opacity: 0, y: 10 }}
              className="product-card__add-to-cart-container"
            >
              <Button
                onClick={handleAddToCart}
                disabled={isOutOfStock}
                variant={inCartQuantity > 0 ? 'success' : 'primary'}
                size="medium"
                fullWidth
                className="product-card__add-to-cart"
              >
                <ShoppingCartIcon className="w-4 h-4 mr-2" />
                {inCartQuantity > 0 ? `In Cart (${inCartQuantity})` : 'Add to Cart'}
              </Button>
            </motion.div>
          )}
        </AnimatePresence>
      </div>
    </motion.div>
  );
});

ProductCard.displayName = 'ProductCard';

export default ProductCard;
```

This comprehensive E-commerce project demonstrates advanced React concepts including:

## Key Features Implemented

1. **Advanced State Management**: Redux Toolkit with complex state logic
2. **Performance Optimization**: Memoized components and selectors
3. **Rich UI Components**: Interactive product cards with animations
4. **Real-world Business Logic**: Cart management, pricing, discounts
5. **Responsive Design**: Grid and list view modes
6. **Accessibility**: ARIA labels and keyboard navigation
7. **Modern Patterns**: Hooks, Context, and component composition

## Upcoming Sections (Preview)

### Phase 3: Checkout and Payment
- Multi-step checkout process
- Payment integration (Stripe/PayPal)
- Order management system
- Receipt and confirmation pages

### Phase 4: Advanced Features
- Product search with filters
- Recommendation engine
- Wishlist functionality
- User reviews and ratings
- Admin dashboard

### Phase 5: Performance and Testing
- Code splitting and lazy loading
- Performance optimization
- Comprehensive testing suite
- E2E testing with Cypress

## Key Takeaways

This e-commerce project showcases:
1. **Enterprise-level Architecture**: Scalable Redux store structure
2. **Component Design**: Reusable, composable React components
3. **User Experience**: Smooth animations and interactions
4. **Business Logic**: Real-world e-commerce features
5. **Performance**: Optimized for large product catalogs

## Next Steps

Continue building the remaining phases to complete a full-featured e-commerce application that demonstrates mastery of React and modern web development practices.