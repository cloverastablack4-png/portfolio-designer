# Wajiha Jabeen Portfolio CMS - Quick Start Guide

## 🎯 Access the CMS

### Development
1. Run the dev server: `npm run dev`
2. Navigate to: `http://localhost:5173/cms/login`
3. Login with demo credentials:
   - **Email**: `admin@wajiha.com`
   - **Password**: `password123`

### Production Build
```bash
npm run build
npm run preview
```

## 📍 Main Routes

All routes are prefixed with `/cms`

### Public Routes
- `/login` - Login page

### Protected Routes (Require Authentication)
- `/dashboard` - Main dashboard with statistics
- `/projects` - Projects list and management
- `/projects/new` - Add new project
- `/projects/:id/edit` - Edit existing project
- `/categories` - Category management
- `/testimonials` - Testimonials management
- `/clients` - Client logos management
- `/settings/website` - Website content settings
- `/settings/social` - Social media links
- `/profile` - User profile and security settings

## 🚀 Features Overview

### 1. Dashboard
- View portfolio statistics
- Recent activity feed
- Portfolio health indicators
- Quick access to all features

### 2. Projects Management
- **List View**: Browse all projects with search and filter
- **Add Project**: Create new projects with:
  - Title, slug, descriptions
  - Category selection
  - Thumbnail and gallery uploads
  - Featured flag
  - Status (Published/Draft/Archived)
- **Edit Project**: Modify existing projects
- **Delete Project**: Remove projects with confirmation
- **Features**: Search, filter, pagination

### 3. Categories
- **Create**: Add new project categories
- **Edit**: Modify category details
- **Delete**: Remove categories
- **Status**: Set active/inactive status
- **View**: Grid-based category cards

### 4. Testimonials
- **Add**: New client testimonials with ratings
- **Rating**: 1-5 star system
- **Images**: Client profile images
- **Status**: Publish or draft testimonials
- **Manage**: Edit and delete testimonials

### 5. Client Logos
- **Upload**: Add company logos
- **Grid View**: Display in grid layout
- **Website**: Link to company websites
- **Manage**: Edit and delete entries

### 6. Settings

#### Website Settings
- Hero section (title, subtitle, description, image)
- About section (description, experience years)
- Skills list management

#### Social Media Settings
- Facebook URL
- Instagram URL
- Behance URL
- WhatsApp Number
- Email Address

#### Profile Settings
- Full name
- Email address (read-only)
- Profile image
- Password change
- Security options

## 🎨 Design Features

### User Interface
- Dark theme with purple accents
- Responsive design (Mobile, Tablet, Desktop)
- Smooth transitions and animations
- Glassmorphism effects
- Professional styling

### Components
- Reusable form components
- Modal dialogs for confirmations
- Toast notifications
- Loading states
- Empty states
- Pagination
- Search functionality
- Drag-and-drop uploads

## 🔐 Authentication

### Session Management
- Login credentials stored securely
- "Remember Me" functionality
- Automatic logout after session expiration
- Protected routes with authentication checks

### Security
- Token-based authentication
- Password validation
- Form input sanitization
- CORS-ready for API integration

## 📱 Responsive Features

### Mobile
- Hamburger menu sidebar
- Touch-friendly buttons
- Optimized table layouts
- Full-width forms

### Tablet & Desktop
- Permanent sidebar
- Multi-column grids
- Advanced filtering
- Hover effects

## 🔄 Data Management

### Mock Data
- 4 sample projects
- 4 sample categories
- 3 sample testimonials
- 4 sample client logos
- Realistic activity logs

### API Ready
- Fully prepared for Laravel API integration
- Service layer for easy backend connection
- Error handling and validation
- Loading states for async operations

## 🛠️ Common Tasks

### Adding a New Project
1. Go to `/projects`
2. Click "Add Project"
3. Fill in project details
4. Upload thumbnail
5. Add gallery images
6. Set status and featured flag
7. Click "Save Project"

### Managing Categories
1. Go to `/categories`
2. Click "Add Category"
3. Enter category name and description
4. Set status (active/inactive)
5. Click "Save"

### Updating Settings
1. Go to appropriate settings page
2. Modify the fields
3. Click "Save Changes"
4. Confirmation message appears

### Uploading Images
- Drag and drop directly to upload area
- Or click to browse files
- Supports: JPG, PNG, GIF, WebP
- Maximum file size: 10MB

## 📊 Dashboard Metrics

- **Total Projects**: Count of all projects
- **Total Categories**: Active categories
- **Total Testimonials**: Client reviews
- **Total Clients**: Company logos
- **Recent Activity**: Last 4 updates
- **Portfolio Health**: Publication rates

## ⚙️ Configuration

### Change API Base URL
Edit `src/cms/constants/index.ts`:
```typescript
export const API_ENDPOINTS = {
  BASE_URL: 'http://your-api.com/api',
};
```

### Modify Theme Colors
Edit `src/cms/constants/index.ts`:
```typescript
export const COLORS = {
  primary: { bg: '#000000' },
  accent: { primary: '#8C7AE6' },
};
```

### Add Navigation Items
Edit `src/cms/constants/index.ts`:
```typescript
export const SIDEBAR_ITEMS = [
  // Add new items here
];
```

## 🐛 Troubleshooting

### Page Won't Load
- Check URL is correct
- Verify logged in (redirect to `/cms/login`)
- Check browser console for errors

### Forms Not Submitting
- Verify all required fields are filled
- Check file sizes if uploading
- Look for validation error messages

### Images Not Displaying
- Verify image URL is correct
- Check image format is supported
- Ensure image file exists

### Sidebar Not Working
- On mobile, click hamburger icon
- Check if JavaScript is enabled
- Clear browser cache

## 📚 File Structure

```
src/cms/
├── components/    # UI components (Button, Input, etc)
├── pages/         # Page components (Dashboard, Projects, etc)
├── layouts/       # Layout components (Sidebar, TopBar, etc)
├── services/      # API service with mock data
├── types/         # TypeScript type definitions
├── utils/         # Utility functions
├── constants/     # Constants and configuration
├── CMSRouter.tsx  # Main router component
└── index.ts       # Module exports
```

## 🔗 Integration Guide

### Connect to Laravel Backend

1. **Update API endpoints** in `constants/index.ts`
2. **Modify `api.ts`** to use real HTTP calls
3. **Handle authentication** with Laravel API
4. **Update types** to match your backend

### Example:
```typescript
// Before (Mock)
async getProjects() {
  return mockProjects;
}

// After (Real API)
async getProjects() {
  const response = await fetch('/api/projects');
  return response.json();
}
```

## 📞 Support & Help

- Check `/cms/README.md` for detailed documentation
- Review component files for prop documentation
- Check browser console for error messages
- Verify data in Network tab (Dev Tools)

## ✅ Verification Checklist

- [ ] CMS loads without errors
- [ ] Can login with demo credentials
- [ ] Dashboard shows statistics
- [ ] Can create a new project
- [ ] Can edit existing projects
- [ ] Can delete projects
- [ ] Can manage categories
- [ ] Can manage testimonials
- [ ] Can manage client logos
- [ ] Can update settings
- [ ] Can change profile
- [ ] Responsive on mobile
- [ ] All features are functional

---

**Happy Managing! 🎉**
