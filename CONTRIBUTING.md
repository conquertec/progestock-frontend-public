# 🤝 Contributing Guide

## Welcome Contributors!

Thank you for your interest in contributing to this inventory management system demo. This guide will help you get started with contributing to the project.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Code Standards](#code-standards)
- [Testing](#testing)
- [Documentation](#documentation)
- [Pull Request Process](#pull-request-process)

## 🤝 Code of Conduct

### Our Standards

- **Be Respectful**: Treat all contributors with respect
- **Be Inclusive**: Welcome contributors from all backgrounds
- **Be Collaborative**: Work together to improve the project
- **Be Constructive**: Provide helpful feedback and suggestions

### Unacceptable Behavior

- Harassment or discrimination of any kind
- Trolling or inflammatory comments
- Publishing private information without permission
- Any other conduct inappropriate in a professional setting

## 🚀 Getting Started

### Prerequisites

- Node.js 18 or higher
- npm or yarn package manager
- Git for version control
- Code editor (VS Code recommended)

### Initial Setup

1. **Fork the Repository**
   ```bash
   # Fork the repo on GitHub, then clone your fork
   git clone https://github.com/yourusername/inventory-management-demo.git
   cd inventory-management-demo
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Set Up Environment**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. **Start Development Server**
   ```bash
   npm run dev
   ```

## 🔄 Development Workflow

### Branch Strategy

We use a simplified Git workflow:

- `main` - Production-ready code
- `develop` - Development branch
- `feature/*` - New features
- `bugfix/*` - Bug fixes
- `hotfix/*` - Critical production fixes

### Creating a Feature Branch

```bash
# Update your local main branch
git checkout main
git pull origin main

# Create and switch to a new feature branch
git checkout -b feature/your-feature-name

# Make your changes and commit
git add .
git commit -m "Add: Brief description of changes"

# Push to your fork
git push origin feature/your-feature-name
```

### Commit Message Convention

We follow conventional commit format:

```
type(scope): description

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Build process or auxiliary tool changes

**Examples:**
```bash
git commit -m "feat(products): add bulk import functionality"
git commit -m "fix(auth): resolve login redirect issue"
git commit -m "docs(api): update authentication examples"
```

## 📝 Code Standards

### JavaScript/React Guidelines

1. **Use Functional Components**
   ```jsx
   // ✅ Good
   const ProductCard = ({ product }) => {
     return <div>{product.name}</div>;
   };

   // ❌ Avoid
   class ProductCard extends Component {
     render() {
       return <div>{this.props.product.name}</div>;
     }
   }
   ```

2. **Use Hooks Properly**
   ```jsx
   // ✅ Good
   const [products, setProducts] = useState([]);
   
   useEffect(() => {
     fetchProducts();
   }, []);

   // ❌ Avoid missing dependencies
   useEffect(() => {
     fetchProducts(searchTerm);
   }, []); // Missing searchTerm dependency
   ```

3. **Component Structure**
   ```jsx
   // ✅ Good structure
   const ProductForm = ({ onSubmit, initialData }) => {
     // 1. State declarations
     const [formData, setFormData] = useState(initialData);
     
     // 2. Custom hooks
     const { user } = useAuth();
     
     // 3. Event handlers
     const handleSubmit = (e) => {
       e.preventDefault();
       onSubmit(formData);
     };
     
     // 4. Effects
     useEffect(() => {
       setFormData(initialData);
     }, [initialData]);
     
     // 5. Render
     return <form onSubmit={handleSubmit}>...</form>;
   };
   ```

### CSS/Styling Guidelines

1. **Use Tailwind Classes**
   ```jsx
   // ✅ Good
   <button className="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded">
     Click me
   </button>

   // ❌ Avoid inline styles
   <button style={{ backgroundColor: 'blue', color: 'white' }}>
     Click me
   </button>
   ```

2. **Component-specific Styles**
   ```jsx
   // ✅ Good - Use CSS modules or styled-components for complex styles
   import styles from './ProductCard.module.css';
   
   const ProductCard = () => (
     <div className={styles.productCard}>
       Content
     </div>
   );
   ```

### File Organization

```
src/
├── components/
│   ├── ui/              # Base UI components
│   ├── features/        # Feature-specific components
│   └── layout/          # Layout components
├── hooks/               # Custom React hooks
├── services/            # API services
├── utils/               # Utility functions
├── context/             # React context providers
└── pages/               # Route components
```

### Naming Conventions

- **Components**: PascalCase (`ProductCard.jsx`)
- **Files**: camelCase (`useAuth.js`)
- **Variables**: camelCase (`productData`)
- **Constants**: UPPER_SNAKE_CASE (`API_BASE_URL`)
- **CSS Classes**: kebab-case (`product-card`)

## 🧪 Testing

### Writing Tests

1. **Component Tests**
   ```jsx
   import { render, screen, fireEvent } from '@testing-library/react';
   import { ProductCard } from './ProductCard';

   describe('ProductCard', () => {
     const mockProduct = {
       id: 1,
       name: 'Test Product',
       price: 99.99
     };

     it('displays product information', () => {
       render(<ProductCard product={mockProduct} />);
       
       expect(screen.getByText('Test Product')).toBeInTheDocument();
       expect(screen.getByText('$99.99')).toBeInTheDocument();
     });

     it('calls onEdit when edit button is clicked', () => {
       const onEdit = jest.fn();
       render(<ProductCard product={mockProduct} onEdit={onEdit} />);
       
       fireEvent.click(screen.getByText('Edit'));
       expect(onEdit).toHaveBeenCalledWith(mockProduct);
     });
   });
   ```

2. **Hook Tests**
   ```jsx
   import { renderHook, act } from '@testing-library/react';
   import { useProductForm } from './useProductForm';

   describe('useProductForm', () => {
     it('updates form data correctly', () => {
       const { result } = renderHook(() => useProductForm());
       
       act(() => {
         result.current.updateField('name', 'New Product');
       });
       
       expect(result.current.formData.name).toBe('New Product');
     });
   });
   ```

### Running Tests

```bash
# Run all tests
npm run test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage

# Run specific test file
npm run test ProductCard.test.jsx
```

## 📚 Documentation

### Code Documentation

1. **Component Documentation**
   ```jsx
   /**
    * ProductCard displays product information in a card format
    * 
    * @param {Object} product - Product data object
    * @param {string} product.name - Product name
    * @param {number} product.price - Product price
    * @param {Function} onEdit - Callback when edit is clicked
    * @param {Function} onDelete - Callback when delete is clicked
    */
   const ProductCard = ({ product, onEdit, onDelete }) => {
     // Implementation
   };
   ```

2. **Function Documentation**
   ```javascript
   /**
    * Formats currency value with proper locale
    * 
    * @param {number} value - Numeric value to format
    * @param {string} currency - Currency code (USD, EUR, etc.)
    * @param {string} locale - Locale for formatting
    * @returns {string} Formatted currency string
    */
   const formatCurrency = (value, currency = 'USD', locale = 'en-US') => {
     return new Intl.NumberFormat(locale, {
       style: 'currency',
       currency: currency
     }).format(value);
   };
   ```

### API Documentation

When adding new API endpoints, update the `API_INTEGRATION.md` file:

```markdown
### New Endpoint

```javascript
// Description of what the endpoint does
POST /api/endpoint/
{
  "param1": "value1",
  "param2": "value2"
}

Response:
{
  "success": true,
  "data": { ... }
}
```
```

## 🔍 Pull Request Process

### Before Submitting

1. **Run Quality Checks**
   ```bash
   # Lint your code
   npm run lint
   
   # Run tests
   npm run test
   
   # Build the project
   npm run build
   ```

2. **Update Documentation**
   - Update README.md if needed
   - Add/update component documentation
   - Update API documentation for backend changes

3. **Self-Review**
   - Review your own changes
   - Check for console.log statements
   - Ensure no sensitive data is committed

### Pull Request Template

When creating a PR, use this template:

```markdown
## Description
Brief description of the changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed

## Screenshots (if applicable)
Add screenshots for UI changes

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] Tests added/updated
```

### Review Process

1. **Automated Checks**
   - All CI checks must pass
   - Code coverage should not decrease
   - Build must succeed

2. **Code Review**
   - At least one reviewer approval required
   - Address all review comments
   - Re-request review after changes

3. **Merge**
   - Use "Squash and merge" for feature branches
   - Delete branch after merge

## 🐛 Reporting Issues

### Bug Reports

Use the bug report template:

```markdown
## Bug Description
Clear description of the bug

## Steps to Reproduce
1. Go to '...'
2. Click on '...'
3. See error

## Expected Behavior
What should happen

## Screenshots
Add screenshots if helpful

## Environment
- Browser: [e.g., Chrome 91]
- Device: [e.g., Desktop, Mobile]
- Version: [e.g., 1.0.0]
```

### Feature Requests

```markdown
## Feature Description
Clear description of the feature

## Use Case
Why is this feature needed?

## Proposed Solution
Your proposed solution

## Additional Context
Any other context about the feature
```

## 🎯 Areas for Contribution

### High Priority
- Bug fixes and performance improvements
- Test coverage improvements
- Accessibility enhancements
- Documentation improvements

### Medium Priority
- New component features
- UI/UX improvements
- Code refactoring
- Integration improvements

### Low Priority
- Nice-to-have features
- Experimental features
- Research and exploration

## 📞 Getting Help

- **GitHub Issues**: For bugs and feature requests
- **GitHub Discussions**: For questions and general discussion
- **Code Review**: Request reviews from maintainers

## 🎉 Recognition

Contributors will be recognized in:
- README.md contributors section
- Release notes for significant contributions
- GitHub contributors graph

Thank you for contributing to make this project better! 🚀