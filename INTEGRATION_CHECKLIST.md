# Frontend-Backend Integration Checklist

## ✅ Completed Setup Steps

### Backend Configuration
- [x] CORS enabled in `src/main.ts`
- [x] Environment template created (`.env.example`)
- [x] Support for JWT authentication
- [x] Database connection ready (Prisma)
- [x] All controllers available (auth, turf, owner, media)

### Frontend Configuration
- [x] API client created (`src/lib/api.ts`)
- [x] Auth service created (`src/lib/services/authService.ts`)
- [x] Turf service created (`src/lib/services/turfService.ts`)
- [x] Media service created (`src/lib/services/mediaService.ts`)
- [x] Services index created (`src/lib/services/index.ts`)
- [x] Environment file created (`.env.local`)
- [x] Axios dependency added and installed
- [x] React Query already available

### Documentation
- [x] Integration guide (`INTEGRATION_GUIDE.md`)
- [x] Quick start guide (`QUICK_START.md`)
- [x] Architecture diagram (`ARCHITECTURE.md`)
- [x] Implementation examples (`IMPLEMENTATION_EXAMPLES.md`)
- [x] Integration summary (`INTEGRATION_SUMMARY.md`)

---

## 📋 TODO: Next Steps (What You Need to Do)

### Phase 1: Backend Configuration (15 minutes)

**Backend Setup:**
- [ ] Navigate to `turf-backend/turf-booking-backend/`
- [ ] Create `.env` file from `.env.example`
- [ ] Fill in environment variables:
  - [ ] `DATABASE_URL` (PostgreSQL connection)
  - [ ] `JWT_SECRET` (any random string)
  - [ ] `CORS_ORIGIN=http://localhost:8080`
  - [ ] Cloudinary credentials (if needed for images)
- [ ] Install dependencies: `npm install`
- [ ] Run migrations: `npx prisma migrate deploy`
- [ ] Start backend: `npm run start:dev`
- [ ] Verify backend runs on `http://localhost:3000`

### Phase 2: Test Backend (5 minutes)

**Verify Backend is Working:**
- [ ] Open terminal and navigate to backend directory
- [ ] Run: `npm run start:dev`
- [ ] See message: "🚀 Application is running on: http://localhost:3000"
- [ ] Test endpoint using curl or Postman:
  ```bash
  curl http://localhost:3000/turf
  ```
- [ ] Should get back JSON response (might be empty array)

### Phase 3: Start Frontend (2 minutes)

**Frontend Startup:**
- [ ] Open new terminal
- [ ] Navigate to `turf-booker-pro/`
- [ ] Run: `npm run dev`
- [ ] Frontend should start on `http://localhost:8080`
- [ ] Open in browser and verify it loads

### Phase 4: Update Pages (1-2 hours)

**Update Turfs Page:**
- [ ] Open `src/pages/Turfs.tsx`
- [ ] Replace hardcoded data with `turfService.getTurfs()`
- [ ] Add loading state
- [ ] Add error handling
- [ ] Test in browser

**Update TurfDetail Page:**
- [ ] Open `src/pages/TurfDetail.tsx`
- [ ] Get `id` from URL params
- [ ] Use `turfService.getTurfById(id)`
- [ ] Add loading and error states
- [ ] Test by clicking on a turf

**Create Auth Pages:**
- [ ] Create `src/pages/Login.tsx`
- [ ] Create `src/pages/Register.tsx`
- [ ] Add routes in `App.tsx`
- [ ] Test registration and login flows

**Update Header:**
- [ ] Update `src/components/layout/Header.tsx`
- [ ] Show login/register when logged out
- [ ] Show user name and logout when logged in
- [ ] Update navigation visibility based on auth

### Phase 5: Test Integration (30 minutes)

**Manual Testing:**
- [ ] [ ] Register new user
- [ ] [ ] Login with credentials
- [ ] [ ] See turfs on /turfs page
- [ ] [ ] Click on turf to see details
- [ ] [ ] Logout
- [ ] [ ] Verify token is cleared

**Browser DevTools Testing:**
- [ ] [ ] Check Network tab - see API calls
- [ ] [ ] Check Application tab - see localStorage with token
- [ ] [ ] Check Console - no CORS errors
- [ ] [ ] Test error scenarios

### Phase 6: Optional Enhancements (as needed)

- [ ] Add React Query for better caching
- [ ] Add error boundaries
- [ ] Add loading skeletons
- [ ] Add image optimization
- [ ] Add search/filter functionality
- [ ] Add pagination
- [ ] Add user profile page
- [ ] Add booking functionality
- [ ] Add review/rating system

---

## 🧪 Testing Commands

### Backend Testing
```bash
# Terminal 1: Start backend
cd turf-backend/turf-booking-backend
npm run start:dev

# Terminal 2: Test endpoints
curl -X GET http://localhost:3000/turf
curl -X GET http://localhost:3000/turf/1
```

### Frontend Testing
```bash
# Terminal 2/3: Start frontend
cd turf-booker-pro
npm run dev

# Visit http://localhost:8080 in browser
```

### Database Testing (if using Prisma Studio)
```bash
cd turf-backend/turf-booking-backend
npx prisma studio
# Opens at http://localhost:5555
```

---

## 🔍 Troubleshooting Checklist

### Backend Won't Start
- [ ] Check if port 3000 is in use
- [ ] Verify `.env` file exists and has `DATABASE_URL`
- [ ] Check database is running (PostgreSQL)
- [ ] Run migrations: `npx prisma migrate deploy`
- [ ] Check Node version >= 18

### Frontend Won't Connect to Backend
- [ ] Verify backend is running on port 3000
- [ ] Check `.env.local` has `VITE_API_URL=http://localhost:3000`
- [ ] Clear browser cache
- [ ] Check Network tab for 404/CORS errors
- [ ] Restart frontend dev server

### CORS Errors
- [ ] Check `CORS_ORIGIN` in backend `.env`
- [ ] Should be `http://localhost:8080`
- [ ] Verify `app.enableCors()` is in `src/main.ts`
- [ ] Restart backend after changing `.env`

### Authentication Not Working
- [ ] Check JWT_SECRET is set in `.env`
- [ ] Verify token is in localStorage after login
- [ ] Check Authorization header in Network tab
- [ ] Verify backend endpoints are returning tokens

### Database Errors
- [ ] Create PostgreSQL database first
- [ ] Update `DATABASE_URL` with correct credentials
- [ ] Run migrations: `npx prisma migrate deploy`
- [ ] Check PostgreSQL service is running

---

## 📊 Integration Status Dashboard

```
Frontend Status:
  ✅ API client configured
  ✅ Services created (auth, turf, media)
  ✅ Environment setup
  ✅ Dependencies installed
  ⏳ Pages updated (TO DO)
  ⏳ Auth UI created (TO DO)

Backend Status:
  ✅ CORS enabled
  ✅ Environment template created
  ✅ Controllers ready
  ✅ Database ORM (Prisma) configured
  ⏳ Database connected (requires .env + migrations)
  ⏳ Running (requires npm run start:dev)

Documentation Status:
  ✅ Integration guide
  ✅ Quick start
  ✅ Architecture overview
  ✅ Implementation examples
  ✅ This checklist
```

---

## 📞 Quick Reference

### Important URLs
- Frontend Dev: `http://localhost:8080`
- Backend API: `http://localhost:3000`
- Prisma Studio: `http://localhost:5555`
- Documentation: `INTEGRATION_GUIDE.md`

### Important Files
- Frontend API: `src/lib/api.ts`
- Frontend Services: `src/lib/services/`
- Backend Config: `src/main.ts`
- Backend Controllers: `src/auth/`, `src/turf/`, `src/media/`
- Frontend Env: `.env.local`
- Backend Env: `.env`

### Important Commands
```bash
# Backend
npm run start:dev       # Start development server
npx prisma migrate deploy  # Run database migrations
npm run build          # Build for production

# Frontend
npm run dev            # Start development server
npm run build          # Build for production
npm install            # Install dependencies
```

---

## 🎉 Success Criteria

You'll know everything is working when:

1. ✅ Backend starts without errors on port 3000
2. ✅ Frontend starts without errors on port 8080
3. ✅ Frontend can fetch turfs from backend API
4. ✅ Can register and login successfully
5. ✅ Token is saved in localStorage
6. ✅ Authenticated requests include Authorization header
7. ✅ Can view turf details after clicking
8. ✅ No CORS errors in console
9. ✅ No 404 errors for API calls

---

## 📈 Next Phases (After Integration)

**Phase 7: Booking System**
- Create booking endpoints
- Add booking UI
- Handle payment integration

**Phase 8: Reviews & Ratings**
- Add review submission
- Display reviews
- Show ratings

**Phase 9: Search & Filtering**
- Implement advanced search
- Add filters by location, sport, price
- Pagination

**Phase 10: Deployment**
- Deploy backend to production
- Deploy frontend to production
- Set up CI/CD pipeline

---

## 💡 Pro Tips

1. **Use Postman** for API testing before implementing in frontend
2. **Check Network tab** in DevTools to debug API issues
3. **Use Prisma Studio** to view/edit database
4. **Keep tokens in localStorage** but consider http-only cookies for production
5. **Add error logging** to catch issues in production
6. **Use React Query** for data fetching and caching
7. **Test on mobile** early to catch responsive design issues
8. **Use environment variables** for all configuration

---

## Questions?

Refer to the documentation files:
- **QUICK_START.md** - Fast setup
- **INTEGRATION_GUIDE.md** - Detailed guide
- **ARCHITECTURE.md** - System design
- **IMPLEMENTATION_EXAMPLES.md** - Code examples
- **This file** - Checklist & troubleshooting

Good luck with your integration! 🚀
