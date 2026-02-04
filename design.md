# PragatiLearn - System Design Document

## Table of Contents
1. [Design Overview](#design-overview)
2. [System Design](#system-design)
3. [UI/UX Design](#uiux-design)
4. [Database Design](#database-design)
5. [API Design](#api-design)
6. [AI/ML Design](#aiml-design)
7. [Security Design](#security-design)
8. [Performance Design](#performance-design)

## Design Overview

### Design Philosophy
PragatiLearn follows a **human-centered design** approach with emphasis on:
- **Accessibility First**: Designed for diverse Indian users across languages, devices, and connectivity levels
- **Agentic Intelligence**: Proactive AI that guides rather than reacts
- **Cultural Sensitivity**: Respects regional learning preferences and cultural contexts
- **Simplicity**: Complex AI capabilities hidden behind intuitive interfaces

### Design Principles
1. **Inclusive Design**: Support for 22+ Indian languages and low-resource environments
2. **Proactive Guidance**: AI initiates learning interventions without user prompts
3. **Contextual Adaptation**: Interface adapts to user's learning style and progress
4. **Offline-First**: Core features work without continuous internet connectivity
5. **Progressive Enhancement**: Advanced features unlock as user engagement increases

## System Design

### 1. Microservices Architecture

```mermaid
graph TB
    subgraph "Frontend Services"
        WA[WhatsApp Interface Service]
        MA[Mobile App Service]
        WP[Web Portal Service]
    end
    
    subgraph "Core Business Services"
        AGS[AI Guru Service]
        LPS[Learning Path Service]
        CMS[Content Management Service]
        ATS[Assessment & Testing Service]
        UMS[User Management Service]
        NTS[Notification Service]
    end
    
    subgraph "AI/ML Services"
        AOS[Agent Orchestration Service]
        MLS[Multilingual Service]
        VIS[Vision Processing Service]
        ANA[Analytics Service]
    end
    
    subgraph "Data Services"
        VDS[Vector Database Service]
        CDS[Cache Data Service]
        FDS[File Data Service]
        SDS[Structured Data Service]
    end
    
    subgraph "External Integration Services"
        BHS[Bhashini Service]
        WBS[WhatsApp Business Service]
        SMS[SMS Service]
        EMS[Email Service]
    end
```

### 2. Service Communication Design

#### Synchronous Communication
- **REST APIs**: For real-time user interactions
- **GraphQL**: For complex data queries from mobile apps
- **gRPC**: For high-performance inter-service communication

#### Asynchronous Communication
- **Amazon SQS**: For task queuing and background processing
- **Amazon SNS**: For event notifications and pub/sub messaging
- **Amazon EventBridge**: For event-driven architecture

#### Communication Patterns
```mermaid
sequenceDiagram
    participant U as User
    participant AG as API Gateway
    participant AGS as AI Guru Service
    participant AOS as Agent Orchestration
    participant MLS as Multilingual Service
    participant VDS as Vector DB Service
    
    U->>AG: Ask question in Hindi
    AG->>AGS: Process learning query
    AGS->>MLS: Translate to English
    MLS->>AGS: Return translation
    AGS->>VDS: Search relevant content
    VDS->>AGS: Return content vectors
    AGS->>AOS: Generate personalized response
    AOS->>AGS: Return AI response
    AGS->>MLS: Translate back to Hindi
    MLS->>AGS: Return Hindi response
    AGS->>AG: Send response
    AG->>U: Display answer in Hindi
```

### 3. Data Flow Design

#### Real-time Data Flow
```mermaid
graph LR
    subgraph "Input Sources"
        UI[User Interactions]
        ST[Study Sessions]
        TA[Test Attempts]
        SC[Scanned Content]
    end
    
    subgraph "Processing Pipeline"
        DP[Data Processor]
        RT[Real-time Analytics]
        AI[AI Processing]
        ML[ML Inference]
    end
    
    subgraph "Storage & Cache"
        RDS[PostgreSQL]
        VDB[Vector DB]
        CACHE[Redis Cache]
        S3[File Storage]
    end
    
    subgraph "Output Systems"
        DASH[Analytics Dashboard]
        NOTIF[Notifications]
        REC[Recommendations]
        INTER[Interventions]
    end
    
    UI --> DP
    ST --> DP
    TA --> DP
    SC --> DP
    
    DP --> RT
    DP --> AI
    RT --> ML
    AI --> ML
    
    ML --> RDS
    ML --> VDB
    ML --> CACHE
    ML --> S3
    
    ML --> DASH
    ML --> NOTIF
    ML --> REC
    ML --> INTER
```

## UI/UX Design

### 1. Design System

#### Color Palette
```css
/* Primary Colors - Inspired by Indian heritage */
--primary-saffron: #FF9933;      /* Saffron - Energy & Learning */
--primary-white: #FFFFFF;        /* White - Purity & Knowledge */
--primary-green: #138808;        /* Green - Growth & Progress */

/* Secondary Colors */
--secondary-blue: #1E88E5;       /* Trust & Reliability */
--secondary-purple: #7B1FA2;     /* Wisdom & Intelligence */
--secondary-orange: #F57C00;     /* Enthusiasm & Creativity */

/* Neutral Colors */
--neutral-dark: #212121;         /* Text Primary */
--neutral-medium: #757575;       /* Text Secondary */
--neutral-light: #F5F5F5;        /* Background */
--neutral-border: #E0E0E0;       /* Borders */

/* Status Colors */
--success-green: #4CAF50;        /* Success States */
--warning-amber: #FF9800;        /* Warning States */
--error-red: #F44336;            /* Error States */
--info-blue: #2196F3;            /* Information */
```

#### Typography
```css
/* Font Families */
--font-primary: 'Noto Sans', 'Roboto', sans-serif;
--font-devanagari: 'Noto Sans Devanagari', serif;
--font-tamil: 'Noto Sans Tamil', serif;
--font-bengali: 'Noto Sans Bengali', serif;

/* Font Sizes */
--text-xs: 12px;     /* Captions */
--text-sm: 14px;     /* Body Small */
--text-base: 16px;   /* Body */
--text-lg: 18px;     /* Body Large */
--text-xl: 20px;     /* Heading 4 */
--text-2xl: 24px;    /* Heading 3 */
--text-3xl: 30px;    /* Heading 2 */
--text-4xl: 36px;    /* Heading 1 */

/* Font Weights */
--font-light: 300;
--font-normal: 400;
--font-medium: 500;
--font-semibold: 600;
--font-bold: 700;
```

### 2. Mobile App Design

#### Navigation Structure
```mermaid
graph TB
    subgraph "Main Navigation"
        HOME[🏠 Home/Dashboard]
        LEARN[📚 Learning Path]
        TEST[📝 Tests & Practice]
        SCAN[📷 Scan-to-Sutra]
        PROGRESS[📊 Progress]
        PROFILE[👤 Profile]
    end
    
    subgraph "Home Features"
        GURU[🤖 AI Guru Chat]
        TODAY[📅 Today's Plan]
        STREAK[🔥 Learning Streak]
        NOTIF[🔔 Notifications]
    end
    
    subgraph "Learning Features"
        TOPICS[📖 Topic Explorer]
        MISSIONS[🎯 Remediation Missions]
        VIDEOS[🎥 Video Lessons]
        NOTES[📝 Smart Notes]
    end
    
    HOME --> GURU
    HOME --> TODAY
    HOME --> STREAK
    HOME --> NOTIF
    
    LEARN --> TOPICS
    LEARN --> MISSIONS
    LEARN --> VIDEOS
    LEARN --> NOTES
```

#### Screen Wireframes

##### Home Dashboard
```
┌─────────────────────────────────────┐
│ ☰  PragatiLearn        🔔 🌐 👤    │
├─────────────────────────────────────┤
│                                     │
│ 🤖 AI Guru Says:                   │
│ ┌─────────────────────────────────┐ │
│ │ "आज आपको Algebra में practice   │ │
│ │  की जरूरत है। चलिए शुरू करते हैं!" │ │
│ └─────────────────────────────────┘ │
│                                     │
│ 📅 Today's Learning Plan            │
│ ┌─────────────────────────────────┐ │
│ │ ✅ Math: Quadratic Equations    │ │
│ │ 🔄 Physics: Motion Laws         │ │
│ │ ⏳ Chemistry: Periodic Table    │ │
│ └─────────────────────────────────┘ │
│                                     │
│ 🔥 Learning Streak: 15 days        │
│ 📊 Weekly Progress: 78%             │
│                                     │
│ Quick Actions:                      │
│ [📚 Continue Learning] [📝 Take Test] │
│ [📷 Scan Notes] [💬 Ask Guru]       │
└─────────────────────────────────────┘
```

##### AI Guru Chat Interface
```
┌─────────────────────────────────────┐
│ ← AI Guru Chat              🌐 ⚙️  │
├─────────────────────────────────────┤
│                                     │
│ 🤖 Guru: आपका Math test score कम    │
│    आया है। Quadratic equations में   │
│    problem है। Practice करें?        │
│    [Yes] [Later] [Explain More]     │
│                                     │
│ 👤 You: Haan, explain karo          │
│                                     │
│ 🤖 Guru: चलिए step-by-step समझते हैं │
│    [📊 Visual] [🎵 Audio] [📝 Notes] │
│                                     │
│ ┌─────────────────────────────────┐ │
│ │ ax² + bx + c = 0                │ │
│ │                                 │ │
│ │ Formula: x = (-b ± √(b²-4ac))/2a│ │
│ └─────────────────────────────────┘ │
│                                     │
│ [🎤 Voice] [📷 Scan] [Type message] │
└─────────────────────────────────────┘
```

### 3. WhatsApp Interface Design

#### Conversation Flow
```mermaid
graph TB
    START[User sends "Hi"] --> WELCOME[Welcome Message + Language Selection]
    WELCOME --> LANG[Language Preference Set]
    LANG --> MENU[Main Menu Options]
    
    MENU --> LEARN[📚 Start Learning]
    MENU --> TEST[📝 Take Test]
    MENU --> SCAN[📷 Scan Notes]
    MENU --> HELP[❓ Get Help]
    
    LEARN --> TOPIC[Select Topic/Subject]
    TOPIC --> CONTENT[AI-Generated Content]
    CONTENT --> PRACTICE[Practice Questions]
    
    TEST --> TESTTYPE[Select Test Type]
    TESTTYPE --> QUESTIONS[Adaptive Questions]
    QUESTIONS --> RESULTS[Results & Analysis]
    
    SCAN --> UPLOAD[Upload Image]
    UPLOAD --> PROCESS[AI Processing]
    PROCESS --> EXPLAIN[Simplified Explanation]
```

#### WhatsApp Message Templates
```
🤖 PragatiLearn AI Guru

नमस्ते! मैं आपका AI Guru हूँ। 

आज आपके लिए:
📚 Math में Quadratic Equations
📝 Physics Mock Test (JEE Pattern)
🎯 3 Remediation Missions

क्या करना चाहेंगे?
1️⃣ Learning शुरू करें
2️⃣ Test लें  
3️⃣ Notes scan करें
4️⃣ Progress देखें

Reply करें: 1, 2, 3, या 4
```

### 4. Responsive Web Design

#### Breakpoints
```css
/* Mobile First Approach */
--mobile: 320px;      /* Small phones */
--mobile-lg: 480px;   /* Large phones */
--tablet: 768px;      /* Tablets */
--desktop: 1024px;    /* Small desktops */
--desktop-lg: 1440px; /* Large desktops */
```

#### Grid System
```css
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 16px;
}

.grid {
  display: grid;
  gap: 24px;
}

.grid-cols-1 { grid-template-columns: 1fr; }
.grid-cols-2 { grid-template-columns: repeat(2, 1fr); }
.grid-cols-3 { grid-template-columns: repeat(3, 1fr); }
.grid-cols-4 { grid-template-columns: repeat(4, 1fr); }

@media (max-width: 768px) {
  .grid-cols-2,
  .grid-cols-3,
  .grid-cols-4 {
    grid-template-columns: 1fr;
  }
}
```

## Database Design

### 1. Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ USER_PROFILES : has
    USERS ||--o{ LEARNING_SESSIONS : participates
    USERS ||--o{ TEST_ATTEMPTS : takes
    USERS ||--o{ PROGRESS_TRACKING : tracks
    
    USER_PROFILES ||--o{ LEARNING_PREFERENCES : has
    USER_PROFILES ||--o{ LANGUAGE_PREFERENCES : has
    
    SUBJECTS ||--o{ TOPICS : contains
    TOPICS ||--o{ SUBTOPICS : contains
    SUBTOPICS ||--o{ CONTENT_ITEMS : has
    
    CONTENT_ITEMS ||--o{ QUESTIONS : contains
    QUESTIONS ||--o{ QUESTION_ATTEMPTS : attempted
    
    LEARNING_SESSIONS ||--o{ SESSION_ACTIVITIES : contains
    TEST_ATTEMPTS ||--o{ QUESTION_ATTEMPTS : includes
    
    AI_INTERVENTIONS ||--o{ REMEDIATION_MISSIONS : generates
    REMEDIATION_MISSIONS ||--o{ MISSION_ACTIVITIES : contains
    
    USERS {
        uuid user_id PK
        string email UK
        string phone_number UK
        string password_hash
        enum status
        timestamp created_at
        timestamp updated_at
    }
    
    USER_PROFILES {
        uuid profile_id PK
        uuid user_id FK
        string full_name
        date date_of_birth
        enum grade_level
        json exam_targets
        string preferred_language
        json learning_style
        timestamp created_at
        timestamp updated_at
    }
    
    SUBJECTS {
        uuid subject_id PK
        string name
        string code
        text description
        json metadata
        boolean is_active
        timestamp created_at
    }
    
    TOPICS {
        uuid topic_id PK
        uuid subject_id FK
        string name
        text description
        integer difficulty_level
        json prerequisites
        json learning_objectives
        timestamp created_at
    }
    
    CONTENT_ITEMS {
        uuid content_id PK
        uuid topic_id FK
        enum content_type
        json content_data
        json multilingual_content
        integer difficulty_level
        json tags
        timestamp created_at
    }
    
    LEARNING_SESSIONS {
        uuid session_id PK
        uuid user_id FK
        uuid topic_id FK
        timestamp start_time
        timestamp end_time
        integer duration_minutes
        json performance_metrics
        enum session_type
    }
    
    TEST_ATTEMPTS {
        uuid attempt_id PK
        uuid user_id FK
        uuid test_id FK
        timestamp start_time
        timestamp end_time
        integer total_questions
        integer correct_answers
        decimal score_percentage
        json detailed_analysis
    }
    
    AI_INTERVENTIONS {
        uuid intervention_id PK
        uuid user_id FK
        enum intervention_type
        json trigger_conditions
        json intervention_data
        timestamp created_at
        enum status
    }
    
    PROGRESS_TRACKING {
        uuid progress_id PK
        uuid user_id FK
        uuid topic_id FK
        decimal mastery_level
        integer time_spent_minutes
        json performance_history
        timestamp last_updated
    }
```

### 2. Database Schema Design

#### Core Tables

```sql
-- Users table
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE,
    phone_number VARCHAR(20) UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    status user_status_enum DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- User profiles table
CREATE TABLE user_profiles (
    profile_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(user_id) ON DELETE CASCADE,
    full_name VARCHAR(255) NOT NULL,
    date_of_birth DATE,
    grade_level grade_enum,
    exam_targets JSONB,
    preferred_language VARCHAR(10) DEFAULT 'hi',
    learning_style JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Subjects table
CREATE TABLE subjects (
    subject_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    code VARCHAR(50) UNIQUE NOT NULL,
    description TEXT,
    metadata JSONB,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Topics table
CREATE TABLE topics (
    topic_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subject_id UUID REFERENCES subjects(subject_id),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    difficulty_level INTEGER CHECK (difficulty_level BETWEEN 1 AND 10),
    prerequisites JSONB,
    learning_objectives JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Content items table
CREATE TABLE content_items (
    content_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    topic_id UUID REFERENCES topics(topic_id),
    content_type content_type_enum NOT NULL,
    content_data JSONB NOT NULL,
    multilingual_content JSONB,
    difficulty_level INTEGER CHECK (difficulty_level BETWEEN 1 AND 10),
    tags JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Performance Tables

```sql
-- Learning sessions table
CREATE TABLE learning_sessions (
    session_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(user_id),
    topic_id UUID REFERENCES topics(topic_id),
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP,
    duration_minutes INTEGER,
    performance_metrics JSONB,
    session_type session_type_enum DEFAULT 'study',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Test attempts table
CREATE TABLE test_attempts (
    attempt_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(user_id),
    test_id UUID NOT NULL,
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP,
    total_questions INTEGER,
    correct_answers INTEGER,
    score_percentage DECIMAL(5,2),
    detailed_analysis JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Progress tracking table
CREATE TABLE progress_tracking (
    progress_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(user_id),
    topic_id UUID REFERENCES topics(topic_id),
    mastery_level DECIMAL(5,2) CHECK (mastery_level BETWEEN 0 AND 100),
    time_spent_minutes INTEGER DEFAULT 0,
    performance_history JSONB,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, topic_id)
);
```

### 3. Vector Database Design (Pinecone)

#### Vector Schema
```python
# Content embeddings schema
content_vector_schema = {
    "id": "content_id",
    "values": [768],  # Embedding dimensions
    "metadata": {
        "content_type": "text|image|video|audio",
        "subject": "math|physics|chemistry|biology",
        "topic": "topic_name",
        "difficulty_level": 1-10,
        "language": "en|hi|ta|bn|...",
        "exam_type": "jee|gate|cat|board",
        "grade_level": "10|11|12",
        "keywords": ["keyword1", "keyword2"],
        "created_at": "timestamp"
    }
}

# User interaction embeddings schema
interaction_vector_schema = {
    "id": "interaction_id",
    "values": [768],
    "metadata": {
        "user_id": "uuid",
        "interaction_type": "question|answer|search|scan",
        "performance_score": 0.0-1.0,
        "time_spent": "seconds",
        "success_rate": 0.0-1.0,
        "created_at": "timestamp"
    }
}
```

## API Design

### 1. RESTful API Structure

#### Base URL Structure
```
Production: https://api.pragatilearn.com/v1
Staging: https://staging-api.pragatilearn.com/v1
Development: https://dev-api.pragatilearn.com/v1
```

#### Authentication
```http
# JWT Token Authentication
Authorization: Bearer <jwt_token>

# API Key for external integrations
X-API-Key: <api_key>
```

### 2. Core API Endpoints

#### User Management APIs
```yaml
# User Registration
POST /auth/register
Content-Type: application/json
{
  "email": "student@example.com",
  "phone_number": "+919876543210",
  "password": "secure_password",
  "full_name": "राहुल शर्मा",
  "grade_level": "12",
  "preferred_language": "hi",
  "exam_targets": ["jee", "board"]
}

# User Login
POST /auth/login
Content-Type: application/json
{
  "email": "student@example.com",
  "password": "secure_password"
}

# Get User Profile
GET /users/profile
Authorization: Bearer <token>

# Update User Profile
PUT /users/profile
Authorization: Bearer <token>
Content-Type: application/json
{
  "learning_style": {
    "visual": 0.7,
    "auditory": 0.5,
    "kinesthetic": 0.3
  },
  "study_hours_per_day": 4,
  "weak_subjects": ["physics", "chemistry"]
}
```

#### AI Guru APIs
```yaml
# Chat with AI Guru
POST /ai-guru/chat
Authorization: Bearer <token>
Content-Type: application/json
{
  "message": "मुझे quadratic equations समझ नहीं आ रहे",
  "language": "hi",
  "context": {
    "current_topic": "algebra",
    "recent_performance": 0.65
  }
}

# Get Proactive Interventions
GET /ai-guru/interventions
Authorization: Bearer <token>
Query Parameters:
  - type: remediation|motivation|practice
  - limit: 10

# Generate Remediation Mission
POST /ai-guru/remediation-mission
Authorization: Bearer <token>
Content-Type: application/json
{
  "weak_topics": ["quadratic_equations", "trigonometry"],
  "target_exam": "jee",
  "difficulty_preference": "medium",
  "time_available": 60
}
```

#### Learning Content APIs
```yaml
# Get Learning Path
GET /learning/path
Authorization: Bearer <token>
Query Parameters:
  - subject: math|physics|chemistry|biology
  - exam_type: jee|gate|cat|board
  - personalized: true

# Get Topic Content
GET /learning/topics/{topic_id}/content
Authorization: Bearer <token>
Query Parameters:
  - language: hi|en|ta|bn
  - content_type: text|video|audio|interactive
  - difficulty: 1-10

# Search Content
GET /learning/search
Authorization: Bearer <token>
Query Parameters:
  - q: search query
  - language: hi|en|ta|bn
  - subject: math|physics|chemistry|biology
  - limit: 20
```

#### Assessment APIs
```yaml
# Generate Adaptive Test
POST /assessments/generate
Authorization: Bearer <token>
Content-Type: application/json
{
  "exam_type": "jee",
  "subjects": ["math", "physics"],
  "duration_minutes": 180,
  "difficulty_adaptation": true,
  "focus_areas": ["weak_topics"]
}

# Submit Test Attempt
POST /assessments/attempts
Authorization: Bearer <token>
Content-Type: application/json
{
  "test_id": "uuid",
  "answers": [
    {
      "question_id": "uuid",
      "selected_option": "A",
      "time_spent": 120,
      "confidence_level": 0.8
    }
  ]
}

# Get Test Results
GET /assessments/attempts/{attempt_id}/results
Authorization: Bearer <token>
```

#### Scan-to-Sutra APIs
```yaml
# Upload and Process Image
POST /scan-to-sutra/process
Authorization: Bearer <token>
Content-Type: multipart/form-data
{
  "image": <file>,
  "language": "hi",
  "processing_type": "explain|solve|summarize"
}

# Get Processing Status
GET /scan-to-sutra/status/{job_id}
Authorization: Bearer <token>

# Get Processed Content
GET /scan-to-sutra/results/{job_id}
Authorization: Bearer <token>
```

### 3. GraphQL Schema

```graphql
type User {
  id: ID!
  email: String!
  profile: UserProfile!
  learningPath: LearningPath!
  progress: [Progress!]!
  interventions: [AIIntervention!]!
}

type UserProfile {
  fullName: String!
  gradeLevel: GradeLevel!
  examTargets: [ExamType!]!
  preferredLanguage: Language!
  learningStyle: LearningStyle!
}

type LearningPath {
  id: ID!
  subjects: [Subject!]!
  currentTopic: Topic
  completionPercentage: Float!
  estimatedCompletionDate: DateTime!
}

type AIIntervention {
  id: ID!
  type: InterventionType!
  message: String!
  language: Language!
  priority: Priority!
  createdAt: DateTime!
  actionRequired: Boolean!
}

type Query {
  me: User!
  learningPath(examType: ExamType!): LearningPath!
  topicContent(topicId: ID!, language: Language!): [ContentItem!]!
  searchContent(query: String!, filters: ContentFilters): [ContentItem!]!
  aiGuruChat(message: String!, language: Language!): AIResponse!
}

type Mutation {
  updateProfile(input: ProfileUpdateInput!): UserProfile!
  startLearningSession(topicId: ID!): LearningSession!
  submitTestAttempt(input: TestAttemptInput!): TestResult!
  processScanToSutra(image: Upload!, language: Language!): ScanResult!
}
```

## AI/ML Design

### 1. Agentic AI Architecture

#### Agent Hierarchy
```mermaid
graph TB
    subgraph "Master AI Guru Agent"
        MGA[Master Guru Agent]
        SP[Strategic Planner]
        DM[Decision Manager]
        EM[Execution Monitor]
    end
    
    subgraph "Specialized Agents"
        LA[Learning Agent]
        AA[Assessment Agent]
        CA[Content Agent]
        IA[Intervention Agent]
        MA[Multilingual Agent]
    end
    
    subgraph "Task Agents"
        QGA[Question Generation Agent]
        EA[Explanation Agent]
        PA[Progress Analysis Agent]
        RA[Recommendation Agent]
    end
    
    MGA --> SP
    SP --> DM
    DM --> EM
    
    MGA --> LA
    MGA --> AA
    MGA --> CA
    MGA --> IA
    MGA --> MA
    
    LA --> QGA
    CA --> EA
    AA --> PA
    IA --> RA
```

#### Agent Communication Protocol
```python
class AgentMessage:
    def __init__(self):
        self.id: str = generate_uuid()
        self.sender_agent: str = ""
        self.receiver_agent: str = ""
        self.message_type: str = ""  # request, response, notification
        self.payload: dict = {}
        self.priority: int = 1  # 1-5, 5 being highest
        self.timestamp: datetime = datetime.now()
        self.correlation_id: str = ""  # For request-response tracking

class AgentCapability:
    def __init__(self):
        self.name: str = ""
        self.description: str = ""
        self.input_schema: dict = {}
        self.output_schema: dict = {}
        self.dependencies: List[str] = []
        self.performance_metrics: dict = {}
```

### 2. Machine Learning Models

#### Model Architecture
```python
# Student Performance Prediction Model
class StudentPerformanceModel:
    def __init__(self):
        self.model_type = "transformer"
        self.input_features = [
            "learning_history",
            "test_scores",
            "time_spent",
            "interaction_patterns",
            "content_engagement",
            "demographic_data"
        ]
        self.output_predictions = [
            "next_topic_performance",
            "exam_readiness_score",
            "optimal_study_time",
            "intervention_triggers"
        ]

# Content Recommendation Model
class ContentRecommendationModel:
    def __init__(self):
        self.model_type = "collaborative_filtering + content_based"
        self.embedding_dim = 768
        self.user_features = ["learning_style", "performance_history", "preferences"]
        self.content_features = ["difficulty", "topic", "format", "language"]
        self.interaction_features = ["engagement_time", "completion_rate", "rating"]

# Multilingual Understanding Model
class MultilingualModel:
    def __init__(self):
        self.base_model = "mBERT"  # Multilingual BERT
        self.supported_languages = [
            "hi", "en", "ta", "te", "bn", "gu", "mr", "kn", 
            "ml", "pa", "or", "as", "ur", "ne", "si", "my"
        ]
        self.tasks = ["translation", "understanding", "generation"]
```

### 3. Vector Database Design

#### Embedding Strategy
```python
class ContentEmbedding:
    def __init__(self):
        self.text_embedder = "sentence-transformers/all-MiniLM-L6-v2"
        self.multimodal_embedder = "CLIP"
        self.dimension = 768
        
    def embed_content(self, content):
        # Text content
        if content.type == "text":
            return self.text_embedder.encode(content.text)
        
        # Image content
        elif content.type == "image":
            return self.multimodal_embedder.encode_image(content.image)
        
        # Combined content
        elif content.type == "multimodal":
            text_emb = self.text_embedder.encode(content.text)
            image_emb = self.multimodal_embedder.encode_image(content.image)
            return np.concatenate([text_emb, image_emb])

class SemanticSearch:
    def __init__(self):
        self.index_name = "pragatilearn-content"
        self.similarity_threshold = 0.7
        
    def search(self, query_embedding, filters=None, top_k=10):
        return pinecone_client.query(
            index=self.index_name,
            vector=query_embedding,
            filter=filters,
            top_k=top_k,
            include_metadata=True
        )
```

## Security Design

### 1. Authentication & Authorization

#### JWT Token Structure
```json
{
  "header": {
    "alg": "RS256",
    "typ": "JWT",
    "kid": "key-id"
  },
  "payload": {
    "sub": "user-uuid",
    "iss": "pragatilearn.com",
    "aud": "pragatilearn-api",
    "exp": 1640995200,
    "iat": 1640908800,
    "roles": ["student"],
    "permissions": ["read:profile", "write:progress"],
    "user_context": {
      "grade_level": "12",
      "exam_targets": ["jee"],
      "preferred_language": "hi"
    }
  }
}
```

#### Role-Based Access Control (RBAC)
```yaml
roles:
  student:
    permissions:
      - read:own_profile
      - write:own_progress
      - read:content
      - write:test_attempts
      - read:ai_interactions
  
  teacher:
    permissions:
      - read:student_progress
      - write:content
      - read:analytics
      - manage:assessments
  
  admin:
    permissions:
      - manage:users
      - manage:content
      - read:system_analytics
      - manage:ai_models

permission_matrix:
  endpoints:
    "/users/profile":
      GET: [student:own, teacher:students, admin:all]
      PUT: [student:own, admin:all]
    
    "/learning/content":
      GET: [student, teacher, admin]
      POST: [teacher, admin]
    
    "/ai-guru/chat":
      POST: [student, teacher]
```

### 2. Data Protection

#### Encryption Strategy
```python
class DataEncryption:
    def __init__(self):
        self.encryption_key = os.getenv("ENCRYPTION_KEY")
        self.algorithm = "AES-256-GCM"
        
    def encrypt_pii(self, data):
        """Encrypt Personally Identifiable Information"""
        cipher = AES.new(self.encryption_key, AES.MODE_GCM)
        ciphertext, tag = cipher.encrypt_and_digest(data.encode())
        return {
            "ciphertext": base64.b64encode(ciphertext).decode(),
            "tag": base64.b64encode(tag).decode(),
            "nonce": base64.b64encode(cipher.nonce).decode()
        }
    
    def decrypt_pii(self, encrypted_data):
        """Decrypt PII data"""
        cipher = AES.new(
            self.encryption_key, 
            AES.MODE_GCM, 
            nonce=base64.b64decode(encrypted_data["nonce"])
        )
        plaintext = cipher.decrypt_and_verify(
            base64.b64decode(encrypted_data["ciphertext"]),
            base64.b64decode(encrypted_data["tag"])
        )
        return plaintext.decode()

# Data classification
class DataClassification:
    PUBLIC = "public"           # Marketing content, public announcements
    INTERNAL = "internal"       # Learning content, question banks
    CONFIDENTIAL = "confidential"  # User profiles, performance data
    RESTRICTED = "restricted"   # Payment info, authentication data
```

### 3. API Security

#### Rate Limiting
```python
class RateLimiter:
    def __init__(self):
        self.limits = {
            "ai_guru_chat": {"requests": 100, "window": 3600},  # 100/hour
            "content_search": {"requests": 1000, "window": 3600},  # 1000/hour
            "test_generation": {"requests": 10, "window": 3600},   # 10/hour
            "scan_to_sutra": {"requests": 50, "window": 3600}     # 50/hour
        }
    
    def check_limit(self, user_id, endpoint):
        key = f"rate_limit:{user_id}:{endpoint}"
        current_count = redis_client.get(key) or 0
        
        if int(current_count) >= self.limits[endpoint]["requests"]:
            raise RateLimitExceeded()
        
        redis_client.incr(key)
        redis_client.expire(key, self.limits[endpoint]["window"])
```

#### Input Validation
```python
from marshmallow import Schema, fields, validate

class ChatMessageSchema(Schema):
    message = fields.Str(
        required=True,
        validate=validate.Length(min=1, max=1000),
        sanitize=True
    )
    language = fields.Str(
        required=True,
        validate=validate.OneOf([
            "hi", "en", "ta", "te", "bn", "gu", "mr", "kn",
            "ml", "pa", "or", "as", "ur", "ne", "si", "my"
        ])
    )
    context = fields.Dict(missing={})

class TestAttemptSchema(Schema):
    test_id = fields.UUID(required=True)
    answers = fields.List(
        fields.Dict(),
        validate=validate.Length(min=1, max=200)
    )
    start_time = fields.DateTime(required=True)
    end_time = fields.DateTime(required=True)
```

## Performance Design

### 1. Caching Strategy

#### Multi-Level Caching
```python
class CacheManager:
    def __init__(self):
        self.l1_cache = {}  # In-memory cache
        self.l2_cache = redis_client  # Redis cache
        self.l3_cache = memcached_client  # Memcached
        
    def get(self, key):
        # L1 Cache (In-memory)
        if key in self.l1_cache:
            return self.l1_cache[key]
        
        # L2 Cache (Redis)
        value = self.l2_cache.get(key)
        if value:
            self.l1_cache[key] = value
            return value
        
        # L3 Cache (Memcached)
        value = self.l3_cache.get(key)
        if value:
            self.l2_cache.setex(key, 3600, value)
            self.l1_cache[key] = value
            return value
        
        return None

# Cache configuration
cache_config = {
    "user_profiles": {"ttl": 3600, "level": "L2"},
    "learning_content": {"ttl": 7200, "level": "L3"},
    "ai_responses": {"ttl": 1800, "level": "L2"},
    "test_questions": {"ttl": 86400, "level": "L3"},
    "vector_embeddings": {"ttl": 604800, "level": "L3"}
}
```

### 2. Database Optimization

#### Indexing Strategy
```sql
-- User-related indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_phone ON users(phone_number);
CREATE INDEX idx_user_profiles_user_id ON user_profiles(user_id);

-- Content-related indexes
CREATE INDEX idx_content_topic_difficulty ON content_items(topic_id, difficulty_level);
CREATE INDEX idx_content_type_language ON content_items(content_type, (multilingual_content->>'language'));

-- Performance-related indexes
CREATE INDEX idx_learning_sessions_user_topic ON learning_sessions(user_id, topic_id);
CREATE INDEX idx_test_attempts_user_date ON test_attempts(user_id, created_at DESC);
CREATE INDEX idx_progress_user_topic ON progress_tracking(user_id, topic_id);

-- Composite indexes for common queries
CREATE INDEX idx_content_search ON content_items 
USING GIN ((content_data->>'text'), tags);

CREATE INDEX idx_user_performance ON test_attempts(user_id, score_percentage DESC, created_at DESC);
```

#### Query Optimization
```sql
-- Optimized query for personalized content recommendation
WITH user_performance AS (
    SELECT 
        topic_id,
        AVG(score_percentage) as avg_score,
        COUNT(*) as attempt_count
    FROM test_attempts ta
    JOIN questions q ON q.question_id = ANY(ta.question_ids)
    WHERE ta.user_id = $1
    AND ta.created_at > NOW() - INTERVAL '30 days'
    GROUP BY topic_id
),
weak_topics AS (
    SELECT topic_id
    FROM user_performance
    WHERE avg_score < 70 OR attempt_count < 3
)
SELECT DISTINCT ci.*
FROM content_items ci
JOIN weak_topics wt ON ci.topic_id = wt.topic_id
WHERE ci.difficulty_level BETWEEN $2 AND $3
AND ci.multilingual_content->>'language' = $4
ORDER BY ci.difficulty_level ASC
LIMIT 20;
```

### 3. Scalability Design

#### Auto-scaling Configuration
```yaml
# Kubernetes HPA configuration
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: pragatilearn-api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: pragatilearn-api
  minReplicas: 3
  maxReplicas: 100
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  - type: Pods
    pods:
      metric:
        name: requests_per_second
      target:
        type: AverageValue
        averageValue: "100"
```

#### Load Balancing Strategy
```nginx
upstream pragatilearn_api {
    least_conn;
    server api-1.pragatilearn.com:8080 weight=3;
    server api-2.pragatilearn.com:8080 weight=3;
    server api-3.pragatilearn.com:8080 weight=2;
    server api-4.pragatilearn.com:8080 weight=2;
}

server {
    listen 443 ssl http2;
    server_name api.pragatilearn.com;
    
    location /ai-guru/ {
        proxy_pass http://pragatilearn_api;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_connect_timeout 30s;
        proxy_send_timeout 30s;
        proxy_read_timeout 30s;
    }
    
    location /learning/ {
        proxy_pass http://pragatilearn_api;
        proxy_cache content_cache;
        proxy_cache_valid 200 1h;
        proxy_cache_key "$scheme$request_method$host$request_uri";
    }
}
```

This comprehensive design document provides detailed specifications for building PragatiLearn's agentic AI-powered learning platform, covering all aspects from system architecture to performance optimization.