# 🔌 API Integration Guide

## Overview

This application follows RESTful API patterns with JWT authentication and automatic token refresh. All API calls are centralized through the `apiClient` service.

## 🔧 API Client Setup

### Base Configuration
```javascript
// src/services/apiClient.js
import axios from 'axios';

const apiClient = axios.create({
  baseURL: `${API_BASE_URL}/api`,
  headers: {
    'Content-Type': 'application/json',
    'Accept-Language': 'en',
  },
  withCredentials: true, // For cookie-based auth
});
```

### Authentication Interceptor
```javascript
// Automatic token refresh on 401 errors
apiClient.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401 && !originalRequest._retry) {
      try {
        await apiClient.post('/auth/token/refresh/');
        return apiClient(originalRequest); // Retry original request
      } catch (refreshError) {
        window.location.href = '/auth'; // Redirect to login
      }
    }
    return Promise.reject(error);
  }
);
```

## 🔐 Authentication Endpoints

### Login
```javascript
// Email/Password Login
POST /api/auth/login/
{
  "email": "user@example.com",
  "password": "password123"
}

// Google OAuth Login
POST /api/auth/google/
{
  "id_token": "google_id_token_here"
}
```

### User Management
```javascript
// Get Current User
GET /api/auth/user/

// Update Profile
PATCH /api/auth/user/
{
  "first_name": "John",
  "last_name": "Doe"
}

// Logout
POST /api/auth/logout/
```

## 📦 Product Endpoints

### Product CRUD
```javascript
// Get Products
GET /api/products/
Query params: ?page=1&limit=20&search=laptop&category=electronics

// Create Product
POST /api/products/
{
  "name": "Laptop",
  "sku": "LAP001",
  "price": 999.99,
  "category_id": 1,
  "description": "High-performance laptop"
}

// Update Product
PUT /api/products/{id}/
PATCH /api/products/{id}/

// Delete Product
DELETE /api/products/{id}/
```

### Stock Management
```javascript
// Get Stock Levels
GET /api/stock/levels/

// Adjust Stock
POST /api/stock/adjust/
{
  "product_id": 1,
  "quantity": 50,
  "reason": "Initial stock",
  "location_id": 1
}

// Transfer Stock
POST /api/stock/transfer/
{
  "product_id": 1,
  "from_location": 1,
  "to_location": 2,
  "quantity": 10
}
```

## 🧾 Invoice Endpoints

### Invoice Management
```javascript
// Get Invoices
GET /api/invoices/
Query params: ?status=pending&client_id=123&date_from=2024-01-01

// Create Invoice
POST /api/invoices/
{
  "client_id": 123,
  "items": [
    {
      "product_id": 1,
      "quantity": 2,
      "unit_price": 50.00
    }
  ],
  "notes": "Thank you for your business"
}

// Update Invoice Status
PATCH /api/invoices/{id}/
{
  "status": "paid"
}

// Generate PDF
GET /api/invoices/{id}/pdf/
```

## 💬 Quote Endpoints

### Quote Management
```javascript
// Create Quote
POST /api/quotes/
{
  "client_id": 123,
  "valid_until": "2024-12-31",
  "items": [
    {
      "product_id": 1,
      "quantity": 5,
      "unit_price": 100.00
    }
  ]
}

// Convert Quote to Invoice
POST /api/quotes/{id}/convert-to-invoice/

// Get Quote Status
GET /api/quotes/{id}/status/
```

## 👥 Client Endpoints

### Client Management
```javascript
// Get Clients
GET /api/clients/
Query params: ?search=john&type=individual

// Create Client
POST /api/clients/
{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "+1234567890",
  "address": "123 Main St",
  "client_type": "individual"
}

// Client Sales History
GET /api/clients/{id}/sales-history/
```

## 📊 Dashboard Endpoints

### Metrics
```javascript
// Dashboard Metrics
GET /api/dashboard/metrics/
Response: {
  "total_sales": 15000.00,
  "total_invoices": 45,
  "pending_quotes": 12,
  "low_stock_items": 8,
  "recent_activities": [...]
}

// Sales Chart Data
GET /api/dashboard/sales-chart/
Query params: ?period=7d&groupby=day

// Top Products
GET /api/dashboard/top-products/
Query params: ?period=30d&limit=5
```

## 📈 Reports Endpoints

### Report Generation
```javascript
// Sales Report
GET /api/reports/sales/
Query params: ?date_from=2024-01-01&date_to=2024-01-31&format=json

// Inventory Valuation
GET /api/reports/inventory-valuation/
Query params: ?location_id=1&date=2024-01-31

// Export Reports
GET /api/reports/sales/export/
Query params: ?format=csv&date_from=2024-01-01
```

## 🏢 Company/Settings Endpoints

### Company Setup
```javascript
// Update Company Info
PATCH /api/company/
{
  "name": "My Company",
  "industry": "technology",
  "currency": "USD"
}

// Upload Company Logo
POST /api/company/logo/
Content-Type: multipart/form-data
```

## 🔔 Notification Endpoints

### Real-time Notifications
```javascript
// Get Notifications
GET /api/notifications/
Query params: ?unread=true&limit=10

// Mark as Read
PATCH /api/notifications/{id}/
{
  "is_read": true
}

// Mark All as Read
POST /api/notifications/mark-all-read/
```

## 🛒 Purchase Order Endpoints

### PO Management
```javascript
// Create Purchase Order
POST /api/purchase-orders/
{
  "supplier_id": 123,
  "items": [
    {
      "product_id": 1,
      "quantity": 100,
      "unit_cost": 25.00
    }
  ],
  "expected_delivery": "2024-02-15"
}

// Update PO Status
PATCH /api/purchase-orders/{id}/
{
  "status": "approved"
}

// Receive Items
POST /api/purchase-orders/{id}/receive/
{
  "items": [
    {
      "product_id": 1,
      "quantity_received": 95
    }
  ]
}
```

## 🔧 Service Management Endpoints

### Service Tickets
```javascript
// Create Service Ticket
POST /api/service-tickets/
{
  "client_id": 123,
  "title": "Printer not working",
  "description": "Office printer stopped working",
  "priority": "high",
  "assigned_to": 456
}

// Update Ticket Status
PATCH /api/service-tickets/{id}/
{
  "status": "in_progress",
  "notes": "Investigating the issue"
}
```

## 📝 Error Handling

### Standard Error Responses
```javascript
// Validation Errors (400)
{
  "error": "validation_failed",
  "details": {
    "email": ["This field is required"],
    "price": ["Must be a positive number"]
  }
}

// Authentication Errors (401)
{
  "error": "authentication_required",
  "message": "Please log in to access this resource"
}

// Permission Errors (403)
{
  "error": "permission_denied",
  "message": "You don't have permission to perform this action"
}

// Not Found Errors (404)
{
  "error": "not_found",
  "message": "Product with ID 123 not found"
}

// Server Errors (500)
{
  "error": "internal_server_error",
  "message": "An unexpected error occurred"
}
```

## 🔄 Pagination

### Standard Pagination Response
```javascript
{
  "count": 150,
  "next": "http://api.example.com/products/?page=3",
  "previous": "http://api.example.com/products/?page=1",
  "results": [
    // Array of items
  ]
}
```

## 🔍 Filtering and Searching

### Common Query Parameters
```javascript
// Pagination
?page=2&limit=20

// Sorting
?ordering=-created_at&ordering=name

// Filtering
?status=active&category=electronics&price_min=100&price_max=500

// Searching
?search=laptop&search_fields=name,description,sku

// Date Filtering
?date_from=2024-01-01&date_to=2024-01-31&created_after=2024-01-15
```

## 🔐 Security Considerations

### Authentication Headers
```javascript
// JWT Token (if using token-based auth)
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

// CSRF Token (for cookie-based auth)
X-CSRFToken: csrf_token_value
```

### Rate Limiting
```javascript
// Rate limit headers in response
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1640995200
```

## 📱 WebSocket Endpoints (Optional)

### Real-time Updates
```javascript
// WebSocket connection for real-time notifications
ws://localhost:8000/ws/notifications/

// Stock level updates
ws://localhost:8000/ws/stock-updates/

// Invoice status changes
ws://localhost:8000/ws/invoice-updates/
```

## 🧪 Testing API Integration

### Mock API Responses
```javascript
// For development/testing
if (process.env.NODE_ENV === 'development') {
  // Use mock data
  return mockApiResponse;
} else {
  // Use real API
  return apiClient.get(url);
}
```

### Error Simulation
```javascript
// Simulate network errors for testing
if (process.env.VITE_SIMULATE_ERRORS === 'true') {
  if (Math.random() < 0.1) {
    throw new Error('Simulated network error');
  }
}
```

This API integration guide provides a comprehensive overview of how to interact with the backend services. Adapt the endpoints and data structures to match your specific backend implementation.