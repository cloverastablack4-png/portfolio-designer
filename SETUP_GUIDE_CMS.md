# CMS Setup & Laravel Integration Guide

## 📋 Project Overview

**Wajiha Jabeen Portfolio CMS** is a premium admin dashboard built with:
- **Frontend**: React 18 + TypeScript + Tailwind CSS
- **Architecture**: Component-based with custom UI library
- **State Management**: React Hooks
- **Routing**: React Router v6
- **Ready for**: Laravel/PHP backend integration

## 🚀 Quick Start

### Prerequisites
```bash
Node.js 16+ (check: node --version)
npm or pnpm (check: npm --version)
```

### Installation & Running

```bash
# 1. Install dependencies
npm install
# or
pnpm install

# 2. Start development server
npm run dev

# 3. Open in browser
# http://localhost:5173/cms/login

# 4. Login with demo credentials
# Email: admin@wajiha.com
# Password: password123
```

## 📁 CMS File Structure

```
src/cms/
├── components/
│   ├── Input.tsx              # Form input component
│   ├── TextArea.tsx           # Multi-line text input
│   ├── Select.tsx             # Dropdown select
│   ├── Checkbox.tsx           # Toggle checkbox
│   ├── Button.tsx             # Reusable button
│   ├── Card.tsx               # Content container
│   ├── Alert.tsx              # Notifications
│   ├── Modal.tsx              # Dialog/Modal
│   ├── FileUpload.tsx         # Drag-drop upload
│   ├── Pagination.tsx         # Page navigation
│   ├── Loading.tsx            # Spinner
│   ├── EmptyState.tsx         # Empty list UI
│   ├── Badge.tsx              # Status badges
│   └── index.ts               # Exports

├── pages/
│   ├── Login.tsx              # Authentication page
│   ├── Dashboard.tsx          # Main dashboard
│   ├── ProjectsPage.tsx       # Projects list
│   ├── ProjectFormPage.tsx    # Add/Edit project
│   ├── CategoriesPage.tsx     # Category management
│   ├── TestimonialsPage.tsx   # Testimonials
│   ├── ClientsPage.tsx        # Client logos
│   ├── WebsiteSettingsPage.tsx    # Website content
│   ├── SocialSettingsPage.tsx     # Social media
│   ├── ProfileSettingsPage.tsx    # User profile
│   └── index.ts               # Exports

├── layouts/
│   ├── Sidebar.tsx            # Navigation sidebar
│   ├── TopBar.tsx             # Header bar
│   ├── MainLayout.tsx         # Main wrapper layout
│   └── index.ts               # Exports

├── services/
│   └── api.ts                 # API service (mock data)

├── types/
│   └── index.ts               # TypeScript interfaces

├── utils/
│   └── index.ts               # Helper functions

├── constants/
│   └── index.ts               # Configuration

├── hooks/
│   └── (empty, ready for custom hooks)

├── CMSRouter.tsx              # Main router
├── index.ts                   # Module exports
└── README.md                  # Detailed documentation
```

## 🎨 Styling & Theme

### Color Scheme
- **Primary Background**: `#000000`
- **Secondary Background**: `#111111`
- **Card Background**: `#1A1A1A`
- **Primary Accent**: `#8C7AE6` (Purple)
- **Secondary Accent**: `#9C88FF` (Light Purple)
- **White Text**: `#FFFFFF`
- **Gray Text**: `#BDBDBD`

### Tailwind Classes Used
- Dark theme classes (dark: prefix where applicable)
- Custom color utilities from tailwind config
- Responsive design (sm, md, lg breakpoints)
- Hover and transition effects

## 🔌 API Integration

### Current Setup (Mock Data)

The CMS includes a fully functional mock API service:

```typescript
// src/cms/services/api.ts
class APIService {
  async getProjects(page, perPage, filter) { }
  async createProject(data) { }
  async updateProject(id, data) { }
  async deleteProject(id) { }
  
  async getCategories() { }
  async createCategory(data) { }
  // ... etc
}
```

### How to Integrate with Laravel

#### Step 1: Setup Laravel API Endpoints

Create Laravel routes:
```php
// routes/api.php
Route::middleware('auth:api')->group(function () {
    // Projects
    Route::apiResource('projects', ProjectController::class);
    
    // Categories
    Route::apiResource('categories', CategoryController::class);
    
    // Testimonials
    Route::apiResource('testimonials', TestimonialController::class);
    
    // Clients
    Route::apiResource('clients', ClientController::class);
    
    // Settings
    Route::get('settings/website', [SettingsController::class, 'getWebsite']);
    Route::post('settings/website', [SettingsController::class, 'updateWebsite']);
    Route::get('settings/social', [SettingsController::class, 'getSocial']);
    Route::post('settings/social', [SettingsController::class, 'updateSocial']);
    Route::get('settings/profile', [SettingsController::class, 'getProfile']);
    Route::post('settings/profile', [SettingsController::class, 'updateProfile']);
    
    // Dashboard
    Route::get('dashboard/stats', [DashboardController::class, 'getStats']);
});

// Auth
Route::post('auth/login', [AuthController::class, 'login']);
Route::post('auth/logout', [AuthController::class, 'logout']);
```

#### Step 2: Update API Service

Modify `src/cms/services/api.ts`:

```typescript
// Before (Mock)
async getProjects(page = 1, perPage = 10) {
  await this.delay(300);
  return { data: mockProjects, total: mockProjects.length };
}

// After (Real API)
async getProjects(page = 1, perPage = 10) {
  const response = await fetch(
    `${API_ENDPOINTS.BASE_URL}${API_ENDPOINTS.PROJECTS}?page=${page}&per_page=${perPage}`,
    {
      headers: {
        'Authorization': `Bearer ${storageService.getToken()}`,
        'Content-Type': 'application/json'
      }
    }
  );
  
  if (!response.ok) throw new Error('Failed to fetch projects');
  return response.json();
}
```

#### Step 3: Update Constants

Edit `src/cms/constants/index.ts`:

```typescript
export const API_ENDPOINTS = {
  BASE_URL: process.env.REACT_APP_API_URL || 'http://localhost:8000/api',
  AUTH: {
    LOGIN: '/auth/login',
    LOGOUT: '/auth/logout',
  },
  PROJECTS: '/projects',
  CATEGORIES: '/categories',
  // ... other endpoints
};
```

#### Step 4: Create .env File

Create `.env.local` in project root:

```env
VITE_API_BASE_URL=http://localhost:8000/api
```

#### Step 5: Handle Authentication

Update login service to use real API:

```typescript
async loginUser(email: string, password: string) {
  const response = await fetch(
    `${API_ENDPOINTS.BASE_URL}${API_ENDPOINTS.AUTH.LOGIN}`,
    {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ email, password })
    }
  );
  
  const data = await response.json();
  
  if (data.token) {
    storageService.setToken(data.token);
    storageService.setUser(data.user);
    return data;
  }
  
  throw new Error('Login failed');
}
```

## 🔐 Authentication Flow

### Login Process

1. User navigates to `/cms/login`
2. Enters email and password
3. Form validates inputs
4. API call to `POST /api/auth/login`
5. Receives JWT token
6. Token stored in localStorage
7. User redirected to dashboard
8. Protected routes check for token

### Protected Routes

```typescript
// CMSRouter.tsx
const ProtectedRoute: React.FC = ({ children }) => {
  const token = storageService.getToken();
  
  if (!token) {
    return <Navigate to="/cms/login" />;
  }
  
  return <MainLayout>{children}</MainLayout>;
};
```

## 📊 Data Types & Models

### Project Model
```typescript
interface Project {
  id: string;
  title: string;
  slug: string;
  description: string;
  fullDescription: string;
  category: string;
  categoryId: string;
  thumbnail: string;
  gallery: string[];
  featured: boolean;
  status: 'published' | 'draft' | 'archived';
  views: number;
  createdAt: string;
  updatedAt: string;
}
```

### Category Model
```typescript
interface Category {
  id: string;
  name: string;
  slug: string;
  description: string;
  projectCount: number;
  status: 'active' | 'inactive';
  createdAt: string;
}
```

### Testimonial Model
```typescript
interface Testimonial {
  id: string;
  clientName: string;
  company: string;
  clientImage: string;
  testimonialText: string;
  rating: number; // 1-5
  status: 'published' | 'draft';
  createdAt: string;
}
```

### ClientLogo Model
```typescript
interface ClientLogo {
  id: string;
  companyName: string;
  logo: string;
  website: string;
  createdAt: string;
}
```

### Settings Models
```typescript
interface WebsiteSettings {
  hero: { title, subtitle, description, image };
  about: { description, yearsOfExperience, skills[] };
  updatedAt: string;
}

interface SocialSettings {
  facebook: string;
  instagram: string;
  behance: string;
  whatsapp: string;
  email: string;
}

interface ProfileSettings {
  fullName: string;
  email: string;
  profileImage: string;
}
```

## 🛠️ Development Commands

```bash
# Start dev server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Type check
npm run type-check

# Lint (if configured)
npm run lint

# Format (if configured)
npm run format
```

## 🔄 Request/Response Format

### Expected API Response Format

```json
{
  "success": true,
  "data": {},
  "message": "Success message"
}
```

### Error Response Format

```json
{
  "success": false,
  "errors": {
    "field_name": ["Error message"]
  },
  "message": "Error message"
}
```

## 📱 Responsive Breakpoints

- **Mobile**: < 768px (Tailwind `sm`)
- **Tablet**: 768px - 1024px (Tailwind `md`, `lg`)
- **Desktop**: > 1024px (Tailwind `lg`, `xl`)

## 🧪 Testing the CMS

### Manual Testing Checklist

```
Authentication:
- [ ] Can login with demo credentials
- [ ] Remember Me works
- [ ] Logout clears session
- [ ] Protected routes redirect to login

Dashboard:
- [ ] Stats load correctly
- [ ] Activity feed displays
- [ ] Health indicators show

Projects:
- [ ] List displays all projects
- [ ] Search works
- [ ] Filter by category works
- [ ] Pagination works
- [ ] Can create new project
- [ ] Can edit project
- [ ] Can delete project
- [ ] Image upload works

Categories:
- [ ] Can create category
- [ ] Can edit category
- [ ] Can delete category
- [ ] Status toggle works

Testimonials:
- [ ] Can add testimonial
- [ ] Rating system works
- [ ] Can edit/delete

Clients:
- [ ] Can add client
- [ ] Can edit client
- [ ] Can delete client

Settings:
- [ ] Can update website settings
- [ ] Can update social links
- [ ] Can update profile

Responsive:
- [ ] Mobile layout correct
- [ ] Tablet layout correct
- [ ] Desktop layout correct
- [ ] Sidebar toggle works on mobile
```

## 🚨 Common Issues & Solutions

### CORS Error
```
Error: Access to XMLHttpRequest blocked by CORS policy
```
**Solution**: Update Laravel API to allow CORS:
```php
// config/cors.php
'allowed_origins' => ['http://localhost:5173']
```

### 401 Unauthorized
```
Error: Unauthorized - Invalid token
```
**Solution**: Check token is being sent with requests:
```typescript
headers: {
  'Authorization': `Bearer ${token}`
}
```

### 404 Not Found
```
Error: API endpoint not found
```
**Solution**: Verify Laravel routes are defined and URL is correct

### CORS on File Upload
**Solution**: Ensure multipart/form-data works with CORS

## 📚 Additional Resources

- [React Documentation](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [React Router Documentation](https://reactrouter.com)
- [Laravel API Documentation](https://laravel.com/docs/api)

## 🎯 Next Steps

1. **Review the CMS**: Navigate through all pages
2. **Understand the structure**: Study component organization
3. **Setup Laravel backend**: Create API endpoints
4. **Integrate API**: Replace mock service with real calls
5. **Deploy**: Build and deploy to production

## 📞 Support

For detailed documentation, see:
- `/src/cms/README.md` - Comprehensive CMS documentation
- `/QUICKSTART_CMS.md` - Quick start guide
- Individual component files for prop documentation

---

**🎉 You're all set! Start building your portfolio management system.**
