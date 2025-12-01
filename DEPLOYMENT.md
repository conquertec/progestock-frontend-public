# 🚀 Deployment Guide

## Quick Deployment Options

### 1. Vercel (Recommended)
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Set environment variables in Vercel dashboard
VITE_API_BASE_URL=your-api-url
VITE_GOOGLE_CLIENT_ID=your-google-client-id
```

### 2. Netlify
```bash
# Build the project
npm run build

# Deploy dist folder to Netlify
# Set environment variables in Netlify settings
```

### 3. Docker
```bash
# Build Docker image
docker build -t inventory-management-demo .

# Run container
docker run -p 3000:3000 inventory-management-demo
```

### 4. Static Hosting
```bash
# Build for production
npm run build

# Upload dist/ folder to your hosting provider
```

## Environment Variables

Set these environment variables for your deployment:

```bash
# Required
VITE_API_BASE_URL=https://your-backend-api.com
VITE_GOOGLE_CLIENT_ID=your-google-oauth-client-id

# Optional
VITE_ENVIRONMENT=production
```

## Pre-deployment Checklist

- [ ] Remove all sensitive information
- [ ] Update API URLs to production endpoints
- [ ] Configure Google OAuth for production domain
- [ ] Test build process: `npm run build`
- [ ] Test production bundle: `npm run preview`
- [ ] Run linting: `npm run lint`
- [ ] Verify environment variables are set
- [ ] Test authentication flow
- [ ] Verify all routes work correctly

## Performance Optimization

The build is already optimized with:
- Code splitting for optimal loading
- Asset compression
- Tree shaking for smaller bundles
- Lazy loading for components
- Optimized image handling

## Security Considerations

- Environment variables are properly configured
- API credentials are not exposed in frontend code
- HTTPS is enforced in production
- CSRF protection is implemented
- XSS protection is in place