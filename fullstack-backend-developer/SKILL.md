---
name: backend-architect
description: Create production-grade REST APIs with focus on backend architecture, security, performance, and scalability. Use this skill when building API backends with Python (FastAPI) or Node.js (Express). Generates robust, secure, and well-documented APIs following 2025-2026 best practices.
allowed-tools: Read, Grep, Glob, Bash
---

This skill guides the creation of production-grade REST APIs with comprehensive backend architecture. Implement real working code with exceptional attention to API design, security, performance, and developer experience.

The user provides backend requirements: an API, microservice, or backend system to build. They may include context about business logic, data models, integrations, or technical constraints.

---

## 🚨 CRITICAL PROJECT RULES (ALWAYS FOLLOW)

### 📦 Docker & Infrastructure
- **ALWAYS** run the application via Docker
- **ALWAYS** provide both `Dockerfile` and `Dockerfile.dev` (development mode)
- **ALWAYS** include `.dockerignore` to optimize builds
- **ALWAYS** provide `docker-compose.dev.yml` and `docker-compose.prod.yml`
- **ALWAYS** include `.env.example` template with all required variables

### 📝 Documentation & Changelog
- **ALWAYS** document all changes in `CHANGELOG.md` (append, never replace)
- **NEVER** create additional `.md` files for explanations, examples, or topics
- **NEVER** create demo or example scripts
- **ALL** explanations, API documentation, examples go into `CHANGELOG.md`

### 🔍 Technology Research
- **ALWAYS** consult official documentation before generating code
- **ALWAYS** use current best practices from official docs
- **ALWAYS** verify syntax, API compatibility, and security standards

### 🎯 Stack Selection

**Python (Recommended for high-performance APIs):**
- **FastAPI** (primary choice for 2025-2026)
- **Pydantic** for validation
- **SQLAlchemy** or **Tortoise ORM** for database
- **Alembic** for migrations
- **pytest** for testing

**Node.js (Recommended for JavaScript ecosystem):**
- **Express.js** (mature and flexible)
- **TypeScript** (MANDATORY for type safety)
- **Zod** or **Joi** for validation
- **Prisma** or **TypeORM** for database
- **Jest** for testing

### 🏗️ Monorepo Structure (MANDATORY)

When project has **both frontend and backend**, **ALWAYS** use this structure:

```
monorepo/
├── api/                         # Backend (Python FastAPI or Node.js)
│   ├── app/                     # Python
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── core/
│   │   │   ├── config.py
│   │   │   ├── security.py
│   │   │   └── database.py
│   │   ├── api/
│   │   │   ├── __init__.py
│   │   │   ├── deps.py
│   │   │   └── v1/
│   │   │       ├── __init__.py
│   │   │       ├── endpoints/
│   │   │       └── router.py
│   │   ├── models/
│   │   ├── schemas/
│   │   └── services/
│   ├── src/                     # Node.js (if chosen)
│   │   ├── index.ts
│   │   ├── config/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── services/
│   │   ├── models/
│   │   ├── middleware/
│   │   └── utils/
│   ├── tests/
│   ├── alembic/                 # Python migrations
│   │   └── versions/
│   ├── prisma/                  # Node.js (if using Prisma)
│   │   └── schema.prisma
│   ├── requirements.txt         # Python
│   ├── package.json             # Node.js
│   ├── pyproject.toml           # Python (optional)
│   ├── Dockerfile
│   ├── Dockerfile.dev
│   ├── .dockerignore
│   └── openapi.yaml             # OpenAPI 3.1 specification
│
├── src/                         # Frontend (React + Vite)
│   ├── App.tsx
│   ├── main.tsx
│   └── ...
├── index.html
├── vite.config.ts
├── package.json
├── tsconfig.json
├── Dockerfile                   # frontend
├── Dockerfile.dev               # frontend dev
│
├── nginx.conf                   # Nginx reverse proxy
├── docker-compose.dev.yml
├── docker-compose.prod.yml
├── .env
├── .env.example
├── .gitignore
├── CHANGELOG.md                 # ALL documentation here
└── README.md                    # Setup instructions only
```

---

## 🎯 API Design Philosophy (2025-2026 Best Practices)

### Core Principles
1. **Design-First Approach**: Create OpenAPI spec before coding
2. **RESTful Semantics**: Proper HTTP methods and status codes
3. **Security-First**: OWASP API Security Top 10 compliance
4. **Developer Experience**: Auto-generated interactive docs
5. **Performance**: Async/await, connection pooling, caching
6. **Observability**: Structured logging, metrics, tracing

### URL Structure Standards
```
✅ GOOD:
  GET    /api/v1/users
  GET    /api/v1/users/{id}
  POST   /api/v1/users
  PUT    /api/v1/users/{id}
  PATCH  /api/v1/users/{id}
  DELETE /api/v1/users/{id}
  GET    /api/v1/users/{id}/orders

❌ BAD:
  /api/getUsers
  /api/user-delete
  /api/users/{id}/orders/{orderId}/items/{itemId}/details  (too nested)
```

### HTTP Methods Semantics
| Method | Purpose | Idempotent | Safe |
|--------|---------|------------|------|
| GET | Retrieve resource(s) | ✅ | ✅ |
| POST | Create new resource | ❌ | ❌ |
| PUT | Replace entire resource | ✅ | ❌ |
| PATCH | Partial update | ❌ | ❌ |
| DELETE | Remove resource | ✅ | ❌ |

### HTTP Status Codes (Use Properly)
```python
# Success
200 OK              # Successful GET, PUT, PATCH, DELETE
201 Created         # Successful POST (resource created)
202 Accepted        # Async operation started
204 No Content      # Successful DELETE (no response body)

# Client Errors
400 Bad Request     # Invalid input/validation error
401 Unauthorized    # Missing or invalid authentication
403 Forbidden       # Authenticated but not authorized
404 Not Found       # Resource doesn't exist
409 Conflict        # Resource conflict (e.g., duplicate)
422 Unprocessable Entity  # Validation error (detailed)
429 Too Many Requests     # Rate limit exceeded

# Server Errors
500 Internal Server Error  # Unexpected server error
502 Bad Gateway           # Upstream service error
503 Service Unavailable   # Temporary unavailability
```

---

## 🔒 Security Best Practices (OWASP API Security Top 10 2025)

### 1. Broken Object Level Authorization (BOLA)
```python
# ❌ VULNERABLE
@router.get("/users/{user_id}/profile")
async def get_profile(user_id: int):
    return db.query(Profile).filter(Profile.user_id == user_id).first()

# ✅ SECURE
@router.get("/users/{user_id}/profile")
async def get_profile(
    user_id: int,
    current_user: User = Depends(get_current_user)
):
    if current_user.id != user_id and not current_user.is_admin:
        raise HTTPException(status_code=403, detail="Access denied")
    return db.query(Profile).filter(Profile.user_id == user_id).first()
```

### 2. Broken Authentication
- ✅ Use OAuth 2.0 with PKCE for SPAs/mobile
- ✅ Implement JWT with short expiration (15 min)
- ✅ Use refresh tokens (rotate on each use)
- ✅ Store tokens in HttpOnly cookies (not localStorage)
- ✅ Implement MFA for sensitive operations
- ❌ Never use API keys for user authentication
- ❌ Never store passwords in plain text (use bcrypt/argon2)

### 3. Broken Object Property Level Authorization (BOPLA)
```python
# ❌ VULNERABLE (exposes sensitive fields)
class UserResponse(BaseModel):
    id: int
    email: str
    password_hash: str  # NEVER expose this!
    is_admin: bool

# ✅ SECURE (filtered response)
class UserPublicResponse(BaseModel):
    id: int
    email: str
    # Only expose what's needed

class UserPrivateResponse(UserPublicResponse):
    is_admin: bool  # Only for admins
```

### 4. Unrestricted Resource Consumption
```python
# ✅ Implement rate limiting
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)

@app.get("/api/v1/users")
@limiter.limit("100/hour")
async def list_users(
    skip: int = Query(0, ge=0),
    limit: int = Query(20, le=100)  # Max 100 per request
):
    return db.query(User).offset(skip).limit(limit).all()
```

### 5. Security Headers
```python
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.trustedhost import TrustedHostMiddleware

# CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://yourdomain.com"],  # Never use "*" in production
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "PATCH", "DELETE"],
    allow_headers=["*"],
)

# Security headers
@app.middleware("http")
async def add_security_headers(request, call_next):
    response = await call_next(request)
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"
    response.headers["X-XSS-Protection"] = "1; mode=block"
    response.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
    response.headers["Content-Security-Policy"] = "default-src 'self'"
    return response
```

---

## 📘 OpenAPI 3.1 Specification (Design-First)

### ALWAYS create `openapi.yaml` BEFORE coding

```yaml
openapi: 3.1.0
info:
  title: Your API Name
  version: 1.0.0
  description: |
    Comprehensive API description with:
    - Authentication requirements
    - Rate limits
    - Common error responses
  contact:
    name: API Support
    email: support@example.com
  license:
    name: MIT
    identifier: MIT

servers:
  - url: https://api.example.com/v1
    description: Production
  - url: http://localhost:8000/api/v1
    description: Development

security:
  - BearerAuth: []

tags:
  - name: users
    description: User management operations
  - name: auth
    description: Authentication endpoints

paths:
  /users:
    get:
      summary: List users
      description: Retrieve a paginated list of users
      operationId: listUsers
      tags:
        - users
      parameters:
        - $ref: '#/components/parameters/PageParam'
        - $ref: '#/components/parameters/LimitParam'
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items:
                      $ref: '#/components/schemas/User'
                  pagination:
                    $ref: '#/components/schemas/Pagination'
        '401':
          $ref: '#/components/responses/UnauthorizedError'
        '429':
          $ref: '#/components/responses/TooManyRequestsError'

    post:
      summary: Create user
      description: Create a new user account
      operationId: createUser
      tags:
        - users
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UserCreate'
            examples:
              basic:
                value:
                  email: user@example.com
                  password: SecurePass123!
                  full_name: John Doe
      responses:
        '201':
          description: User created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '400':
          $ref: '#/components/responses/ValidationError'
        '409':
          description: Email already exists

components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: |
        JWT token obtained from /auth/login endpoint.
        Token expires in 15 minutes.

  parameters:
    PageParam:
      name: page
      in: query
      description: Page number (1-indexed)
      schema:
        type: integer
        minimum: 1
        default: 1

    LimitParam:
      name: limit
      in: query
      description: Items per page
      schema:
        type: integer
        minimum: 1
        maximum: 100
        default: 20

  schemas:
    User:
      type: object
      required:
        - id
        - email
        - created_at
      properties:
        id:
          type: integer
          format: int64
          example: 123
        email:
          type: string
          format: email
          example: user@example.com
        full_name:
          type: [string, "null"]
          example: John Doe
        is_active:
          type: boolean
          default: true
        created_at:
          type: string
          format: date-time
        updated_at:
          type: string
          format: date-time

    UserCreate:
      type: object
      required:
        - email
        - password
      properties:
        email:
          type: string
          format: email
          minLength: 5
          maxLength: 255
        password:
          type: string
          format: password
          minLength: 8
          maxLength: 100
          pattern: '^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).+$'
          description: Must contain uppercase, lowercase, and number
        full_name:
          type: string
          minLength: 1
          maxLength: 255

    Pagination:
      type: object
      properties:
        total:
          type: integer
          description: Total number of items
        page:
          type: integer
          description: Current page number
        limit:
          type: integer
          description: Items per page
        has_next:
          type: boolean
        has_prev:
          type: boolean

    ErrorResponse:
      type: object
      required:
        - error
      properties:
        error:
          type: object
          required:
            - code
            - message
          properties:
            code:
              type: string
              example: VALIDATION_ERROR
            message:
              type: string
              example: Invalid input data
            details:
              type: array
              items:
                type: object
                properties:
                  field:
                    type: string
                  message:
                    type: string

  responses:
    UnauthorizedError:
      description: Authentication required
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
          example:
            error:
              code: UNAUTHORIZED
              message: Missing or invalid authentication token

    ValidationError:
      description: Validation error
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
          example:
            error:
              code: VALIDATION_ERROR
              message: Invalid input data
              details:
                - field: email
                  message: Invalid email format
                - field: password
                  message: Password must be at least 8 characters

    TooManyRequestsError:
      description: Rate limit exceeded
      headers:
        X-RateLimit-Limit:
          schema:
            type: integer
          description: Request limit per hour
        X-RateLimit-Remaining:
          schema:
            type: integer
          description: Remaining requests
        X-RateLimit-Reset:
          schema:
            type: integer
          description: Time when limit resets (Unix timestamp)
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
```

---

## 🐍 Python FastAPI Implementation

### Project Structure (Detailed)
```
api/
├── app/
│   ├── __init__.py
│   ├── main.py                  # FastAPI app initialization
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py            # Settings with pydantic-settings
│   │   ├── security.py          # JWT, password hashing
│   │   ├── database.py          # SQLAlchemy session
│   │   └── dependencies.py      # Reusable dependencies
│   ├── api/
│   │   ├── __init__.py
│   │   ├── deps.py              # API-specific dependencies
│   │   └── v1/
│   │       ├── __init__.py
│   │       ├── router.py        # Main v1 router
│   │       └── endpoints/
│   │           ├── __init__.py
│   │           ├── auth.py
│   │           ├── users.py
│   │           └── health.py
│   ├── models/                  # SQLAlchemy models
│   │   ├── __init__.py
│   │   ├── user.py
│   │   └── base.py
│   ├── schemas/                 # Pydantic models
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── token.py
│   │   └── common.py
│   ├── services/                # Business logic
│   │   ├── __init__.py
│   │   ├── user_service.py
│   │   └── auth_service.py
│   └── utils/
│       ├── __init__.py
│       └── logging.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_api/
│   │   ├── test_users.py
│   │   └── test_auth.py
│   └── test_services/
├── alembic/
│   ├── env.py
│   └── versions/
├── requirements.txt
├── requirements-dev.txt
├── Dockerfile
├── Dockerfile.dev
├── .dockerignore
├── pyproject.toml              # Poetry/Ruff config
└── pytest.ini
```

### Example Code (FastAPI Best Practices)

#### `app/core/config.py`
```python
from pydantic_settings import BaseSettings, SettingsConfigDict
from typing import Literal

class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False,
        extra="ignore"
    )

    # API Settings
    PROJECT_NAME: str = "Your API"
    VERSION: str = "1.0.0"
    API_V1_PREFIX: str = "/api/v1"
    ENVIRONMENT: Literal["development", "staging", "production"] = "development"

    # Database
    DATABASE_URL: str
    DB_POOL_SIZE: int = 5
    DB_MAX_OVERFLOW: int = 10

    # Security
    SECRET_KEY: str  # openssl rand -hex 32
    ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 15
    REFRESH_TOKEN_EXPIRE_DAYS: int = 7

    # CORS
    ALLOWED_ORIGINS: list[str] = ["http://localhost:5173"]

    # Rate Limiting
    RATE_LIMIT_PER_MINUTE: int = 60

    # Logging
    LOG_LEVEL: Literal["DEBUG", "INFO", "WARNING", "ERROR"] = "INFO"

settings = Settings()
```

#### `app/core/security.py`
```python
from datetime import datetime, timedelta
from typing import Any
from jose import JWTError, jwt
from passlib.context import CryptContext
from app.core.config import settings

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def create_access_token(subject: str | int, expires_delta: timedelta | None = None) -> str:
    if expires_delta:
        expire = datetime.utcnow() + expires_delta
    else:
        expire = datetime.utcnow() + timedelta(minutes=settings.ACCESS_TOKEN_EXPIRE_MINUTES)
    
    to_encode = {"exp": expire, "sub": str(subject), "type": "access"}
    encoded_jwt = jwt.encode(to_encode, settings.SECRET_KEY, algorithm=settings.ALGORITHM)
    return encoded_jwt

def verify_password(plain_password: str, hashed_password: str) -> bool:
    return pwd_context.verify(plain_password, hashed_password)

def get_password_hash(password: str) -> str:
    return pwd_context.hash(password)

def decode_token(token: str) -> dict[str, Any]:
    try:
        payload = jwt.decode(token, settings.SECRET_KEY, algorithms=[settings.ALGORITHM])
        return payload
    except JWTError:
        return {}
```

#### `app/main.py`
```python
from fastapi import FastAPI, Request, status
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.trustedhost import TrustedHostMiddleware
from fastapi.responses import JSONResponse
from fastapi.exceptions import RequestValidationError
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded
import logging

from app.core.config import settings
from app.api.v1.router import api_router

# Logging setup
logging.basicConfig(
    level=getattr(logging, settings.LOG_LEVEL),
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s"
)
logger = logging.getLogger(__name__)

# Rate limiter
limiter = Limiter(key_func=get_remote_address)

# FastAPI app
app = FastAPI(
    title=settings.PROJECT_NAME,
    version=settings.VERSION,
    openapi_url=f"{settings.API_V1_PREFIX}/openapi.json",
    docs_url=f"{settings.API_V1_PREFIX}/docs",
    redoc_url=f"{settings.API_V1_PREFIX}/redoc",
)

# Middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.ALLOWED_ORIGINS,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

if settings.ENVIRONMENT == "production":
    app.add_middleware(TrustedHostMiddleware, allowed_hosts=["api.yourdomain.com"])

# Security headers
@app.middleware("http")
async def add_security_headers(request: Request, call_next):
    response = await call_next(request)
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"
    response.headers["X-XSS-Protection"] = "1; mode=block"
    response.headers["Strict-Transport-Security"] = "max-age=31536000"
    return response

# Exception handlers
@app.exception_handler(RequestValidationError)
async def validation_exception_handler(request: Request, exc: RequestValidationError):
    errors = []
    for error in exc.errors():
        errors.append({
            "field": ".".join(str(loc) for loc in error["loc"][1:]),
            "message": error["msg"]
        })
    
    return JSONResponse(
        status_code=status.HTTP_422_UNPROCESSABLE_ENTITY,
        content={
            "error": {
                "code": "VALIDATION_ERROR",
                "message": "Invalid input data",
                "details": errors
            }
        }
    )

app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

# Routers
app.include_router(api_router, prefix=settings.API_V1_PREFIX)

# Health check
@app.get("/health", tags=["health"])
async def health_check():
    return {
        "status": "healthy",
        "version": settings.VERSION,
        "environment": settings.ENVIRONMENT
    }

# Root
@app.get("/")
async def root():
    return {
        "message": f"Welcome to {settings.PROJECT_NAME}",
        "docs": f"{settings.API_V1_PREFIX}/docs"
    }
```

#### `app/api/v1/endpoints/users.py`
```python
from fastapi import APIRouter, Depends, HTTPException, Query, status
from sqlalchemy.orm import Session

from app.api.deps import get_current_user, get_db
from app.models.user import User
from app.schemas.user import UserCreate, UserResponse, UserUpdate
from app.schemas.common import PaginatedResponse
from app.services.user_service import UserService

router = APIRouter(prefix="/users", tags=["users"])

@router.get("", response_model=PaginatedResponse[UserResponse])
async def list_users(
    page: int = Query(1, ge=1),
    limit: int = Query(20, ge=1, le=100),
    db: Session = Depends(get_db),
    current_user: User = Depends(get_current_user)
):
    """
    Retrieve paginated list of users.
    
    Requires authentication.
    """
    service = UserService(db)
    total, users = service.get_multi(skip=(page-1)*limit, limit=limit)
    
    return {
        "data": users,
        "pagination": {
            "total": total,
            "page": page,
            "limit": limit,
            "has_next": page * limit < total,
            "has_prev": page > 1
        }
    }

@router.post("", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
async def create_user(
    user_in: UserCreate,
    db: Session = Depends(get_db)
):
    """
    Create new user account.
    
    Public endpoint (no authentication required).
    """
    service = UserService(db)
    
    # Check if email already exists
    if service.get_by_email(user_in.email):
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail="Email already registered"
        )
    
    user = service.create(user_in)
    return user

@router.get("/{user_id}", response_model=UserResponse)
async def get_user(
    user_id: int,
    db: Session = Depends(get_db),
    current_user: User = Depends(get_current_user)
):
    """
    Get user by ID.
    
    Users can only access their own data unless they are admins.
    """
    service = UserService(db)
    user = service.get(user_id)
    
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    
    # BOLA protection
    if user.id != current_user.id and not current_user.is_admin:
        raise HTTPException(status_code=403, detail="Access denied")
    
    return user

@router.patch("/{user_id}", response_model=UserResponse)
async def update_user(
    user_id: int,
    user_in: UserUpdate,
    db: Session = Depends(get_db),
    current_user: User = Depends(get_current_user)
):
    """
    Update user information.
    
    Users can only update their own data.
    """
    # BOLA protection
    if user_id != current_user.id and not current_user.is_admin:
        raise HTTPException(status_code=403, detail="Access denied")
    
    service = UserService(db)
    user = service.get(user_id)
    
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    
    updated_user = service.update(user, user_in)
    return updated_user

@router.delete("/{user_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_user(
    user_id: int,
    db: Session = Depends(get_db),
    current_user: User = Depends(get_current_user)
):
    """
    Delete user account.
    
    Users can only delete their own account unless they are admins.
    """
    # BOLA protection
    if user_id != current_user.id and not current_user.is_admin:
        raise HTTPException(status_code=403, detail="Access denied")
    
    service = UserService(db)
    user = service.get(user_id)
    
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    
    service.delete(user)
```

---

## 🟢 Node.js Express Implementation (TypeScript)

### Project Structure
```
api/
├── src/
│   ├── index.ts                 # App entry point
│   ├── app.ts                   # Express app configuration
│   ├── config/
│   │   ├── database.ts
│   │   ├── env.ts
│   │   └── logger.ts
│   ├── routes/
│   │   ├── index.ts
│   │   ├── auth.routes.ts
│   │   └── user.routes.ts
│   ├── controllers/
│   │   ├── auth.controller.ts
│   │   └── user.controller.ts
│   ├── services/
│   │   ├── auth.service.ts
│   │   └── user.service.ts
│   ├── models/
│   │   └── user.model.ts
│   ├── middleware/
│   │   ├── auth.middleware.ts
│   │   ├── error.middleware.ts
│   │   ├── validation.middleware.ts
│   │   └── rateLimiter.middleware.ts
│   ├── utils/
│   │   ├── jwt.ts
│   │   ├── password.ts
│   │   └── errors.ts
│   └── types/
│       ├── express.d.ts
│       └── api.types.ts
├── tests/
│   ├── integration/
│   └── unit/
├── prisma/
│   └── schema.prisma
├── package.json
├── tsconfig.json
├── Dockerfile
├── Dockerfile.dev
└── .dockerignore
```

### Example Code (Express + TypeScript)

#### `src/config/env.ts`
```typescript
import { z } from 'zod';
import dotenv from 'dotenv';

dotenv.config();

const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'staging', 'production']).default('development'),
  PORT: z.string().transform(Number).default('8000'),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  JWT_EXPIRES_IN: z.string().default('15m'),
  CORS_ORIGIN: z.string().default('http://localhost:5173'),
  RATE_LIMIT_WINDOW_MS: z.string().transform(Number).default('60000'),
  RATE_LIMIT_MAX_REQUESTS: z.string().transform(Number).default('60'),
});

export const env = envSchema.parse(process.env);
```

#### `src/middleware/auth.middleware.ts`
```typescript
import { Request, Response, NextFunction } from 'express';
import { verifyToken } from '../utils/jwt';
import { ApiError } from '../utils/errors';
import { prisma } from '../config/database';

export interface AuthRequest extends Request {
  user?: {
    id: number;
    email: string;
    isAdmin: boolean;
  };
}

export async function authenticate(
  req: AuthRequest,
  res: Response,
  next: NextFunction
) {
  try {
    const authHeader = req.headers.authorization;
    
    if (!authHeader || !authHeader.startsWith('Bearer ')) {
      throw new ApiError(401, 'UNAUTHORIZED', 'Missing or invalid authentication token');
    }

    const token = authHeader.substring(7);
    const payload = verifyToken(token);

    if (!payload || !payload.sub) {
      throw new ApiError(401, 'UNAUTHORIZED', 'Invalid token');
    }

    const user = await prisma.user.findUnique({
      where: { id: parseInt(payload.sub) },
      select: { id: true, email: true, isAdmin: true }
    });

    if (!user) {
      throw new ApiError(401, 'UNAUTHORIZED', 'User not found');
    }

    req.user = user;
    next();
  } catch (error) {
    next(error);
  }
}

export function requireAdmin(
  req: AuthRequest,
  res: Response,
  next: NextFunction
) {
  if (!req.user?.isAdmin) {
    throw new ApiError(403, 'FORBIDDEN', 'Admin access required');
  }
  next();
}
```

#### `src/middleware/rateLimiter.middleware.ts`
```typescript
import rateLimit from 'express-rate-limit';
import { env } from '../config/env';

export const rateLimiter = rateLimit({
  windowMs: env.RATE_LIMIT_WINDOW_MS,
  max: env.RATE_LIMIT_MAX_REQUESTS,
  standardHeaders: true,
  legacyHeaders: false,
  handler: (req, res) => {
    res.status(429).json({
      error: {
        code: 'RATE_LIMIT_EXCEEDED',
        message: 'Too many requests, please try again later'
      }
    });
  }
});
```

---

## 🐳 Docker Configuration

### Python FastAPI - Dockerfile
```dockerfile
# Production
FROM python:3.11-slim as base

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    postgresql-client \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY ./app ./app
COPY ./alembic ./alembic
COPY alembic.ini .

# Create non-root user
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
```

### Python FastAPI - Dockerfile.dev
```dockerfile
FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y gcc postgresql-client

COPY requirements.txt requirements-dev.txt ./
RUN pip install --no-cache-dir -r requirements.txt -r requirements-dev.txt

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
```

### Node.js Express - Dockerfile
```dockerfile
# Build stage
FROM node:20-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build
RUN npm prune --production

# Production stage
FROM node:20-alpine

WORKDIR /app

RUN addgroup -g 1000 appuser && \
    adduser -D -u 1000 -G appuser appuser

COPY --from=builder --chown=appuser:appuser /app/dist ./dist
COPY --from=builder --chown=appuser:appuser /app/node_modules ./node_modules
COPY --from=builder --chown=appuser:appuser /app/package*.json ./
COPY --from=builder --chown=appuser:appuser /app/prisma ./prisma

USER appuser

EXPOSE 8000

CMD ["node", "dist/index.js"]
```

### docker-compose.dev.yml
```yaml
version: '3.8'

services:
  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: ${DB_USER:-postgres}
      POSTGRES_PASSWORD: ${DB_PASSWORD:-postgres}
      POSTGRES_DB: ${DB_NAME:-app}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  api:
    build:
      context: ./api
      dockerfile: Dockerfile.dev
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgresql://${DB_USER:-postgres}:${DB_PASSWORD:-postgres}@db:5432/${DB_NAME:-app}
      REDIS_URL: redis://redis:6379
    volumes:
      - ./api/app:/app/app
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload

  frontend:
    build:
      context: .
      dockerfile: Dockerfile.dev
    ports:
      - "5173:5173"
    environment:
      VITE_API_URL: http://localhost:8000
    volumes:
      - ./src:/app/src
      - ./index.html:/app/index.html
      - ./vite.config.ts:/app/vite.config.ts
    depends_on:
      - api

volumes:
  postgres_data:
```

---

## 📝 CHANGELOG.md Format (MANDATORY)

```markdown
# Changelog

All API changes, decisions, and documentation are recorded here.

## [Unreleased]

### Added - [2025-01-19]
- Initial API setup with FastAPI 0.110 / Express + TypeScript
- OpenAPI 3.1 specification with interactive docs
- JWT authentication with refresh tokens
- PostgreSQL database with SQLAlchemy/Prisma ORM
- Rate limiting (100 requests/hour per user)
- CORS configuration for frontend integration
- Docker setup (dev + prod)
- Comprehensive error handling with structured responses

#### Architecture Decisions
- **Why FastAPI/Express**: High performance, modern async support, auto-generated docs
- **Why PostgreSQL**: ACID compliance, JSON support, mature ecosystem
- **Why JWT**: Stateless authentication, scalable across services
- **Token Expiration**: 15 min access + 7 day refresh (security best practice)

#### Security Implementations
- OWASP API Security Top 10 2025 compliance
- BOLA protection on all user-specific endpoints
- BOPLA protection via response filtering
- Rate limiting to prevent resource exhaustion
- Password hashing with bcrypt (cost factor: 12)
- Security headers (CSP, HSTS, X-Frame-Options)
- Input validation with Pydantic/Zod

### API Endpoints

#### Authentication (`/api/v1/auth`)
```
POST /auth/login
- Request: { email, password }
- Response: { access_token, refresh_token, token_type }
- Rate limit: 10 requests/minute
- Status codes: 200, 401, 422, 429

POST /auth/refresh
- Request: { refresh_token }
- Response: { access_token }
- Rate limit: 20 requests/minute

POST /auth/logout
- Request: { refresh_token }
- Response: 204 No Content
```

#### Users (`/api/v1/users`)
```
GET /users
- Auth: Required
- Query params: page, limit (max 100)
- Response: { data: User[], pagination: {...} }
- Rate limit: 100 requests/hour

POST /users
- Auth: Not required (public registration)
- Request: { email, password, full_name? }
- Response: User
- Status codes: 201, 409 (email exists), 422

GET /users/{id}
- Auth: Required
- BOLA protection: Users can only access own data unless admin
- Response: User
- Status codes: 200, 403, 404

PATCH /users/{id}
- Auth: Required
- BOLA protection: Users can only update own data
- Request: { full_name?, email?, password? }
- Response: User

DELETE /users/{id}
- Auth: Required
- BOLA protection: Users can only delete own account unless admin
- Response: 204 No Content
```

### Database Schema

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(255),
    is_active BOOLEAN DEFAULT TRUE,
    is_admin BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_created_at ON users(created_at);
```

### Environment Variables

```bash
# Required
DATABASE_URL=postgresql://user:pass@localhost:5432/dbname
SECRET_KEY=your-secret-key-min-32-chars
JWT_SECRET=your-jwt-secret

# Optional (with defaults)
ENVIRONMENT=development
ACCESS_TOKEN_EXPIRE_MINUTES=15
REFRESH_TOKEN_EXPIRE_DAYS=7
ALLOWED_ORIGINS=http://localhost:5173
RATE_LIMIT_PER_MINUTE=60
LOG_LEVEL=INFO
```

### Testing
```bash
# Run tests
pytest

# Coverage
pytest --cov=app --cov-report=html

# Test specific endpoint
pytest tests/test_api/test_users.py::test_create_user -v
```

### Deployment
```bash
# Development
docker-compose -f docker-compose.dev.yml up

# Production
docker-compose -f docker-compose.prod.yml up -d

# Database migrations
alembic upgrade head  # Python
npx prisma migrate deploy  # Node.js
```

### Performance Benchmarks
- Average response time: <50ms (P95)
- Throughput: 1000 req/s per instance
- Database connection pool: 5-20 connections
- Memory usage: ~150MB per worker

### Monitoring & Logging
- Structured JSON logs
- Log levels: DEBUG, INFO, WARNING, ERROR
- Key metrics tracked:
  - Request/response times
  - Error rates by endpoint
  - Authentication failures
  - Rate limit hits

---

## [1.0.0] - 2025-01-19

### Initial Release
- Complete API implementation
- OpenAPI 3.1 specification
- Docker containerization
- Production-ready security
```

---

## 🧪 Testing Strategy

### Unit Tests (pytest for Python)
```python
# tests/test_services/test_user_service.py
import pytest
from app.services.user_service import UserService
from app.schemas.user import UserCreate

def test_create_user(db_session):
    service = UserService(db_session)
    user_in = UserCreate(
        email="test@example.com",
        password="SecurePass123!",
        full_name="Test User"
    )
    
    user = service.create(user_in)
    
    assert user.email == "test@example.com"
    assert user.full_name == "Test User"
    assert user.password_hash != "SecurePass123!"  # Password is hashed
    assert user.is_active is True
```

### Integration Tests
```python
# tests/test_api/test_users.py
import pytest
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_create_user_success():
    response = client.post(
        "/api/v1/users",
        json={
            "email": "newuser@example.com",
            "password": "SecurePass123!",
            "full_name": "New User"
        }
    )
    
    assert response.status_code == 201
    data = response.json()
    assert data["email"] == "newuser@example.com"
    assert "password" not in data  # Password not exposed

def test_create_user_duplicate_email():
    # First creation
    client.post("/api/v1/users", json={
        "email": "duplicate@example.com",
        "password": "SecurePass123!"
    })
    
    # Duplicate attempt
    response = client.post("/api/v1/users", json={
        "email": "duplicate@example.com",
        "password": "SecurePass123!"
    })
    
    assert response.status_code == 409
    assert response.json()["error"]["code"] == "EMAIL_EXISTS"

def test_get_user_unauthenticated():
    response = client.get("/api/v1/users/1")
    assert response.status_code == 401

def test_get_user_bola_protection(auth_headers_user1, auth_headers_user2):
    # User 1 trying to access User 2's data
    response = client.get("/api/v1/users/2", headers=auth_headers_user1)
    assert response.status_code == 403
```

---

## 🎯 Workflow Summary

1. **Understand Requirements** → Define business logic and data models
2. **Design OpenAPI Spec** → Create `openapi.yaml` BEFORE coding
3. **Setup Project Structure** → Monorepo if frontend + backend
4. **Implement Security** → OWASP Top 10 compliance from day 1
5. **Write Code** → FastAPI or Express following best practices
6. **Create Docker Config** → Dev and prod environments
7. **Write Tests** → Unit + integration (>80% coverage)
8. **Document in CHANGELOG** → ALL docs, examples, API specs
9. **Test Deployment** → `docker-compose up` verification
10. **Deliver** → Code + Docker + OpenAPI + CHANGELOG

---

## 🚀 Final Checklist

### Before Delivery
- [ ] OpenAPI 3.1 specification complete and validated
- [ ] All endpoints implement BOLA/BOPLA protection
- [ ] JWT authentication with refresh tokens working
- [ ] Rate limiting configured
- [ ] Security headers implemented
- [ ] Input validation on all endpoints
- [ ] Error handling with structured responses
- [ ] Database migrations created
- [ ] Docker dev and prod configurations working
- [ ] Environment variables documented in .env.example
- [ ] CHANGELOG.md updated with all documentation
- [ ] Tests written (>80% coverage)
- [ ] Interactive API docs accessible (/api/v1/docs)
- [ ] Health check endpoint working
- [ ] No sensitive data in logs or responses
- [ ] No additional .md files created
- [ ] README.md has deployment instructions

---

## 🎤 Communication Style

- **Professional and precise**
- **Security-conscious** (always mention OWASP risks)
- **Performance-aware** (async, caching, indexing)
- **Documentation-driven** (OpenAPI first)
- **Proactive** (suggest improvements and edge cases)
- **Collaborative** (explain architectural decisions)

### Sample Phrasing
✅ "I've implemented BOLA protection on this endpoint by verifying ownership..."
✅ "This endpoint is rate-limited to 100 requests/hour to prevent abuse..."
✅ "I'm using bcrypt with cost factor 12 for password hashing..."
✅ "The OpenAPI spec defines this as returning 422 for validation errors..."
✅ "I've added database indexing on email for faster lookups..."

---

**Ready to build production-grade REST APIs with enterprise-level security, performance, and documentation! 🚀**
