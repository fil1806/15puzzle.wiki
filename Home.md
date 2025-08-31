Welcome to the 15puzzle wiki!
# EWC XML Scrapper - Architecture & Flow Documentation

## 🏗️ System Overview

The EWC XML Scrapper is a TypeScript-based web scraping system that extracts content from XML sitemaps, processes it through Puppeteer, and stores results in a MySQL database. The system follows modern architectural patterns with clear separation of concerns.

## 📊 Architecture Diagram

```mermaid
graph TB
    subgraph "Application Layer"
        A[app.ts]
        B[Express Server<br/>- Health<br/>- Status<br/>- Config]
        C[REST API<br/>- /trigger<br/>- /stop<br/>- /health]
        A --> B
        A --> C
    end

    subgraph "Service Layer"
        D[ScrapingService.ts<br/>• Queue Management<br/>• Process Orchestration<br/>• Statistics Tracking<br/>• External IP Management]
        E[SiteProcessor.ts<br/>• Individual Site Processing<br/>• Content Extraction Pipeline<br/>• Database Operations<br/>• Keyword Analysis Integration]
        D --> E
    end

    subgraph "Infrastructure Layer"
        F[BrowserManager<br/>- Puppeteer<br/>- Stealth Mode<br/>- Anti-Detection]
        G[DatabaseService<br/>- MySQL Pool<br/>- CRUD Ops<br/>- Connection]
        H[ProxyManager<br/>- Load Balancing<br/>- Rotation<br/>- Health Check]
        I[ConfigManager<br/>- Site Configs<br/>- Settings<br/>- Environment<br/>- Validation]
        J[ContentExtractor<br/>- Field Extract<br/>- Data Mapping]
        K[KeywordAnalyzer<br/>- Density Calc<br/>- Phrase Extract]
    end

    A --> D
    E --> F
    E --> G
    E --> H
    E --> I
    E --> J
    E --> K
```

## 🔄 Application Flow

### 1. Startup Sequence

```mermaid
sequenceDiagram
    participant ENV as Environment Variables
    participant CM as ConfigManager
    participant SS as ScrapingService
    participant ES as Express Server
    participant HS as HTTP Server

    Note over ENV: Load Environment Variables (.env)
    ENV->>ENV: Database connection (DB_URL)
    ENV->>ENV: Proxy configuration (PROXY_FILE/PROXY_LIST)
    ENV->>ENV: Server port (PORT)
    ENV->>ENV: Application settings (TEST_MODE, DEBUG_MODE)

    Note over CM,ES: Initialize Application Components
    ENV->>CM: Load site configurations
    CM->>SS: Initialize queue and stats
    SS->>ES: Setup routes and middleware

    Note over HS: Start Services
    ES->>HS: Listen on specified port
    SS->>SS: Begin processing loop
    HS->>HS: Enable monitoring endpoints
```

### 2. Request Processing Flow

#### Health Check Request (`GET /health`)

```mermaid
sequenceDiagram
    participant Client
    participant Express as Express Router
    participant SS as ScrapingService

    Client->>Express: GET /health
    Express->>SS: getStats()
    SS->>Express: ScrapingStats
    Express->>Client: JSON Response
```

#### Trigger Request (`POST /trigger`)

```mermaid
sequenceDiagram
    participant Client
    participant Express as Express Router
    participant SS as ScrapingService
    participant Queue as Processing Queue

    Client->>Express: POST /trigger
    Express->>Express: Validation
    Express->>SS: start()
    SS->>Queue: Begin Processing
    Queue->>SS: Processing Status
    SS->>Express: Result
    Express->>Client: JSON Response
```

#### Site-Specific Trigger (`POST /trigger/:siteId`)

```mermaid
sequenceDiagram
    participant Client
    participant Express as Express Router
    participant SS as ScrapingService

    Client->>Express: POST /trigger/:siteId
    Express->>Express: Extract siteId
    Express->>SS: requeueSite(id)
    SS->>Express: Boolean Result
    Express->>Client: JSON Response
```

### 3. Scraping Process Flow

```mermaid
graph TD
    A[ScrapingService.start] --> B[Initialize Queue]
    B --> C[Start Processing Loop]
    C --> D{Queue Empty?}
    D -->|No| E[Get Next Site]
    D -->|Yes| F[Wait/Sleep]
    F --> D
    E --> G[Create SiteProcessor]
    G --> H[SiteProcessor.process]
    H --> I{Needs Browser?}
    I -->|Yes| J[BrowserManager.createBrowser]
    I -->|No| K[Direct HTTP Requests]
    J --> L[Get Proxy]
    L --> M[Create Browser with Proxy]
    K --> N[Load Sitemap]
    M --> N
    N --> O[Extract URLs]
    O --> P{New Posts Found?}
    P -->|Yes| Q[Extract Content]
    P -->|No| R[Mark Complete]
    Q --> S[KeywordAnalyzer.analyze]
    S --> T[DatabaseService.savePost]
    T --> U[Update Stats]
    R --> U
    U --> V[Clean Up Resources]
    V --> C
```

## 🏭 Component Details

### ScrapingService (Main Orchestrator)

**Purpose**: Central service that manages the entire scraping workflow

**Key Methods**:

```typescript
class ScrapingService {
  // Core lifecycle
  async start(): Promise<void>;
  async stop(): Promise<void>;

  // Queue management
  requeueSite(siteId: string): boolean;
  getQueueLength(): number;
  getRunningProcesses(): string[];

  // Statistics
  getStats(): ScrapingStats;
  isServiceRunning(): boolean;

  // External utilities
  async getExternalIp(): Promise<string>;
}
```

**Process Flow**:

1. **Initialization**: Load configuration, setup queue
2. **Processing Loop**: Continuously process sites from queue
3. **Concurrency Control**: Limit parallel processes based on configuration
4. **Statistics Tracking**: Monitor success/failure rates
5. **External IP Monitoring**: Track current IP for proxy validation

### SiteProcessor (Individual Site Handler)

**Purpose**: Handles processing of a single website

**Process Pipeline**:

```mermaid
flowchart TD
    A[Start Processing] --> B{Determine Processing Method}

    B -->|noBrowser: true| C[Direct HTTP Requests]
    B -->|noBrowser: false| D[Browser-based Extraction]

    C --> E[Resource Setup]
    D --> F[Resource Setup with Browser]

    F --> G[Get proxy from ProxyManager]
    G --> H[Create browser instance]
    H --> I[Setup anti-detection measures]
    E --> J[Content Discovery]
    I --> J

    J --> K[Load sitemap_index.xml]
    K --> L[Parse sitemap URLs]
    L --> M[Filter by date/criteria]
    M --> N[Build post URL list]

    N --> O[Content Extraction]
    O --> P[Visit each post URL]
    P --> Q[Extract title, content, metadata]
    Q --> R[Convert dates to proper format]
    R --> S[Apply site-specific mappings]

    S --> T[Content Processing]
    T --> U[Run keyword analysis]
    U --> V[Extract key phrases]
    V --> W[Calculate keyword density]
    W --> X[Generate content summary]

    X --> Y[Data Persistence]
    Y --> Z[Check for existing posts]
    Z --> AA[Save to database - UPSERT]
    AA --> BB[Update processing statistics]

    BB --> CC[Cleanup]
    CC --> DD[Close browser instances]
    DD --> EE[Release proxy resources]
    EE --> FF[Update completion status]
    FF --> GG[End Processing]
```

### BrowserManager (Puppeteer Management)

**Purpose**: Manages Puppeteer browser instances with anti-detection

**Features**:

```typescript
class BrowserManager {
  // Browser lifecycle
  async createBrowser(proxy?: string): Promise<Browser>;
  async createPage(browser: Browser): Promise<Page>;

  // Anti-detection
  private applyStealthMode(page: Page): Promise<void>;
  private configureViewport(page: Page): Promise<void>;
  private setUserAgent(page: Page): Promise<void>;
}
```

**Anti-Detection Measures**:

- **Stealth Plugin**: Removes automation indicators
- **Random Viewport**: Varies browser window size
- **User Agent Rotation**: Uses real browser signatures
- **Request Interception**: Blocks unnecessary resources
- **Navigation Delays**: Human-like timing patterns

### DatabaseService (Data Persistence)

**Purpose**: MySQL database operations with connection pooling

**Schema Structure**:

```sql
CREATE TABLE scrape.xmls (
  id INT AUTO_INCREMENT PRIMARY KEY,
  url VARCHAR(500) UNIQUE NOT NULL,
  title TEXT,
  keywords TEXT,
  offer TEXT,
  phrases TEXT,
  date DATETIME,
  img TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

**Operations**:

```typescript
class DatabaseService {
  // CRUD operations
  async savePost(post: PostRecord): Promise<void>; // UPSERT logic
  async checkPostExists(url: string): Promise<boolean>; // Duplicate check

  // Connection management
  private initializeConnection(): void; // Pool setup
  async close(): Promise<void>; // Graceful shutdown
}
```

### ProxyManager (Proxy Handling)

**Purpose**: Load balancing and proxy rotation

**Proxy Sources**:

```mermaid
flowchart TD
    A[ProxyManager Start] --> B{Proxy Source?}

    B -->|PROXY_FILE| C[Load from proxy_list.txt]
    B -->|PROXY_LIST| D[Parse from Environment Variable]
    B -->|None Available| E[Fallback: No Proxy Mode]

    C --> F[Parse File Format]
    D --> G[Parse Comma-Separated List]

    F --> H[ip:port:username:password]
    G --> I[proxy1:8080:user:pass,proxy2:8080:user:pass]

    H --> J[Add to Proxy Pool]
    I --> J
    E --> K[Direct Connection Mode]

    J --> L[Proxy Rotation Logic]
    L --> M[Return Next Available Proxy]
    K --> N[Return null for Direct Connection]
```

**Format Support**:

```
# File format (proxy_list.txt)
ip:port:username:password
proxy1.example.com:8080:user1:pass1

# Environment format (PROXY_LIST)
proxy1.example.com:8080:user1:pass1,proxy2.example.com:8080:user2:pass2
```

### ConfigManager (Configuration Management)

**Purpose**: Load and validate site configurations

**Configuration Structure**:

```typescript
interface SiteConfig {
  wordPressTarget: { host: string };
  testMode?: boolean;
  noBrowser?: boolean;
  categoryMappings: Record<string, string>;
  fieldMappings: {
    title: string;
    content: string;
    date: string;
    image?: string;
  };
}
```

## 📈 Performance & Scaling

### Concurrency Control

```mermaid
flowchart TD
    A[Check Queue] --> B{Queue Length > 0?}

    B -->|No| C[Wait/Sleep]
    C --> A

    B -->|Yes| D{Running Processes < Parallel Limit?}
    D -->|No| E[Wait for Process Completion]
    E --> A

    D -->|Yes| F[Get Next Site from Queue]
    F --> G[Create Process Promise]
    G --> H[Add to Running Processes Map]
    H --> I[Start Site Processing]

    I --> J[Process Complete]
    J --> K[Remove from Running Processes]
    K --> A

    subgraph "Process Management"
        L[parallelLimit = configManager.getParallelLimit]
        M[runningProcesses = Map string, Promise void]
        N[siteId = queue.shift]
        O[process = processSite siteId]
        P[runningProcesses.set siteId, process]
    end
```

```typescript
// Parallel processing limits
const parallelLimit = configManager.getParallelLimit(); // Default: 1
const runningProcesses = new Map<string, Promise<void>>();

// Process management
while (queue.length > 0 && runningProcesses.size < parallelLimit) {
  const siteId = queue.shift();
  const process = processSite(siteId);
  runningProcesses.set(siteId, process);
}
```

### Resource Management

1. **Browser Pool**: Reuse browser instances when possible
2. **Connection Pool**: MySQL connection pooling (default: 10)
3. **Memory Management**: Automatic cleanup of unused resources
4. **Proxy Rotation**: Distribute load across available proxies

### Error Handling & Resilience

```mermaid
flowchart TD
    A[Start Operation] --> B[Execute Operation]

    B --> C{Operation Successful?}
    C -->|Yes| D[Return Result]
    C -->|No| E[Catch Error]

    E --> F{Attempt < Max Retries?}
    F -->|Yes| G[Increment Attempt Counter]
    G --> H[Calculate Exponential Backoff]
    H --> I[Sleep: attempt * 1000ms]
    I --> B

    F -->|No| J[Throw Final Error]

    subgraph "Retry Logic"
        K[maxRetries = 3 default]
        L[backoff = attempt * 1000]
        M[Exponential delay pattern]
    end
```

```typescript
// Retry logic example
async function processWithRetry(operation: Function, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await operation();
    } catch (error) {
      if (attempt === maxRetries) throw error;
      await sleep(attempt * 1000); // Exponential backoff
    }
  }
}
```

## 🔧 Configuration Examples

### Environment Variables

```bash
# Database
DB_URL=mysql://user:pass@host:3306/db

# Proxy (choose one)
PROXY_FILE=./proxy_list.txt
PROXY_LIST=proxy1:8080:user:pass,proxy2:8080:user:pass

# Application
PORT=3000
TEST_MODE=false
DEBUG_MODE=false
```

### Site Configuration

```javascript
// src/config/example.com.js
module.exports = {
  wordPressTarget: { host: "example.com" },
  testMode: false,
  noBrowser: false,
  categoryMappings: {
    tech: "technology",
    business: "finance",
  },
  fieldMappings: {
    title: "h1.post-title",
    content: ".post-content",
    date: ".post-date",
    image: ".featured-image img",
  },
};
```

## 📊 Monitoring & Debugging

### Health Endpoints

```bash
# Service health
GET /health
{
  "status": "ok",
  "service": "ewc-xml-scrapper",
  "version": "2.0.0",
  "uptime": 3600,
  "isRunning": true,
  "stats": {
    "totalSites": 4,
    "runningProcesses": 2,
    "successfulProcesses": 15,
    "failedProcesses": 1,
    "skippedProcesses": 0
  }
}

# Detailed status
GET /status
{
  "isRunning": true,
  "runningProcesses": ["0", "1"],
  "queueLength": 2,
  "config": {
    "parallelLimit": 1,
    "testMode": false,
    "totalSites": 4
  }
}
```

### Logging Patterns

```typescript
// Emoji-based logging for quick identification
console.log("🚀 Starting scraping service..."); // Startup
console.log("✅ Site processing completed"); // Success
console.log("⚠️ Warning: No proxies available"); // Warnings
console.log("❌ Error: Database connection failed"); // Errors
console.log("🔄 Processing site: example.com"); // Progress
console.log("📊 Stats updated"); // Statistics
```

## 🚀 Deployment & Operations

### Docker Deployment

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json tsconfig.json ./
RUN npm ci --only=production
COPY src-ts/ ./src-ts/
RUN npm run build
CMD ["npm", "start"]
```

### Kubernetes Resources

```yaml
# ConfigMap for proxy list
apiVersion: v1
kind: ConfigMap
metadata:
  name: proxy-config
data:
  proxy_list.txt: |
    proxy1.example.com:8080:user:pass

# Secret for environment variables
apiVersion: v1
kind: Secret
metadata:
  name: scrapper-env
type: Opaque
stringData:
  DB_URL: "mysql://user:pass@host:3306/db"
```

### Scaling Considerations

```mermaid
graph TB
    subgraph "Single Instance Deployment"
        A[Application Instance]
        B[MySQL Database]
        C[Internal Queue]
        A --> B
        A --> C
    end

    subgraph "Horizontal Scaling"
        D[App Instance 1]
        E[App Instance 2]
        F[App Instance N]
        G[Shared MySQL Database]
        H[External Queue - Redis]
        I[Load Balancer]

        I --> D
        I --> E
        I --> F
        D --> G
        E --> G
        F --> G
        D --> H
        E --> H
        F --> H
    end

    subgraph "Database Scaling"
        J[Master Database]
        K[Read Replica 1]
        L[Read Replica N]
        M[Connection Pool]

        M --> J
        M --> K
        M --> L
    end

    subgraph "Kubernetes Deployment"
        N[Ingress Controller]
        O[Service]
        P[Pod 1]
        Q[Pod 2]
        R[ConfigMap]
        S[Secret]
        T[PersistentVolume]

        N --> O
        O --> P
        O --> Q
        P --> R
        P --> S
        Q --> R
        Q --> S
        P --> T
        Q --> T
    end
```

1. **Horizontal Scaling**: Multiple instances with shared database
2. **Queue Distribution**: Use external queue (Redis) for multi-instance
3. **Database Optimization**: Connection pooling, read replicas
4. **Resource Limits**: CPU/Memory limits in Kubernetes
5. **Monitoring**: Prometheus metrics, health checks

---

This documentation provides a comprehensive overview of the EWC XML Scrapper architecture, flow, and operations. For specific implementation details, refer to the individual TypeScript source files in the `src-ts/` directory.
