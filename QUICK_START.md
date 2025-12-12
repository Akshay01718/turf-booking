# Quick Start Guide

## Prerequisites
- Node.js (v18+)
- npm or yarn
- PostgreSQL database
- Git

## Quick Setup (2 steps)

### Step 1: Backend Setup (5 minutes)

```bash
# Navigate to backend
cd turf-backend/turf-booking-backend

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Edit .env and add:
# - DATABASE_URL: Your PostgreSQL connection string
# - JWT_SECRET: Any random string (e.g., "your-secret-key-123")
# - CLOUDINARY credentials (optional, for image uploads)

# Run migrations
npx prisma migrate deploy

# Start backend (will run on port 3000)
npm run start:dev
```

### Step 2: Frontend Setup (2 minutes)

```bash
# In a new terminal, navigate to frontend
cd turf-booker-pro

# Dependencies already installed, just start
npm run dev
```

Frontend will be available at: **http://localhost:8080**
Backend API will be available at: **http://localhost:3000**

## Testing the Integration

### 1. Test in Browser
Visit `http://localhost:8080` - you should see the TurfBook homepage

### 2. Test API Connection
Open browser console and run:
```javascript
import api from '/src/lib/api.ts'
api.get('/turf').then(res => console.log('API Connected!', res))
```

### 3. Available Endpoints
- `GET http://localhost:3000/turf` - Get all turfs
- `POST http://localhost:3000/auth/login` - Login user
- `POST http://localhost:3000/auth/register` - Register user

## Using the Services

### Auth Service
```typescript
import { authService } from '@/lib/services';

// Register
await authService.register({
  email: 'user@example.com',
  password: 'password123',
  name: 'John Doe'
});

// Login
await authService.login({
  email: 'user@example.com',
  password: 'password123'
});

// Get current user
const user = await authService.getCurrentUser();
```

### Turf Service
```typescript
import { turfService } from '@/lib/services';

// Get all turfs
const turfs = await turfService.getTurfs();

// Get single turf
const turf = await turfService.getTurfById('id');
```

## Troubleshooting

### Backend won't start
- Check if port 3000 is in use
- Verify DATABASE_URL is correct
- Run migrations: `npx prisma migrate deploy`

### Frontend can't reach backend
- Verify backend is running on port 3000
- Check .env.local has VITE_API_URL=http://localhost:3000
- Check browser console for CORS errors

### Database errors
- Create the database first: `createdb turf_booking`
- Check DATABASE_URL format in .env
- Run migrations: `npx prisma migrate deploy`

## Next: Implementing Pages

Update your pages to use the services:

### Turfs.tsx
```typescript
import { turfService } from '@/lib/services';
import { useEffect, useState } from 'react';

export default function Turfs() {
  const [turfs, setTurfs] = useState([]);

  useEffect(() => {
    turfService.getTurfs().then(res => setTurfs(res.data));
  }, []);

  return (
    <div>
      {turfs.map(turf => (
        <div key={turf.id}>{turf.name}</div>
      ))}
    </div>
  );
}
```

## Full Integration Guide
See `INTEGRATION_GUIDE.md` for complete documentation.
