# Troubleshooting Guide

Common issues and their solutions during frontend-backend integration.

## 🔴 Critical Issues

### Issue: "Cannot GET /turf" (404 Error)

**Symptoms:**
- Browser console shows 404 error
- Network tab shows red response

**Possible Causes & Solutions:**

1. **Backend not running**
   ```bash
   # Check if backend is running
   # Should see: "🚀 Application is running on: http://localhost:3000"
   
   # If not, start it:
   cd turf-backend/turf-booking-backend
   npm run start:dev
   ```

2. **Wrong API URL in frontend**
   ```
   Check .env.local:
   VITE_API_URL=http://localhost:3000  ✅ Correct
   VITE_API_URL=http://localhost:3001  ❌ Wrong port
   VITE_API_URL=https://localhost:3000 ❌ Wrong protocol
   ```

3. **Endpoint doesn't exist**
   - Verify backend has the route implemented
   - Check controller in `src/turf/turf.controller.ts`
   - Ensure `@Get()` decorator exists

---

### Issue: CORS Error

**Symptoms:**
```
Access to XMLHttpRequest at 'http://localhost:3000/turf' 
from origin 'http://localhost:8080' has been blocked by CORS policy
```

**Solution:**

1. **Check CORS is enabled in backend**
   ```typescript
   // src/main.ts should have:
   app.enableCors({
     origin: process.env.CORS_ORIGIN || 'http://localhost:8080',
     credentials: true,
   });
   ```

2. **Verify .env has correct CORS_ORIGIN**
   ```
   CORS_ORIGIN=http://localhost:8080  ✅
   ```

3. **Restart backend** (environment changes require restart)
   ```bash
   # Kill running backend (Ctrl+C)
   # Start again:
   npm run start:dev
   ```

4. **Clear browser cache**
   - Open DevTools → Network
   - Check "Disable cache" checkbox
   - Hard refresh: Ctrl+Shift+R (or Cmd+Shift+R on Mac)

---

### Issue: "401 Unauthorized" After Login

**Symptoms:**
- Login works but subsequent requests fail with 401
- Token not being sent to backend

**Possible Causes & Solutions:**

1. **Token not saved in localStorage**
   ```javascript
   // In browser console:
   localStorage.getItem('authToken')
   // Should show token, not null
   ```

2. **Token not sent in request**
   - Check Network tab → Headers
   - Should have: `Authorization: Bearer <token>`
   - If missing, check `src/lib/api.ts` interceptor

3. **Token expired**
   - Check backend JWT_EXPIRATION in .env
   - Default is 24h, might be very short for testing
   - Increase for testing: `JWT_EXPIRATION=7d`

4. **Wrong JWT_SECRET**
   ```bash
   # Backend is using different secret to validate
   # Make sure JWT_SECRET is set in .env
   JWT_SECRET=your-super-secret-key
   ```

---

## 🟡 Common Issues

### Issue: "Cannot find module '@/lib/api'"

**Symptoms:**
```
Cannot find module '@/lib/api'
```

**Solution:**
- File doesn't exist in correct location
- Should be: `turf-booker-pro/src/lib/api.ts`
- Verify file exists and has correct content
- TypeScript path alias `@` should resolve to `src/`

---

### Issue: API Calls Timeout

**Symptoms:**
- API calls take very long (>10s)
- Network tab shows pending request

**Possible Causes:**

1. **Backend crashed**
   ```bash
   # Check backend terminal
   # Should show no errors
   # Restart if needed: npm run start:dev
   ```

2. **Database not responding**
   ```bash
   # Check PostgreSQL is running
   # Test connection:
   psql -h localhost -U postgres
   ```

3. **Network issue**
   ```bash
   # Test connectivity:
   ping localhost
   # Should respond immediately
   ```

---

### Issue: Axios Not Installed

**Symptoms:**
```
Module not found: Error: Can't resolve 'axios'
```

**Solution:**
```bash
cd turf-booker-pro
npm install
# or
npm install axios@1.6.5
```

---

### Issue: Services Not Importing Correctly

**Symptoms:**
```typescript
import { turfService } from '@/lib/services'
// Error: Cannot find module
```

**Solution:**

Make sure all files exist:
- ✅ `src/lib/services/authService.ts`
- ✅ `src/lib/services/turfService.ts`
- ✅ `src/lib/services/mediaService.ts`
- ✅ `src/lib/services/index.ts`

Check index.ts exports:
```typescript
export { default as authService } from './authService';
export { default as turfService } from './turfService';
export { default as mediaService } from './mediaService';
```

---

### Issue: Database Connection Failed

**Symptoms:**
```
Error: Can't reach database server at `localhost`
```

**Solution:**

1. **Check DATABASE_URL in .env**
   ```
   # Format should be:
   DATABASE_URL="postgresql://username:password@localhost:5432/database_name"
   ```

2. **Verify PostgreSQL is running**
   ```bash
   # Windows
   # Check Services (services.msc)
   # PostgreSQL service should be running
   
   # Or test connection:
   psql -h localhost -U postgres
   ```

3. **Create database if missing**
   ```bash
   createdb turf_booking
   ```

4. **Run migrations**
   ```bash
   npx prisma migrate deploy
   ```

---

## 🔵 Configuration Issues

### Issue: Environment Variables Not Loading

**Symptoms:**
- Code accesses `process.env.PORT` but it's undefined
- Environment variables don't work

**Frontend:**
```typescript
// ✅ Correct in frontend (Vite)
import.meta.env.VITE_API_URL

// ❌ Wrong
process.env.VITE_API_URL
```

**Backend:**
```typescript
// ✅ Correct in backend (Node)
process.env.PORT

// Make sure .env exists and has:
PORT=3000
```

---

### Issue: Wrong Port Numbers

**Symptoms:**
- Can't connect to backend
- Port already in use error

**Check ports:**
```bash
# See if port is in use (Windows)
netstat -ano | findstr :3000

# See if port is in use (Mac/Linux)
lsof -i :3000
```

**Solution:**
- Change backend port in .env: `PORT=3001`
- Update frontend .env: `VITE_API_URL=http://localhost:3001`

---

### Issue: Hot Reload Not Working

**Symptoms:**
- Changes in backend don't reflect without restart
- Frontend works but backend doesn't

**Backend:**
```bash
# Ensure you're running watch mode:
npm run start:dev  # ✅ Has --watch flag
npm start          # ❌ Production mode, no watch
```

**Frontend:**
```bash
# Vite should auto-reload:
npm run dev  # ✅ Correct
npm run build # ❌ Wrong, this just builds
```

---

## 🟢 Testing Issues

### Issue: Registration Fails with "User Already Exists"

**Solution:**
- Email already registered in database
- Use different email: `test+timestamp@example.com`
- Or reset database

---

### Issue: No Turfs Showing After API Call

**Symptoms:**
- API returns success but no data
- Empty array from backend

**Check:**
1. Database has turfs
   ```bash
   npx prisma studio
   # Check if turfs table has data
   ```

2. API endpoint returns data
   ```bash
   curl http://localhost:3000/turf
   # Should return JSON array
   ```

3. Frontend correctly processes response
   ```typescript
   // Check response structure in browser console
   turfService.getTurfs().then(res => console.log(res))
   ```

---

### Issue: Login Works but User Data Empty

**Symptoms:**
- Login endpoint returns token
- But user object is empty

**Solution:**
- Check backend response includes user data
- Verify auth controller returns user in response
- May need to update authService to match backend response

---

## 🟣 Advanced Troubleshooting

### Enable Debug Logging

**Frontend:**
```typescript
// In src/lib/api.ts
api.interceptors.request.use(config => {
  console.log('API Request:', config.method?.toUpperCase(), config.url);
  return config;
});

api.interceptors.response.use(
  response => {
    console.log('API Response:', response.status, response.data);
    return response;
  },
  error => {
    console.error('API Error:', error.response?.status, error.response?.data);
    return Promise.reject(error);
  }
);
```

**Backend:**
```typescript
// Add logging in main.ts
app.use((req, res, next) => {
  console.log(`[${new Date().toISOString()}] ${req.method} ${req.path}`);
  next();
});
```

---

### Check Network Requests

1. **Open DevTools** (F12)
2. **Go to Network tab**
3. **Make API call** (login, fetch turfs, etc.)
4. **Click on request**
5. **Check:**
   - **General:** Method, URL, Status code
   - **Headers:** Authorization header present?
   - **Response:** What data is returned?
   - **Timing:** How long did it take?

---

### Database Debugging

```bash
# Connect to database directly
psql -h localhost -U postgres -d turf_booking

# List tables
\dt

# Check users table
SELECT * FROM "User";

# Check turfs table
SELECT * FROM "Turf";

# Exit
\q
```

---

## 📋 Debugging Checklist

When something breaks, check:

- [ ] Backend is running (`npm run start:dev`)
- [ ] Frontend is running (`npm run dev`)
- [ ] `.env` file exists with correct values
- [ ] `.env.local` exists in frontend
- [ ] Port 3000 and 8080 are not in use
- [ ] PostgreSQL database is running
- [ ] Database migrations are up to date
- [ ] Browser console has no errors
- [ ] Network tab shows API requests
- [ ] localStorage contains auth token (if logged in)
- [ ] No typos in environment variable names
- [ ] Backend was restarted after .env changes

---

## 🚀 Quick Fix Commands

```bash
# Kill and restart backend
cd turf-backend/turf-booking-backend
npm run start:dev  # Ctrl+C to stop, run again

# Reinstall frontend dependencies
cd turf-booker-pro
rm -rf node_modules package-lock.json
npm install

# Reset database
cd turf-backend/turf-booking-backend
npx prisma migrate reset

# Clear npm cache
npm cache clean --force

# Kill processes on ports
# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# Mac/Linux
lsof -i :3000
kill -9 <PID>
```

---

## 📞 Still Having Issues?

1. **Check all documentation files:**
   - QUICK_START.md - Basic setup
   - INTEGRATION_GUIDE.md - Detailed integration
   - IMPLEMENTATION_EXAMPLES.md - Code examples
   - ARCHITECTURE.md - System design

2. **Search for error message** in this file or other docs

3. **Check backend logs** - important error info

4. **Check browser console** (F12) - frontend errors

5. **Check Network tab** - see what requests are being made

6. **Re-read configuration requirements** - might be a missing env var

7. **Start fresh:**
   ```bash
   # Backend
   rm -rf node_modules dist
   npm install
   npx prisma migrate deploy
   npm run start:dev
   
   # Frontend
   rm -rf node_modules dist
   npm install
   npm run dev
   ```

Good luck! 🍀
