# Design Document: FarmGuard AI

## Overview

FarmGuard AI is a mobile-first, offline-capable livestock health monitoring system designed for rural farmers in Maharashtra. The system architecture follows a microservices pattern with three primary layers: a Flutter mobile application (frontend), FastAPI microservices (backend), and an AI/ML inference layer powered by AWS SageMaker and EC2 GPU instances.

The design prioritizes offline-first operation, Marathi language support, and low-latency AI inference. The system uses a Feature Fusion approach combining computer vision (CNN models) and NLP analysis to provide comprehensive disease risk assessments. Data persistence spans multiple storage systems: SQLite for local mobile storage, MongoDB for user profiles and marketplace data, Redis for caching, and Amazon Timestream for time-series production data.

Key architectural decisions:
- Offline-first mobile architecture with sync queue management
- Microservices decomposition for independent scaling
- Multi-model AI inference with confidence-based routing
- Hybrid caching strategy (device + Redis) for performance
- Event-driven synchronization with exponential backoff

## Architecture

### System Architecture Diagram

```mermaid
graph TB
    subgraph "Mobile Layer"
        FA[Flutter App]
        SQLite[(SQLite DB)]
        OM[Offline Manager]
        MVA[Marathi Voice Assistant]
    end
    
    subgraph "API Gateway Layer"
        ALB[AWS ALB]
    end
    
    subgraph "Backend Services - EKS"
        DDS[Disease Detection Service]
        UMS[User Management Service]
        MPS[Marketplace Service]
        SCS[Scheme Service]
        VCS[Vet Consultation Service]
        SS[Sync Service]
    end
    
    subgraph "AI/ML Layer"
        SM[SageMaker Endpoints]
        EC2[EC2 GPU Instances]
        FFE[Feature Fusion Engine]
    end
    
    subgraph "Data Layer"
        Mongo[(MongoDB)]
        Redis[(Redis Cache)]
        TS[(Timestream)]
        S3[(S3 Storage)]
    end
    
    FA --> OM
    FA --> MVA
    OM --> SQLite
    FA --> ALB
    ALB --> DDS
    ALB --> UMS
    ALB --> MPS
    ALB --> SCS
    ALB --> VCS
    ALB --> SS
    
    DDS --> FFE
    FFE --> SM
    FFE --> EC2
    
    DDS --> Redis
    UMS --> Mongo
    UMS --> Redis
    MPS --> Mongo
    MPS --> Redis
    SCS --> Mongo
    VCS --> Mongo
    DDS --> TS
    DDS --> S3
    
    SS --> Mongo
    SS --> TS
```

### Deployment Architecture

```mermaid
graph TB
    subgraph "AWS Cloud"
        subgraph "EKS Cluster"
            subgraph "API Pods"
                API1[API Pod 1]
                API2[API Pod 2]
                APIN[API Pod N]
            end
            HPA[Horizontal Pod Autoscaler]
        end
        
        subgraph "AI Infrastructure"
            SM[SageMaker Endpoint]
            EC2G[EC2 GPU Instance Pool]
        end
        
        subgraph "Data Services"
            RDS[MongoDB Atlas]
            ElastiCache[ElastiCache Redis]
            Timestream[Amazon Timestream]
            S3Bucket[S3 Bucket]
        end
        
        ALB[Application Load Balancer]
        CloudWatch[CloudWatch Logs & Metrics]
    end
    
    Mobile[Mobile Devices] --> ALB
    ALB --> API1
    ALB --> API2
    ALB --> APIN
    
    HPA --> API1
    HPA --> API2
    HPA --> APIN
    
    API1 --> SM
    API1 --> EC2G
    API1 --> RDS
    API1 --> ElastiCache
    API1 --> Timestream
    API1 --> S3Bucket
    
    API1 --> CloudWatch
    API2 --> CloudWatch
    APIN --> CloudWatch
```

## Components and Interfaces

### 1. Flutter Mobile Application

**Responsibilities:**
- User interface and interaction management
- Local data persistence and offline queue management
- Image capture and preprocessing
- Voice input/output via Marathi assistant
- Synchronization orchestration

**Key Modules:**

**1.1 Offline Manager**
```dart
class OfflineManager {
  final Database localDb;
  final SyncQueue syncQueue;
  final ConnectivityMonitor connectivityMonitor;
  
  // Add data to sync queue when offline
  Future<void> queueForSync(SyncItem item);
  
  // Process sync queue when connectivity returns
  Future<SyncResult> processSyncQueue();
  
  // Retry failed items with exponential backoff
  Future<void> retryFailedItems();
  
  // Get current connectivity status
  ConnectivityStatus getConnectivityStatus();
}

class SyncQueue {
  // Add item to queue with timestamp and priority
  Future<void> enqueue(SyncItem item);
  
  // Get next batch of items to sync (chronological order)
  Future<List<SyncItem>> getNextBatch(int batchSize);
  
  // Mark item as synced and remove from queue
  Future<void> markSynced(String itemId);
  
  // Mark item as failed and update retry count
  Future<void> markFailed(String itemId, String error);
  
  // Get all pending items count
  Future<int> getPendingCount();
}

class SyncItem {
  String id;
  SyncItemType type; // IMAGE, SYMPTOM, PROFILE, etc.
  Map<String, dynamic> data;
  DateTime timestamp;
  int retryCount;
  SyncStatus status; // PENDING, SYNCING, FAILED, SYNCED
}
```

**1.2 Image Capture Module**
```dart
class ImageCaptureModule {
  final ImagePicker imagePicker;
  final ImageValidator validator;
  final ImageCompressor compressor;
  
  // Capture image with livestock-optimized camera settings
  Future<CapturedImage> captureImage();
  
  // Validate image quality (resolution, brightness, blur)
  Future<ValidationResult> validateImage(CapturedImage image);
  
  // Compress image to max 2MB for upload
  Future<CompressedImage> compressImage(CapturedImage image);
  
  // Store original image locally for 30 days
  Future<void> storeOriginal(CapturedImage image);
}

class ImageValidator {
  // Check minimum resolution (1280x720)
  bool checkResolution(CapturedImage image);
  
  // Check brightness levels (not too dark/bright)
  bool checkBrightness(CapturedImage image);
  
  // Detect blur using Laplacian variance
  bool checkBlur(CapturedImage image);
  
  // Overall validation
  ValidationResult validate(CapturedImage image);
}
```

**1.3 Marathi Voice Assistant**
```dart
class MarathiVoiceAssistant {
  final SpeechRecognizer speechRecognizer;
  final TextToSpeech tts;
  final LanguageModel marathiModel;
  
  // Start recording voice input
  Future<void> startRecording();
  
  // Stop recording and convert to text
  Future<String> stopAndConvert();
  
  // Speak text in Marathi
  Future<void> speak(String text);
  
  // Check if offline models are available
  bool isOfflineCapable();
}
```

**1.4 Local Database Schema (SQLite)**
```sql
-- User profile cache
CREATE TABLE user_profile (
  id TEXT PRIMARY KEY,
  phone_number TEXT NOT NULL,
  name TEXT,
  taluka TEXT,
  livestock_types TEXT, -- JSON array
  last_synced TIMESTAMP
);

-- Sync queue
CREATE TABLE sync_queue (
  id TEXT PRIMARY KEY,
  type TEXT NOT NULL, -- IMAGE, SYMPTOM, PROFILE, etc.
  data TEXT NOT NULL, -- JSON blob
  timestamp TIMESTAMP NOT NULL,
  retry_count INTEGER DEFAULT 0,
  status TEXT DEFAULT 'PENDING',
  error_message TEXT
);

-- Cached risk assessments
CREATE TABLE risk_assessments (
  id TEXT PRIMARY KEY,
  livestock_image_path TEXT,
  symptoms TEXT,
  risk_level TEXT,
  confidence_score REAL,
  advisory TEXT,
  created_at TIMESTAMP,
  synced BOOLEAN DEFAULT 0
);

-- Cached market prices
CREATE TABLE market_prices (
  id TEXT PRIMARY KEY,
  taluka TEXT NOT NULL,
  livestock_type TEXT NOT NULL,
  price REAL,
  updated_at TIMESTAMP
);

-- Cached schemes
CREATE TABLE schemes (
  id TEXT PRIMARY KEY,
  title TEXT NOT NULL,
  description TEXT,
  eligibility TEXT,
  benefits TEXT,
  deadline TIMESTAMP,
  cached_at TIMESTAMP
);
```

### 2. Backend API Services (FastAPI)

**2.1 Disease Detection Service**

**Responsibilities:**
- Orchestrate AI model inference
- Combine image and text analysis via Feature Fusion
- Generate risk assessments
- Cache results in Redis

**API Endpoints:**
```python
from fastapi import FastAPI, UploadFile, File
from pydantic import BaseModel

app = FastAPI()

class SymptomData(BaseModel):
    text: str
    language: str = "marathi"
    livestock_type: str

class RiskAssessment(BaseModel):
    risk_level: str  # LOW, MEDIUM, HIGH
    confidence_score: float  # 0-100
    advisory_treatment: str
    detected_conditions: List[str]
    recommend_vet: bool
    analysis_timestamp: datetime

@app.post("/api/v1/disease-detection/analyze")
async def analyze_livestock(
    image: UploadFile = File(...),
    symptoms: SymptomData = None,
    user_id: str = Header(...)
) -> RiskAssessment:
    """
    Analyze livestock image and symptoms to generate risk assessment.
    Uses Feature Fusion when both image and symptoms provided.
    """
    pass

@app.get("/api/v1/disease-detection/history/{user_id}")
async def get_analysis_history(
    user_id: str,
    limit: int = 20,
    offset: int = 0
) -> List[RiskAssessment]:
    """
    Retrieve historical risk assessments for a user.
    Results cached in Redis for 15 minutes.
    """
    pass
```

**Feature Fusion Engine:**
```python
class FeatureFusionEngine:
    def __init__(self, image_model, nlp_model):
        self.image_model = image_model
        self.nlp_model = nlp_model
        self.fusion_weights = {"image": 0.6, "text": 0.4}
    
    async def analyze(
        self, 
        image: bytes, 
        symptoms: str
    ) -> FusionResult:
        """
        Combine image and text analysis using weighted fusion.
        
        Process:
        1. Run image analysis (CNN model on SageMaker/EC2)
        2. Run symptom analysis (NLP model)
        3. Extract feature vectors from both
        4. Apply weighted fusion
        5. Generate unified risk assessment
        """
        # Parallel execution
        image_result = await self.analyze_image(image)
        text_result = await self.analyze_symptoms(symptoms)
        
        # Feature fusion
        fused_score = (
            image_result.confidence * self.fusion_weights["image"] +
            text_result.confidence * self.fusion_weights["text"]
        )
        
        # Combine detected conditions
        conditions = self.merge_conditions(
            image_result.conditions,
            text_result.conditions
        )
        
        return FusionResult(
            risk_level=self.calculate_risk_level(fused_score),
            confidence_score=fused_score,
            conditions=conditions,
            image_confidence=image_result.confidence,
            text_confidence=text_result.confidence
        )
    
    async def analyze_image(self, image: bytes) -> ImageAnalysisResult:
        """
        Send image to SageMaker endpoint or EC2 GPU instance.
        Returns detected conditions and confidence scores.
        """
        pass
    
    async def analyze_symptoms(self, symptoms: str) -> TextAnalysisResult:
        """
        Analyze symptom text using NLP model.
        Handles Marathi text input.
        """
        pass
```

**2.2 User Management Service**

**API Endpoints:**
```python
class UserProfile(BaseModel):
    id: str
    phone_number: str
    name: str
    taluka: str
    livestock_types: List[str]
    created_at: datetime
    last_login: datetime

class AuthRequest(BaseModel):
    phone_number: str
    otp: str

class AuthResponse(BaseModel):
    access_token: str
    refresh_token: str
    user_profile: UserProfile
    expires_in: int

@app.post("/api/v1/auth/send-otp")
async def send_otp(phone_number: str) -> dict:
    """
    Send OTP to phone number for authentication.
    Rate limited: 5 attempts per 15 minutes.
    """
    pass

@app.post("/api/v1/auth/verify-otp")
async def verify_otp(auth_request: AuthRequest) -> AuthResponse:
    """
    Verify OTP and issue JWT tokens.
    Access token: 24-hour expiration.
    """
    pass

@app.post("/api/v1/auth/refresh")
async def refresh_token(refresh_token: str) -> AuthResponse:
    """
    Refresh access token using refresh token.
    """
    pass

@app.get("/api/v1/users/{user_id}")
async def get_user_profile(user_id: str) -> UserProfile:
    """
    Get user profile from MongoDB.
    Cached in Redis for 15 minutes.
    """
    pass

@app.put("/api/v1/users/{user_id}")
async def update_user_profile(
    user_id: str,
    profile: UserProfile
) -> UserProfile:
    """
    Update user profile in MongoDB.
    Invalidates Redis cache.
    """
    pass
```

**2.3 Marketplace Service**

**API Endpoints:**
```python
class MarketPrice(BaseModel):
    taluka: str
    livestock_type: str
    price: float
    unit: str
    updated_at: datetime
    source: str

class LivestockListing(BaseModel):
    id: str
    seller_id: str
    livestock_type: str
    age_months: int
    price: float
    location: str
    taluka: str
    images: List[str]
    description: str
    status: str  # ACTIVE, SOLD, EXPIRED
    created_at: datetime

@app.get("/api/v1/marketplace/prices")
async def get_market_prices(
    taluka: str = None,
    livestock_type: str = None
) -> List[MarketPrice]:
    """
    Get taluka-wise market prices.
    Updated daily from government sources.
    Cached in Redis for 24 hours.
    """
    pass

@app.get("/api/v1/marketplace/listings")
async def get_listings(
    taluka: str = None,
    livestock_type: str = None,
    limit: int = 20,
    offset: int = 0
) -> List[LivestockListing]:
    """
    Get Digital Pashu Mela listings filtered by taluka.
    """
    pass

@app.post("/api/v1/marketplace/listings")
async def create_listing(
    listing: LivestockListing,
    user_id: str = Header(...)
) -> LivestockListing:
    """
    Create new livestock listing.
    Stores in MongoDB.
    """
    pass
```

**2.4 Scheme Service**

**API Endpoints:**
```python
class GovernmentScheme(BaseModel):
    id: str
    title: str
    description: str
    eligibility_criteria: List[str]
    benefits: str
    application_process: str
    deadline: datetime
    livestock_types: List[str]
    target_categories: List[str]
    official_link: str
    updated_at: datetime

@app.get("/api/v1/schemes/search")
async def search_schemes(
    query: str = None,
    livestock_type: str = None,
    category: str = None
) -> List[GovernmentScheme]:
    """
    Search government schemes by keywords, livestock type, or category.
    Results in Marathi.
    Cached in Redis.
    """
    pass

@app.get("/api/v1/schemes/{scheme_id}")
async def get_scheme_details(scheme_id: str) -> GovernmentScheme:
    """
    Get detailed scheme information.
    """
    pass
```

**2.5 Vet Consultation Service**

**API Endpoints:**
```python
class Veterinarian(BaseModel):
    id: str
    name: str
    specialization: str
    taluka: str
    available: bool
    rating: float
    consultation_fee: float

class ConsultationRequest(BaseModel):
    user_id: str
    vet_id: str
    consultation_type: str  # VIDEO, AUDIO
    risk_assessment_id: str
    livestock_images: List[str]
    symptoms: str
    scheduled_time: datetime

class ConsultationSession(BaseModel):
    id: str
    request: ConsultationRequest
    status: str  # SCHEDULED, IN_PROGRESS, COMPLETED, CANCELLED
    call_link: str
    notes: str
    started_at: datetime
    ended_at: datetime

@app.get("/api/v1/vets/available")
async def get_available_vets(taluka: str = None) -> List[Veterinarian]:
    """
    Get list of available veterinarians.
    """
    pass

@app.post("/api/v1/consultations")
async def create_consultation(
    request: ConsultationRequest
) -> ConsultationSession:
    """
    Schedule or initiate emergency consultation.
    Sends notifications to both parties.
    """
    pass

@app.get("/api/v1/consultations/{consultation_id}")
async def get_consultation(consultation_id: str) -> ConsultationSession:
    """
    Get consultation details and call link.
    """
    pass

@app.put("/api/v1/consultations/{consultation_id}/notes")
async def update_consultation_notes(
    consultation_id: str,
    notes: str
) -> ConsultationSession:
    """
    Update consultation notes (vet only).
    Stores in MongoDB.
    """
    pass
```

**2.6 Sync Service**

**API Endpoints:**
```python
class SyncBatch(BaseModel):
    items: List[SyncItem]
    user_id: str
    device_id: str

class SyncResponse(BaseModel):
    successful: List[str]  # Item IDs
    failed: List[dict]  # {item_id, error}
    timestamp: datetime

@app.post("/api/v1/sync/batch")
async def sync_batch(batch: SyncBatch) -> SyncResponse:
    """
    Process batch of sync items from offline queue.
    Validates and persists to appropriate storage.
    Returns success/failure status for each item.
    """
    pass

@app.get("/api/v1/sync/status/{user_id}")
async def get_sync_status(user_id: str) -> dict:
    """
    Get synchronization status for user.
    Returns last sync time and pending items count.
    """
    pass
```

### 3. AI/ML Infrastructure

**3.1 Model Deployment Architecture**

```python
class ModelInferenceRouter:
    """
    Routes inference requests to appropriate compute resource
    based on load and latency requirements.
    """
    def __init__(self):
        self.sagemaker_endpoint = SageMakerEndpoint("farmguard-cnn-v1")
        self.ec2_pool = EC2GPUPool(min_instances=2, max_instances=10)
        self.load_balancer = InferenceLoadBalancer()
    
    async def route_inference(
        self, 
        image: bytes,
        priority: str = "normal"
    ) -> InferenceResult:
        """
        Route to SageMaker for normal priority.
        Route to EC2 GPU pool for high priority or when SageMaker busy.
        """
        if priority == "high" or self.sagemaker_endpoint.is_busy():
            return await self.ec2_pool.infer(image)
        else:
            return await self.sagemaker_endpoint.infer(image)
```

**3.2 CNN Model Architecture**

The disease detection CNN model follows a transfer learning approach:

- Base: ResNet50 or EfficientNet-B3 pretrained on ImageNet
- Custom classification head for livestock disease categories
- Input: 224x224 RGB images
- Output: Probability distribution over disease classes + confidence score
- Training data: Livestock disease image dataset (augmented)

**3.3 NLP Model for Symptom Analysis**

- Model: Multilingual BERT fine-tuned on Marathi veterinary text
- Input: Symptom description text (Marathi or English)
- Output: Extracted symptom entities and disease probability scores
- Handles code-mixing (Marathi-English)

## Data Models

### MongoDB Collections

**users collection:**
```javascript
{
  _id: ObjectId,
  phone_number: String (indexed, unique),
  name: String,
  taluka: String,
  livestock_types: [String],
  created_at: ISODate,
  last_login: ISODate,
  device_ids: [String],
  preferences: {
    language: String,
    notifications_enabled: Boolean
  }
}
```

**risk_assessments collection:**
```javascript
{
  _id: ObjectId,
  user_id: ObjectId (indexed),
  livestock_image_s3_key: String,
  symptoms_text: String,
  risk_level: String, // LOW, MEDIUM, HIGH
  confidence_score: Number, // 0-100
  advisory_treatment: String,
  detected_conditions: [String],
  recommend_vet: Boolean,
  image_analysis: {
    confidence: Number,
    conditions: [String],
    model_version: String
  },
  text_analysis: {
    confidence: Number,
    conditions: [String],
    model_version: String
  },
  created_at: ISODate (indexed),
  synced_from_offline: Boolean
}
```

**marketplace_listings collection:**
```javascript
{
  _id: ObjectId,
  seller_id: ObjectId (indexed),
  livestock_type: String (indexed),
  age_months: Number,
  price: Number,
  location: String,
  taluka: String (indexed),
  images_s3_keys: [String],
  description: String,
  status: String, // ACTIVE, SOLD, EXPIRED
  created_at: ISODate (indexed),
  updated_at: ISODate,
  views_count: Number,
  contact_requests: Number
}
```

**schemes collection:**
```javascript
{
  _id: ObjectId,
  title: String,
  description: String,
  eligibility_criteria: [String],
  benefits: String,
  application_process: String,
  deadline: ISODate (indexed),
  livestock_types: [String] (indexed),
  target_categories: [String],
  official_link: String,
  updated_at: ISODate,
  source: String
}
```

**consultations collection:**
```javascript
{
  _id: ObjectId,
  user_id: ObjectId (indexed),
  vet_id: ObjectId (indexed),
  consultation_type: String, // VIDEO, AUDIO
  risk_assessment_id: ObjectId,
  livestock_images_s3_keys: [String],
  symptoms: String,
  scheduled_time: ISODate,
  status: String, // SCHEDULED, IN_PROGRESS, COMPLETED, CANCELLED
  call_link: String,
  notes: String,
  started_at: ISODate,
  ended_at: ISODate,
  created_at: ISODate (indexed)
}
```

### Amazon Timestream Schema

**livestock_health_metrics table:**
```
Dimensions:
- user_id (String)
- livestock_id (String)
- livestock_type (String)

Measures:
- risk_score (Double)
- confidence_score (Double)
- analysis_count (Bigint)
- time (Timestamp)

Retention: 30 days in memory, 1 year in magnetic store
```

### Redis Cache Keys

```
# User profile cache
user:profile:{user_id} -> JSON (TTL: 15 minutes)

# Market prices cache
market:prices:{taluka}:{livestock_type} -> JSON (TTL: 24 hours)

# Scheme search results cache
schemes:search:{query_hash} -> JSON (TTL: 1 hour)

# Risk assessment cache
risk:assessment:{assessment_id} -> JSON (TTL: 15 minutes)

# Available vets cache
vets:available:{taluka} -> JSON (TTL: 5 minutes)

# Rate limiting
ratelimit:login:{phone_number} -> Counter (TTL: 15 minutes)
```

### S3 Bucket Structure

```
farmguard-data/
├── livestock-images/
│   ├── {user_id}/
│   │   ├── {timestamp}_{image_id}.jpg
│   │   └── thumbnails/
│   │       └── {timestamp}_{image_id}_thumb.jpg
├── marketplace-images/
│   ├── {listing_id}/
│   │   ├── image_1.jpg
│   │   └── image_2.jpg
└── ml-models/
    ├── cnn-disease-detection-v1/
    └── nlp-symptom-analysis-v1/
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

