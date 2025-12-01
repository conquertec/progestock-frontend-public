# 🧩 Component Architecture Guide

## Component Structure Overview

This application follows a well-organized component architecture that promotes reusability, maintainability, and scalability.

## 📁 Component Organization

```
src/components/
├── auth/              # Authentication related components
├── charts/            # Data visualization components  
├── clients/           # Customer management components
├── common/            # Shared/reusable components
├── contracts/         # Contract management components
├── invoices/          # Invoice related components
├── modals/            # Modal dialog components
├── onboarding/        # User onboarding flow
├── products/          # Product management components
├── purchasing/        # Purchase order components
├── quotes/            # Quote management components
├── routes/            # Route protection components
├── sales/             # Sales related components
├── stock/             # Inventory management components
├── suppliers/         # Supplier management components
├── team/              # Team management components
├── ui/                # Base UI components
└── *.jsx              # Top-level feature components
```

## 🎯 Key Component Categories

### Base UI Components (`ui/`)
Foundational components that form the design system:

- **Button.jsx** - Versatile button component with multiple variants
- **Input.jsx** - Form input component with validation support
- **Modal.jsx** - Base modal component for dialogs
- **Table.jsx** - Data table component with sorting/filtering
- **Card.jsx** - Content container component
- **Toast.jsx** - Notification component
- **DatePicker.jsx** - Date selection component
- **DropDown.jsx** - Dropdown/select component

### Feature Components
Business logic components organized by domain:

#### Dashboard Components
- **DashboardMetrics.jsx** - Key performance indicators
- **ActivityFeed.jsx** - Real-time activity stream
- **QuickActions.jsx** - Fast action buttons
- **StatCard.jsx** - Statistical display cards

#### Chart Components (`charts/`)
- **SalesTrendChart.jsx** - Sales performance visualization
- **TopProductsChart.jsx** - Best-performing products chart
- **ApprovalStatusChart.jsx** - Approval workflow visualization

#### Inventory Components
- **LowStockTable.jsx** - Low inventory warnings
- **LowStockWarning.jsx** - Stock level alerts
- **ProductForm.jsx** - Product creation/editing
- **AddEditProductModal.jsx** - Product modal dialog

#### Financial Components
- **QuickCreateInvoiceForm.jsx** - Fast invoice creation
- **RecordPaymentModal.jsx** - Payment recording
- **InvoicePDF.jsx** - PDF invoice generation
- **QuoteForm.jsx** - Quote creation form

### Layout Components (`layouts/`)
- **MainLayout.jsx** - Primary application layout
- **AuthLayout.jsx** - Authentication page layout

### Common Components (`common/`)
Shared components used across features:

- **Header.jsx** - Application header
- **LanguageSwitcher.jsx** - Multi-language support
- **PageTitle.jsx** - Consistent page titles
- **FilterDatePicker.jsx** - Date range filtering
- **SlideOver.jsx** - Side panel component
- **SetupWizard.jsx** - Onboarding wizard

## 🔧 Component Patterns

### 1. Container vs Presentational Components
```jsx
// Container Component (handles logic)
const ProductsPage = () => {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(true);
  
  // Business logic here
  
  return <ProductList products={products} loading={loading} />;
};

// Presentational Component (handles display)
const ProductList = ({ products, loading }) => {
  if (loading) return <LoadingSpinner />;
  
  return (
    <div>
      {products.map(product => (
        <ProductCard key={product.id} product={product} />
      ))}
    </div>
  );
};
```

### 2. Compound Components
```jsx
// Modal with compound pattern
<Modal>
  <Modal.Header>Title</Modal.Header>
  <Modal.Body>Content</Modal.Body>
  <Modal.Footer>Actions</Modal.Footer>
</Modal>
```

### 3. Render Props Pattern
```jsx
// Data fetching with render props
<DataFetcher url="/api/products">
  {({ data, loading, error }) => (
    loading ? <Spinner /> : <ProductList products={data} />
  )}
</DataFetcher>
```

### 4. Higher-Order Components (HOCs)
```jsx
// Authentication wrapper
const withAuth = (WrappedComponent) => {
  return (props) => {
    const { isAuthenticated } = useAuth();
    
    if (!isAuthenticated) {
      return <LoginPrompt />;
    }
    
    return <WrappedComponent {...props} />;
  };
};
```

## 🎨 Styling Approach

### Tailwind CSS Classes
Components use Tailwind CSS for styling:

```jsx
const Button = ({ variant = 'primary', size = 'md', children, ...props }) => {
  const baseClasses = 'font-medium rounded-lg transition-colors duration-200';
  
  const variants = {
    primary: 'bg-blue-600 text-white hover:bg-blue-700',
    secondary: 'bg-gray-200 text-gray-900 hover:bg-gray-300',
    danger: 'bg-red-600 text-white hover:bg-red-700'
  };
  
  const sizes = {
    sm: 'px-3 py-1.5 text-sm',
    md: 'px-4 py-2',
    lg: 'px-6 py-3 text-lg'
  };
  
  const classes = `${baseClasses} ${variants[variant]} ${sizes[size]}`;
  
  return (
    <button className={classes} {...props}>
      {children}
    </button>
  );
};
```

## 🔄 State Management Patterns

### 1. Local State with useState
```jsx
const ProductForm = () => {
  const [formData, setFormData] = useState({
    name: '',
    price: '',
    description: ''
  });
  
  const handleChange = (field, value) => {
    setFormData(prev => ({ ...prev, [field]: value }));
  };
  
  // Component logic
};
```

### 2. Context for Global State
```jsx
// Context creation
const ThemeContext = createContext();

// Provider component
export const ThemeProvider = ({ children }) => {
  const [theme, setTheme] = useState('light');
  
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
};

// Hook for consuming context
export const useTheme = () => {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider');
  }
  return context;
};
```

### 3. Custom Hooks for Logic Reuse
```jsx
// Custom hook for API calls
const useApi = (url) => {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    fetchData();
  }, [url]);
  
  const fetchData = async () => {
    try {
      setLoading(true);
      const response = await apiClient.get(url);
      setData(response.data);
    } catch (err) {
      setError(err);
    } finally {
      setLoading(false);
    }
  };
  
  return { data, loading, error, refetch: fetchData };
};
```

## 📝 Component Documentation

### PropTypes Usage
```jsx
import PropTypes from 'prop-types';

const ProductCard = ({ product, onEdit, onDelete }) => {
  // Component implementation
};

ProductCard.propTypes = {
  product: PropTypes.shape({
    id: PropTypes.number.isRequired,
    name: PropTypes.string.isRequired,
    price: PropTypes.number.isRequired
  }).isRequired,
  onEdit: PropTypes.func,
  onDelete: PropTypes.func
};

ProductCard.defaultProps = {
  onEdit: () => {},
  onDelete: () => {}
};
```

### Component Comments
```jsx
/**
 * ProductCard Component
 * 
 * Displays product information in a card format with edit/delete actions
 * 
 * @param {Object} product - Product data object
 * @param {Function} onEdit - Callback when edit button is clicked
 * @param {Function} onDelete - Callback when delete button is clicked
 */
const ProductCard = ({ product, onEdit, onDelete }) => {
  // Implementation
};
```

## 🧪 Testing Patterns

### Component Testing
```jsx
// Example test structure
import { render, screen, fireEvent } from '@testing-library/react';
import { Button } from '../ui/Button';

describe('Button Component', () => {
  it('renders with correct text', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });
  
  it('calls onClick when clicked', () => {
    const handleClick = jest.fn();
    render(<Button onClick={handleClick}>Click me</Button>);
    
    fireEvent.click(screen.getByText('Click me'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
});
```

## 🔄 Component Lifecycle

### Functional Components with Hooks
```jsx
const ProductComponent = () => {
  // State initialization
  const [products, setProducts] = useState([]);
  
  // Side effects
  useEffect(() => {
    // Component mount logic
    fetchProducts();
    
    return () => {
      // Cleanup logic
      cancelRequests();
    };
  }, []);
  
  // Update effects
  useEffect(() => {
    // Logic that runs when products change
    updateDocumentTitle();
  }, [products]);
  
  // Component logic
  const fetchProducts = async () => {
    // Implementation
  };
  
  // Render
  return <div>{/* JSX */}</div>;
};
```

## 📋 Best Practices

### 1. Component Composition
```jsx
// Good - Composable components
const ProductCard = ({ children, product }) => (
  <div className="card">
    <ProductHeader product={product} />
    {children}
    <ProductFooter product={product} />
  </div>
);

// Usage
<ProductCard product={product}>
  <ProductDescription description={product.description} />
  <ProductActions onEdit={handleEdit} onDelete={handleDelete} />
</ProductCard>
```

### 2. Error Boundaries
```jsx
class ErrorBoundary extends Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }
  
  static getDerivedStateFromError(error) {
    return { hasError: true };
  }
  
  componentDidCatch(error, errorInfo) {
    console.error('Component error:', error, errorInfo);
  }
  
  render() {
    if (this.state.hasError) {
      return <ErrorFallback />;
    }
    
    return this.props.children;
  }
}
```

### 3. Performance Optimization
```jsx
// Memoization for expensive calculations
const ExpensiveComponent = ({ data }) => {
  const expensiveValue = useMemo(() => {
    return heavyCalculation(data);
  }, [data]);
  
  return <div>{expensiveValue}</div>;
};

// Callback memoization
const ParentComponent = () => {
  const handleClick = useCallback((id) => {
    // Handle click logic
  }, []);
  
  return (
    <div>
      {items.map(item => (
        <ChildComponent 
          key={item.id} 
          item={item} 
          onClick={handleClick}
        />
      ))}
    </div>
  );
};
```

This component architecture ensures maintainable, scalable, and performant React applications with clear separation of concerns and reusable patterns.