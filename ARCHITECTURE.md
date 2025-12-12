# Architecture Overview

## System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                         CLIENT BROWSER                              │
│                   http://localhost:8080                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │              FRONTEND (React + TypeScript)                  │  │
│  ├─────────────────────────────────────────────────────────────┤  │
│  │                                                             │  │
│  │  Pages:                   Components:                       │  │
│  │  ├─ Index.tsx            ├─ Header                         │  │
│  │  ├─ Turfs.tsx            ├─ Footer                         │  │
│  │  ├─ TurfDetail.tsx        ├─ NavLink                       │  │
│  │  ├─ About.tsx             └─ UI Components (shadcn)        │  │
│  │  └─ Contact.tsx                                            │  │
│  │                                                             │  │
│  │  ┌──────────────────────────────────────────────────────┐  │  │
│  │  │         API Integration Layer                        │  │  │
│  │  ├──────────────────────────────────────────────────────┤  │  │
│  │  │                                                      │  │  │
│  │  │  ┌────────────────────────────────────────────┐    │  │  │
│  │  │  │  API Client (axios)                        │    │  │  │
│  │  │  │  - Base URL: http://localhost:3000        │    │  │  │
│  │  │  │  - JWT Token Injection                    │    │  │  │
│  │  │  │  - Error Handling (401, 5xx)             │    │  │  │
│  │  │  │  - Interceptors                           │    │  │  │
│  │  │  └────────────────────────────────────────────┘    │  │  │
│  │  │                                                      │  │  │
│  │  │  Services:                                           │  │  │
│  │  │  ├─ authService      (login, register, me)         │  │  │
│  │  │  ├─ turfService      (CRUD operations)             │  │  │
│  │  │  └─ mediaService     (upload, delete)              │  │  │
│  │  │                                                      │  │  │
│  │  └──────────────────────────────────────────────────────┘  │  │
│  │                                                             │  │
│  │  State Management:                                         │  │
│  │  ├─ React Query (data fetching & caching)               │  │
│  │  ├─ Context API (user auth state)                       │  │
│  │  └─ Component State (UI state)                          │  │
│  │                                                             │  │
│  └─────────────────────────────────────────────────────────────┘  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                                 ↕
                    HTTP/REST API (JSON)
                                 ↕
┌─────────────────────────────────────────────────────────────────────┐
│                         SERVER                                      │
│                   http://localhost:3000                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │            BACKEND (NestJS + TypeScript)                    │ │
│  ├──────────────────────────────────────────────────────────────┤ │
│  │                                                              │ │
│  │  API Routes:                                                │ │
│  │                                                              │ │
│  │  /auth                                                      │ │
│  │  ├─ POST /register    → authService.register()            │ │
│  │  ├─ POST /login       → authService.login()               │ │
│  │  └─ GET /me           → authService.getCurrentUser()      │ │
│  │                                                              │ │
│  │  /turf                                                      │ │
│  │  ├─ GET /             → turfService.getTurfs()            │ │
│  │  ├─ GET /:id          → turfService.getTurfById()         │ │
│  │  ├─ POST /            → turfService.createTurf()          │ │
│  │  ├─ PATCH /:id        → turfService.updateTurf()          │ │
│  │  └─ DELETE /:id       → turfService.deleteTurf()          │ │
│  │                                                              │ │
│  │  /media                                                     │ │
│  │  ├─ POST /upload      → mediaService.upload()             │ │
│  │  └─ DELETE /:publicId → mediaService.delete()             │ │
│  │                                                              │ │
│  │  /owner (optional)                                         │ │
│  │  ├─ GET /profile      → ownerService.getProfile()         │ │
│  │  └─ PATCH /profile    → ownerService.updateProfile()      │ │
│  │                                                              │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │          Core Components                            │  │ │
│  │  ├─────────────────────────────────────────────────────┤  │ │
│  │  │                                                     │  │ │
│  │  │  Authentication (JWT Passport)                    │  │ │
│  │  │  ├─ JWT Strategy                                 │  │ │
│  │  │  ├─ Local Strategy (password)                    │  │ │
│  │  │  └─ Guards (JwtAuthGuard)                        │  │ │
│  │  │                                                     │  │ │
│  │  │  Business Logic                                    │  │ │
│  │  │  ├─ AuthService (registration, login)            │  │ │
│  │  │  ├─ TurfService (turf operations)                │  │ │
│  │  │  ├─ OwnerService (owner profile)                 │  │ │
│  │  │  └─ MediaService (file uploads)                  │  │ │
│  │  │                                                     │  │ │
│  │  │  Database Access (Prisma ORM)                     │  │ │
│  │  │  ├─ PrismaService                                │  │ │
│  │  │  └─ Models (User, Turf, Owner, Media)            │  │ │
│  │  │                                                     │  │ │
│  │  │  External Services                                │  │ │
│  │  │  ├─ Cloudinary (image storage)                   │  │ │
│  │  │  └─ JWT (token generation)                       │  │ │
│  │  │                                                     │  │ │
│  │  └─────────────────────────────────────────────────────┘  │ │
│  │                                                              │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                                 ↕
                      Database Connection
                                 ↕
┌─────────────────────────────────────────────────────────────────────┐
│                      DATABASE                                       │
│                  PostgreSQL Database                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Tables:                                                            │
│  ├─ users          (email, password, name, role)                  │
│  ├─ turfs          (name, location, price, sports)                │
│  ├─ owners         (name, phone, verified)                        │
│  ├─ media          (url, publicId, userId)                        │
│  └─ ...                                                            │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## Data Flow Diagram

### 1. Authentication Flow

```
User Input (Email, Password)
        ↓
[Frontend] authService.login()
        ↓
HTTP POST /auth/login → [Backend] POST /auth/login
        ↓
[Backend] AuthService.login()
  - Validate credentials
  - Compare password hash (argon2)
  - Generate JWT token
        ↓
Response: { accessToken, user }
        ↓
[Frontend] Store in localStorage
        ↓
Subsequent requests include: Authorization: Bearer <token>
```

### 2. Fetch Turfs Flow

```
User Visits /turfs page
        ↓
[Frontend] useEffect → turfService.getTurfs()
        ↓
API Call: GET /turf?sport=football&page=1&limit=10
        ↓
[Backend] GET /turf
  - Parse filters
  - Query database with Prisma
  - Return paginated results
        ↓
Response: { data: Turf[], total: number }
        ↓
[Frontend] setTurfs(data) → Render UI
```

### 3. Upload Media Flow

```
User Selects Image File
        ↓
[Frontend] mediaService.uploadMedia(file)
        ↓
FormData with file + JWT token
        ↓
HTTP POST /media/upload → [Backend]
        ↓
[Backend] MediaService.upload()
  - Receive FormData
  - Upload to Cloudinary
  - Save metadata to database
        ↓
Response: { url, publicId, format }
        ↓
[Frontend] Get URL → Store/Display image
```

## Environment Configuration

```
┌──────────────────────────┐
│   Frontend (.env.local)  │
├──────────────────────────┤
│ VITE_API_URL             │
│ http://localhost:3000    │
└──────────────────────────┘

┌────────────────────────────────┐
│   Backend (.env)               │
├────────────────────────────────┤
│ PORT=3000                      │
│ DATABASE_URL=<connection>      │
│ JWT_SECRET=<secret>            │
│ CORS_ORIGIN=http://localhost:8080 │
│ CLOUDINARY_NAME=<name>         │
│ CLOUDINARY_API_KEY=<key>       │
│ CLOUDINARY_API_SECRET=<secret> │
└────────────────────────────────┘
```

## Technology Stack

### Frontend
- **Framework**: React 18.3
- **Language**: TypeScript 5.8
- **Styling**: Tailwind CSS 3.4
- **HTTP Client**: Axios 1.6
- **State Management**: React Query 5.83
- **Routing**: React Router 6.30
- **UI Components**: shadcn/ui
- **Build Tool**: Vite 5.4
- **Animation**: Framer Motion 12.23

### Backend
- **Framework**: NestJS 11
- **Language**: TypeScript
- **Database ORM**: Prisma
- **Database**: PostgreSQL
- **Authentication**: JWT + Passport
- **Image Upload**: Cloudinary
- **Password Hashing**: Argon2
- **Validation**: class-validator

## Security Measures

1. **Authentication**
   - JWT tokens with expiration
   - Password hashing with Argon2
   - HTTP-only localStorage (for tokens)

2. **Authorization**
   - JWT Guards on protected routes
   - Role-based access control

3. **CORS**
   - Configured to only allow frontend origin
   - Credentials enabled for cookies/auth

4. **Validation**
   - Request DTO validation on backend
   - Whitelist validation in pipes

5. **Error Handling**
   - Sensitive error info never exposed
   - Generic error messages to client
   - Server-side logging for debugging

## Deployment Strategy

```
Development:  Frontend: http://localhost:8080
              Backend:  http://localhost:3000

Production:   Frontend: https://turfbook.com
              Backend:  https://api.turfbook.com
              Database: Managed PostgreSQL service
              Storage:  Cloudinary CDN
```

## Performance Considerations

1. **Frontend**
   - React Query for caching
   - Code splitting with React Router
   - Lazy loading images
   - Memoization for expensive renders

2. **Backend**
   - Database indexing
   - Pagination for list endpoints
   - JWT token caching
   - Connection pooling

3. **Network**
   - Gzip compression
   - CDN for static assets
   - Image optimization via Cloudinary
