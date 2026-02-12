# AI DevOps Agent - Design Document
## Hackathon Edition

## Executive Overview

The AI DevOps Agent is a serverless, AI-powered system that automates the creation of production-ready CI/CD pipelines. By combining AWS Bedrock (Claude Sonnet 4.5), GitHub API integration, and intelligent prompt engineering, the system transforms complex DevOps setup from a multi-hour manual process into a 2-3 minute automated workflow.

**Key Innovation:** Context-aware AI that analyzes your specific codebase and generates tailored configurations, not generic templates.

---

## System Architecture

### High-Level Architecture

```
┌─────────────────┐
│  React Frontend │
│   (Web UI)      │
└────────┬────────┘
         │ HTTP POST /task
         ▼
┌─────────────────────────────────────────────────────┐
│              AWS Lambda Handler                     │
│  ┌──────────────────────────────────────────────┐  │
│  │ 1. Validate Request                          │  │
│  │ 2. Retrieve GitHub Token (Secrets Manager)   │  │
│  │ 3. Analyze Repository (GitHub API)           │  │
│  │ 4. Generate Configurations (Bedrock AI)      │  │
│  │ 5. Create Branch & PR (GitHub API)           │  │
│  └──────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
         │                    │                    │
         ▼                    ▼                    ▼
    ┌─────────┐         ┌──────────┐        ┌─────────┐
    │ Secrets │         │  Bedrock │        │ GitHub  │
    │ Manager │         │  Claude  │        │   API   │
    └─────────┘         │ Sonnet   │        └─────────┘
                        │   4.5    │
                        └──────────┘
```

### Component Architecture

```
┌────────────────────────────────────────────────────────┐
│                   Lambda Function                      │
│                                                        │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │   GitHub     │  │   Bedrock    │  │  Pipeline   │ │
│  │   Client     │  │   Client     │  │  Generator  │ │
│  │              │  │              │  │             │ │
│  │ - Auth       │  │ - Model      │  │ - Prompts   │ │
│  │ - Repo Info  │  │   Invocation │  │ - Parsing   │ │
│  │ - File Ops   │  │ - Response   │  │ - Validation│ │
│  │ - PR Creation│  │   Handling   │  │             │ │
│  └──────────────┘  └──────────────┘  └─────────────┘ │
│                                                        │
│  ┌──────────────────────────────────────────────────┐ │
│  │           Request Handler & Orchestrator         │ │
│  └──────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────┘
```

---

## AI Model Strategy

### Model Selection: Claude Sonnet 4.5

**Model ID:** `anthropic.claude-sonnet-4-20250514`

**Rationale:**
- **Code Understanding:** Exceptional comprehension of code structure and patterns
- **Best Practices Knowledge:** Trained on extensive DevOps documentation
- **Instruction Following:** Reliably follows complex multi-step instructions
- **Documentation Synthesis:** Can reference and apply official documentation
- **Context Window:** 200K tokens supports entire repository analysis
- **AWS Integration:** Native Bedrock support for serverless invocation

### Prompt Engineering Architecture

#### Core Principles

1. **Documentation-Driven Generation**
   - Explicitly instruct AI to reference official Docker docs
   - Mandate GitHub Actions official documentation usage
   - Include tech-specific best practices (Node.js, Python guides)

2. **Context-Rich Prompts**
   - Complete repository file structure
   - Key file contents (package.json, etc.)
   - Detected project type and dependencies
   - User's specific task description

3. **Structured Output Requirements**
   - Clear section markers for parsing
   - Commented code explanations
   - Secrets identification
   - Validation-friendly format

#### Example Prompt Structure

```
You are a DevOps expert. Analyze this repository and generate CI/CD configurations.

REPOSITORY CONTEXT:
- Project Type: Node.js
- Dependencies: React, Express, PostgreSQL
- File Structure: [list of files]
- Key Files: [package.json content]

TASK: {user's task description}

REQUIREMENTS:
1. Reference official Docker documentation for Dockerfile best practices
2. Follow GitHub Actions official documentation for workflow structure
3. Include comments explaining each section
4. Identify all required secrets

GENERATE:
1. Dockerfile (multi-stage, optimized)
2. docker-compose.yml (development + production ready)
3. GitHub Actions workflow (.github/workflows/ci-cd.yml)
4. List of required GitHub Secrets

FORMAT: Use clear section markers for parsing:
--- DOCKERFILE ---
[content]
--- DOCKER-COMPOSE ---
[content]
--- WORKFLOW ---
[content]
--- SECRETS ---
[list]
```

---

## Workflow Diagrams

### Primary Workflow: Pipeline Generation

```
┌─────────────────┐
│  User submits   │
│  task via UI    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate input │
│  (owner, repo,  │
│   task)         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Authenticate   │
│  with GitHub    │
│  (Secrets Mgr)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Analyze repo   │
│  structure &    │
│  detect type    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Build AI       │
│  prompt with    │
│  context        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Invoke Claude  │
│  Sonnet 4.5 via │
│  Bedrock        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Parse AI       │
│  response into  │
│  files          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Validate       │
│  generated      │
│  configs        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create feature │
│  branch         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Commit files   │
│  to branch      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Create PR with │
│  documentation  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Return result  │
│  (PR URL, files,│
│   secrets)      │
└─────────────────┘
```

### Code Analysis Workflow

```
┌──────────────────┐
│ User requests    │
│ code analysis    │
└────────┬─────────┘
         │
         ▼
    ┌────────────┐
    │ Branch     │───No──┐
    │ specified? │       │
    └─────┬──────┘       │
          │Yes           ▼
          │        ┌──────────────┐
          │        │ Ask user for │
          │        │ branch name  │
          │        └──────┬───────┘
          │               │
          ▼               ▼
    ┌────────────────────────┐
    │ Fetch file contents    │
    │ with line numbers      │
    └────────┬───────────────┘
             │
             ▼
    ┌────────────────────────┐
    │ Build analysis prompt  │
    │ with code context      │
    └────────┬───────────────┘
             │
             ▼
    ┌────────────────────────┐
    │ Invoke AI for detailed │
    │ analysis               │
    └────────┬───────────────┘
             │
             ▼
    ┌────────────────────────┐
    │ Parse structured       │
    │ response (issues,      │
    │ line #s, suggestions)  │
    └────────┬───────────────┘
             │
             ▼
    ┌────────────────────────┐
    │ Format response with   │
    │ file paths, snippets   │
    └────────┬───────────────┘
             │
             ▼
         ┌───────┐
         │ Apply │───No──┐
         │ fixes?│       │
         └───┬───┘       │
             │Yes        │
             ▼           ▼
    ┌────────────┐  ┌────────────┐
    │ Create     │  │ Return     │
    │ feature/   │  │ analysis   │
    │ branch     │  │ only       │
    └─────┬──────┘  └────────────┘
          │
          ▼
    ┌────────────┐
    │ Apply      │
    │ changes    │
    └─────┬──────┘
          │
          ▼
    ┌────────────┐
    │ Create PR  │
    └─────┬──────┘
          │
          ▼
    ┌────────────┐
    │ Return PR  │
    │ details    │
    └────────────┘
```

---

## Data Models & Interfaces

### API Request/Response

```typescript
// Incoming Request
interface TaskRequest {
  task: string;              // Natural language task
  repoOwner: string;         // GitHub username/org
  repoName: string;          // Repository name
  branch?: string;           // Optional: specific branch
  triggerType: 'web' | 'api';
}

// Successful Response
interface TaskResponse {
  success: true;
  summary: string;           // Human-readable summary
  pullRequest: {
    url: string;             // GitHub PR URL
    number: number;          // PR number
    branch: string;          // Feature branch name
  };
  filesCreated: string[];    // List of generated files
  requiredSecrets: Array<{
    name: string;            // Secret name (e.g., 'DOCKER_USERNAME')
    description: string;     // Setup instructions
    documentationUrl?: string;
  }>;
  estimatedPipelineTime?: string;  // e.g., "5-10 minutes"
}

// Error Response
interface ErrorResponse {
  success: false;
  error: string;             // User-friendly error message
  step: 'validation' | 'github-auth' | 'repo-analysis' | 
        'ai-generation' | 'pr-creation';
  retryable: boolean;        // Can user retry?
  suggestion?: string;       // How to fix
}

// Code Analysis Response
interface AnalysisResponse {
  success: boolean;
  needsBranch?: boolean;     // True if branch not specified
  analysis?: {
    summary: string;
    issues: Array<{
      category: 'security' | 'performance' | 'best-practice' | 'bug';
      severity: 'high' | 'medium' | 'low';
      file: string;          // Exact file path
      line: number;          // Line number
      snippet: string;       // Code snippet
      issue: string;         // Problem description
      recommendation: string;
      documentationRef: string;  // Official docs link
      suggestedFix?: string; // Example code
    }>;
    improvements: string[];
    canApplyChanges: boolean;
  };
}
```

### Internal Data Structures

```typescript
// Repository Information
interface RepoInfo {
  name: string;
  owner: string;
  defaultBranch: string;
  primaryLanguage: string;
  detectedFrameworks: string[];  // ['React', 'Express']
  files: string[];               // All file paths
  keyFiles: {
    packageJson?: PackageJson;
    requirementsTxt?: string;
    dockerfile?: string;
    existingWorkflows?: string[];
  };
  hasDocker: boolean;
  hasCICD: boolean;
  dependencies: string[];
}

// Generated Configurations
interface GeneratedConfigs {
  dockerfile: string;            // Multi-stage Dockerfile
  dockerCompose: string;         // docker-compose.yml
  githubWorkflow: string;        // .github/workflows/ci-cd.yml
  readme?: string;               // Optional: README updates
  requiredSecrets: Array<{
    name: string;
    description: string;
    example?: string;
  }>;
  summary: string;               // What was generated
  estimatedCost?: string;        // CI/CD cost estimate
}

// File with Line Numbers (for analysis)
interface FileWithLines {
  path: string;
  content: string;
  lines: string[];               // Array of individual lines
  language: string;              // Detected language
  size: number;                  // File size in bytes
}
```

---

## Component Specifications

### 1. GitHub Client (`github-client.js`)

**Responsibilities:**
- Authenticate with GitHub using PAT from Secrets Manager
- Retrieve repository information and file structure
- Read file contents (with optional line numbering)
- Create branches and commit files
- Create and manage pull requests

**Key Methods:**

```javascript
class GitHubClient {
  constructor(token: string)
  
  // Repository Operations
  async getRepositoryInfo(owner, repo, branch?): Promise<RepoInfo>
  async listBranches(owner, repo): Promise<string[]>
  async getDefaultBranch(owner, repo): Promise<string>
  
  // File Operations
  async getFileContent(owner, repo, path, branch?): Promise<string>
  async getFileWithLines(owner, repo, path, branch): Promise<FileWithLines>
  async listFiles(owner, repo, path, branch?): Promise<string[]>
  
  // Git Operations
  async createBranch(owner, repo, branchName, fromBranch): Promise<void>
  async commitFiles(owner, repo, branch, files): Promise<void>
  
  // Pull Request Operations
  async createPullRequest(owner, repo, params): Promise<PRResult>
  async updatePullRequest(owner, repo, prNumber, updates): Promise<void>
}
```

### 2. Bedrock Client (`bedrock-client.js`)

**Responsibilities:**
- Initialize AWS Bedrock client with proper region
- Invoke Claude Sonnet 4.5 model
- Handle token limits and context window
- Parse and validate AI responses
- Implement retry logic for rate limits

**Key Methods:**

```javascript
class BedrockClient {
  constructor(region: string = 'us-east-1')
  
  async generateConfigurations(
    context: RepoInfo,
    task: string,
    options?: {
      maxTokens?: number;
      temperature?: number;
    }
  ): Promise<GeneratedConfigs>
  
  async analyzeCode(
    files: FileWithLines[],
    task: string,
    repoContext: RepoInfo
  ): Promise<AnalysisResult>
  
  private async invokeModel(
    prompt: string,
    maxTokens: number
  ): Promise<string>
}
```

**Model Configuration:**
```javascript
{
  modelId: 'anthropic.claude-sonnet-4-20250514',
  maxTokens: 4096,
  temperature: 0.3,  // Lower for more deterministic code generation
  topP: 0.95,
  stopSequences: ['--- END ---']
}
```

### 3. Pipeline Generator (`pipeline-generator.js`)

**Responsibilities:**
- Build AI prompts with repository context
- Include documentation references in prompts
- Parse AI responses into structured configs
- Validate generated configurations
- Extract secrets from workflows

**Key Methods:**

```javascript
class PipelineGenerator {
  buildPrompt(repoInfo: RepoInfo, task: string): string
  
  buildCodeAnalysisPrompt(
    repoInfo: RepoInfo,
    files: FileWithLines[],
    task: string
  ): string
  
  parseResponse(aiResponse: string): GeneratedConfigs
  
  parseAnalysisResponse(aiResponse: string): AnalysisResult
  
  validateConfigs(configs: GeneratedConfigs): ValidationResult
  
  extractSecrets(workflowContent: string): Secret[]
  
  private buildDocumentationContext(projectType: string): string
}
```

**Prompt Template Structure:**

```javascript
const PROMPT_TEMPLATE = `
You are an expert DevOps engineer. Generate production-ready CI/CD configurations.

REPOSITORY ANALYSIS:
- Project: ${repoInfo.name}
- Type: ${repoInfo.primaryLanguage}
- Frameworks: ${repoInfo.detectedFrameworks.join(', ')}
- Dependencies: ${repoInfo.dependencies.join(', ')}

FILE STRUCTURE:
${repoInfo.files.map(f => `- ${f}`).join('\n')}

KEY FILES:
${JSON.stringify(repoInfo.keyFiles, null, 2)}

USER TASK:
${task}

DOCUMENTATION REQUIREMENTS:
1. Dockerfile: Follow official Docker documentation best practices
   - Multi-stage builds for optimization
   - Proper layer caching
   - Security best practices
2. GitHub Actions: Reference official GitHub Actions documentation
   - Proper secret management
   - Caching strategies
   - Matrix builds if applicable
3. ${projectType} Best Practices: Apply framework-specific optimizations

GENERATE:
1. Dockerfile (optimized, commented)
2. docker-compose.yml (development + production)
3. GitHub Actions workflow (complete CI/CD)
4. Required GitHub Secrets list

FORMAT:
--- DOCKERFILE ---
[content with comments]
--- DOCKER-COMPOSE ---
[content with comments]
--- WORKFLOW ---
[content with comments]
--- SECRETS ---
SECRET_NAME: Description of what it's for
...
--- END ---
`;
```

---

## Security Architecture

### Secrets Management

```
┌──────────────────┐
│  Lambda Function │
│                  │
│  Environment:    │
│  - AWS_REGION    │
│  - SECRET_ARN    │
└────────┬─────────┘
         │
         │ GetSecretValue(SECRET_ARN)
         ▼
┌─────────────────────────┐
│  AWS Secrets Manager    │
│                         │
│  Secret: GitHub Token   │
│  Encryption: KMS        │
│  Rotation: Enabled      │
└─────────────────────────┘
```

**Security Controls:**

1. **Credential Protection**
   - GitHub token stored in AWS Secrets Manager
   - Encrypted at rest with AWS KMS
   - Automatic rotation enabled (90 days)
   - Never logged or exposed in responses

2. **IAM Permissions** (Least Privilege)
   ```json
   {
     "Statement": [
       {
         "Effect": "Allow",
         "Action": [
           "secretsmanager:GetSecretValue"
         ],
         "Resource": "arn:aws:secretsmanager:*:*:secret:github-token-*"
       },
       {
         "Effect": "Allow",
         "Action": [
           "bedrock:InvokeModel"
         ],
         "Resource": "arn:aws:bedrock:*:*:model/anthropic.claude-sonnet-4-*"
       }
     ]
   }
   ```

3. **Network Security**
   - HTTPS-only communication
   - VPC deployment (optional)
   - Security group restrictions

4. **Input Validation**
   - Sanitize all user inputs
   - Validate GitHub repository exists
   - Check token permissions before operations

---

## Testing Strategy

### Property-Based Testing

Using `fast-check` library for formal property verification:

```javascript
// Example: Property 3 - GitHub Token Security
fc.assert(
  fc.property(
    fc.record({
      summary: fc.string(),
      pullRequest: fc.record({
        url: fc.webUrl(),
        number: fc.integer()
      }),
      filesCreated: fc.array(fc.string()),
      requiredSecrets: fc.array(fc.record({
        name: fc.string(),
        description: fc.string()
      }))
    }),
    (response) => {
      const responseStr = JSON.stringify(response);
      return !responseStr.includes(process.env.GITHUB_TOKEN);
    }
  ),
  { numRuns: 100 }
);
```

**All 11 Properties:**
1. CORS headers present in all responses
2. Missing fields return descriptive errors
3. GitHub token never in response
4. Success responses complete
5. Error responses structured
6. Workflows contain required sections
7. Secrets extracted consistently
8. Project type detection accuracy
9. Branch specification for analysis
10. Analysis responses structured
11. Feature branch naming convention

### Test Coverage Goals

- **Unit Tests:** 90%+ code coverage
- **Integration Tests:** All critical paths
- **Property Tests:** 100 iterations minimum
- **E2E Tests:** Happy path + major error scenarios

---

## Deployment Architecture

### AWS Lambda Configuration

```yaml
FunctionName: ai-devops-agent
Runtime: nodejs20.x
MemorySize: 2048  # AI processing needs memory
Timeout: 900      # 15 minutes for complex repos
Environment:
  Variables:
    AWS_REGION: us-east-1
    SECRET_ARN: arn:aws:secretsmanager:...:github-token
    BEDROCK_REGION: us-east-1
```

### API Gateway Configuration

```yaml
Type: HTTP API
CORS:
  AllowOrigins: ['https://your-frontend.com']
  AllowMethods: ['POST', 'OPTIONS']
  AllowHeaders: ['Content-Type', 'Authorization']
Routes:
  - POST /task -> Lambda
  - OPTIONS /task -> CORS preflight
```

---

## Performance Optimization

### Caching Strategy
- Cache repository metadata (5-minute TTL)
- Reuse GitHub API responses within session
- Lambda container reuse for warm starts

### Parallel Processing
- Fetch multiple files concurrently
- Parallel validation of generated configs
- Async GitHub operations

### Cost Optimization
- Use Lambda provisioned concurrency during peak hours
- Bedrock on-demand pricing (pay per token)
- Optimize AI prompts to reduce token usage

---

## Monitoring & Observability

### CloudWatch Metrics
- Lambda invocations
- Execution duration
- Error rates
- Bedrock API calls
- GitHub API rate limit usage

### Logging Strategy
```javascript
logger.info('Task started', {
  correlationId: uuid(),
  repository: `${owner}/${repo}`,
  taskType: task
});

logger.error('Generation failed', {
  correlationId: uuid(),
  step: 'ai-generation',
  error: error.message,
  retryable: true
});
```

### Alarms
- Error rate > 5%
- P95 latency > 180 seconds
- Bedrock throttling
- GitHub API rate limit approaching

---

## Conclusion

The AI DevOps Agent represents a significant advancement in automating software delivery pipelines. By combining:

1. **AI Intelligence:** Claude Sonnet 4.5 for context-aware generation
2. **Cloud Infrastructure:** Serverless AWS architecture
3. **Developer Experience:** Simple, intuitive interface
4. **Quality Assurance:** Property-based formal verification

We deliver a solution that reduces DevOps setup time by 95% while ensuring best-practice compliance and production readiness.

**Next Steps:**
1. Complete property-based test suite
2. Deploy to AWS production environment
3. Integrate frontend with Lambda backend
4. Beta testing with select users
5. Gather feedback and iterate

**Success Criteria:**
- ✅ Sub-3-minute end-to-end workflow
- ✅ 100% property verification passing
- ✅ Zero credential exposure
- ✅ Production-ready generated pipelines
- ✅ Positive user feedback (NPS > 70)
