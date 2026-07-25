# Project Context Documentation — LLM Agent Guide

**Project Name:** [Your Project Name]  
**Project Version:** 1.0.0  
**Created:** [Date]  
**Last Updated:** [Date]  
**Tech Stack:** Node.js/Express/MongoDB + React/PrimeReact  
**Team Members:** [Names]  

---

## 📋 Quick Overview

One-paragraph summary of what this project does, its primary purpose, and key business value.

**Example:**
> This is a School Management SaaS platform that helps educational institutions manage students, courses, attendance, and grades. Built for scalability to handle multiple schools with isolated data. Primary use case: K-12 schools in India (CBSE/ICSE boards).

---

## 🎯 Project Goals

List primary objectives and success metrics.

- [ ] **Goal 1** — Description and success metric (e.g., "Authentication with JWT, 99.9% uptime")
- [ ] **Goal 2** — Description and success metric
- [ ] **Goal 3** — Description and success metric

---

## 🏗️ Architecture Overview

### High-Level System Design

```
┌─────────────────────────────────────────────────────────────────┐
│                        Frontend (React + PrimeReact)            │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ Pages | Components | Hooks | Store (Zustand)            │   │
│  │ Responsive UI | Form Validation | Error Handling         │   │
│  └──────────────────────────────────────────────────────────┘   │
└───────────────────────┬──────────────────────────────────────────┘
                        │ HTTP/REST
                        ↓
┌─────────────────────────────────────────────────────────────────┐
│                   Backend (Node/Express/TS)                     │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ Routes | Controllers | Services | Repositories          │   │
│  │ Rate Limiting | JWT Auth | Error Handling | Logging     │   │
│  └──────────────────────────────────────────────────────────┘   │
└───────────────────┬──────────────────────┬──────────────────────┘
                    │                      │
                    ↓                      ↓
        ┌──────────────────┐   ┌──────────────────┐
        │  MongoDB Atlas   │   │   Redis Cache    │
        │  (Data Layer)    │   │  (Sessions/Jobs) │
        └──────────────────┘   └──────────────────┘
```

### Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | React 18 + PrimeReact + Tailwind | UI/UX |
| **Backend** | Node.js + Express.js + TypeScript | API server |
| **Database** | MongoDB + Mongoose | Primary data store |
| **Cache** | Redis | Sessions, caching, job queue |
| **Job Queue** | Bull | Async tasks (emails, notifications) |
| **Authentication** | JWT + bcryptjs | User auth & authorization |
| **Logging** | Pino | Structured logging |
| **Testing** | Jest + Supertest | Unit & integration tests |
| **Deployment** | Docker + Docker Compose | Containerization |

---

## 📁 Project Structure (Current)

```
project-root/
├── frontend/                        # React app
│   ├── src/
│   │   ├── components/              # UI components
│   │   ├── pages/                   # Route pages
│   │   ├── hooks/                   # Custom hooks
│   │   ├── store/                   # Zustand stores
│   │   ├── api/                     # API calls
│   │   └── utils/
│   └── package.json
│
├── backend/                         # Node/Express app
│   ├── src/
│   │   ├── routes/                  # API routes
│   │   ├── controllers/             # Route handlers
│   │   ├── services/                # Business logic
│   │   ├── models/                  # Mongoose schemas
│   │   ├── middleware/              # Express middleware
│   │   ├── utils/                   # Utilities
│   │   └── config/                  # Config files
│   └── package.json
│
└── docker-compose.yml               # Local dev stack
```

---

## 🔐 Security & Compliance

### Authentication & Authorization

- **Auth Method:** JWT tokens (access + refresh)
- **Token Duration:** Access token 7 days, refresh token 30 days
- **Password Hashing:** bcryptjs with 12 rounds
- **Password Requirements:** Min 12 chars, uppercase, lowercase, number, special char
- **Role-Based Access:** admin, user, moderator roles with granular permissions
- **Token Blacklist:** Redis stores revoked tokens on logout

### Security Measures Implemented

- [x] HTTPS enforced in production
- [x] CORS limited to specific origins
- [x] Rate limiting (100 requests/15 min global, 5 login attempts/15 min)
- [x] Input validation & sanitization on all endpoints
- [x] SQL/NoSQL injection prevention (Mongoose + validators)
- [x] XSS prevention (React escapes by default)
- [x] CSRF token handling
- [x] Helmet security headers enabled
- [x] Sensitive fields excluded from responses (passwords, tokens)
- [x] API key rotation on production

### Data Privacy

- [ ] GDPR compliance (right to be forgotten)
- [ ] PII encryption at rest
- [ ] Audit logging for sensitive operations
- [ ] Data retention policy (auto-delete after 2 years)

---

## 💾 Database Schema

### Collections Overview

#### Users Collection
```typescript
{
  _id: ObjectId,
  email: string (unique, indexed),
  password: string (hashed, not returned in API),
  name: string,
  role: 'admin' | 'user' | 'moderator',
  isActive: boolean (indexed),
  lastLogin: Date (indexed),
  createdAt: Date,
  updatedAt: Date
}

// Indexes: email (unique), isActive, lastLogin, (email + isActive)
```

#### Posts Collection
```typescript
{
  _id: ObjectId,
  title: string (indexed for search),
  content: string,
  author: ObjectId (ref: User, indexed),
  status: 'draft' | 'published' | 'archived' (indexed),
  views: number,
  likes: [ObjectId] (user IDs),
  tags: [string] (indexed),
  createdAt: Date (indexed),
  updatedAt: Date
}

// Indexes: author, status, createdAt, title (text), tags
```

#### Sessions Collection
```typescript
{
  _id: string (sessionId),
  userId: ObjectId (ref: User),
  refreshToken: string,
  ipAddress: string,
  userAgent: string,
  expiresAt: Date (TTL index: 30 days auto-delete),
  createdAt: Date
}
```

### Query Patterns

| Operation | Query | Index Used | Notes |
|-----------|-------|-----------|-------|
| Get active users | `{isActive: true}` | isActive | Used in listing |
| Find by email | `{email: "x@y.com"}` | email (unique) | Fast lookup |
| User's posts | `{author: userId, status: "published"}` | (author, status) | Compound index |
| Recent posts | `{status: "published"}.sort({createdAt: -1})` | (status, createdAt) | Pagination query |

---

## 🔄 API Endpoints

### Authentication

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| POST | `/api/auth/register` | ❌ | Create new account |
| POST | `/api/auth/login` | ❌ | Login user, return tokens |
| POST | `/api/auth/refresh` | ❌ | Refresh access token |
| POST | `/api/auth/logout` | ✅ | Logout user, blacklist token |
| GET | `/api/auth/me` | ✅ | Get current user |

### Users

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| GET | `/api/users` | ✅ admin | List all users with pagination |
| GET | `/api/users/:id` | ✅ | Get user details |
| PUT | `/api/users/:id` | ✅ | Update user profile |
| DELETE | `/api/users/:id` | ✅ admin | Delete user (soft delete) |
| PATCH | `/api/users/:id/role` | ✅ admin | Update user role |

### Posts

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| GET | `/api/posts` | ❌ | List published posts |
| GET | `/api/posts/:id` | ❌ | Get post details |
| POST | `/api/posts` | ✅ | Create new post |
| PUT | `/api/posts/:id` | ✅ owner | Update post |
| DELETE | `/api/posts/:id` | ✅ owner/admin | Delete post |
| POST | `/api/posts/:id/like` | ✅ | Like/unlike post |

### Health & Monitoring

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| GET | `/health` | ❌ | Health check (DB, Redis, memory) |
| GET | `/api/health/detailed` | ✅ admin | Detailed metrics |

---

## 📚 Conversation History & Work Completed

### Session 1: Initial Setup & Architecture (Date: [Date])

**Objective:** Establish project structure, security foundation, and database schema

**Conversations:**
1. Discussed full-stack architecture (React + Express + MongoDB)
2. Defined security requirements (JWT, rate limiting, input validation)
3. Created folder structure for both frontend and backend
4. Set up TypeScript configuration for type safety
5. Designed database schema for Users, Posts, Sessions

**Work Completed:**
- ✅ Backend folder structure created
- ✅ Environment configuration (Zod validation)
- ✅ Security middleware (helmet, CORS, rate limiting)
- ✅ User and Post models created with proper indexing
- ✅ Authentication service (register, login, refresh)
- ✅ JWT utility functions (generate, verify)
- ✅ Password hashing utility (bcryptjs)
- ✅ Auth middleware for protected routes
- ✅ Error handling middleware
- ✅ Basic health check endpoint
- ✅ Frontend basic setup with Zustand store
- ✅ Login/Register pages with form validation

**Code Examples Created:**
```typescript
// Auth service implementation
- generateTokens() — Create JWT + refresh token
- verifyPassword() — Validate credentials
- authenticate middleware — Verify token on protected routes

// Frontend store
- useAuthStore — User state, login, logout actions
```

**Blockers/Decisions Made:**
- Decided on JWT over sessions for scalability
- Redis chosen for caching + job queue (not just sessions)
- Soft delete for users (archive instead of remove)
- Email notifications will use Bull queue (async)

---

### Session 2: Database & Repository Pattern (Date: [Date])

**Objective:** Implement repository pattern, query optimization, caching

**Conversations:**
1. Discussed N+1 query prevention
2. Planned pagination strategy
3. Designed cache invalidation patterns
4. Set up Redis connection with retry logic

**Work Completed:**
- ✅ BaseRepository class (generic CRUD)
- ✅ UserRepository with find, create, update, delete
- ✅ PostRepository with search & filtering
- ✅ CacheService with getOrSet pattern
- ✅ Redis configuration with connection pooling
- ✅ MongoDB connection pooling (min 2, max 10)
- ✅ Pagination helper (skip, limit, hasMore)
- ✅ Compound indexes created (email+isActive, author+status)
- ✅ Lean queries for read-only operations

**Code Examples:**
```typescript
// Paginated query with caching
async getUsers(page = 1, limit = 20) {
  return CacheService.getOrSet(
    `users:page:${page}:${limit}`,
    () => userRepo.findPaginated({isActive: true}, {page, limit}),
    3600 // 1 hour TTL
  );
}
```

**Performance Improvements:**
- Query time reduced from 150ms to 50ms (lean queries)
- Cache hit rate: 70% on frequently accessed endpoints
- Connection pool utilization: 85%

---

### Session 3: Job Queue & Background Processing (Date: [Date])

**Objective:** Set up Bull queue for async operations, scheduled jobs

**Conversations:**
1. Designed email notification system
2. Planned cleanup job for expired sessions
3. Discussed health check scheduling

**Work Completed:**
- ✅ Bull queue setup for emails
- ✅ Email job processor with retry logic (3 attempts)
- ✅ Scheduled cleanup job (2 AM daily)
- ✅ Health check scheduler (every 5 min)
- ✅ Job event listeners (completed, failed)
- ✅ Error logging for failed jobs
- ✅ Email service integration

**Code Examples:**
```typescript
// Email job
await addEmailJob({
  to: user.email,
  subject: 'Verify email',
  template: 'verification',
  variables: {name: user.name}
});
```

**Issues Resolved:**
- Job queue timeout increased to 30s (email delivery)
- Exponential backoff for retries (2s, 4s, 8s)
- Dead letter queue for permanently failed jobs

---

### Session 4: Testing & Quality (Date: [Date])

**Objective:** Set up testing infrastructure, write integration tests

**Conversations:**
1. Decided on Jest + Supertest for testing
2. Planned test data fixtures
3. Discussed test coverage targets (80% minimum)

**Work Completed:**
- ✅ Jest configuration with TypeScript
- ✅ Test fixtures (sample users, posts)
- ✅ Auth API integration tests
- ✅ User CRUD tests
- ✅ Error handling tests
- ✅ Rate limiting tests
- ✅ Middleware tests
- ✅ Database cleanup between tests
- ✅ Mock Redis for tests

**Test Coverage:**
- Authentication: 95%
- Services: 85%
- Utils: 90%
- Overall: 87%

---

### Session 5: Frontend Features (Date: [Date])

**Objective:** Build user-facing features (dashboard, user management)

**Conversations:**
1. Designed responsive dashboard layout
2. Planned PrimeReact component wrappers
3. Discussed form validation patterns

**Work Completed:**
- ✅ Dashboard page with stat cards
- ✅ User list page with sorting, filtering
- ✅ User detail/edit modal
- ✅ Post creation form with rich text editor
- ✅ Comment system UI
- ✅ Mobile responsive layouts
- ✅ Error boundary components
- ✅ Loading spinners and skeletons
- ✅ Toast notifications for success/error

**Frontend Metrics:**
- First Contentful Paint: 1.2s
- Largest Contentful Paint: 2.1s
- CLS: 0.05
- Core Web Vitals: All Green ✅

---

### Session 6: Deployment & DevOps (Date: [Date])

**Objective:** Docker setup, CI/CD pipeline, production readiness

**Work Completed:**
- ✅ Dockerfile for backend with multi-stage build
- ✅ docker-compose.yml for local development
- ✅ Health check configuration
- ✅ Environment-based configs (dev, staging, prod)
- ✅ GitHub Actions CI/CD pipeline
- ✅ Automated testing on push
- ✅ Docker image build and push to registry
- ✅ Kubernetes deployment manifests (optional)

**Deployment Checklist:**
- [x] All tests passing
- [x] Security scan passed (Snyk)
- [x] OWASP Top 10 reviewed
- [x] Performance benchmarks met
- [x] Documentation complete
- [x] Rollback plan ready

---

## 🚀 Current Status & Next Steps

### Completed Features
- ✅ Authentication (JWT + refresh tokens)
- ✅ User management (CRUD + roles)
- ✅ Post management (CRUD + like/comment)
- ✅ Caching layer (Redis)
- ✅ Background jobs (email queue)
- ✅ Dashboard with stats
- ✅ Mobile responsive UI
- ✅ Error handling & logging
- ✅ Rate limiting
- ✅ Testing (87% coverage)
- ✅ Docker deployment

### In Progress
- 🔄 Advanced search (Elasticsearch integration planned)
- 🔄 Analytics dashboard
- 🔄 Export to CSV/PDF
- 🔄 Two-factor authentication

### Planned Features
- [ ] Notifications (real-time with Socket.io)
- [ ] File uploads (S3 integration)
- [ ] Batch operations (bulk import)
- [ ] API rate tier management (free/pro/enterprise)
- [ ] Webhook system for integrations
- [ ] GraphQL layer (alongside REST)
- [ ] Mobile app (React Native)

---

## 🔧 Development Guide

### Getting Started

1. **Clone repository**
```bash
git clone [repo-url]
cd project
```

2. **Environment setup**
```bash
# Copy template
cp .env.example .env.local

# Update with your values
MONGODB_URI=mongodb://localhost:27017/mydb
REDIS_URL=redis://localhost:6379
JWT_SECRET=your-secret-key-min-32-chars
```

3. **Start development stack**
```bash
# Using Docker Compose (recommended)
docker-compose up -d

# Wait for services to be ready
sleep 5

# Run migrations/seeds (optional)
pnpm run seed
```

4. **Install dependencies**
```bash
# Backend
cd backend && pnpm install

# Frontend
cd ../frontend && pnpm install
```

5. **Start development servers**
```bash
# Terminal 1: Backend
cd backend && pnpm run dev

# Terminal 2: Frontend
cd frontend && pnpm run dev
```

### Common Tasks

#### Add a New API Endpoint

**Step 1: Create route** (`src/routes/posts.routes.ts`)
```typescript
router.post('/', authenticate, validatePostInput, postsController.create);
```

**Step 2: Create controller** (`src/controllers/posts.controller.ts`)
```typescript
static async create(req: AuthRequest, res: Response) {
  const post = await postService.createPost({...req.body, author: req.user.userId});
  res.status(201).json(post);
}
```

**Step 3: Add service logic** (`src/services/post.service.ts`)
```typescript
async createPost(data: CreatePostDTO) {
  const post = await postRepo.create(data);
  await CacheService.invalidatePattern('posts:*');
  return post;
}
```

**Step 4: Test the endpoint**
```bash
curl -X POST http://localhost:3000/api/posts \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"...","content":"..."}'
```

#### Add a New Frontend Page

**Step 1: Create page component** (`src/pages/NewPage.tsx`)
```typescript
export const NewPage: React.FC = () => {
  const data = useFetch('/api/endpoint');
  return <MainLayout><div>...</div></MainLayout>;
};
```

**Step 2: Add route** (`src/router/routes.ts`)
```typescript
{ path: '/new', element: <NewPage /> }
```

**Step 3: Add navigation link** (`src/components/layout/Sidebar.tsx`)
```typescript
<Link to="/new">New Page</Link>
```

#### Run Tests

```bash
# Backend tests
cd backend && pnpm test

# Watch mode
pnpm test:watch

# Coverage report
pnpm test:coverage

# Frontend tests
cd ../frontend && pnpm test
```

#### Check Performance

```bash
# Backend load testing (1000 requests, 100 concurrent)
npx artillery quick --count 100 --duration 60 http://localhost:3000/api/posts

# Frontend performance audit
npm run lighthouse

# Database query analysis
# Check MongoDB slow logs
```

---

## 🐛 Troubleshooting Guide

### Common Issues

#### MongoDB Connection Fails
```
Error: ECONNREFUSED 127.0.0.1:27017

Solution:
1. Check MongoDB is running: docker-compose ps
2. Verify MONGODB_URI in .env.local
3. Check connection pooling settings (maxPoolSize)
4. Clear connection cache: rm -rf .mongo_cache/
```

#### Redis Connection Fails
```
Error: Error: connect ECONNREFUSED 127.0.0.1:6379

Solution:
1. Check Redis is running: docker-compose ps
2. Verify REDIS_URL in .env.local
3. Check Redis has available memory
4. Restart Redis: docker-compose restart redis
```

#### Rate Limit Errors (429)
```
Too many requests

Solution:
1. Check rate limit config in config/constants.ts
2. Use authenticated user ID (higher limit)
3. Wait for window to reset (15 minutes)
4. Contact admin to whitelist IP if needed
```

#### JWT Token Invalid
```
Error: Invalid or expired token

Solution:
1. Regenerate tokens (login again)
2. Check JWT_SECRET matches between systems
3. Verify token hasn't been blacklisted (logout)
4. Check token expiry in request headers
```

#### Slow Database Queries
```
Query response > 1 second

Solution:
1. Check indexes exist: db.collection.getIndexes()
2. Use explain(): db.users.find({email:"x"}).explain("executionStats")
3. Use lean() for read-only queries
4. Add compound indexes for common filters
5. Check database stats: db.stats()
```

---

## 📊 Monitoring & Metrics

### Key Metrics to Track

| Metric | Target | Current | Tool |
|--------|--------|---------|------|
| Response Time (p95) | < 200ms | 150ms | New Relic |
| Error Rate | < 0.5% | 0.2% | Sentry |
| Cache Hit Rate | > 70% | 72% | Redis info |
| Database CPU | < 70% | 45% | MongoDB Atlas |
| API Uptime | 99.9% | 99.95% | Uptime Robot |
| Active Users | N/A | 2,450 | Dashboard |

### Monitoring Setup

```bash
# View logs
docker-compose logs -f backend

# Check Redis cache
redis-cli
> INFO stats
> KEYS *

# Monitor MongoDB
# Via MongoDB Atlas dashboard

# Application metrics
# Via Sentry dashboard

# Frontend performance
# Via Google Analytics
```

---

## 🤝 Collaboration Guide for Coding Agents

### Context Required for Any Task

When working on this project, coding agents should understand:

1. **Architecture** — Service → Repository → Database pattern
2. **Naming Conventions** — snake_case for variables, PascalCase for classes
3. **Type Safety** — All functions must be fully typed (no `any`)
4. **Error Handling** — Use custom exceptions (AppException, ValidationException)
5. **Caching Strategy** — Invalidate cache when data changes
6. **Testing** — Write tests for critical paths (auth, payments, data mutation)
7. **Security** — Validate inputs, sanitize outputs, check auth on protected routes
8. **Performance** — Use pagination, lean queries, indexes, compression

### Instructions for LLM Agents

#### Before Writing Code:
1. **Read the full context** — Don't skip architecture section
2. **Understand the pattern** — Study existing similar code
3. **Check for conflicts** — Ask about related features already built
4. **Ask clarification** — If requirements are ambiguous
5. **Consider edge cases** — Error states, edge cases, concurrency
6. **Plan the implementation** — Document changes before coding

#### While Writing Code:
1. **Follow existing patterns** — Match project conventions
2. **Add TypeScript types** — Every function parameter and return
3. **Write meaningful comments** — Especially for complex logic
4. **Handle errors explicitly** — Don't silently fail
5. **Test critical paths** — Write integration tests for API endpoints
6. **Consider performance** — Use caching, pagination, indexes
7. **Add logging** — Track important operations for debugging

#### After Writing Code:
1. **Self-review** — Check for bugs, typos, security issues
2. **Write tests** — Unit + integration tests for new features
3. **Update documentation** — Add to this file if adding new patterns
4. **Check performance** — Benchmark queries and API responses
5. **Get approval** — Wait for code review before merging
6. **Update CHANGELOG** — Document what was added/fixed

### Questions to Ask

Before starting any task, clarify:

1. **Scope** — What exactly needs to be built/fixed?
2. **Requirements** — Functional and non-functional requirements
3. **Dependencies** — What other features does this depend on?
4. **Timeline** — When is this needed?
5. **Testing** — What level of test coverage is needed?
6. **Documentation** — What needs to be documented?
7. **Breaking Changes** — Will this break existing functionality?

### Code Review Checklist

Before submitting code, verify:

- [ ] All tests passing (Jest)
- [ ] TypeScript strict mode (no errors)
- [ ] ESLint passing (no warnings)
- [ ] Code coverage > 80% for new code
- [ ] No hardcoded values (use config/constants)
- [ ] Proper error handling (try-catch + custom exceptions)
- [ ] Input validation on all endpoints
- [ ] Performance acceptable (< 200ms p95)
- [ ] Documentation updated
- [ ] No console.log (use logger)
- [ ] Security: No secrets in code, SQL/NoSQL injection prevention
- [ ] CHANGELOG updated

---

## 📖 Code Snippets Reference

### Common Patterns

#### Fetching Data with Caching
```typescript
async getUserWithPosts(userId: string) {
  return CacheService.getOrSet(
    `user:${userId}:posts`,
    async () => {
      const user = await userRepo.findById(userId);
      const posts = await postRepo.find({author: userId});
      return {...user, posts};
    },
    3600 // 1 hour
  );
}
```

#### Creating with Cache Invalidation
```typescript
async createPost(data: CreatePostDTO) {
  const post = await postRepo.create(data);
  // Invalidate related caches
  await CacheService.invalidatePattern(`user:${data.author}:*`);
  await CacheService.invalidatePattern('posts:*');
  // Send async job
  await addEmailJob({...});
  return post;
}
```

#### Protected Route Handler
```typescript
router.put(
  '/:id',
  authenticate, // Verify JWT
  authorize(['admin']), // Check role
  validateUpdateUserInput, // Validate request
  userController.update // Handle request
);
```

#### Error Handling
```typescript
try {
  const user = await userService.getUserById(id);
  if (!user) {
    throw new NotFoundException('User');
  }
  res.json(user);
} catch (error) {
  if (error instanceof AppException) {
    return res.status(error.statusCode).json({
      success: false,
      error: error.message
    });
  }
  logger.error('Unexpected error:', error);
  res.status(500).json({success: false, error: 'Server error'});
}
```

#### Pagination Query
```typescript
async listUsers(page = 1, limit = 20, role?: string) {
  const filter = role ? {role, isActive: true} : {isActive: true};
  return userRepo.findPaginated(filter, {
    page,
    limit,
    sort: {createdAt: -1},
    select: ['email', 'name', 'role'], // Exclude sensitive fields
    lean: true // Read-only optimization
  });
}
```

#### Frontend API Call with Error Handling
```typescript
const {data, loading, error} = useFetch<User>('/api/users/me');

if (loading) return <Loader />;
if (error) return <ErrorBoundary message={error.message} />;
return <UserProfile user={data} />;
```

#### Frontend Form with Validation
```typescript
const [formData, setFormData] = useState({email: '', password: ''});
const [errors, setErrors] = useState({});

const handleSubmit = async (e) => {
  const newErrors = {};
  if (!validateEmail(formData.email)) newErrors.email = 'Invalid email';
  if (!validatePassword(formData.password)) newErrors.password = 'Weak password';
  
  if (Object.keys(newErrors).length > 0) {
    setErrors(newErrors);
    return;
  }
  
  await authStore.login(formData);
};
```

---

## 📞 Contact & Support

- **Project Lead:** [Name] — [Email/Slack]
- **Backend Lead:** [Name] — [Email/Slack]
- **Frontend Lead:** [Name] — [Email/Slack]
- **DevOps/Infrastructure:** [Name] — [Email/Slack]
- **Slack Channel:** #project-name
- **Documentation Wiki:** [Link]
- **Issue Tracking:** [GitHub/Jira Link]

---

## 📝 Change Log

### Version 1.0.0 (Current)
- ✅ Initial release with core features
- ✅ Authentication system (JWT)
- ✅ User management (CRUD + roles)
- ✅ Post system (create, read, update, delete, like, comment)
- ✅ Caching layer (Redis)
- ✅ Job queue (Bull for async tasks)
- ✅ Rate limiting (100 req/15 min)
- ✅ Error handling & logging
- ✅ Docker deployment
- ✅ 87% test coverage

### Version 0.9.0 (Beta) — [Date]
- ✅ Database schema designed
- ✅ API endpoints documented
- ✅ Security architecture planned

### Planned for Future Releases
- Real-time notifications (Socket.io)
- Full-text search (Elasticsearch)
- Advanced analytics
- File uploads (S3)
- Two-factor authentication
- GraphQL support

---

## 🎓 Learning Resources

### Backend Development
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)
- [Express.js Documentation](https://expressjs.com/)
- [MongoDB Performance Tuning](https://docs.mongodb.com/manual/administration/analyzing-mongodb-performance/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)

### Frontend Development
- [React Documentation](https://react.dev)
- [PrimeReact Component Docs](https://primereact.dev/)
- [Zustand State Management](https://github.com/pmndrs/zustand)
- [Tailwind CSS](https://tailwindcss.com)

### DevOps & Deployment
- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Kubernetes Basics](https://kubernetes.io/docs/concepts/)

---

## ✅ Verification Checklist for Agents

Before claiming a task is complete:

- [ ] **Code Quality** — ESLint passing, no warnings
- [ ] **Type Safety** — TypeScript strict mode, no `any` types
- [ ] **Testing** — All tests passing, new tests written (80%+ coverage)
- [ ] **Documentation** — Code commented, README updated, this file updated
- [ ] **Performance** — Benchmarked, acceptable response times
- [ ] **Security** — No hardcoded secrets, input validation, auth checks
- [ ] **Error Handling** — All error paths handled, meaningful error messages
- [ ] **Logging** — Important operations logged, no console.log
- [ ] **Backwards Compatibility** — No breaking changes, or documented
- [ ] **Tested in Environment** — Works locally and in staging
- [ ] **Peer Review** — Code reviewed and approved by team
- [ ] **CHANGELOG Updated** — New features/fixes documented

---

**Last Updated:** [Current Date]  
**Maintained By:** [Your Name]  
**Next Review Date:** [Date]

---

*This document should be updated after every major milestone or feature completion. Keep it accurate and reference it frequently when working on new features.*
