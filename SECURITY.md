# 🔐 Security Guidelines

## Overview

This document outlines security best practices and guidelines for the inventory management system. Security is a top priority, and all contributors should follow these guidelines.

## 🔑 Authentication & Authorization

### JWT Token Management
- Tokens are automatically refreshed before expiration
- Secure token storage using HTTP-only cookies
- Automatic logout on token expiration
- CSRF protection for cookie-based authentication

### Password Security
- Minimum password requirements enforced
- Password strength validation
- Secure password reset flow
- Protection against brute force attacks

### OAuth Integration
- Secure Google OAuth implementation
- Proper scope validation
- State parameter validation
- Secure token handling

## 🛡️ Data Protection

### Input Validation
- All user inputs are validated and sanitized
- XSS protection through proper escaping
- SQL injection prevention (backend)
- File upload validation and restrictions

### Sensitive Data Handling
- No sensitive data in frontend code
- Environment variables for configuration
- Secure API communication over HTTPS
- Data encryption in transit and at rest

## 🔒 Frontend Security

### Environment Variables
```bash
# ✅ Good - Use environment variables for configuration
VITE_API_BASE_URL=https://your-api.com
VITE_GOOGLE_CLIENT_ID=your-client-id

# ❌ Never put secrets in frontend code
const API_KEY = "secret-key-here"; // Don't do this!
```

### Content Security Policy
```html
<!-- Recommended CSP headers -->
<meta http-equiv="Content-Security-Policy" 
      content="default-src 'self'; 
               script-src 'self' 'unsafe-inline' https://accounts.google.com;
               style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
               font-src 'self' https://fonts.gstatic.com;">
```

### XSS Prevention
```jsx
// ✅ Good - React automatically escapes content
<div>{user.name}</div>

// ❌ Dangerous - Using dangerouslySetInnerHTML without sanitization
<div dangerouslySetInnerHTML={{ __html: userContent }} />

// ✅ Good - Sanitize HTML content
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(userContent) }} />
```

## 🔐 API Security

### Request Headers
```javascript
// Always include security headers
const securityHeaders = {
  'X-Content-Type-Options': 'nosniff',
  'X-Frame-Options': 'DENY',
  'X-XSS-Protection': '1; mode=block',
  'Referrer-Policy': 'strict-origin-when-cross-origin'
};
```

### Error Handling
```javascript
// ✅ Good - Don't expose sensitive information in errors
catch (error) {
  if (error.response?.status === 401) {
    // Handle authentication error
    redirectToLogin();
  } else {
    // Log detailed error for debugging (server-side only)
    console.error('API Error:', error);
    // Show generic error to user
    showError('Something went wrong. Please try again.');
  }
}

// ❌ Bad - Exposing internal details
catch (error) {
  alert(`Error: ${error.response.data.internal_message}`);
}
```

## 🛡️ Component Security

### Form Validation
```jsx
// ✅ Good - Validate all inputs
const validateForm = (data) => {
  const errors = {};
  
  // Email validation
  if (!data.email || !/\S+@\S+\.\S+/.test(data.email)) {
    errors.email = 'Valid email is required';
  }
  
  // Sanitize text inputs
  if (data.description) {
    data.description = data.description.replace(/<[^>]*>/g, '');
  }
  
  return errors;
};
```

### File Upload Security
```jsx
// ✅ Good - Validate file types and sizes
const validateFile = (file) => {
  const allowedTypes = ['image/jpeg', 'image/png', 'image/gif'];
  const maxSize = 5 * 1024 * 1024; // 5MB
  
  if (!allowedTypes.includes(file.type)) {
    throw new Error('Invalid file type');
  }
  
  if (file.size > maxSize) {
    throw new Error('File too large');
  }
  
  return true;
};
```

## 🔒 State Management Security

### Context Security
```jsx
// ✅ Good - Don't store sensitive data in React state/context
const AuthContext = createContext();

export const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);
  const [isAuthenticated, setIsAuthenticated] = useState(false);
  
  // ❌ Don't store tokens in React state
  // const [accessToken, setAccessToken] = useState(null);
  
  return (
    <AuthContext.Provider value={{ user, isAuthenticated }}>
      {children}
    </AuthContext.Provider>
  );
};
```

### Local Storage Security
```javascript
// ✅ Good - Only store non-sensitive data
localStorage.setItem('theme', 'dark');
localStorage.setItem('language', 'en');

// ❌ Never store sensitive data in localStorage
// localStorage.setItem('access_token', token);
// localStorage.setItem('user_password', password);
```

## 🌐 Network Security

### HTTPS Enforcement
```javascript
// ✅ Good - Always use HTTPS in production
const API_BASE_URL = process.env.NODE_ENV === 'production' 
  ? 'https://api.yourapp.com'
  : 'http://localhost:8000';
```

### Request Validation
```javascript
// ✅ Good - Validate and sanitize request data
const createProduct = async (productData) => {
  // Validate required fields
  if (!productData.name || !productData.price) {
    throw new Error('Name and price are required');
  }
  
  // Sanitize data
  const sanitizedData = {
    name: productData.name.trim(),
    price: parseFloat(productData.price),
    description: productData.description?.replace(/<[^>]*>/g, '') || ''
  };
  
  return apiClient.post('/products/', sanitizedData);
};
```

## 🔍 Security Monitoring

### Error Logging
```javascript
// ✅ Good - Log security events (server-side)
const logSecurityEvent = (event, details) => {
  // Only log to server, never to console in production
  if (process.env.NODE_ENV === 'production') {
    // Send to monitoring service
    monitoringService.logEvent(event, details);
  } else {
    console.warn(`Security Event: ${event}`, details);
  }
};
```

### Failed Authentication Tracking
```javascript
// Track failed login attempts
const handleLoginFailure = (email) => {
  // Implement rate limiting
  const attempts = getFailedAttempts(email);
  
  if (attempts > 5) {
    // Lock account or require CAPTCHA
    triggerSecurityMeasures(email);
  }
  
  logSecurityEvent('failed_login', { email, attempts: attempts + 1 });
};
```

## 🔧 Development Security

### Environment Setup
```bash
# ✅ Good - Use different configs for different environments
# .env.development
VITE_API_BASE_URL=http://localhost:8000
VITE_DEBUG=true

# .env.production
VITE_API_BASE_URL=https://api.yourapp.com
VITE_DEBUG=false
```

### Code Review Security
- Review all authentication/authorization code
- Check for hard-coded secrets
- Validate input handling
- Review file upload implementations
- Check error handling for information disclosure

### Dependencies
```bash
# Regular security audits
npm audit

# Fix vulnerabilities
npm audit fix

# Check for known vulnerabilities
npx retire

# Update dependencies regularly
npm update
```

## 📋 Security Checklist

### Before Deployment
- [ ] All secrets moved to environment variables
- [ ] HTTPS enforced for all API calls
- [ ] Input validation implemented
- [ ] XSS protection in place
- [ ] CSRF protection enabled
- [ ] File upload restrictions configured
- [ ] Error handling doesn't expose sensitive data
- [ ] Security headers configured
- [ ] Dependencies updated and audited
- [ ] Authentication flow tested
- [ ] Authorization rules verified

### Regular Security Tasks
- [ ] Monthly dependency audits
- [ ] Review access logs
- [ ] Update security documentation
- [ ] Test backup and recovery procedures
- [ ] Review user permissions
- [ ] Update security policies

## 🚨 Incident Response

### Security Incident Procedure
1. **Identify**: Detect and confirm the security incident
2. **Contain**: Limit the scope and impact
3. **Assess**: Determine the extent of the breach
4. **Notify**: Inform stakeholders as required
5. **Recover**: Restore normal operations
6. **Learn**: Document lessons learned and improve

### Contact Information
- Security Team: security@yourcompany.com
- Emergency Contact: +1-xxx-xxx-xxxx

## 📚 Additional Resources

### Security Tools
- **ESLint Security Plugin**: Detect security issues in code
- **Snyk**: Vulnerability scanning for dependencies
- **OWASP ZAP**: Web application security testing
- **SonarQube**: Code quality and security analysis

### Security References
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [React Security Best Practices](https://blog.sqreen.com/security-tips-for-react/)
- [Node.js Security Checklist](https://blog.risingstack.com/node-js-security-checklist/)
- [Web Security Guidelines](https://infosec.mozilla.org/guidelines/web_security)

## 🔒 Reporting Security Issues

If you discover a security vulnerability, please:

1. **Do NOT** open a public GitHub issue
2. Email security@yourcompany.com with details
3. Include steps to reproduce the issue
4. Allow time for the issue to be addressed before disclosure

We appreciate responsible disclosure and will acknowledge security reports promptly.

---

Remember: Security is everyone's responsibility. When in doubt, choose the more secure approach.