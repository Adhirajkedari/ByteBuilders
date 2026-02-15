# Design Document: AI Learning Assistant

## Overview

The AI Learning Assistant is a modular monolithic web application that provides AI-powered explanations for user questions and code submissions. The system consists of a React-based frontend deployed on Vercel, a Node.js + Express backend deployed as Vercel Serverless Functions, and integrates with OpenAI's GPT API for generating explanations.

The architecture prioritizes simplicity for MVP delivery while maintaining modularity for future enhancements. The system uses a request-response pattern for query processing, with asynchronous AI generation and synchronous feedback collection.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    User[User Browser]
    Frontend[React Frontend<br/>Vercel Static]
    API[Express API<br/>Vercel Serverless]
    AI[OpenAI GPT API]
    DB[(Database<br/>SQLite/PostgreSQL)]
    
    User -->|HTTPS| Frontend
    Frontend -->|REST API| API
    API -->|Query| AI
    AI -->|Explanation| API
    API -->|Store| DB
    DB -->|Retrieve| API
    API -->|Response| Frontend
    Frontend -->|Display| User
```

### Component Layers

1. **Presentation Layer**: React frontend with form handling and response display
2. **API Layer**: Express REST API with route handlers and middleware
3. **Business Logic Layer**: Query processing, validation, and AI orchestration
4. **Integration Layer**: OpenAI API client wrapper
5. **Data Layer**: Database access layer with query and feedback repositories

### Deployment Architecture

- **Frontend**: Static React build deployed to Vercel CDN
- **Backend**: Express app wrapped as Vercel Serverless Functions
- **Database**: PostgreSQL (production) or SQLite (development)
- **External Services**: OpenAI API (GPT-4 or GPT-3.5-turbo)

## Components and Interfaces

### Frontend Components

#### QueryForm Component
```typescript
interface QueryFormProps {
  onSubmit: (query: string, skillLevel: SkillLevel) => Promise<void>;
  isLoading: boolean;
}

type SkillLevel = 'beginner' | 'intermediate' | 'advanced';

// Renders input field, skill level selector, and submit button
// Handles client-side validation (length, empty checks)
// Displays loading state during API calls
```

#### ExplanationDisplay Component
```typescript
interface ExplanationDisplayProps {
  explanation: string | null;
  queryId: string | null;
  onFeedback: (queryId: string, rating: number, comment?: string) => Promise<void>;
}

// Renders formatted explanation with syntax highlighting for code
// Provides feedback UI (star rating + optional comment)
// Handles error display
```

#### ErrorBoundary Component
```typescript
interface ErrorBoundaryProps {
  children: React.ReactNode;
  fallback: React.ComponentType<{error: Error}>;
}

// Catches React errors and displays user-friendly messages
// Logs errors for debugging
```

### Backend API Endpoints

#### POST /api/query
```typescript
interface QueryRequest {
  query: string;           // User question or code (max 5000 chars)
  skillLevel?: SkillLevel; // Optional: 'beginner' | 'intermediate' | 'advanced'
}

interface QueryResponse {
  success: boolean;
  queryId: string;
  explanation: string;
  timestamp: string;
}

interface ErrorResponse {
  success: false;
  error: string;
  code: string;
  timestamp: string;
}
```

#### POST /api/feedback
```typescript
interface FeedbackRequest {
  queryId: string;
  rating: number;      // 1-5 stars
  comment?: string;    // Optional text feedback
}

interface FeedbackResponse {
  success: boolean;
  feedbackId: string;
  timestamp: string;
}
```

#### GET /api/health
```typescript
interface HealthResponse {
  status: 'healthy' | 'degraded' | 'unhealthy';
  timestamp: string;
  components: {
    database: 'up' | 'down';
    aiEngine: 'up' | 'down';
  };
}
```

### Business Logic Components

#### QueryProcessor
```typescript
class QueryProcessor {
  constructor(
    private aiEngine: AIEngine,
    private queryRepository: QueryRepository,
    private validator: InputValidator
  ) {}

  async processQuery(query: string, skillLevel: SkillLevel): Promise<QueryResult> {
    // 1. Validate input (length, content)
    // 2. Generate prompt based on skill level
    // 3. Call AI engine
    // 4. Store query and response in database
    // 5. Return formatted result
  }
}

interface QueryResult {
  queryId: string;
  explanation: string;
  processingTime: number;
}
```

#### AIEngine
```typescript
class AIEngine {
  constructor(
    private openAIClient: OpenAI,
    private config: AIConfig
  ) {}

  async generateExplanation(query: string, skillLevel: SkillLevel): Promise<string> {
    // 1. Build system prompt based on skill level
    // 2. Format user query
    // 3. Call OpenAI API with timeout
    // 4. Parse and validate response
    // 5. Return explanation
  }

  private buildSystemPrompt(skillLevel: SkillLevel): string {
    // Returns skill-appropriate system prompt
    // Beginner: Simple language, more examples
    // Intermediate: Balanced technical depth
    // Advanced: Concise, technical terminology
  }
}

interface AIConfig {
  model: string;           // 'gpt-4' or 'gpt-3.5-turbo'
  maxTokens: number;       // Response length limit
  temperature: number;     // Creativity (0.3-0.7)
  timeout: number;         // API timeout in ms
}
```

#### InputValidator
```typescript
class InputValidator {
  validateQuery(query: string): ValidationResult {
    // Check: not empty, not only whitespace
    // Check: length <= 5000 characters
    // Check: no malicious patterns (basic XSS prevention)
    // Return: { valid: boolean, errors: string[] }
  }

  validateFeedback(feedback: FeedbackRequest): ValidationResult {
    // Check: queryId is valid UUID
    // Check: rating is 1-5
    // Check: comment length <= 1000 characters
    // Return: { valid: boolean, errors: string[] }
  }
}

interface ValidationResult {
  valid: boolean;
  errors: string[];
}
```

#### FeedbackCollector
```typescript
class FeedbackCollector {
  constructor(
    private feedbackRepository: FeedbackRepository,
    private validator: InputValidator
  ) {}

  async collectFeedback(feedback: FeedbackRequest): Promise<FeedbackResult> {
    // 1. Validate feedback data
    // 2. Verify queryId exists
    // 3. Store feedback in database
    // 4. Return confirmation
  }
}

interface FeedbackResult {
  feedbackId: string;
  stored: boolean;
}
```

### Data Layer Components

#### QueryRepository
```typescript
interface QueryRepository {
  save(query: QueryRecord): Promise<string>;
  findById(queryId: string): Promise<QueryRecord | null>;
  findRecent(limit: number): Promise<QueryRecord[]>;
}

interface QueryRecord {
  id: string;
  query: string;
  skillLevel: SkillLevel;
  explanation: string;
  createdAt: Date;
}
```

#### FeedbackRepository
```typescript
interface FeedbackRepository {
  save(feedback: FeedbackRecord): Promise<string>;
  findByQueryId(queryId: string): Promise<FeedbackRecord[]>;
}

interface FeedbackRecord {
  id: string;
  queryId: string;
  rating: number;
  comment: string | null;
  createdAt: Date;
}
```

### Middleware Components

#### AuthenticationMiddleware
```typescript
function authMiddleware(req: Request, res: Response, next: NextFunction) {
  // For MVP: Simple API key validation
  // Check Authorization header
  // Validate against environment variable
  // Return 401 if invalid
  // Call next() if valid
}
```

#### ErrorHandlerMiddleware
```typescript
function errorHandler(err: Error, req: Request, res: Response, next: NextFunction) {
  // Log error with context
  // Sanitize error message for user
  // Return appropriate status code
  // Format as ErrorResponse
}
```

#### RateLimitMiddleware
```typescript
function rateLimiter(options: RateLimitOptions) {
  // Limit requests per IP address
  // For MVP: 10 requests per minute
  // Return 429 if exceeded
}

interface RateLimitOptions {
  windowMs: number;
  maxRequests: number;
}
```

## Data Models

### Database Schema

#### queries table
```sql
CREATE TABLE queries (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  query TEXT NOT NULL,
  skill_level VARCHAR(20) NOT NULL CHECK (skill_level IN ('beginner', 'intermediate', 'advanced')),
  explanation TEXT NOT NULL,
  processing_time_ms INTEGER,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  CONSTRAINT query_length CHECK (LENGTH(query) <= 5000)
);

CREATE INDEX idx_queries_created_at ON queries(created_at DESC);
```

#### feedback table
```sql
CREATE TABLE feedback (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  query_id UUID NOT NULL REFERENCES queries(id) ON DELETE CASCADE,
  rating INTEGER NOT NULL CHECK (rating >= 1 AND rating <= 5),
  comment TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  CONSTRAINT comment_length CHECK (comment IS NULL OR LENGTH(comment) <= 1000)
);

CREATE INDEX idx_feedback_query_id ON feedback(query_id);
CREATE INDEX idx_feedback_created_at ON feedback(created_at DESC);
```

### Environment Configuration

```typescript
interface EnvironmentConfig {
  // Server
  PORT: number;
  NODE_ENV: 'development' | 'production' | 'test';
  
  // Database
  DATABASE_URL: string;
  
  // OpenAI
  OPENAI_API_KEY: string;
  OPENAI_MODEL: string;
  OPENAI_MAX_TOKENS: number;
  OPENAI_TEMPERATURE: number;
  
  // Security
  API_KEY: string;
  CORS_ORIGIN: string;
  
  // Rate Limiting
  RATE_LIMIT_WINDOW_MS: number;
  RATE_LIMIT_MAX_REQUESTS: number;
}
```

## Correctness Properties


*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Query Input Validation
*For any* query string, the Query_Handler should accept it if and only if it is non-empty, not purely whitespace, and does not exceed 5000 characters. Invalid queries should be rejected with descriptive error messages.

**Validates: Requirements 1.1, 1.4**

### Property 2: Query Processing Round-Trip
*For any* valid query that is processed and stored, retrieving it from the database should return the same query text, skill level, and explanation that were originally stored.

**Validates: Requirements 6.1**

### Property 3: AI Engine Integration
*For any* valid query and skill level, when the AI_Engine processes the query, it should call the OpenAI API with a properly formatted prompt that includes skill-appropriate system instructions.

**Validates: Requirements 1.2, 9.1, 9.4**

### Property 4: Feedback Validation and Storage
*For any* feedback submission, the Feedback_Collector should accept it if and only if it contains a valid query ID, a rating between 1-5, and an optional comment under 1000 characters. Valid feedback should be stored and retrievable with correct association to the original query.

**Validates: Requirements 2.1, 2.2, 2.3, 2.4, 6.2**

### Property 5: Skill Level Support
*For any* query request, the system should accept skill levels 'beginner', 'intermediate', or 'advanced', and reject any other values. When no skill level is provided, the system should default to 'intermediate'.

**Validates: Requirements 9.2, 9.3, 9.5**

### Property 6: Authentication Enforcement
*For any* request to protected endpoints, the system should validate authentication credentials and return a 401 status code with rejection for invalid credentials, or allow the request to proceed for valid credentials.

**Validates: Requirements 5.2, 5.3**

### Property 7: Input Sanitization
*For any* user input containing potentially malicious patterns (SQL injection, XSS attempts), the system should sanitize or reject the input to prevent security vulnerabilities.

**Validates: Requirements 5.4**

### Property 8: Sensitive Data Protection
*For any* API response, the response body should not contain sensitive configuration values, API keys, database credentials, or internal system paths.

**Validates: Requirements 5.5**

### Property 9: API Response Format Consistency
*For any* API endpoint response, it should be valid JSON containing a success indicator, appropriate HTTP status code, timestamp, and either data (on success) or error details with code and message (on failure).

**Validates: Requirements 7.1, 7.2, 7.3, 7.4, 7.5**

### Property 10: Database Constraint Enforcement
*For any* attempt to store data that violates schema constraints (e.g., rating outside 1-5 range, query exceeding length limit), the database should reject the operation and return an error.

**Validates: Requirements 6.4**

### Property 11: UI Loading State Management
*For any* query submission through the UI, the loading indicator should be displayed immediately upon submission and hidden when the response is received or an error occurs.

**Validates: Requirements 4.2**

### Property 12: UI Explanation Display
*For any* explanation received from the API, the UI should render it in a formatted display that preserves code blocks and maintains readability.

**Validates: Requirements 4.3**

### Property 13: UI Error Display
*For any* error that occurs during query processing, the UI should display a user-friendly error message without exposing technical details or stack traces.

**Validates: Requirements 4.5**

### Property 14: Error Logging Completeness
*For any* error that occurs in the system, it should be logged with a timestamp, error context, and stack trace (in server logs), while ensuring sensitive information is sanitized before logging.

**Validates: Requirements 10.1, 10.5**

### Property 15: Graceful External Service Failure
*For any* failure of the AI_Engine or Database, the system should return an appropriate error response (with 503 status for service unavailability) and log the error, without crashing or exposing internal details to users.

**Validates: Requirements 10.2, 10.3, 10.4**

## Error Handling

### Error Categories

1. **Validation Errors (400)**
   - Empty or whitespace-only queries
   - Queries exceeding 5000 characters
   - Invalid skill level values
   - Missing required feedback fields
   - Invalid rating values (outside 1-5)

2. **Authentication Errors (401)**
   - Missing API key
   - Invalid API key
   - Malformed Authorization header

3. **Not Found Errors (404)**
   - Query ID not found when submitting feedback
   - Invalid API endpoint

4. **Rate Limit Errors (429)**
   - Too many requests from single IP
   - Exceeded rate limit window

5. **Server Errors (500)**
   - Unexpected application errors
   - Unhandled exceptions

6. **Service Unavailable Errors (503)**
   - Database connection failure
   - OpenAI API timeout or failure
   - System overload

### Error Response Format

All errors follow a consistent format:

```typescript
interface ErrorResponse {
  success: false;
  error: string;        // User-friendly message
  code: string;         // Machine-readable error code
  timestamp: string;    // ISO 8601 timestamp
  requestId?: string;   // Optional request tracking ID
}
```

### Error Handling Strategy

1. **Input Validation**: Validate all inputs at the API boundary before processing
2. **Fail Fast**: Return errors immediately when validation fails
3. **Graceful Degradation**: Continue operation when non-critical components fail
4. **User-Friendly Messages**: Translate technical errors into actionable user messages
5. **Comprehensive Logging**: Log all errors with context for debugging
6. **Sanitization**: Remove sensitive data from error messages and logs
7. **Timeout Handling**: Set timeouts for external API calls (OpenAI: 10 seconds)
8. **Retry Logic**: Implement exponential backoff for transient failures (optional for MVP)

### Error Handling Examples

```typescript
// Validation Error Example
{
  "success": false,
  "error": "Query must be between 1 and 5000 characters",
  "code": "INVALID_QUERY_LENGTH",
  "timestamp": "2024-01-15T10:30:00Z"
}

// Authentication Error Example
{
  "success": false,
  "error": "Invalid or missing API key",
  "code": "UNAUTHORIZED",
  "timestamp": "2024-01-15T10:30:00Z"
}

// Service Unavailable Example
{
  "success": false,
  "error": "AI service is temporarily unavailable. Please try again.",
  "code": "AI_SERVICE_UNAVAILABLE",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

## Testing Strategy

### Dual Testing Approach

The system requires both unit testing and property-based testing for comprehensive coverage:

- **Unit tests**: Verify specific examples, edge cases, and error conditions
- **Property tests**: Verify universal properties across all inputs

Both approaches are complementary and necessary. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across a wide range of inputs.

### Unit Testing

Unit tests focus on:

1. **Specific Examples**
   - Health endpoint returns correct format
   - Default skill level is 'intermediate'
   - UI components render with expected structure

2. **Edge Cases**
   - Empty query strings
   - Queries at exactly 5000 characters
   - Ratings at boundary values (1 and 5)
   - Missing optional fields

3. **Error Conditions**
   - Database connection failures
   - OpenAI API timeouts
   - Invalid authentication tokens
   - Malformed request bodies

4. **Integration Points**
   - API endpoint routing
   - Middleware execution order
   - Database transaction handling
   - Component interaction

**Testing Framework**: Jest for both frontend and backend

**Coverage Target**: 80% code coverage minimum

### Property-Based Testing

Property tests verify universal properties using randomized inputs. Each property test should:

- Run a minimum of 100 iterations
- Generate diverse random inputs
- Reference the design document property
- Use the tag format: **Feature: ai-learning-assistant, Property {number}: {property_text}**

**Property Testing Library**: 
- **Backend**: fast-check (TypeScript/JavaScript)
- **Frontend**: fast-check with React Testing Library

**Property Test Examples**:

```typescript
// Property 1: Query Input Validation
// Feature: ai-learning-assistant, Property 1: Query Input Validation
test('query validation accepts valid queries and rejects invalid ones', () => {
  fc.assert(
    fc.property(fc.string(), (query) => {
      const result = validator.validateQuery(query);
      const isValid = query.trim().length > 0 && query.length <= 5000;
      expect(result.valid).toBe(isValid);
    })
  );
});

// Property 4: Feedback Validation and Storage
// Feature: ai-learning-assistant, Property 4: Feedback Validation and Storage
test('feedback round-trip preserves data', async () => {
  fc.assert(
    fc.asyncProperty(
      fc.uuid(),
      fc.integer({ min: 1, max: 5 }),
      fc.option(fc.string({ maxLength: 1000 })),
      async (queryId, rating, comment) => {
        const feedback = { queryId, rating, comment };
        const feedbackId = await feedbackRepo.save(feedback);
        const retrieved = await feedbackRepo.findById(feedbackId);
        
        expect(retrieved.queryId).toBe(queryId);
        expect(retrieved.rating).toBe(rating);
        expect(retrieved.comment).toBe(comment);
      }
    )
  );
});
```

### Test Organization

```
tests/
├── unit/
│   ├── api/
│   │   ├── query.test.ts
│   │   ├── feedback.test.ts
│   │   └── health.test.ts
│   ├── components/
│   │   ├── QueryForm.test.tsx
│   │   ├── ExplanationDisplay.test.tsx
│   │   └── ErrorBoundary.test.tsx
│   ├── services/
│   │   ├── QueryProcessor.test.ts
│   │   ├── AIEngine.test.ts
│   │   └── InputValidator.test.ts
│   └── repositories/
│       ├── QueryRepository.test.ts
│       └── FeedbackRepository.test.ts
├── property/
│   ├── validation.property.test.ts
│   ├── storage.property.test.ts
│   ├── api-format.property.test.ts
│   └── security.property.test.ts
└── integration/
    ├── query-flow.test.ts
    └── feedback-flow.test.ts
```

### Mocking Strategy

1. **OpenAI API**: Mock all OpenAI calls in tests using jest.mock()
2. **Database**: Use in-memory SQLite for test isolation
3. **Environment Variables**: Mock configuration in test setup
4. **Time**: Mock Date.now() for timestamp testing
5. **HTTP Requests**: Use supertest for API endpoint testing

### Continuous Integration

- Run all tests on every commit
- Fail builds if tests fail or coverage drops below 80%
- Run property tests with 100 iterations in CI
- Generate coverage reports and track trends
