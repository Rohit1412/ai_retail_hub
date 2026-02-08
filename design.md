# Design Document: Voice Inventory Management

## Overview

The Voice Inventory Management system is a voice-first application that enables Indian Kirana store owners to manage inventory through natural language commands in 10+ Indian languages. The system architecture follows a client-server model with mobile clients (React Native/Expo) communicating with a Python FastAPI backend. Voice processing leverages AWS Transcribe for speech-to-text and AWS Polly for text-to-speech, while a fine-tuned LLM with LangChain handles natural language understanding and entity extraction.

The design prioritizes low latency (<2 seconds response time), offline resilience, and high accuracy (>95% entity extraction) to support shop owners during busy retail hours. The system handles concurrent voice commands, maintains data consistency, and provides proactive inventory alerts.

## Architecture

### High-Level Architecture

```mermaid
graph TB
 
### System Architecture Diagram

```mermaid
graph TB
    subgraph "Mobile App (React Native + Expo)"
        UI[UI Layer]
        VM[Voice Manager]
        OQ[Offline Queue]
        LC[Local Cache SQLite]
        VF[Visual Feedback]
    end
    
    subgraph "Backend (FastAPI)"
        API[API Gateway]
        VC[Voice Command Service]
        IM[Inventory Manager]
        AS[Alert Service]
        AUTH[Auth Service]
    end
    
    subgraph "AWS Services"
        TR[AWS Transcribe STT]
        PL[AWS Polly TTS]
    end
    
    subgraph "AI/ML"
        LLM[OpenAI API + LangChain]
        EE[Entity Extractor]
    end
    
    subgraph "Data Layer"
        PG[(PostgreSQL)]
        RD[(Redis Cache)]
    end
    
    UI --> VM
    VM --> VF
    VM --> TR
    TR --> VC
    VC --> EE
    EE --> LLM
    LLM --> EE
    EE --> VC
    VC --> IM
    IM --> PG
    IM --> RD
    IM --> AS
    VC --> PL
    PL --> VM
    VM --> UI
    
    VM --> OQ
    OQ --> LC
    OQ --> API
    AUTH --> API
    
```

## Component Specifications

### 1. Voice Command Processor (Mobile)

**Responsibility:** Orchestrate voice input capture, transcription, entity extraction, and response delivery.

**Key Methods:**
- `captureVoiceCommand()` - Records audio from microphone
- `processCommand(audioData)` - Sends to transcription service
- `handleResponse(result)` - Delivers voice/text feedback to user
- `queueOfflineCommand(command)` - Stores command locally when offline

**Technology:** React Native Audio library, AWS Amplify for offline support

**Response Time SLA:** <2 seconds end-to-end

---

### 2. Speech-to-Text Engine (AWS Transcribe)

**Responsibility:** Convert spoken audio to text with high accuracy for Indian languages and retail terminology.

**Configuration:**
- **Languages Supported:** Hindi, Tamil, Telugu, Marathi, Gujarati, Bengali, Kannada, Malayalam, Punjabi, English
- **Custom Vocabulary:** Product names (Tata Salt, Sona Masoori Rice), units (kg, liters, pieces), measurements
- **Accuracy Target:** >95% for vocabulary terms
- **Latency:** <1 second for typical 5-second audio clip

**Integration:**
```python
# Pseudo-code
transcribe_client = boto3.client('transcribe')
response = transcribe_client.start_transcription_job(
    TranscriptionJobName=job_name,
    Media={'MediaFileUri': s3_uri},
    MediaFormat='wav',
    LanguageCode='hi-IN',  # Dynamic based on user language
    VocabularyName='kirana-retail-vocabulary'
)
```

---

### 3. Natural Language Understanding Engine (LangChain + OpenAI)

**Responsibility:** Extract entities and intent from transcribed text in multiple languages.

**Entity Types to Extract:**
- **Product Name** (e.g., "Tata Salt", "Sona Masoori Rice")
- **Quantity** (e.g., "50kg", "5 liters")
- **Unit** (kg, liters, pieces, packets)
- **Price** (e.g., "₹20 per kg")
- **Expiry** (e.g., "6 months", "30 days")
- **Intent** (ADD_STOCK, CHECK_STOCK, REMOVE_STOCK)

**Extraction Accuracy Target:** >95% per entity

**Implementation:**
```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

prompt_template = """
Extract the following entities from the voice command:
- Product Name
- Quantity
- Unit
- Price (if mentioned)
- Expiry (if mentioned)
- Intent (ADD_STOCK, CHECK_STOCK, REMOVE_STOCK)

Command: {command}
Language: {language}

Return as JSON with confidence scores for each entity.
"""

llm = OpenAI(model="gpt-4", temperature=0)
chain = LLMChain(llm=llm, prompt=PromptTemplate(template=prompt_template, input_variables=["command", "language"]))
```

**Confidence Threshold:** If any entity confidence < 80%, request user confirmation

---

### 4. Inventory Manager Service (FastAPI Backend)

**Responsibility:** Core business logic for inventory operations (add, check, remove stock).

**Database Schema:**

```sql
-- Inventory Items Table
CREATE TABLE inventory_items (
    id UUID PRIMARY KEY,
    store_id UUID NOT NULL REFERENCES stores(id),
    product_name VARCHAR(255) NOT NULL,
    quantity DECIMAL(10, 2) NOT NULL,
    unit VARCHAR(50) NOT NULL,
    cost_price DECIMAL(10, 2),
    selling_price DECIMAL(10, 2),
    expiry_date DATE,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(store_id, product_name)
);

-- Inventory Transactions Table (Audit Log)
CREATE TABLE inventory_transactions (
    id UUID PRIMARY KEY,
    inventory_item_id UUID NOT NULL REFERENCES inventory_items(id),
    transaction_type VARCHAR(50) NOT NULL, -- ADD, REMOVE, ADJUST
    quantity_change DECIMAL(10, 2) NOT NULL,
    previous_quantity DECIMAL(10, 2),
    new_quantity DECIMAL(10, 2),
    transaction_timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    user_id UUID NOT NULL REFERENCES users(id),
    notes TEXT
);

-- Sales Velocity Table (for forecasting)
CREATE TABLE sales_velocity (
    id UUID PRIMARY KEY,
    inventory_item_id UUID NOT NULL REFERENCES inventory_items(id),
    date DATE NOT NULL,
    quantity_sold DECIMAL(10, 2),
    UNIQUE(inventory_item_id, date)
);
```

**API Endpoints:**

```python
# Add Stock
POST /api/v1/inventory/add
{
    "product_name": "Tata Salt",
    "quantity": 50,
    "unit": "kg",
    "cost_price": 20,
    "selling_price": 25,
    "expiry_date": "2025-08-09"
}
Response: { "status": "success", "new_stock_level": 150, "message": "Added 50kg Tata Salt" }

# Check Stock
GET /api/v1/inventory/check?product_name=Tata%20Salt
Response: {
    "product_name": "Tata Salt",
    "current_quantity": 150,
    "unit": "kg",
    "days_remaining": 12,
    "status": "healthy"
}

# Remove Stock
POST /api/v1/inventory/remove
{
    "product_name": "Tata Salt",
    "quantity": 5,
    "reason": "sold_to_customer"
}
Response: { "status": "success", "new_stock_level": 145 }
```

**Key Methods:**
- `add_stock(product_name, quantity, unit, price, expiry)` - Validates and adds stock
- `check_stock(product_name)` - Returns current level and days remaining
- `remove_stock(product_name, quantity)` - Validates sufficient stock before removal
- `calculate_days_remaining(product_id)` - Uses sales velocity to estimate days of stock
- `validate_inventory_data(data)` - Ensures data integrity

---

### 5. Alert Generator Service

**Responsibility:** Monitor inventory levels and generate low-stock alerts.

**Alert Logic:**

```python
def check_low_stock_alerts():
    """
    Runs daily (scheduled job via Celery)
    Checks all inventory items for low stock condition
    """
    for item in get_all_inventory_items():
        days_remaining = calculate_days_remaining(item.id)
        if days_remaining < 7:  # Reorder threshold
            create_alert(
                item_id=item.id,
                alert_type="LOW_STOCK",
                recommended_quantity=calculate_reorder_qty(item.id),
                days_remaining=days_remaining
            )

def calculate_reorder_qty(item_id):
    """
    Based on 30-day average sales velocity
    """
    avg_daily_sales = get_average_daily_sales(item_id, days=30)
    return avg_daily_sales * 30  # 30-day supply
```

**Alert Storage:**

```sql
CREATE TABLE alerts (
    id UUID PRIMARY KEY,
    store_id UUID NOT NULL REFERENCES stores(id),
    inventory_item_id UUID NOT NULL REFERENCES inventory_items(id),
    alert_type VARCHAR(50) NOT NULL, -- LOW_STOCK, EXPIRY_WARNING
    severity VARCHAR(20) NOT NULL, -- CRITICAL, WARNING, INFO
    recommended_action TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    acknowledged_at TIMESTAMP,
    acknowledged_by UUID REFERENCES users(id)
);
```

---

### 6. Text-to-Speech Engine (AWS Polly)

**Responsibility:** Convert text responses to natural-sounding speech in user's language.

**Configuration:**
- **Languages:** All 10 supported languages
- **Voice Quality:** Neural voices for natural sound
- **Latency:** <500ms for typical response

**Implementation:**

```python
polly_client = boto3.client('polly')

def generate_voice_response(text, language_code):
    response = polly_client.synthesize_speech(
        Text=text,
        OutputFormat='mp3',
        VoiceId=get_voice_id(language_code),  # e.g., 'Aditi' for Hindi
        Engine='neural'
    )
    return response['AudioStream'].read()
```

---

### 7. Offline Queue & Sync Manager

**Responsibility:** Queue commands when offline and synchronize when connectivity restored.

**Local Storage (SQLite):**

```sql
CREATE TABLE offline_queue (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    command_type VARCHAR(50) NOT NULL,
    command_data JSON NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    synced BOOLEAN DEFAULT FALSE,
    sync_attempts INTEGER DEFAULT 0
);
```

**Sync Logic:**

```python
async def sync_offline_commands():
    """
    Called when connectivity restored
    Processes queued commands in chronological order
    """
    queued_commands = get_unsynced_commands()
    
    for cmd in sorted(queued_commands, key=lambda x: x.created_at):
        try:
            result = await process_command(cmd)
            mark_as_synced(cmd.id)
        except ConflictError as e:
            # Handle conflicts (e.g., product modified multiple times)
            handle_sync_conflict(cmd, e)
        except Exception as e:
            increment_sync_attempts(cmd.id)
            if cmd.sync_attempts > 3:
                mark_as_failed(cmd.id)
```

---

## Data Flow

### Add Stock Command Flow

```
1. User speaks: "DukaanAI, add 50kg Tata Salt, ₹20 per kg, expiry 6 months"
   ↓
2. Voice Manager captures audio (5-10 seconds)
   ↓
3. Audio sent to AWS Transcribe
   ↓
4. Transcribed text: "add 50kg Tata Salt, ₹20 per kg, expiry 6 months"
   ↓
5. LangChain + OpenAI extracts entities:
   {
     "intent": "ADD_STOCK",
     "product_name": "Tata Salt",
     "quantity": 50,
     "unit": "kg",
     "price": 20,
     "expiry": "2025-08-09",
     "confidence": 0.98
   }
   ↓
6. Inventory Manager validates and adds to database
   ↓
7. Alert Service checks if stock now exceeds low-stock threshold
   ↓
8. Response generated: "Added 50kg Tata Salt at ₹20 per kg. New stock: 150kg"
   ↓
9. AWS Polly converts to speech in Hindi
   ↓
10. Voice response played to user
```

---

## Correctness Properties

These properties define the expected behavior of the system and will be validated through property-based testing.

### Property 1: Stock Level Consistency
**Validates: Requirements 1.3, 10.4, 10.5**

For any inventory item, the current stock level must equal the initial stock plus all additions minus all removals.

```
∀ item ∈ inventory_items:
  current_stock_level(item) = initial_stock + Σ(additions) - Σ(removals)
```

**Test Strategy:** Generate random sequences of add/remove operations and verify final stock level matches calculation.

---

### Property 2: Entity Extraction Accuracy
**Validates: Requirements 8.1, 8.2, 8.3, 8.4**

For voice commands containing entities from the custom vocabulary, the NLU engine must extract them with at least 95% accuracy.

```
∀ command ∈ voice_commands:
  IF entity ∈ custom_vocabulary THEN
    extraction_accuracy(entity) ≥ 0.95
```

**Test Strategy:** Generate voice commands with known entities and verify extraction accuracy across all languages.

---

### Property 3: Low Stock Alert Triggering
**Validates: Requirements 4.1, 4.2**

When any inventory item's stock level falls below the reorder threshold (7 days of stock), an alert must be generated.

```
∀ item ∈ inventory_items:
  IF days_remaining(item) < 7 THEN
    ∃ alert ∈ alerts WHERE alert.item_id = item.id AND alert.type = "LOW_STOCK"
```

**Test Strategy:** Simulate sales velocity and verify alerts trigger at correct thresholds.

---

### Property 4: Response Time SLA
**Validates: Requirement 6.1, 6.2, 6.3, 6.4**

All voice commands must receive a response within 2 seconds.

```
∀ command ∈ voice_commands:
  response_time(command) ≤ 2000ms
```

**Test Strategy:** Measure end-to-end latency for various command types and verify SLA compliance.

---

### Property 5: Offline Command Synchronization
**Validates: Requirement 7.1, 7.2, 7.4**

All offline commands must be synchronized to the backend in chronological order when connectivity is restored, with no data loss.

```
∀ offline_commands ∈ queue:
  IF connectivity_restored THEN
    ∀ cmd ∈ offline_commands:
      synced(cmd) = TRUE AND
      sync_order(cmd) = chronological_order(cmd)
```

**Test Strategy:** Simulate offline scenarios with multiple commands and verify sync order and completeness.

---

### Property 6: Multi-Language Support
**Validates: Requirement 5.1, 5.2, 5.3, 5.4**

Voice commands in any supported language must be processed correctly and responses returned in the same language.

```
∀ language ∈ supported_languages:
  ∀ command ∈ voice_commands_in_language:
    transcription_language(command) = language AND
    response_language(response) = language
```

**Test Strategy:** Generate commands in each language and verify transcription and response language matching.

---

### Property 7: Data Integrity Under Concurrent Operations
**Validates: Requirement 10.2, 10.4**

When multiple voice commands are received concurrently, the final inventory state must be consistent regardless of processing order.

```
∀ concurrent_commands ∈ command_set:
  final_stock_level = deterministic_result(concurrent_commands)
```

**Test Strategy:** Generate concurrent add/remove operations and verify final state consistency.

---

## Implementation Phases

### Phase 1: Core Voice Processing (Weeks 1-2)
- [ ] Set up React Native mobile app with audio capture
- [ ] Integrate AWS Transcribe for STT
- [ ] Implement basic entity extraction with LangChain
- [ ] Create FastAPI backend with inventory endpoints
- [ ] Set up PostgreSQL database schema

### Phase 2: Voice Response & Alerts (Weeks 3-4)
- [ ] Integrate AWS Polly for TTS
- [ ] Implement Alert Service with low-stock detection
- [ ] Add voice feedback for all operations
- [ ] Create alert UI components

### Phase 3: Offline Support (Weeks 5-6)
- [ ] Implement SQLite offline queue
- [ ] Build sync manager for offline commands
- [ ] Add conflict resolution logic
- [ ] Test offline scenarios

### Phase 4: Multi-Language & Optimization (Weeks 7-8)
- [ ] Add support for all 10 languages
- [ ] Optimize response times to <2 seconds
- [ ] Implement caching layer (Redis)
- [ ] Performance testing and tuning

---

## Technology Decisions

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| Mobile App | React Native + Expo | Cross-platform, fast development, large community |
| Backend | Python FastAPI | High performance, async support, easy to deploy |
| Database | PostgreSQL | ACID compliance, JSON support, time-series data |
| Cache | Redis | Sub-millisecond latency, session management |
| STT | AWS Transcribe | Multi-language support, custom vocabulary, high accuracy |
| TTS | AWS Polly | Neural voices, natural sound, multi-language |
| NLU | OpenAI API + LangChain | State-of-the-art accuracy, easy integration, multi-language |
| Offline Storage | SQLite | Lightweight, no server required, ACID compliance |

---

## Security Considerations

- **Authentication:** JWT tokens with 24-hour expiry
- **Encryption:** TLS 1.3 for all API communication, AES-256 for sensitive data at rest
- **Data Validation:** All inputs validated server-side before database operations
- **Rate Limiting:** 100 requests per minute per user to prevent abuse
- **Audit Logging:** All inventory operations logged with user ID and timestamp

---

## Performance Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| Voice Command Response Time | <2 seconds | End-to-end latency |
| STT Latency | <1 second | Transcription completion |
| Entity Extraction Accuracy | >95% | Precision on test set |
| Database Query Latency | <100ms | P95 latency |
| Cache Hit Rate | >80% | Redis hit ratio |
| Offline Sync Time | <5 seconds | Per command |
