# Integration Examples - How to Update Pages

This file shows practical examples of how to update your pages to use the real API.

## Example 1: Turfs.tsx - Fetching Real Data

### Before (Hardcoded)
```typescript
const turfs = [
  { id: "1", name: "Football Arena", image: "https://..." },
  { id: "2", name: "Cricket Ground", image: "https://..." },
];

export default function Turfs() {
  return (
    <div>
      {turfs.map(turf => (
        <div key={turf.id}>{turf.name}</div>
      ))}
    </div>
  );
}
```

### After (Using API)
```typescript
import { useState, useEffect } from 'react';
import { turfService, type Turf } from '@/lib/services';

export default function Turfs() {
  const [turfs, setTurfs] = useState<Turf[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const fetchTurfs = async () => {
      try {
        setLoading(true);
        const response = await turfService.getTurfs({
          page: 1,
          limit: 10
        });
        setTurfs(response.data);
      } catch (err) {
        setError('Failed to fetch turfs');
        console.error(err);
      } finally {
        setLoading(false);
      }
    };

    fetchTurfs();
  }, []);

  if (loading) return <div className="p-8">Loading turfs...</div>;
  if (error) return <div className="p-8 text-red-600">{error}</div>;

  return (
    <div className="grid gap-6">
      {turfs.map(turf => (
        <div key={turf.id} className="border rounded-lg p-4">
          <h3>{turf.name}</h3>
          <p>{turf.description}</p>
          <p>₹{turf.price}/hour</p>
        </div>
      ))}
    </div>
  );
}
```

## Example 2: TurfDetail.tsx - Fetching Single Turf

### Before (Hardcoded)
```typescript
const turf = {
  id: "1",
  name: "Football Arena",
  image: "https://...",
  price: 500
};
```

### After (Using API)
```typescript
import { useState, useEffect } from 'react';
import { useParams } from 'react-router-dom';
import { turfService, type Turf } from '@/lib/services';

export default function TurfDetail() {
  const { id } = useParams<{ id: string }>();
  const [turf, setTurf] = useState<Turf | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    if (!id) return;

    const fetchTurf = async () => {
      try {
        setLoading(true);
        const data = await turfService.getTurfById(id);
        setTurf(data);
      } catch (err) {
        setError('Failed to fetch turf details');
        console.error(err);
      } finally {
        setLoading(false);
      }
    };

    fetchTurf();
  }, [id]);

  if (loading) return <div>Loading...</div>;
  if (error) return <div className="text-red-600">{error}</div>;
  if (!turf) return <div>Turf not found</div>;

  return (
    <div>
      <h1>{turf.name}</h1>
      <p>{turf.description}</p>
      <p className="text-2xl font-bold">₹{turf.price}</p>
      <p>Location: {turf.location}</p>
      <div>
        Sports: {turf.sports?.join(', ')}
      </div>
      <button className="btn btn-primary">
        Book Now
      </button>
    </div>
  );
}
```

## Example 3: Authentication - Login Page

### Create Login Component
```typescript
// src/pages/Login.tsx
import { useState } from 'react';
import { useNavigate } from 'react-router-dom';
import { authService } from '@/lib/services';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';

export default function Login() {
  const navigate = useNavigate();
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const handleLogin = async (e: React.FormEvent) => {
    e.preventDefault();
    try {
      setLoading(true);
      setError(null);
      
      const result = await authService.login({
        email,
        password
      });

      console.log('Login successful:', result.user);
      navigate('/turfs'); // Redirect to turfs page
    } catch (err: any) {
      setError(err.response?.data?.message || 'Login failed');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="max-w-md mx-auto p-8">
      <h1 className="text-2xl font-bold mb-6">Login</h1>
      
      {error && <div className="bg-red-100 text-red-600 p-3 mb-4">{error}</div>}

      <form onSubmit={handleLogin} className="space-y-4">
        <div>
          <label className="block text-sm font-medium mb-1">Email</label>
          <Input
            type="email"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
            required
          />
        </div>

        <div>
          <label className="block text-sm font-medium mb-1">Password</label>
          <Input
            type="password"
            value={password}
            onChange={(e) => setPassword(e.target.value)}
            required
          />
        </div>

        <Button 
          type="submit" 
          disabled={loading}
          className="w-full"
        >
          {loading ? 'Logging in...' : 'Login'}
        </Button>
      </form>

      <p className="mt-4 text-center text-sm">
        Don't have an account? <a href="/register" className="text-blue-600">Register</a>
      </p>
    </div>
  );
}
```

### Create Register Component
```typescript
// src/pages/Register.tsx
import { useState } from 'react';
import { useNavigate } from 'react-router-dom';
import { authService } from '@/lib/services';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';

export default function Register() {
  const navigate = useNavigate();
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const handleRegister = async (e: React.FormEvent) => {
    e.preventDefault();
    try {
      setLoading(true);
      setError(null);

      await authService.register({
        name,
        email,
        password
      });

      navigate('/turfs');
    } catch (err: any) {
      setError(err.response?.data?.message || 'Registration failed');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="max-w-md mx-auto p-8">
      <h1 className="text-2xl font-bold mb-6">Create Account</h1>

      {error && <div className="bg-red-100 text-red-600 p-3 mb-4">{error}</div>}

      <form onSubmit={handleRegister} className="space-y-4">
        <div>
          <label className="block text-sm font-medium mb-1">Name</label>
          <Input
            type="text"
            value={name}
            onChange={(e) => setName(e.target.value)}
            required
          />
        </div>

        <div>
          <label className="block text-sm font-medium mb-1">Email</label>
          <Input
            type="email"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
            required
          />
        </div>

        <div>
          <label className="block text-sm font-medium mb-1">Password</label>
          <Input
            type="password"
            value={password}
            onChange={(e) => setPassword(e.target.value)}
            required
          />
        </div>

        <Button 
          type="submit" 
          disabled={loading}
          className="w-full"
        >
          {loading ? 'Creating account...' : 'Register'}
        </Button>
      </form>

      <p className="mt-4 text-center text-sm">
        Already have an account? <a href="/login" className="text-blue-600">Login</a>
      </p>
    </div>
  );
}
```

## Example 4: Header with Auth Status

### Update Header Component
```typescript
// src/components/layout/Header.tsx
import { Link } from 'react-router-dom';
import { useState, useEffect } from 'react';
import { authService, type User } from '@/lib/services';
import { Button } from '@/components/ui/button';

export function Header() {
  const [user, setUser] = useState<User | null>(null);
  const [isAuthenticated, setIsAuthenticated] = useState(false);

  useEffect(() => {
    // Check auth status on mount
    if (authService.isAuthenticated()) {
      setIsAuthenticated(true);
      authService.getCurrentUser()
        .then(setUser)
        .catch(console.error);
    }
  }, []);

  const handleLogout = () => {
    authService.logout();
    setUser(null);
    setIsAuthenticated(false);
  };

  return (
    <header className="border-b">
      <div className="container mx-auto px-4 py-4 flex justify-between items-center">
        <Link to="/" className="text-xl font-bold">TurfBook</Link>

        <nav className="flex gap-4">
          <Link to="/turfs">Turfs</Link>
          <Link to="/about">About</Link>
          <Link to="/contact">Contact</Link>
        </nav>

        <div className="flex gap-2">
          {isAuthenticated && user ? (
            <>
              <span className="text-sm">Welcome, {user.name}</span>
              <Button variant="outline" onClick={handleLogout}>
                Logout
              </Button>
            </>
          ) : (
            <>
              <Button variant="ghost" asChild>
                <Link to="/login">Login</Link>
              </Button>
              <Button asChild>
                <Link to="/register">Register</Link>
              </Button>
            </>
          )}
        </div>
      </div>
    </header>
  );
}
```

## Example 5: Using React Query for Better UX

### Install React Query (already included)
Already in your dependencies!

### Update Turfs with React Query
```typescript
import { useQuery } from '@tanstack/react-query';
import { turfService } from '@/lib/services';

export default function Turfs() {
  const { data, isLoading, error } = useQuery({
    queryKey: ['turfs'],
    queryFn: () => turfService.getTurfs({ limit: 20 })
  });

  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error loading turfs</div>;

  return (
    <div className="grid gap-6">
      {data?.data.map(turf => (
        <div key={turf.id} className="border rounded-lg p-4">
          <h3>{turf.name}</h3>
          <p>{turf.description}</p>
          <p>₹{turf.price}/hour</p>
        </div>
      ))}
    </div>
  );
}
```

## Example 6: Handling File Upload

```typescript
import { useState } from 'react';
import { mediaService } from '@/lib/services';
import { Button } from '@/components/ui/button';

export default function ImageUpload() {
  const [uploading, setUploading] = useState(false);
  const [uploadedUrl, setUploadedUrl] = useState<string | null>(null);

  const handleFileChange = async (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (!file) return;

    try {
      setUploading(true);
      const result = await mediaService.uploadMedia(file);
      setUploadedUrl(result.url);
    } catch (error) {
      console.error('Upload failed:', error);
      alert('Failed to upload image');
    } finally {
      setUploading(false);
    }
  };

  return (
    <div>
      <input
        type="file"
        accept="image/*"
        onChange={handleFileChange}
        disabled={uploading}
      />
      {uploading && <p>Uploading...</p>}
      {uploadedUrl && (
        <div>
          <p>Upload successful!</p>
          <img src={uploadedUrl} alt="Uploaded" style={{ maxWidth: '200px' }} />
        </div>
      )}
    </div>
  );
}
```

## Example 7: Error Handling with Toast Notifications

```typescript
import { useState } from 'react';
import { useToast } from '@/components/ui/use-toast';
import { turfService } from '@/lib/services';

export default function TurfForm() {
  const { toast } = useToast();
  const [loading, setLoading] = useState(false);

  const handleCreateTurf = async (formData: any) => {
    try {
      setLoading(true);
      await turfService.createTurf(formData);
      
      toast({
        title: 'Success',
        description: 'Turf created successfully',
      });
    } catch (error: any) {
      toast({
        title: 'Error',
        description: error.response?.data?.message || 'Failed to create turf',
        variant: 'destructive',
      });
    } finally {
      setLoading(false);
    }
  };

  return (
    // Form JSX
    <div></div>
  );
}
```

## API Error Response Format

Backend returns errors like:
```json
{
  "statusCode": 400,
  "message": "Validation failed",
  "error": "Bad Request"
}
```

Handle in try-catch:
```typescript
try {
  await someService.method();
} catch (error: any) {
  const message = error.response?.data?.message || 'An error occurred';
  console.error(message);
}
```

## Summary of Changes

| Component | Changes | Status |
|-----------|---------|--------|
| Turfs.tsx | Use turfService.getTurfs() | Ready to implement |
| TurfDetail.tsx | Use turfService.getTurfById() | Ready to implement |
| Header.tsx | Show auth status | Example provided |
| Login.tsx | Create new page | Example provided |
| Register.tsx | Create new page | Example provided |
| File Upload | Use mediaService | Example provided |

All examples are ready to copy and adapt for your specific needs!
