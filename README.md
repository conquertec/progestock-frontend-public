# 📦 Inventory Management System - React Demo

A modern, full-featured inventory and business management application built with React 19, Vite, and Tailwind CSS. This demo showcases key features of a comprehensive ERP/inventory system without sensitive data.

## 🚀 Key Features

### 📊 Dashboard & Analytics
- **Real-time Metrics**: Sales, stock levels, and performance indicators
- **Interactive Charts**: Sales trends, top products, approval status tracking
- **Activity Feed**: Real-time business activity tracking
- **Quick Actions**: Fast access to common tasks

### 📦 Inventory Management
- **Product Catalog**: Complete product management with categories and locations
- **Stock Control**: Real-time stock tracking with low stock warnings
- **Stock Adjustments**: Easy stock level adjustments and transfers
- **Parts Management**: Track parts and components separately

### 💼 Business Operations
- **Quote Management**: Create, edit, and track customer quotes
- **Invoice Generation**: Professional invoice creation with PDF export
- **Purchase Orders**: Supplier purchase order management
- **Client Management**: Comprehensive customer relationship management
- **Supplier Management**: Vendor and supplier tracking

### 🎯 Service Management
- **Service Tickets**: Track customer service requests
- **Contract Management**: Manage service contracts
- **Service Catalog**: Organize available services

### 📈 Reports & Analytics
- **Sales Reports**: Detailed sales performance analysis
- **Inventory Valuation**: Current stock value assessments
- **Quote Conversion**: Track quote-to-sale conversion rates
- **Custom Reports**: Flexible reporting system

### 👥 Team & Collaboration
- **Team Management**: Invite and manage team members
- **Role-based Access**: Secure access control
- **Activity Tracking**: Monitor user activities
- **Notifications**: Real-time alerts and updates

## 🛠 Technical Stack

- **Frontend**: React 19 with JSX
- **Build Tool**: Vite (fast development and building)
- **Styling**: Tailwind CSS with custom components
- **Routing**: React Router DOM v6
- **Charts**: Recharts for data visualization
- **HTTP Client**: Axios with interceptors
- **Internationalization**: i18next with multiple language support
- **Authentication**: JWT with Google OAuth integration
- **State Management**: React Context API
- **Icons**: Heroicons, Lucide React, and HugeIcons

## 🏗 Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── auth/           # Authentication components
│   ├── charts/         # Chart components
│   ├── common/         # Common/shared components
│   ├── modals/         # Modal dialogs
│   ├── ui/            # Base UI components
│   └── ...            # Feature-specific components
├── pages/              # Route pages
├── services/           # API services
├── context/            # React context providers
├── hooks/              # Custom React hooks
├── utils/              # Utility functions
├── layouts/            # Layout components
└── assets/             # Static assets

public/
├── locales/            # Translation files
│   ├── en/            # English translations
│   └── fr/            # French translations
└── ...                # Static files
```

## 🚦 Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd inventory-management-demo
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and configure:
   ```
   VITE_API_BASE_URL=http://localhost:8000
   VITE_GOOGLE_CLIENT_ID=your-google-client-id
   ```

4. **Start development server**
   ```bash
   npm run dev
   ```

5. **Build for production**
   ```bash
   npm run build
   ```

## 🔧 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## 🌍 Internationalization

The application supports multiple languages:
- **English (en)** - Default language
- **French (fr)** - Complete translation

Language switching is handled automatically based on browser preferences or manual selection.

## 📱 Responsive Design

- **Mobile First**: Optimized for mobile devices
- **Tablet Support**: Enhanced tablet experience
- **Desktop**: Full-featured desktop interface
- **Touch Friendly**: Optimized touch interactions

## 🔐 Authentication Features

- **Email/Password**: Traditional authentication
- **Google OAuth**: One-click Google sign-in
- **JWT Tokens**: Secure token-based authentication
- **Auto-refresh**: Automatic token renewal
- **Password Reset**: Secure password recovery

## 🎨 UI Components

### Base Components
- **Button**: Multiple variants and sizes
- **Input**: Various input types with validation
- **Modal**: Flexible modal dialogs
- **Table**: Data tables with sorting/filtering
- **Cards**: Information display cards
- **Toast**: Notification system

### Advanced Components
- **Date Picker**: Advanced date selection
- **Dropdown**: Multi-select dropdowns
- **Charts**: Interactive data visualization
- **File Upload**: Drag-and-drop file handling

## 📊 Chart Types

- **Line Charts**: Trend analysis
- **Bar Charts**: Comparative data
- **Pie Charts**: Distribution analysis
- **Area Charts**: Volume over time

## 🔄 State Management

The application uses React Context for state management:
- **AuthContext**: User authentication state
- **ThemeContext**: UI theme preferences
- **LanguageContext**: Internationalization
- **AlertContext**: Global notifications
- **ToastContext**: Toast notifications

## 🛡 Security Features

- **CSRF Protection**: Cross-site request forgery protection
- **XSS Prevention**: Input sanitization
- **Secure Headers**: Security-focused HTTP headers
- **Role-based Access**: Granular permission control

## 🚀 Deployment

### Vercel (Recommended)
1. Connect your GitHub repository to Vercel
2. Set environment variables in Vercel dashboard
3. Deploy automatically on git push

### Docker
```bash
docker build -t inventory-app .
docker run -p 3000:3000 inventory-app
```

### Traditional Hosting
```bash
npm run build
# Upload dist/ folder to your web server
```

## 📈 Performance Optimizations

- **Code Splitting**: Automatic route-based splitting
- **Lazy Loading**: Components loaded on demand
- **Image Optimization**: Automatic image compression
- **Bundle Analysis**: Webpack bundle analyzer
- **Caching**: Intelligent browser caching

## 🧪 Testing (Recommended Setup)

While this demo doesn't include tests, here's a recommended testing setup:

```bash
npm install --save-dev vitest @testing-library/react @testing-library/jest-dom
```

## 📦 Key Dependencies

- **react**: ^19.1.1
- **react-router-dom**: ^6.30.1
- **axios**: ^1.12.2
- **tailwindcss**: ^4.1.13
- **i18next**: ^25.5.2
- **recharts**: ^3.2.1
- **@react-oauth/google**: ^0.12.2

## 🤝 Contributing

This is a demo application. For contribution guidelines:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This demo is provided as-is for educational and demonstration purposes.

## 🆘 Support

For questions about the demo:
- Create an issue in the repository
- Check the documentation in `/docs`
- Review the component examples

## 🔮 Future Enhancements

Potential areas for expansion:
- **Mobile App**: React Native companion
- **Advanced Analytics**: ML-powered insights
- **Integrations**: Third-party service connections
- **API Documentation**: Comprehensive API docs
- **Testing Suite**: Complete test coverage
- **Performance Monitoring**: Real-time performance tracking

---

**Note**: This is a demonstration application. Remove any sensitive information and configure proper environment variables before deploying to production.