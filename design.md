# Design Document: CodeGate Learning Platform

## Overview

CodeGate is an AI-powered learning platform built with Flutter frontend and Firebase backend that enforces real skill development through mandatory code validation. The system integrates GitHub API for repository access and AI services (Gemini/OpenAI) for code analysis and task generation.

The platform follows a microservices-inspired architecture using Firebase Cloud Functions for backend logic, Firestore for data persistence, and Firebase Auth for user management. The core innovation lies in the strict progression model where users cannot advance without submitting and validating real code through AI analysis.

## Architecture

### System Architecture Overview

```mermaid
graph TB
    subgraph "Client Layer"
        A[Flutter Mobile App]
        A1[Authentication UI]
        A2[Dashboard UI]
        A3[Task UI]
        A4[Submission UI]
        A5[Admin UI]
        
        A --> A1
        A --> A2
        A --> A3
        A --> A4
        A --> A5
    end
    
    subgraph "Firebase Backend"
        B[Firebase Auth]
        C[Cloud Functions]
        D[Firestore Database]
        E[Firebase Storage]
        
        C1[Auth Service]
        C2[Roadmap Engine]
        C3[Task Generator]
        C4[Code Validator]
        C5[GitHub Analyzer]
        C6[Feedback Generator]
        C7[Progress Tracker]
        C8[Admin Service]
        
        C --> C1
        C --> C2
        C --> C3
        C --> C4
        C --> C5
        C --> C6
        C --> C7
        C --> C8
    end
    
    subgraph "External APIs"
        F[GitHub API]
        G[Gemini/OpenAI API]
    end
    
    subgraph "Data Storage"
        D1[(User Profiles)]
        D2[(Roadmaps)]
        D3[(Tasks)]
        D4[(Progress)]
        D5[(Submissions)]
        D6[(Feedback)]
        
        D --> D1
        D --> D2
        D --> D3
        D --> D4
        D --> D5
        D --> D6
    end
    
    %% Client to Firebase connections
    A1 --> B
    A1 --> C1
    A2 --> C2
    A2 --> C7
    A3 --> C3
    A4 --> C4
    A5 --> C8
    
    %% Firebase internal connections
    C1 --> B
    C1 --> D1
    C2 --> D2
    C2 --> D4
    C3 --> D3
    C3 --> G
    C4 --> C5
    C4 --> C6
    C4 --> G
    C5 --> F
    C6 --> G
    C7 --> D4
    C7 --> D5
    C8 --> D2
    C8 --> D3
    
    %% External API connections
    C5 --> F
    C3 --> G
    C4 --> G
    C6 --> G
```

### User Flow Architecture

```mermaid
flowchart TD
    Start([User Opens App]) --> Auth{Authenticated?}
    
    Auth -->|No| Login[Login/Register]
    Auth -->|Yes| Dashboard[Dashboard]
    
    Login --> AuthProcess[Firebase Auth]
    AuthProcess --> CreateProfile[Create/Load Profile]
    CreateProfile --> Dashboard
    
    Dashboard --> SelectRoadmap[Select Learning Roadmap]
    SelectRoadmap --> EnrollCheck{Already Enrolled?}
    
    EnrollCheck -->|No| Enroll[Enroll in Roadmap]
    EnrollCheck -->|Yes| ShowProgress[Show Current Progress]
    
    Enroll --> ShowProgress
    ShowProgress --> TaskList[Display Available Tasks]
    
    TaskList --> TaskCheck{Task Unlocked?}
    TaskCheck -->|No| Locked[Show Locked Task]
    TaskCheck -->|Yes| LoadTask[Load Task Details]
    
    LoadTask --> GenerateTask[AI Generate Challenge]
    GenerateTask --> DisplayTask[Display Coding Challenge]
    
    DisplayTask --> UserCodes[User Writes Code]
    UserCodes --> PushGitHub[Push to GitHub]
    PushGitHub --> SubmitRepo[Submit Repository URL]
    
    SubmitRepo --> ValidateURL[Validate GitHub URL]
    ValidateURL --> URLValid{URL Valid?}
    
    URLValid -->|No| URLError[Show Error Message]
    URLValid -->|Yes| FetchCode[Fetch Code from GitHub]
    
    URLError --> SubmitRepo
    
    FetchCode --> AnalyzeCode[AI Code Analysis]
    AnalyzeCode --> ValidationResult{Code Valid?}
    
    ValidationResult -->|No| GenerateFeedback[Generate AI Feedback]
    ValidationResult -->|Yes| UnlockNext[Unlock Next Task]
    
    GenerateFeedback --> ShowFeedback[Display Feedback]
    ShowFeedback --> RetryOption[Allow Retry]
    RetryOption --> UserCodes
    
    UnlockNext --> UpdateProgress[Update User Progress]
    UpdateProgress --> CheckComplete{Roadmap Complete?}
    
    CheckComplete -->|No| TaskList
    CheckComplete -->|Yes| Congratulations[Show Completion]
    
    Congratulations --> Dashboard
    
    %% Admin Flow
    Dashboard --> AdminCheck{Admin User?}
    AdminCheck -->|Yes| AdminPanel[Admin Panel]
    AdminPanel --> ManageRoadmaps[Manage Roadmaps]
    AdminPanel --> ViewAnalytics[View Analytics]
    AdminPanel --> ManageTasks[Manage Tasks]
```

### Component Interaction Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Flutter App
    participant A as Firebase Auth
    participant CF as Cloud Functions
    participant DB as Firestore
    participant GH as GitHub API
    participant AI as AI Service
    
    %% Authentication Flow
    U->>F: Login Request
    F->>A: Authenticate User
    A->>F: Auth Token
    F->>CF: Get User Profile
    CF->>DB: Query User Data
    DB->>CF: User Profile
    CF->>F: Profile Data
    
    %% Task Generation Flow
    U->>F: Access Task
    F->>CF: Request Task Generation
    CF->>AI: Generate Coding Challenge
    AI->>CF: Generated Task
    CF->>DB: Store Task
    CF->>F: Task Details
    F->>U: Display Challenge
    
    %% Code Submission Flow
    U->>F: Submit GitHub URL
    F->>CF: Validate Submission
    CF->>GH: Fetch Repository
    GH->>CF: Code Files
    CF->>AI: Analyze Code
    AI->>CF: Validation Result
    CF->>DB: Store Result
    
    alt Code Valid
        CF->>DB: Update Progress
        CF->>F: Success + Next Task
    else Code Invalid
        CF->>AI: Generate Feedback
        AI->>CF: Feedback
        CF->>F: Feedback + Retry
    end
    
    F->>U: Show Result
```

## System Flow Diagram

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│    USER     │───▶│    TASK     │───▶│   GITHUB    │───▶│     AI      │───▶│   UNLOCK    │
│   Login &   │    │ Assignment  │    │ Repository  │    │    Code     │    │ Next Task   │
│  Dashboard  │    │   (AI Gen)  │    │ Submission  │    │ Validation  │    │             │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
       │                                                          │                   │
       │                                                          ▼                   │
       │                                                  ┌─────────────┐            │
       │                                                  │     AI      │            │
       │                                                  │  Feedback   │            │
       │                                                  │ (If Failed) │            │
       │                                                  └─────────────┘            │
       │                                                          │                   │
       └──────────────────────────────────────────────────────────┘◀──────────────────┘
                                    RETRY LOOP
```

### How CodeGate Works - Simple Explanation

**Step 1: User Login & Dashboard**
- Students create an account and see their learning dashboard
- They can view available programming courses (roadmaps) and their current progress
- All tasks are locked except the first one - no skipping ahead!

**Step 2: Task Assignment (AI Generated)**
- When a student clicks on an unlocked task, our AI creates a unique coding challenge
- Each challenge includes clear instructions, requirements, and examples
- Tasks are personalized and cover real programming concepts like loops, functions, or data structures

**Step 3: GitHub Repository Submission**
- Students must write actual code to solve the challenge
- They push their solution to their own GitHub repository (like a code portfolio)
- Then they submit the GitHub link to our platform for verification

**Step 4: AI Code Validation**
- Our AI analyzes the submitted code automatically
- It checks if the code works correctly, follows good practices, and solves the problem
- The AI also detects if code was copied from somewhere else

**Step 5: Unlock Next Task**
- **If code passes:** Student gets positive feedback and the next task unlocks
- **If code fails:** Student receives specific feedback on what to improve and must retry
- No progression without proving real coding skills!

### Why This Approach Works
- **No Fake Learning:** Students can't just watch videos or copy answers
- **Real Skills:** Every student builds an actual GitHub portfolio of working code
- **Personalized:** AI generates unique challenges and provides individual feedback
- **Scalable:** Can handle thousands of students without human teachers

### System Components

The system is organized into distinct functional components:

- **Authentication Service**: Manages user registration, login, and session management
- **Roadmap Engine**: Handles learning path creation, progression tracking, and task sequencing
- **Task Generator**: AI-powered component for creating coding challenges
- **Code Validator**: AI-based code analysis and validation engine
- **GitHub Analyzer**: Repository access and code extraction service
- **Feedback Generator**: AI component for educational feedback creation
- **Progress Tracker**: User advancement and achievement tracking
- **Admin Panel**: Administrative interface for content management

## Components and Interfaces

### Authentication Service

**Purpose**: Secure user management and session handling

**Interface**:
```dart
abstract class AuthenticationService {
  Future<UserCredential> registerUser(String email, String password, UserProfile profile);
  Future<UserCredential> loginUser(String email, String password);
  Future<void> logoutUser();
  Future<void> resetPassword(String email);
  Stream<User?> get authStateChanges;
}
```

**Implementation**: Firebase Auth with email/password authentication, profile data stored in Firestore

### Roadmap Engine

**Purpose**: Manages learning paths and progression logic

**Interface**:
```dart
abstract class RoadmapEngine {
  Future<List<LearningRoadmap>> getAvailableRoadmaps();
  Future<void> enrollUserInRoadmap(String userId, String roadmapId);
  Future<UserProgress> getUserProgress(String userId, String roadmapId);
  Future<List<Task>> getUnlockedTasks(String userId, String roadmapId);
  Future<void> unlockNextTask(String userId, String roadmapId, String completedTaskId);
}
```

**Key Logic**: Maintains task dependencies, enforces sequential progression, tracks completion status

### Task Generator

**Purpose**: AI-powered coding challenge creation

**Interface**:
```dart
abstract class TaskGenerator {
  Future<CodingTask> generateTask(String topic, DifficultyLevel level, String userId);
  Future<List<String>> generateHints(String taskId);
  Future<String> generateStarterCode(CodingTask task, ProgrammingLanguage language);
}
```

**AI Integration**: Uses Gemini/OpenAI API with structured prompts to generate contextual coding challenges

### Code Validator

**Purpose**: Automated code analysis and validation

**Interface**:
```dart
abstract class CodeValidator {
  Future<ValidationResult> validateCode(String repositoryUrl, CodingTask task);
  Future<QualityScore> analyzeCodeQuality(List<CodeFile> files);
  Future<bool> checkOriginality(List<CodeFile> files, String userId);
}
```

**Validation Logic**:
- Functional correctness against task requirements
- Code quality assessment (readability, best practices)
- Originality checking to prevent plagiarism
- Security analysis for common vulnerabilities

### GitHub Analyzer

**Purpose**: Repository access and code extraction

**Interface**:
```dart
abstract class GitHubAnalyzer {
  Future<Repository> fetchRepository(String repositoryUrl);
  Future<List<CodeFile>> extractCodeFiles(Repository repository);
  Future<bool> validateRepositoryAccess(String repositoryUrl);
  Future<CommitHistory> getRecentCommits(Repository repository);
}
```

**Security**: Read-only access, public repositories only, no code storage beyond validation

### Feedback Generator

**Purpose**: Educational feedback creation

**Interface**:
```dart
abstract class FeedbackGenerator {
  Future<DetailedFeedback> generateFeedback(ValidationResult result, List<CodeFile> files);
  Future<List<Suggestion>> generateImprovementSuggestions(CodeFile file);
  Future<String> generateEncouragement(UserProgress progress);
}
```

**AI Prompting**: Structured prompts for constructive, educational feedback avoiding punitive language

## Data Models

### User Profile
```dart
class UserProfile {
  final String userId;
  final String email;
  final String displayName;
  final DateTime createdAt;
  final List<String> enrolledRoadmaps;
  final Map<String, UserProgress> progressMap;
  final UserPreferences preferences;
}
```

### Learning Roadmap
```dart
class LearningRoadmap {
  final String roadmapId;
  final String title;
  final String description;
  final List<String> topics;
  final List<Task> tasks;
  final Map<String, List<String>> dependencies; // taskId -> prerequisite taskIds
  final DifficultyLevel overallDifficulty;
}
```

### Coding Task
```dart
class CodingTask {
  final String taskId;
  final String title;
  final String description;
  final String problemStatement;
  final List<String> requirements;
  final List<TestCase> testCases;
  final DifficultyLevel difficulty;
  final List<String> hints;
  final String starterCode;
  final Duration estimatedTime;
}
```

### Validation Result
```dart
class ValidationResult {
  final String submissionId;
  final bool passed;
  final double qualityScore;
  final List<ValidationError> errors;
  final List<QualityIssue> qualityIssues;
  final bool isOriginal;
  final DateTime validatedAt;
  final String validatorVersion;
}
```

### User Progress
```dart
class UserProgress {
  final String userId;
  final String roadmapId;
  final List<String> completedTasks;
  final String currentTaskId;
  final double completionPercentage;
  final Map<String, SubmissionHistory> submissions;
  final DateTime lastActivity;
  final List<Achievement> achievements;
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Before defining the correctness properties, let me analyze the acceptance criteria to determine which ones are testable as properties.

<function_calls>
<invoke name="prework">
<parameter name="featureName">codegate-learning-platform

Based on the prework analysis, I'll now define the key correctness properties after eliminating redundancy:

### Property 1: User Authentication Round Trip
*For any* valid user registration data, creating an account and then logging in with those credentials should successfully authenticate the user and maintain session state.
**Validates: Requirements 1.1, 1.2, 1.5**

### Property 2: Profile Data Persistence
*For any* user profile updates, the changes should be persisted to Firestore and retrievable in subsequent sessions.
**Validates: Requirements 1.3**

### Property 3: Password Reset Functionality
*For any* registered user email, requesting a password reset should generate and send a secure reset link.
**Validates: Requirements 1.4**

### Property 4: Roadmap Enrollment and Task Access
*For any* user and available roadmap, enrollment should unlock the first task and prevent access to locked subsequent tasks.
**Validates: Requirements 2.2, 2.5**

### Property 5: Progress Tracking Consistency
*For any* user progress state, the dashboard should accurately display completion percentages, completed tasks, and pending tasks that match the actual progress data.
**Validates: Requirements 7.1, 7.2, 7.5**

### Property 6: Task Generation Completeness
*For any* unlocked task, the generated coding challenge should include all required components: problem statement, requirements, expected outcomes, and appropriate starter code.
**Validates: Requirements 3.2, 3.3**

### Property 7: Task Persistence Prevention
*For any* user-task combination, generating a task multiple times should return the same task content to prevent regeneration.
**Validates: Requirements 3.5**

### Property 8: Repository Access Validation
*For any* submitted GitHub repository URL, the system should validate accessibility and extract code files if accessible, or provide appropriate error messages if not.
**Validates: Requirements 4.1, 4.2, 4.3, 4.4**

### Property 9: Code Validation Completeness
*For any* code submission, the validation process should analyze functional correctness, code quality, and originality, then generate a complete result with pass/fail status and detailed reasoning.
**Validates: Requirements 5.1, 5.2, 5.3**

### Property 10: Progression Control
*For any* validation result, failed validations should prevent task progression while successful validations should unlock the next task in the roadmap.
**Validates: Requirements 5.4, 5.5**

### Property 11: Validation Performance
*For any* typical code submission, the validation process should complete within 30 seconds.
**Validates: Requirements 5.6**

### Property 12: Feedback Quality Structure
*For any* generated feedback, it should contain both strengths and improvement areas, use educational tone, and provide concrete recommendations.
**Validates: Requirements 6.1, 6.2, 6.3, 6.4**

### Property 13: Progress Update Consistency
*For any* task completion, the progress tracker should update statistics, maintain historical records, and unlock subsequent tasks atomically.
**Validates: Requirements 7.3, 7.4**

### Property 14: Admin Operations Integrity
*For any* administrative action (roadmap creation, task modification), the system should preserve user progress while logging all changes for audit purposes.
**Validates: Requirements 8.2, 8.3, 8.5**

### Property 15: Security and Privacy Compliance
*For any* system operation involving user data or external API access, the system should maintain read-only permissions, encrypt sensitive data, and avoid exposing system information in errors.
**Validates: Requirements 9.1, 9.2, 9.3, 9.5**

### Property 16: Performance Under Load
*For any* system load scenario, the platform should maintain response times under 3 seconds for dashboard/roadmap requests and handle concurrent submissions without degradation.
**Validates: Requirements 10.1, 10.2, 10.3**

## Error Handling

### Validation Errors
- **Invalid Repository URLs**: Clear error messages with format examples
- **Private Repository Access**: Informative messages about public repository requirements
- **Code Analysis Failures**: Graceful degradation with manual review options
- **AI Service Outages**: Fallback mechanisms and user notifications

### System Errors
- **Database Connection Issues**: Retry mechanisms with exponential backoff
- **Authentication Failures**: Clear error messages without security information exposure
- **Rate Limit Exceeded**: Automatic throttling and user notifications
- **Network Timeouts**: Graceful handling with retry options

### User Input Errors
- **Malformed Data**: Client-side validation with server-side verification
- **Missing Required Fields**: Clear field-level error indicators
- **File Upload Issues**: Progress indicators and error recovery
- **Session Expiration**: Automatic re-authentication prompts

## Testing Strategy

### Dual Testing Approach

The CodeGate platform requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of user workflows (registration, login, task submission)
- Edge cases in code validation (empty files, syntax errors, large repositories)
- Integration points between Firebase services and external APIs
- Error conditions and boundary cases
- UI component behavior and state management

**Property-Based Tests** focus on:
- Universal properties that hold across all valid inputs
- Comprehensive input coverage through randomization
- Validation of the 16 correctness properties defined above
- System behavior under various load conditions
- Data consistency across different user scenarios

### Property-Based Testing Configuration

**Framework**: Use `test` package with `faker` for Dart/Flutter property-based testing
**Iterations**: Minimum 100 iterations per property test
**Test Tagging**: Each property test must reference its design document property

Example test structure:
```dart
// Feature: codegate-learning-platform, Property 1: User Authentication Round Trip
testWidgets('User authentication round trip property', (WidgetTester tester) async {
  // Generate random valid user data
  // Test registration -> login -> session persistence
  // Verify property holds for all generated inputs
});
```

### Testing Priorities

1. **Critical Path Testing**: Authentication, code validation, progression control
2. **Security Testing**: Data encryption, API permissions, error information exposure
3. **Performance Testing**: Response times, concurrent user handling, AI service integration
4. **Integration Testing**: Firebase services, GitHub API, AI services coordination
5. **User Experience Testing**: UI responsiveness, error message clarity, feedback quality

### Test Data Management

- **Synthetic Data**: Generate realistic but fake user profiles, code repositories, and learning content
- **Mock Services**: Mock external APIs (GitHub, AI services) for consistent testing
- **Test Isolation**: Each test should create and clean up its own data
- **Performance Baselines**: Establish benchmarks for response times and throughput