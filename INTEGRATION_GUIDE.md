# Frontend-Backend Integration Guide

## Overview
This document describes how the frontend (turf-booker-pro) and backend (turf-booking-backend) are integrated.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   Frontend (React + Vite)               │
│                   Port: 8080                            │
├─────────────────────────────────────────────────────────┤
│  - TurfsPage, TurfDetailPage, AuthPages                │
│  - API Client (axios with interceptors)                │
│  - Services: authService, turfService, mediaService    │
└─────────────────────────────────────────────────────────┘
                          ↕
                      HTTP/HTTPS
                          ↕
┌─────────────────────────────────────────────────────────┐
│               Backend (NestJS)                          │
│               Port: 3000                                │
├─────────────────────────────────────────────────────────┤
│  - Controllers: auth, turf, owner, media               │
│  - Services: business logic                            │
│  - Prisma ORM: database interactions                   │
│  - PostgreSQL Database                                 │
└─────────────────────────────────────────────────────────┘
```

## Getting Started

### 1. Backend Setup

```bash
cd turf-backend/turf-booking-backend

# Install dependencies
npm install

# Create .env file from .env.example
cp .env.example .env

# Update .env with your configuration:
# - DATABASE_URL: PostgreSQL connection string
# - JWT_SECRET: Your secret key
# - CLOUDINARY credentials (for media uploads)
# - CORS_ORIGIN: http://localhost:8080

# Run database migrations
npx prisma migrate deploy

# Start development server
npm run start:dev
```

The backend will be available at: `http://localhost:3000`

### 2. Frontend Setup

```bash
cd turf-booker-pro

# Install dependencies (already done)
npm install

# Create .env.local file (already created)
# Verify VITE_API_URL=http://localhost:3000

# Start development server
npm run dev
```

The frontend will be available at: `http://localhost:8080`

## API Integration

### API Client Configuration
- **Location**: `src/lib/api.ts`
- **Base URL**: `http://localhost:3000` (configurable via `VITE_API_URL`)
- **Features**:
  - Automatic JWT token injection in Authorization header
  - Automatic token refresh on 401 errors
  - Centralized error handling

### Available Services

#### 1. Auth Service (`src/lib/services/authService.ts`)
- `register(data)` - Register new user
- `login(data)` - User login
- `logout()` - Logout user
- `getCurrentUser()` - Get current user info
- `isAuthenticated()` - Check authentication status

Usage:
```typescript
import { authService } from '@/lib/services';

// Login
const { accessToken, user } = await authService.login({
  email: 'user@example.com',
  password: 'password'
});

// Check if authenticated
if (authService.isAuthenticated()) {
  const user = await authService.getCurrentUser();
}
```

#### 2. Turf Service (`src/lib/services/turfService.ts`)
- `getTurfs(filters)` - Get all turfs with optional filters
- `getTurfById(id)` - Get single turf
- `createTurf(data)` - Create new turf (authenticated)
- `updateTurf(id, data)` - Update turf (authenticated)
- `deleteTurf(id)` - Delete turf (authenticated)

Usage:
```typescript
import { turfService } from '@/lib/services';

// Get all turfs
const { data, total } = await turfService.getTurfs({
  search: 'football',
  sport: 'football',
  page: 1,
  limit: 10
});

// Get single turf
const turf = await turfService.getTurfById('turf-id');
```

#### 3. Media Service (`src/lib/services/mediaService.ts`)
- `uploadMedia(file)` - Upload image/media to Cloudinary
- `deleteMedia(publicId)` - Delete media

Usage:
```typescript
import { mediaService } from '@/lib/services';

// Upload file
const { url, publicId } = await mediaService.uploadMedia(file);

// Delete media
await mediaService.deleteMedia(publicId);
```

## Backend API Endpoints

### Authentication
- `POST /auth/register` - Register new user
- `POST /auth/login` - User login
- `GET /auth/me` - Get current user (requires auth)

### Turfs
- `GET /turf` - Get all turfs (with filters)
- `GET /turf/:id` - Get single turf
- `POST /turf` - Create turf (requires auth)
- `PATCH /turf/:id` - Update turf (requires auth)
- `DELETE /turf/:id` - Delete turf (requires auth)

### Media
- `POST /media/upload` - Upload media (requires auth)
- `DELETE /media/:publicId` - Delete media (requires auth)

### Owner (optional)
- `GET /owner/profile` - Get owner profile
- `PATCH /owner/profile` - Update owner profile

## Environment Variables

### Frontend (.env.local)
```
VITE_API_URL=http://localhost:3000
```

### Backend (.env)
```
# Server
PORT=3000
NODE_ENV=development

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/turf_booking

# CORS
CORS_ORIGIN=http://localhost:8080

# JWT
JWT_SECRET=your_secret_key
JWT_EXPIRATION=24h

# Cloudinary
CLOUDINARY_NAME=your_name
CLOUDINARY_API_KEY=your_key
CLOUDINARY_API_SECRET=your_secret
```

## CORS Configuration
The backend is configured to accept requests from `http://localhost:8080` (frontend).
To change this, update `CORS_ORIGIN` in the backend `.env` file.

## Error Handling

### Frontend
All API errors are handled through axios interceptors:
- `4xx` errors: Validation/client errors
- `401` Unauthorized: Auto-logout and redirect to home
- `5xx` errors: Server errors

### Example
```typescript
try {
  await turfService.getTurfs();
} catch (error) {
  console.error('Failed to fetch turfs:', error);
  // Handle error in UI
}
```

## Development Workflow

1. **Start Backend**:
   ```bash
   cd turf-backend/turf-booking-backend
   npm run start:dev
   ```

2. **Start Frontend** (in another terminal):
   ```bash
   cd turf-booker-pro
   npm run dev
   ```

3. **Make API Calls**: Use the services from `src/lib/services/`

## Deployment

### Backend Deployment
1. Build: `npm run build`
2. Start: `npm run start:prod`
3. Set environment variables on the hosting platform

### Frontend Deployment
1. Build: `npm run build`
2. Deploy the `dist/` folder to your hosting service
3. Update `VITE_API_URL` to point to production backend

## Troubleshooting

### CORS Errors
- Ensure backend has `enableCors()` enabled
- Check `CORS_ORIGIN` matches frontend URL
- Verify backend is running on port 3000

### 401 Unauthorized Errors
- Token might be expired
- Check `localStorage` for `authToken`
- Verify JWT_SECRET matches between requests

### API Not Found (404)
- Verify backend is running
- Check endpoint paths in backend controllers
- Confirm filters/parameters are correct

## Next Steps

1. **Implement Pages**: Update pages to use services
   - Turfs.tsx - Use `turfService.getTurfs()`
   - TurfDetail.tsx - Use `turfService.getTurfById()`
   - Create Auth pages for login/register

2. **Add State Management**: Consider React Context or Redux for user state

3. **Error Handling**: Add proper error boundaries and user notifications

4. **Loading States**: Add loading indicators using React Query

5. **Testing**: Add integration tests for API calls

## Support
For issues or questions, refer to:
- Backend README: `turf-backend/turf-booking-backend/README.md`
- Frontend README: `turf-booker-pro/README.md`
