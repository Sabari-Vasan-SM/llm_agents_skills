# Backend Agent Template — Production-Grade Node.js + Express + MongoDB Stack

**Author:** Senior Full-Stack Developer  
**Last Updated:** July 2026  
**Stack:** Node.js 18+, Express.js, MongoDB, TypeScript  
**Focus:** Security, Scalability, Performance, Concurrent Requests  

---

## 🎯 Core Principles

1. **Security First** — Rate limiting, input validation, JWT auth, helmet, CORS, SQL/NoSQL injection prevention
2. **Scalability at Scale** — Connection pooling, caching layers, queue workers, horizontal scaling patterns
3. **Performance** — Response compression, lazy loading, indexing strategy, query optimization
4. **Concurrent Request Handling** — Event-driven architecture, worker threads, proper error handling
5. **Observability** — Structured logging, distributed tracing, metrics collection
6. **Type Safety** — 100% TypeScript coverage, strict mode enabled
7. **Clean Architecture** — Separation of concerns, dependency injection, SOLID principles

---

## 📁 Folder Structure

```
project-root/
├── src/
│   ├── index.ts                     # App entry point
│   ├── server.ts                    # Server config & startup
│   │
│   ├── config/                      # Configuration management
│   │   ├── database.ts              # MongoDB connection & pooling
│   │   ├── redis.ts                 # Redis client config
│   │   ├── env.ts                   # Environment validation (Zod)
│   │   ├── logger.ts                # Winston/Pino logger setup
│   │   ├── security.ts              # Security headers, CORS, CSP
│   │   └── constants.ts             # App constants (timeouts, limits)
│   │
│   ├── middleware/                  # Express middleware
│   │   ├── auth.middleware.ts       # JWT verification
│   │   ├── errorHandler.ts          # Global error handling
│   │   ├── requestLogger.ts         # Request/response logging
│   │   ├── rateLimiter.ts           # Rate limiting (express-rate-limit)
│   │   ├── validation.ts            # Request validation (Zod/Joi)
│   │   ├── security.ts              # Security headers (helmet)
│   │   ├── compression.ts           # Response compression
│   │   └── index.ts                 # Middleware setup
│   │
│   ├── routes/                      # API routes
│   │   ├── index.ts                 # Route aggregator
│   │   ├── auth.routes.ts           # Auth endpoints
│   │   ├── users.routes.ts          # User CRUD endpoints
│   │   ├── posts.routes.ts          # Posts CRUD endpoints
│   │   └── health.routes.ts         # Health check endpoints
│   │
│   ├── controllers/                 # Request handlers
│   │   ├── auth.controller.ts       # Auth logic
│   │   ├── users.controller.ts      # User operations
│   │   ├── posts.controller.ts      # Post operations
│   │   └── health.controller.ts     # Health checks
│   │
│   ├── services/                    # Business logic layer
│   │   ├── auth.service.ts          # Auth service (login, register, token)
│   │   ├── user.service.ts          # User operations (CRUD, search)
│   │   ├── post.service.ts          # Post operations
│   │   ├── email.service.ts         # Email/notifications
│   │   ├── cache.service.ts         # Redis caching layer
│   │   └── index.ts                 # Service exports
│   │
│   ├── models/                      # MongoDB Mongoose models
│   │   ├── User.ts                  # User schema
│   │   ├── Post.ts                  # Post schema
│   │   ├── Session.ts               # Session/token blacklist
│   │   └── index.ts                 # Model exports
│   │
│   ├── repositories/                # Data access layer (DAL)
│   │   ├── user.repository.ts       # User queries
│   │   ├── post.repository.ts       # Post queries
│   │   ├── base.repository.ts       # Base repository (generic CRUD)
│   │   └── index.ts                 # Repository exports
│   │
│   ├── utils/                       # Utility functions
│   │   ├── jwt.ts                   # JWT generation/verification
│   │   ├── password.ts              # Password hashing (bcrypt)
│   │   ├── validators.ts            # Input validation helpers
│   │   ├── errorHandler.ts          # Error parsing & formatting
│   │   ├── pagination.ts            # Pagination helpers
│   │   ├── cache.ts                 # Cache key builders
│   │   ├── decorators.ts            # TypeScript decorators
│   │   ├── helpers.ts               # General helpers
│   │   └── index.ts                 # Utilities export
│   │
│   ├── types/                       # Shared TypeScript interfaces
│   │   ├── common.ts                # Common types
│   │   ├── api.ts                   # API request/response types
│   │   ├── database.ts              # Database types
│   │   ├── auth.ts                  # Auth types
│   │   └── index.ts                 # Types export
│   │
│   ├── jobs/                        # Background jobs & queues
│   │   ├── email.job.ts             # Email queue processor
│   │   ├── cleanup.job.ts           # Data cleanup job
│   │   ├── scheduler.ts             # Job scheduler (node-schedule)
│   │   └── index.ts                 # Jobs export
│   │
│   ├── decorators/                  # Express & TypeScript decorators
│   │   ├── validate.ts              # Validation decorator
│   │   ├── auth.ts                  # Auth required decorator
│   │   ├── cache.ts                 # Caching decorator
│   │   └── index.ts                 # Decorators export
│   │
│   └── exceptions/                  # Custom error classes
│       ├── AppException.ts          # Base exception
│       ├── ValidationException.ts   # Validation errors
│       ├── AuthException.ts         # Auth errors
│       ├── NotFoundException.ts     # 404 errors
│       └── index.ts                 # Exceptions export
│
├── tests/                           # Test suite
│   ├── unit/                        # Unit tests
│   │   ├── auth.service.test.ts
│   │   ├── user.service.test.ts
│   │   └── validators.test.ts
│   ├── integration/                 # Integration tests
│   │   ├── auth.api.test.ts
│   │   ├── users.api.test.ts
│   │   └── database.test.ts
│   └── fixtures/                    # Test data & mocks
│       ├── users.fixture.ts
│       └── posts.fixture.ts
│
├── scripts/                         # Utility scripts
│   ├── seed.ts                      # Database seeding
│   ├── migrate.ts                   # Database migrations
│   └── backup.ts                    # Database backup
│
├── .env.example                     # Environment template
├── .env.local                       # Local env (gitignored)
├── .gitignore
├── tsconfig.json                    # TypeScript config
├── tsconfig.build.json              # Build config
├── jest.config.js                   # Testing config
├── nodemon.json                     # Development watch config
├── .eslintrc.cjs                    # ESLint config
├── .prettierrc                      # Prettier config
├── package.json
├── pnpm-lock.yaml
├── Dockerfile                       # Docker config
├── docker-compose.yml               # Docker compose (local dev)
├── .dockerignore
└── README.md
```

---

## 🔧 Setup & Installation

### Prerequisites
- Node.js 18.x+
- MongoDB 5.x+ (local or Atlas)
- Redis 6.x+ (optional, for caching)
- pnpm 8.x+

### Initial Setup

```bash
# Create project
mkdir my-backend && cd my-backend
pnpm init

# Install core dependencies
pnpm add express mongoose redis
pnpm add dotenv cors helmet compression
pnpm add bcryptjs jsonwebtoken
pnpm add express-rate-limit express-validator
pnpm add zod joi
pnpm add winston pino pino-pretty
pnpm add axios bull node-schedule

# Dev dependencies
pnpm add -D typescript @types/node @types/express
pnpm add -D ts-node nodemon
pnpm add -D eslint prettier @typescript-eslint/parser @typescript-eslint/eslint-plugin
pnpm add -D jest @types/jest ts-jest
pnpm add -D supertest @types/supertest

# Type definitions
pnpm add -D @types/bcryptjs @types/jsonwebtoken

# Initialize TypeScript
npx tsc --init

# Create source directories
mkdir -p src/{config,middleware,routes,controllers,services,models,repositories,utils,types,jobs,decorators,exceptions}
mkdir -p tests/{unit,integration,fixtures}
```

### .env.example

```env
# Server
NODE_ENV=development
PORT=3000
APP_NAME=MyBackend
APP_VERSION=1.0.0

# Database
MONGODB_URI=mongodb://localhost:27017/mydb
MONGODB_MAX_POOL_SIZE=10
MONGODB_MIN_POOL_SIZE=2
MONGODB_CONNECT_TIMEOUT=30000

# Redis (Caching & Sessions)
REDIS_URL=redis://localhost:6379
REDIS_DB=0

# Security & Auth
JWT_SECRET=your-super-secret-key-change-this
JWT_EXPIRY=7d
JWT_REFRESH_EXPIRY=30d
BCRYPT_ROUNDS=10

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Logging
LOG_LEVEL=info
LOG_FORMAT=json

# Email (Optional)
SMTP_HOST=smtp.mailtrap.io
SMTP_PORT=587
SMTP_USER=your-user
SMTP_PASS=your-pass
EMAIL_FROM=noreply@example.com

# CORS
CORS_ORIGIN=http://localhost:5173

# External APIs
THIRD_PARTY_API_KEY=xxx

# Sentry (Error Tracking)
SENTRY_DSN=xxx
```

---

## 🔐 Security Implementation

### 1. **Environment & Configuration Validation**

**`src/config/env.ts`**
```typescript
import { z } from 'zod';

const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'production', 'test']).default('development'),
  PORT: z.coerce.number().default(3000),
  MONGODB_URI: z.string().url('Invalid MongoDB URI'),
  REDIS_URL: z.string().url('Invalid Redis URL'),
  JWT_SECRET: z.string().min(32, 'JWT_SECRET must be at least 32 chars'),
  JWT_EXPIRY: z.string().default('7d'),
  BCRYPT_ROUNDS: z.coerce.number().min(10).max(15).default(10),
  RATE_LIMIT_MAX_REQUESTS: z.coerce.number().default(100),
  CORS_ORIGIN: z.string().default('http://localhost:5173'),
  LOG_LEVEL: z.enum(['debug', 'info', 'warn', 'error']).default('info'),
});

export const env = envSchema.parse(process.env);

// Validate on startup
if (process.env.NODE_ENV === 'production' && !process.env.JWT_SECRET?.startsWith('sk_')) {
  throw new Error('Production JWT_SECRET must start with sk_');
}
```

### 2. **Security Headers & CORS**

**`src/config/security.ts`**
```typescript
import helmet from 'helmet';
import cors from 'cors';
import { env } from './env';
import { Express } from 'express';

export const setupSecurity = (app: Express) => {
  // Helmet: Set security headers
  app.use(helmet({
    contentSecurityPolicy: {
      directives: {
        defaultSrc: ["'self'"],
        scriptSrc: ["'self'", "'unsafe-inline'"],
        styleSrc: ["'self'", "'unsafe-inline'"],
        imgSrc: ["'self'", 'data:', 'https:'],
      },
    },
    hsts: {
      maxAge: 31536000, // 1 year in seconds
      includeSubDomains: true,
      preload: true,
    },
    frameguard: { action: 'deny' },
    xssFilter: true,
    noSniff: true,
  }));

  // CORS: Restrict origins
  app.use(cors({
    origin: env.CORS_ORIGIN,
    credentials: true,
    methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH', 'OPTIONS'],
    allowedHeaders: ['Content-Type', 'Authorization'],
    maxAge: 600, // 10 minutes
  }));

  // Disable x-powered-by header
  app.disable('x-powered-by');

  // Limit request payload size
  app.use(express.json({ limit: '10kb' }));
  app.use(express.urlencoded({ limit: '10kb', extended: true }));
};
```

### 3. **JWT Authentication**

**`src/utils/jwt.ts`**
```typescript
import jwt, { JwtPayload } from 'jsonwebtoken';
import { env } from '../config/env';

export interface AuthPayload {
  userId: string;
  email: string;
  role: string;
}

export const generateTokens = (payload: AuthPayload) => {
  const accessToken = jwt.sign(
    payload,
    env.JWT_SECRET,
    { expiresIn: env.JWT_EXPIRY, algorithm: 'HS256' }
  );

  const refreshToken = jwt.sign(
    { userId: payload.userId },
    env.JWT_SECRET,
    { expiresIn: '30d', algorithm: 'HS256' }
  );

  return { accessToken, refreshToken };
};

export const verifyToken = (token: string): AuthPayload | null => {
  try {
    return jwt.verify(token, env.JWT_SECRET) as AuthPayload;
  } catch (error) {
    return null;
  }
};

export const decodeToken = (token: string): JwtPayload | null => {
  try {
    return jwt.decode(token) as JwtPayload;
  } catch {
    return null;
  }
};
```

### 4. **Password Hashing with Bcrypt**

**`src/utils/password.ts`**
```typescript
import bcrypt from 'bcryptjs';
import { env } from '../config/env';

export const hashPassword = async (password: string): Promise<string> => {
  const salt = await bcrypt.genSalt(env.BCRYPT_ROUNDS);
  return bcrypt.hash(password, salt);
};

export const verifyPassword = async (
  password: string,
  hash: string
): Promise<boolean> => {
  return bcrypt.compare(password, hash);
};

// Enforce strong passwords
export const validatePasswordStrength = (password: string): boolean => {
  const regex = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{12,}$/;
  return regex.test(password);
};
```

### 5. **Input Validation & Sanitization**

**`src/middleware/validation.ts`**
```typescript
import { body, validationResult } from 'express-validator';
import { Request, Response, NextFunction } from 'express';

// Validation chains
export const validateEmail = () =>
  body('email')
    .isEmail()
    .normalizeEmail()
    .trim();

export const validatePassword = () =>
  body('password')
    .isLength({ min: 12 })
    .matches(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])/)
    .withMessage('Password must contain uppercase, lowercase, number, special char');

export const validateUserInput = () => [
  body('name').trim().isLength({ min: 2, max: 100 }).escape(),
  body('email').isEmail().normalizeEmail(),
  body('age').optional().isInt({ min: 0, max: 150 }),
];

// Middleware to handle validation errors
export const handleValidationErrors = (
  req: Request,
  res: Response,
  next: NextFunction
) => {
  const errors = validationResult(req);
  if (!errors.isEmpty()) {
    return res.status(400).json({
      success: false,
      errors: errors.array().map((err) => ({
        field: err.param,
        message: err.msg,
      })),
    });
  }
  next();
};
```

### 6. **Rate Limiting**

**`src/middleware/rateLimiter.ts`**
```typescript
import rateLimit from 'express-rate-limit';
import RedisStore from 'rate-limit-redis';
import { redisClient } from '../config/redis';
import { env } from '../config/env';

// Global rate limiter
export const globalLimiter = rateLimit({
  store: new RedisStore({
    client: redisClient,
    prefix: 'rl:global:',
  }),
  windowMs: env.RATE_LIMIT_WINDOW_MS, // 15 minutes
  max: env.RATE_LIMIT_MAX_REQUESTS, // 100 requests per window
  message: 'Too many requests, please try again later',
  standardHeaders: true,
  legacyHeaders: false,
  skip: (req) => req.path === '/health',
});

// Auth-specific limiter (stricter)
export const authLimiter = rateLimit({
  store: new RedisStore({
    client: redisClient,
    prefix: 'rl:auth:',
  }),
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 5, // 5 login attempts
  message: 'Too many login attempts, try again later',
  skipSuccessfulRequests: true, // Don't count successful requests
});

// Create account limiter
export const createAccountLimiter = rateLimit({
  store: new RedisStore({
    client: redisClient,
    prefix: 'rl:signup:',
  }),
  windowMs: 60 * 60 * 1000, // 1 hour
  max: 3, // 3 new accounts per IP per hour
});

// API limiter (per user)
export const apiLimiter = rateLimit({
  keyGenerator: (req) => {
    // Use userId if authenticated, otherwise IP
    return (req as any).user?.userId || req.ip;
  },
  windowMs: 60 * 1000, // 1 minute
  max: 30,
});
```

### 7. **Auth Middleware**

**`src/middleware/auth.middleware.ts`**
```typescript
import { Request, Response, NextFunction } from 'express';
import { verifyToken, AuthPayload } from '../utils/jwt';
import { AuthException } from '../exceptions';

export interface AuthRequest extends Request {
  user?: AuthPayload;
}

export const authenticate = async (
  req: AuthRequest,
  res: Response,
  next: NextFunction
) => {
  try {
    const token = req.headers.authorization?.split(' ')[1];

    if (!token) {
      throw new AuthException('Missing authorization token');
    }

    const payload = verifyToken(token);
    if (!payload) {
      throw new AuthException('Invalid or expired token');
    }

    // Check token blacklist (logout)
    const isBlacklisted = await redis.get(`blacklist:${token}`);
    if (isBlacklisted) {
      throw new AuthException('Token has been revoked');
    }

    req.user = payload;
    next();
  } catch (error) {
    res.status(401).json({
      success: false,
      message: error instanceof AuthException ? error.message : 'Unauthorized',
    });
  }
};

export const authorize = (allowedRoles: string[]) => {
  return (req: AuthRequest, res: Response, next: NextFunction) => {
    if (!req.user || !allowedRoles.includes(req.user.role)) {
      return res.status(403).json({
        success: false,
        message: 'Forbidden: Insufficient permissions',
      });
    }
    next();
  };
};
```

---

## ⚡ Performance & Scalability

### 1. **Database Connection Pooling**

**`src/config/database.ts`**
```typescript
import mongoose from 'mongoose';
import { env } from './env';
import { logger } from './logger';

export const connectDatabase = async () => {
  try {
    await mongoose.connect(env.MONGODB_URI, {
      maxPoolSize: env.MONGODB_MAX_POOL_SIZE, // Max connections per process
      minPoolSize: env.MONGODB_MIN_POOL_SIZE, // Min idle connections
      socketTimeoutMS: 45000,
      connectTimeoutMS: env.MONGODB_CONNECT_TIMEOUT,
      serverSelectionTimeoutMS: 5000,
      retryWrites: true,
      w: 'majority',
      // Connection retry logic
      family: 4,
    });

    logger.info('✅ MongoDB connected with connection pooling');

    // Monitor connection pool
    mongoose.connection.on('connected', () => {
      logger.info('Mongoose connected to MongoDB');
    });

    mongoose.connection.on('error', (err) => {
      logger.error('Mongoose connection error:', err);
    });

    mongoose.connection.on('disconnected', () => {
      logger.warn('Mongoose disconnected from MongoDB');
    });
  } catch (error) {
    logger.error('Database connection failed:', error);
    process.exit(1);
  }
};

export const disconnectDatabase = async () => {
  await mongoose.disconnect();
  logger.info('✅ MongoDB disconnected');
};
```

### 2. **Redis Caching Layer**

**`src/config/redis.ts`**
```typescript
import { createClient } from 'redis';
import { env } from './env';
import { logger } from './logger';

export const redisClient = createClient({
  url: env.REDIS_URL,
  socket: {
    reconnectStrategy: (retries) => {
      if (retries > 10) {
        return new Error('Max retries exceeded');
      }
      return retries * 50;
    },
  },
});

redisClient.on('connect', () => {
  logger.info('✅ Redis connected');
});

redisClient.on('error', (err) => {
  logger.error('Redis error:', err);
});

export const connectRedis = async () => {
  try {
    await redisClient.connect();
  } catch (error) {
    logger.error('Redis connection failed:', error);
    // Don't exit - cache is optional
  }
};

export const disconnectRedis = async () => {
  await redisClient.disconnect();
  logger.info('✅ Redis disconnected');
};
```

### 3. **Cache Service with TTL**

**`src/services/cache.service.ts`**
```typescript
import { redisClient } from '../config/redis';
import { logger } from '../config/logger';

export class CacheService {
  private static readonly DEFAULT_TTL = 3600; // 1 hour

  /**
   * Get from cache or fetch from source
   */
  static async getOrSet<T>(
    key: string,
    fetcher: () => Promise<T>,
    ttl: number = this.DEFAULT_TTL
  ): Promise<T> {
    try {
      // Try cache first
      const cached = await redisClient.get(key);
      if (cached) {
        logger.debug(`Cache HIT: ${key}`);
        return JSON.parse(cached);
      }

      // Cache miss - fetch from source
      logger.debug(`Cache MISS: ${key}`);
      const data = await fetcher();

      // Store in cache
      await redisClient.setEx(key, ttl, JSON.stringify(data));

      return data;
    } catch (error) {
      logger.error(`Cache error for key ${key}:`, error);
      // Fall back to direct fetch on cache error
      return fetcher();
    }
  }

  static async set<T>(
    key: string,
    value: T,
    ttl: number = this.DEFAULT_TTL
  ): Promise<void> {
    try {
      await redisClient.setEx(key, ttl, JSON.stringify(value));
    } catch (error) {
      logger.error(`Cache set error for key ${key}:`, error);
    }
  }

  static async get<T>(key: string): Promise<T | null> {
    try {
      const cached = await redisClient.get(key);
      return cached ? JSON.parse(cached) : null;
    } catch (error) {
      logger.error(`Cache get error for key ${key}:`, error);
      return null;
    }
  }

  static async delete(key: string): Promise<void> {
    try {
      await redisClient.del(key);
    } catch (error) {
      logger.error(`Cache delete error for key ${key}:`, error);
    }
  }

  static async invalidatePattern(pattern: string): Promise<void> {
    try {
      const keys = await redisClient.keys(pattern);
      if (keys.length > 0) {
        await redisClient.del(keys);
      }
    } catch (error) {
      logger.error(`Cache pattern invalidation error for ${pattern}:`, error);
    }
  }
}
```

### 4. **Database Indexing Strategy**

**`src/models/User.ts`**
```typescript
import { Schema, model } from 'mongoose';

const UserSchema = new Schema(
  {
    email: {
      type: String,
      required: true,
      unique: true,
      sparse: true, // Allow nulls
      index: true, // B-tree index for fast lookups
    },
    username: {
      type: String,
      required: true,
      unique: true,
      index: true,
    },
    password: {
      type: String,
      required: true,
      select: false, // Don't return in queries by default
    },
    role: {
      type: String,
      enum: ['user', 'admin'],
      default: 'user',
      index: true, // Index for filtering by role
    },
    isActive: {
      type: Boolean,
      default: true,
      index: true, // Index for active users query
    },
    lastLogin: {
      type: Date,
      index: true, // For sorting recent logins
    },
  },
  {
    timestamps: true,
    indexes: [
      // Compound indexes for common queries
      { fields: { email: 1, isActive: 1 } },
      { fields: { createdAt: -1 }, options: { expireAfterSeconds: 2592000 } }, // TTL index (30 days)
    ],
  }
);

// Compound index for better query performance
UserSchema.index({ email: 1, isActive: 1 });
UserSchema.index({ role: 1, isActive: 1 });

export const User = model('User', UserSchema);
```

### 5. **Query Optimization & Pagination**

**`src/repositories/base.repository.ts`**
```typescript
import { Model, Query } from 'mongoose';

export class BaseRepository<T> {
  constructor(protected model: Model<T>) {}

  /**
   * Find with pagination, lean queries, and field selection
   */
  async findPaginated(
    filter: Record<string, any> = {},
    options: {
      page?: number;
      limit?: number;
      sort?: Record<string, 1 | -1>;
      select?: string[];
      lean?: boolean;
    } = {}
  ) {
    const {
      page = 1,
      limit = 20,
      sort = { createdAt: -1 },
      select = [],
      lean = true,
    } = options;

    const skip = (page - 1) * limit;

    // Build query with optimization
    let query: Query<any, T> = this.model
      .find(filter)
      .skip(skip)
      .limit(limit)
      .sort(sort);

    // Select specific fields (reduce payload)
    if (select.length > 0) {
      query = query.select(select);
    }

    // Use lean() for read-only queries (faster)
    if (lean) {
      query = query.lean();
    }

    const [data, total] = await Promise.all([
      query.exec(),
      this.model.countDocuments(filter),
    ]);

    return {
      data,
      pagination: {
        total,
        page,
        limit,
        pages: Math.ceil(total / limit),
        hasMore: page * limit < total,
      },
    };
  }

  /**
   * Bulk operations for performance
   */
  async bulkWrite(operations: any[]) {
    return this.model.bulkWrite(operations);
  }

  /**
   * Aggregate for complex queries
   */
  async aggregate(pipeline: any[]) {
    return this.model.aggregate(pipeline);
  }
}
```

### 6. **Response Compression**

**`src/middleware/compression.ts`**
```typescript
import compression from 'compression';
import { Express } from 'express';

export const setupCompression = (app: Express) => {
  // Compress all responses
  app.use(
    compression({
      level: 6, // Balance between speed and size
      threshold: 1024, // Only compress responses > 1KB
      filter: (req, res) => {
        // Don't compress if client doesn't support it
        if (req.headers['x-no-compression']) {
          return false;
        }
        return compression.filter(req, res);
      },
    })
  );
};
```

---

## 🔄 Concurrent Request Handling

### 1. **Event-Driven Architecture with Bull (Job Queue)**

**`src/jobs/email.job.ts`**
```typescript
import Bull from 'bull';
import { logger } from '../config/logger';

interface EmailJobData {
  to: string;
  subject: string;
  template: string;
  variables?: Record<string, any>;
}

export const emailQueue = new Bull<EmailJobData>('email', {
  redis: process.env.REDIS_URL,
  defaultJobOptions: {
    attempts: 3, // Retry 3 times
    backoff: {
      type: 'exponential',
      delay: 2000, // Start with 2s delay
    },
    removeOnComplete: true,
    removeOnFail: false,
  },
});

// Process email jobs
emailQueue.process(async (job) => {
  try {
    const { to, subject, template, variables } = job.data;

    logger.info(`Sending email to ${to}`);

    // Simulate email sending
    // await emailProvider.send({...});

    job.progress(100);
    return { success: true, messageId: 'xxx' };
  } catch (error) {
    logger.error(`Email job failed:`, error);
    throw error;
  }
});

// Event listeners
emailQueue.on('completed', (job) => {
  logger.info(`Email job ${job.id} completed`);
});

emailQueue.on('failed', (job, err) => {
  logger.error(`Email job ${job.id} failed:`, err);
});

export const addEmailJob = async (data: EmailJobData, delay?: number) => {
  return emailQueue.add(data, {
    delay: delay || 0,
  });
};
```

### 2. **Service Using Job Queue**

**`src/services/auth.service.ts`**
```typescript
import { User } from '../models/User';
import { hashPassword, verifyPassword } from '../utils/password';
import { generateTokens } from '../utils/jwt';
import { addEmailJob } from '../jobs/email.job';
import { CacheService } from './cache.service';

export class AuthService {
  async register(email: string, password: string, name: string) {
    // Check if user exists
    const existing = await User.findOne({ email });
    if (existing) {
      throw new Error('Email already registered');
    }

    // Hash password
    const hashedPassword = await hashPassword(password);

    // Create user
    const user = await User.create({
      email,
      password: hashedPassword,
      name,
    });

    // Send verification email (async, non-blocking)
    await addEmailJob({
      to: email,
      subject: 'Verify your email',
      template: 'verification',
      variables: { name, verificationLink: '...' },
    });

    // Clear cache
    await CacheService.invalidatePattern('users:*');

    return { success: true, userId: user._id };
  }

  async login(email: string, password: string) {
    const user = await User.findOne({ email }).select('+password');

    if (!user || !(await verifyPassword(password, user.password))) {
      throw new Error('Invalid credentials');
    }

    // Update last login
    user.lastLogin = new Date();
    await user.save();

    // Generate tokens
    const tokens = generateTokens({
      userId: user._id.toString(),
      email: user.email,
      role: user.role,
    });

    // Cache user data (with invalidation on logout)
    await CacheService.set(
      `user:${user._id}`,
      { ...user.toObject(), password: undefined },
      86400 // 1 day
    );

    return tokens;
  }

  async logout(userId: string, token: string) {
    // Blacklist token
    const ttl = 7 * 24 * 60 * 60; // 7 days
    await redisClient.setEx(`blacklist:${token}`, ttl, '1');

    // Clear user cache
    await CacheService.delete(`user:${userId}`);
  }
}
```

### 3. **Worker Threads for CPU-Intensive Tasks**

**`src/jobs/scheduler.ts`**
```typescript
import schedule from 'node-schedule';
import { logger } from '../config/logger';

/**
 * Cleanup expired sessions and tokens
 * Runs daily at 2 AM
 */
export const scheduleCleanupJobs = () => {
  schedule.scheduleJob('0 2 * * *', async () => {
    try {
      logger.info('Running cleanup job...');

      // Delete expired sessions
      await Session.deleteMany({
        expiresAt: { $lt: new Date() },
      });

      // Delete old logs
      await Log.deleteMany({
        createdAt: { $lt: new Date(Date.now() - 30 * 24 * 60 * 60 * 1000) },
      });

      logger.info('Cleanup job completed');
    } catch (error) {
      logger.error('Cleanup job failed:', error);
    }
  });

  // Health check - runs every 5 minutes
  schedule.scheduleJob('*/5 * * * *', async () => {
    const metrics = {
      timestamp: new Date(),
      memoryUsage: process.memoryUsage(),
      cpuUsage: process.cpuUsage(),
    };

    logger.debug('Health metrics:', metrics);

    // Store in Redis for monitoring
    await redisClient.setEx('metrics:health', 300, JSON.stringify(metrics));
  });
};
```

---

## 🏗️ Architecture Patterns

### 1. **Service Layer Pattern**

**`src/services/user.service.ts`**
```typescript
import { UserRepository } from '../repositories/user.repository';
import { CacheService } from './cache.service';
import { logger } from '../config/logger';

export class UserService {
  private userRepo = new UserRepository();

  async getUserById(userId: string) {
    // Try cache first
    const cacheKey = `user:${userId}`;
    return CacheService.getOrSet(
      cacheKey,
      () => this.userRepo.findById(userId),
      3600 // 1 hour TTL
    );
  }

  async updateUser(userId: string, data: Partial<any>) {
    // Update database
    const updated = await this.userRepo.update(userId, data);

    // Invalidate cache
    await CacheService.delete(`user:${userId}`);
    await CacheService.invalidatePattern('users:*');

    logger.info(`User ${userId} updated`);
    return updated;
  }

  async searchUsers(query: string, limit = 20) {
    const cacheKey = `users:search:${query}:${limit}`;

    return CacheService.getOrSet(
      cacheKey,
      () => this.userRepo.search(query, limit),
      600 // 10 minutes TTL for search results
    );
  }
}
```

### 2. **Dependency Injection Container**

**`src/container.ts`**
```typescript
import { UserService } from './services/user.service';
import { AuthService } from './services/auth.service';
import { UserRepository } from './repositories/user.repository';

export class DIContainer {
  private services = new Map<string, any>();

  register(name: string, service: any) {
    this.services.set(name, service);
  }

  resolve<T>(name: string): T {
    const service = this.services.get(name);
    if (!service) {
      throw new Error(`Service ${name} not registered`);
    }
    return service;
  }
}

export const container = new DIContainer();

// Register all services
container.register('userService', new UserService());
container.register('authService', new AuthService());
container.register('userRepository', new UserRepository());
```

### 3. **Error Handling with Custom Exceptions**

**`src/exceptions/AppException.ts`**
```typescript
export class AppException extends Error {
  constructor(
    public statusCode: number,
    message: string,
    public errorCode?: string
  ) {
    super(message);
    this.name = 'AppException';
  }
}

export class ValidationException extends AppException {
  constructor(message: string, public errors?: Record<string, string>) {
    super(400, message, 'VALIDATION_ERROR');
  }
}

export class AuthException extends AppException {
  constructor(message: string) {
    super(401, message, 'AUTH_ERROR');
  }
}

export class NotFoundException extends AppException {
  constructor(resource: string) {
    super(404, `${resource} not found`, 'NOT_FOUND');
  }
}
```

**`src/middleware/errorHandler.ts`**
```typescript
import { Express, Request, Response, NextFunction } from 'express';
import { AppException } from '../exceptions';
import { logger } from '../config/logger';

export const globalErrorHandler = (app: Express) => {
  app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
    logger.error('Error:', {
      message: err.message,
      stack: err.stack,
      path: req.path,
      method: req.method,
    });

    if (err instanceof AppException) {
      return res.status(err.statusCode).json({
        success: false,
        error: {
          code: err.errorCode || 'ERROR',
          message: err.message,
          errors: (err as any).errors,
        },
      });
    }

    // Unknown error
    res.status(500).json({
      success: false,
      error: {
        code: 'INTERNAL_SERVER_ERROR',
        message: 'An unexpected error occurred',
      },
    });
  });

  // 404 handler
  app.use((req: Request, res: Response) => {
    res.status(404).json({
      success: false,
      error: {
        code: 'NOT_FOUND',
        message: `Route ${req.path} not found`,
      },
    });
  });
};
```

---

## 📊 Monitoring & Logging

### 1. **Structured Logging with Pino**

**`src/config/logger.ts`**
```typescript
import pino from 'pino';
import { env } from './env';

export const logger = pino({
  level: env.LOG_LEVEL,
  transport:
    env.NODE_ENV === 'development'
      ? {
          target: 'pino-pretty',
          options: {
            colorize: true,
            ignore: 'pid,hostname',
            singleLine: false,
          },
        }
      : undefined,
  formatters: {
    level: (label) => {
      return { level: label };
    },
  },
  timestamp: pino.stdTimeFunctions.isoTime,
});

// Add context logging
export const createLogger = (context: string) => {
  return logger.child({ context });
};
```

### 2. **Request Logging Middleware**

**`src/middleware/requestLogger.ts`**
```typescript
import { Request, Response, NextFunction } from 'express';
import { v4 as uuidv4 } from 'uuid';
import { logger } from '../config/logger';

export const requestLogger = (
  req: Request,
  res: Response,
  next: NextFunction
) => {
  const requestId = uuidv4();
  const startTime = Date.now();

  // Store requestId for downstream use
  (req as any).requestId = requestId;

  // Log request
  logger.info({
    requestId,
    method: req.method,
    path: req.path,
    ip: req.ip,
    userAgent: req.get('user-agent'),
  });

  // Log response
  res.on('finish', () => {
    const duration = Date.now() - startTime;
    logger.info({
      requestId,
      method: req.method,
      path: req.path,
      statusCode: res.statusCode,
      duration: `${duration}ms`,
    });
  });

  next();
};
```

### 3. **Health Check Endpoint**

**`src/controllers/health.controller.ts`**
```typescript
import { Request, Response } from 'express';
import { mongoose } from 'mongoose';
import { redisClient } from '../config/redis';

export class HealthController {
  static async check(req: Request, res: Response) {
    const checks = {
      timestamp: new Date().toISOString(),
      uptime: process.uptime(),
      memory: process.memoryUsage(),
      database: {
        connected: mongoose.connection.readyState === 1,
      },
      redis: {
        connected: redisClient.isReady,
      },
    };

    const allHealthy = checks.database.connected && checks.redis.connected;

    res.status(allHealthy ? 200 : 503).json({
      success: allHealthy,
      ...checks,
    });
  }
}
```

---

## 🧪 Testing

### 1. **Integration Tests**

**`tests/integration/auth.api.test.ts`**
```typescript
import request from 'supertest';
import { app } from '../../src/server';
import { User } from '../../src/models/User';

describe('Auth API', () => {
  beforeAll(async () => {
    // Connect to test DB
  });

  afterEach(async () => {
    // Clean up
    await User.deleteMany({});
  });

  describe('POST /auth/register', () => {
    it('should register new user', async () => {
      const res = await request(app)
        .post('/auth/register')
        .send({
          email: 'test@example.com',
          password: 'SecurePass123!',
          name: 'Test User',
        });

      expect(res.statusCode).toBe(201);
      expect(res.body.success).toBe(true);
      expect(res.body.userId).toBeDefined();
    });

    it('should reject duplicate email', async () => {
      await User.create({
        email: 'test@example.com',
        password: 'hashed',
        name: 'Test',
      });

      const res = await request(app)
        .post('/auth/register')
        .send({
          email: 'test@example.com',
          password: 'SecurePass123!',
          name: 'Test',
        });

      expect(res.statusCode).toBe(409);
    });
  });
});
```

---

## 🚀 Deployment

### Docker Configuration

**`Dockerfile`**
```dockerfile
FROM node:18-alpine

WORKDIR /app

# Install dependencies
COPY package*.json pnpm-lock.yaml ./
RUN npm install -g pnpm && pnpm install --frozen-lockfile

# Copy source
COPY src ./src
COPY tsconfig.json .

# Build
RUN pnpm run build

# Remove dev dependencies
RUN pnpm prune --prod

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD node -e "require('http').get('http://localhost:3000/health', (r) => {if (r.statusCode !== 200) throw new Error(r.statusCode)})"

# Start
CMD ["node", "dist/index.js"]
```

**`docker-compose.yml`**
```yaml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: development
      MONGODB_URI: mongodb://mongo:27017/mydb
      REDIS_URL: redis://redis:6379
    depends_on:
      - mongo
      - redis
    volumes:
      - ./src:/app/src

  mongo:
    image: mongo:6
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

volumes:
  mongo_data:
  redis_data:
```

---

## 📋 Production Checklist

- [ ] All environment variables set (no defaults for secrets)
- [ ] Database indexes created and verified
- [ ] Connection pooling configured
- [ ] Rate limiting enabled
- [ ] HTTPS enforced with HSTS headers
- [ ] CORS configured for specific origins only
- [ ] Input validation on all endpoints
- [ ] Error tracking (Sentry) configured
- [ ] Logging aggregation (DataDog/CloudWatch) set up
- [ ] Database backups scheduled
- [ ] Load testing completed (100+ concurrent users)
- [ ] Security audit passed (OWASP Top 10)
- [ ] API documentation generated
- [ ] CI/CD pipeline configured
- [ ] Health check endpoint monitored

---

## 🎯 Performance Benchmarks

| Metric | Target | Tools |
|--------|--------|-------|
| Response Time (p95) | < 200ms | New Relic, DataDog |
| Database Query Time | < 50ms | MongoDB logs, Compass |
| Throughput | > 1000 RPS | Artillery, K6 |
| Memory Usage | < 200MB | Node metrics |
| Connection Pool | 80% utilization | MongoDB monitoring |
| Cache Hit Rate | > 70% | Redis info stats |

---

## 🔗 Useful Resources

- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)
- [Express Security](https://expressjs.com/en/advanced/best-practice-security.html)
- [MongoDB Indexing](https://docs.mongodb.com/manual/indexes/)
- [Redis for Caching](https://redis.io/topics/cache)
- [Bull Job Queue](https://github.com/OptimalBits/bull)
- [Pino Logger](https://getpino.io/)

---

**Status:** Production-ready template ✅  
**Last Reviewed:** July 2026  
**Maintainer:** Senior Backend Engineer
