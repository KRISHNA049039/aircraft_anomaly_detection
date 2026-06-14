# Design Document: Flight Path Anomaly Detection Platform

## Overview

The Flight Path Anomaly Detection Platform is a distributed, microservices-based system designed to ingest high-volume aviation telemetry data from multiple sources, detect anomalies in flight paths during approach and takeoff phases, identify recurring anti-patterns, perform CFD analysis on specific aircraft types, and provide map-based BI visualization. The system is deployed on Kubernetes with Docker containers and integrates AI models for enhanced anomaly classification.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph Data Sources
        ILS[ILS System]
        VOR[VOR/DME]
        XPDR[Transponders/ADS-B]
        FR24[FlightRadar24 API]
    end

    subgraph Ingestion Layer
        KAFKA[Apache Kafka]
        INGEST[Ingestion Service]
    end

    subgraph Processing Layer
        FLINK[Apache Flink / Stream Processing]
        BATCH[Batch Processing Service]
    end

    subgraph Analytics Layer
        ANOMALY[Anomaly Detection Service]
        PATTERN[Anti-Pattern Service]
        AI[AI Model Serving - TensorFlow Serving / Triton]
        CFD[CFD Service - OpenFOAM]
    end

    subgraph Storage Layer
        TSDB[TimescaleDB - Time-Series]
        OBJECT[MinIO / S3 - Object Storage]
        REDIS[Redis - Cache]
        PG[PostgreSQL - Metadata]
    end

    subgraph Visualization Layer
        API[REST/GraphQL API Gateway]
        BI[BI Integration - Grafana/Superset]
        MAP[Map Visualization Service]
    end

    subgraph Infrastructure
        K8S[Kubernetes Cluster]
        PROM[Prometheus + Grafana]
        OTEL[OpenTelemetry Collector]
        VAULT[HashiCorp Vault / K8s Secrets]
    end

    ILS --> INGEST
    VOR --> INGEST
    XPDR --> INGEST
    FR24 --> INGEST
    INGEST --> KAFKA
    KAFKA --> FLINK
    FLINK --> ANOMALY
    FLINK --> TSDB
    ANOMALY --> AI
    ANOMALY --> TSDB
    ANOMALY --> PATTERN
    PATTERN --> PG
    CFD --> OBJECT
    API --> TSDB
    API --> PG
    API --> REDIS
    MAP --> API
    BI --> API
```

### Deployment Architecture

```mermaid
graph TB
    subgraph Kubernetes Cluster
        subgraph Namespace: ingestion
            ING_POD[Ingestion Pods x3]
            KAFKA_POD[Kafka Cluster - 3 brokers]
        end
        subgraph Namespace: processing
            FLINK_POD[Flink JobManager + TaskManagers]
            BATCH_POD[Batch Processing CronJobs]
        end
        subgraph Namespace: analytics
            ANOMALY_POD[Anomaly Detection Pods x3]
            PATTERN_POD[Anti-Pattern Service Pod]
            AI_POD[AI Model Serving Pods x2]
            CFD_POD[CFD Worker Pods - GPU enabled]
        end
        subgraph Namespace: storage
            TSDB_POD[TimescaleDB StatefulSet]
            PG_POD[PostgreSQL StatefulSet]
            REDIS_POD[Redis Cluster]
            MINIO_POD[MinIO StatefulSet]
        end
        subgraph Namespace: visualization
            API_POD[API Gateway Pods x3]
            MAP_POD[Map Service Pods x2]
        end
        subgraph Namespace: observability
            PROM_POD[Prometheus]
            GRAF_POD[Grafana]
            OTEL_POD[OpenTelemetry Collector]
        end
    end
```

## Components and Interfaces

### 1. Ingestion Service

**Technology:** Python (FastAPI) + Kafka Producer

**Responsibilities:**
- Connect to ILS, VOR/DME data feeds via configurable adapters (TCP/UDP socket listeners, serial protocol adapters)
- Decode ADS-B/Mode S transponder data using pyModeS library
- Poll FlightRadar24 API at configurable intervals
- Validate, normalize, and publish data to Kafka topics
- Implement retry logic with exponential backoff on source failures

**Interfaces:**
```
POST /api/v1/ingest/manual       - Manual data upload endpoint
GET  /api/v1/ingest/status       - Ingestion pipeline status
GET  /health                      - Health check
```

**Kafka Topics:**
- `flight.raw.ils` - Raw ILS data
- `flight.raw.vor-dme` - Raw VOR/DME data
- `flight.raw.transponder` - Raw transponder data
- `flight.raw.flightradar24` - FlightRadar24 data

### 2. Stream Processing Service

**Technology:** Apache Flink (Java/Scala)

**Responsibilities:**
- Consume from Kafka raw topics
- Perform data enrichment (correlate aircraft ID across sources)
- Window-based aggregation for flight segments
- Compute derived metrics (rate of descent, lateral deviation rate, speed trend)
- Publish enriched data to processed topics and write to TimescaleDB

**Kafka Topics (output):**
- `flight.processed.segment` - Completed flight segments
- `flight.processed.realtime` - Real-time enriched position data

### 3. Anomaly Detection Service

**Technology:** Python (FastAPI) + NumPy/SciPy + AI Model Client

**Responsibilities:**
- Consume processed flight segments from Kafka
- Apply rule-based anomaly detection (threshold checks on glideslope, localizer, speed)
- Invoke AI model for ML-based anomaly classification
- Score and classify anomalies (type and severity)
- Publish anomaly events and persist to database

**Interfaces:**
```
GET  /api/v1/anomalies                    - Query detected anomalies
GET  /api/v1/anomalies/{flight_id}        - Anomalies for a specific flight
POST /api/v1/anomalies/detect             - Trigger manual detection on a segment
GET  /health                               - Health check
```

**Anomaly Detection Algorithms:**
- Statistical: Z-score on glideslope/localizer deviation time series
- Rule-based: Threshold violations (>1 dot ILS, >10kt speed deviation)
- ML-based: LSTM autoencoder for sequence anomaly detection
- Ensemble: Combine rule + statistical + ML scores with configurable weights

### 4. Anti-Pattern Service

**Technology:** Python (FastAPI) + Pandas + Scikit-learn

**Responsibilities:**
- Aggregate anomaly data across flights (minimum 50 flights per route)
- Cluster anomalies by aircraft type, airport, runway, time-of-day
- Identify recurring patterns (>15% occurrence threshold)
- Generate anti-pattern reports

**Interfaces:**
```
GET  /api/v1/patterns                      - List identified anti-patterns
GET  /api/v1/patterns/{pattern_id}         - Pattern details
POST /api/v1/patterns/analyze              - Trigger pattern analysis
GET  /health                               - Health check
```

### 5. CFD Service

**Technology:** Python (Flask) + OpenFOAM + ParaView (headless)

**Responsibilities:**
- Manage CFD simulation jobs for ATR-72 and Boeing aircraft
- Generate simulation meshes from stored aircraft geometries
- Execute OpenFOAM simulations with parametric inputs
- Post-process results and store coefficients/distributions
- Expose results for correlation with flight anomalies

**Interfaces:**
```
POST /api/v1/cfd/jobs                      - Submit CFD job
GET  /api/v1/cfd/jobs/{job_id}             - Job status and results
GET  /api/v1/cfd/results/{aircraft_type}   - Query stored results
DELETE /api/v1/cfd/jobs/{job_id}           - Cancel job
GET  /health                               - Health check
```

**Supported Aircraft Configurations:**
- ATR-72-600: Clean, flaps 15°, flaps 30° (approach), ground effect
- Boeing 737-800: Clean, flaps 5°/15°/30°/40°, gear down
- Boeing 787-9: Clean, flaps configurations, approach and takeoff

### 6. AI Model Serving

**Technology:** NVIDIA Triton Inference Server / TensorFlow Serving

**Responsibilities:**
- Host trained anomaly classification models (LSTM autoencoder, gradient boosted classifier)
- Serve inference requests with low latency (<100ms p95)
- Support model versioning and A/B testing
- Validate new models against reference dataset before promotion

**Models:**
- `anomaly-classifier-v1`: Multi-class anomaly type classifier
- `anomaly-autoencoder-v1`: LSTM autoencoder for sequence anomaly scoring
- `trajectory-predictor-v1`: Expected trajectory prediction for deviation scoring

### 7. API Gateway

**Technology:** Python (FastAPI) + GraphQL (Strawberry)

**Responsibilities:**
- Unified REST and GraphQL API for all platform data
- Authentication and authorization (JWT-based)
- Rate limiting and request validation
- Aggregate data from multiple backend services

**Key Endpoints:**
```
GET    /api/v1/flights                     - List flights with filters
GET    /api/v1/flights/{id}/track          - GeoJSON flight track
GET    /api/v1/flights/{id}/anomalies      - Flight anomalies
GET    /api/v1/analytics/dashboard         - Dashboard metrics
GET    /api/v1/maps/tracks                 - Map layer data (GeoJSON/MVT)
POST   /graphql                            - GraphQL endpoint
GET    /health                             - Health check
```

### 8. Map Visualization Service

**Technology:** React + Deck.gl / Mapbox GL JS

**Responsibilities:**
- Render flight tracks on interactive map
- Color-code tracks by anomaly status
- Support live tracking with 5-second refresh
- Provide filtering controls (date, aircraft type, airport, anomaly type)
- Flight detail panel on track selection

**Data Format:**
- GeoJSON for flight tracks
- WebSocket for live position updates
- Mapbox Vector Tiles (MVT) for large-scale historical data

## Data Models

### Flight Record
```json
{
  "flight_id": "string (UUID)",
  "aircraft_type": "string (e.g., ATR-72-600, B737-800)",
  "aircraft_registration": "string",
  "callsign": "string",
  "departure_airport": "string (ICAO)",
  "arrival_airport": "string (ICAO)",
  "runway": "string",
  "flight_phase": "enum (APPROACH | TAKEOFF)",
  "start_time": "timestamp",
  "end_time": "timestamp",
  "status": "enum (ACTIVE | COMPLETED | ANOMALOUS)"
}
```

### Flight Data Point
```json
{
  "point_id": "string (UUID)",
  "flight_id": "string (FK)",
  "timestamp": "timestamp (ms precision)",
  "source": "enum (ILS | VOR_DME | TRANSPONDER | FLIGHTRADAR24)",
  "latitude": "float64",
  "longitude": "float64",
  "altitude_ft": "float32",
  "ground_speed_kts": "float32",
  "indicated_airspeed_kts": "float32",
  "heading_deg": "float32",
  "vertical_rate_fpm": "float32",
  "ils_localizer_deviation": "float32 (dots, nullable)",
  "ils_glideslope_deviation": "float32 (dots, nullable)",
  "vor_radial_deg": "float32 (nullable)",
  "vor_distance_nm": "float32 (nullable)"
}
```

### Anomaly Record
```json
{
  "anomaly_id": "string (UUID)",
  "flight_id": "string (FK)",
  "detected_at": "timestamp",
  "anomaly_type": "enum (GLIDESLOPE_DEVIATION | LATERAL_DEVIATION | SPEED_DEVIATION | ALTITUDE_DEVIATION | RATE_OF_CLIMB_DEVIATION)",
  "severity": "enum (LOW | MEDIUM | HIGH)",
  "start_timestamp": "timestamp",
  "end_timestamp": "timestamp",
  "max_deviation_value": "float64",
  "threshold_value": "float64",
  "ml_confidence_score": "float32",
  "model_version": "string",
  "description": "string"
}
```

### Anti-Pattern Record
```json
{
  "pattern_id": "string (UUID)",
  "identified_at": "timestamp",
  "anomaly_type": "string",
  "aircraft_type": "string (nullable)",
  "airport": "string (ICAO, nullable)",
  "runway": "string (nullable)",
  "time_of_day_range": "string (nullable)",
  "occurrence_rate": "float32 (percentage)",
  "total_flights_analyzed": "int",
  "affected_flights_count": "int",
  "contributing_factors": "string[]",
  "status": "enum (NEW | ACKNOWLEDGED | MITIGATED)"
}
```

### CFD Job Record
```json
{
  "job_id": "string (UUID)",
  "aircraft_type": "string",
  "configuration": {
    "airspeed_ms": "float64",
    "angle_of_attack_deg": "float64",
    "flap_angle_deg": "float64",
    "altitude_ft": "float64",
    "temperature_k": "float64",
    "pressure_pa": "float64"
  },
  "status": "enum (QUEUED | RUNNING | COMPLETED | FAILED)",
  "submitted_at": "timestamp",
  "completed_at": "timestamp (nullable)",
  "results": {
    "lift_coefficient": "float64",
    "drag_coefficient": "float64",
    "moment_coefficient": "float64",
    "pressure_distribution_file": "string (object storage path)",
    "flow_visualization_file": "string (object storage path)",
    "separation_points": "object[]"
  }
}
```

### Database Schema (TimescaleDB)

```sql
-- Hypertable for time-series flight data points
CREATE TABLE flight_data_points (
    point_id UUID DEFAULT gen_random_uuid(),
    flight_id UUID NOT NULL,
    timestamp TIMESTAMPTZ NOT NULL,
    source VARCHAR(20) NOT NULL,
    latitude DOUBLE PRECISION NOT NULL,
    longitude DOUBLE PRECISION NOT NULL,
    altitude_ft REAL,
    ground_speed_kts REAL,
    indicated_airspeed_kts REAL,
    heading_deg REAL,
    vertical_rate_fpm REAL,
    ils_localizer_deviation REAL,
    ils_glideslope_deviation REAL,
    vor_radial_deg REAL,
    vor_distance_nm REAL,
    PRIMARY KEY (point_id, timestamp)
);

SELECT create_hypertable('flight_data_points', 'timestamp');

-- PostgreSQL tables for metadata
CREATE TABLE flights (
    flight_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aircraft_type VARCHAR(50) NOT NULL,
    aircraft_registration VARCHAR(20),
    callsign VARCHAR(10),
    departure_airport VARCHAR(4),
    arrival_airport VARCHAR(4),
    runway VARCHAR(10),
    flight_phase VARCHAR(10) NOT NULL,
    start_time TIMESTAMPTZ NOT NULL,
    end_time TIMESTAMPTZ,
    status VARCHAR(20) DEFAULT 'ACTIVE'
);

CREATE TABLE anomalies (
    anomaly_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    flight_id UUID REFERENCES flights(flight_id),
    detected_at TIMESTAMPTZ NOT NULL,
    anomaly_type VARCHAR(30) NOT NULL,
    severity VARCHAR(10) NOT NULL,
    start_timestamp TIMESTAMPTZ NOT NULL,
    end_timestamp TIMESTAMPTZ NOT NULL,
    max_deviation_value DOUBLE PRECISION,
    threshold_value DOUBLE PRECISION,
    ml_confidence_score REAL,
    model_version VARCHAR(50),
    description TEXT
);

CREATE TABLE anti_patterns (
    pattern_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    identified_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    anomaly_type VARCHAR(30) NOT NULL,
    aircraft_type VARCHAR(50),
    airport VARCHAR(4),
    runway VARCHAR(10),
    time_of_day_range VARCHAR(20),
    occurrence_rate REAL NOT NULL,
    total_flights_analyzed INTEGER NOT NULL,
    affected_flights_count INTEGER NOT NULL,
    contributing_factors TEXT[],
    status VARCHAR(20) DEFAULT 'NEW'
);

CREATE TABLE cfd_jobs (
    job_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aircraft_type VARCHAR(50) NOT NULL,
    configuration JSONB NOT NULL,
    status VARCHAR(20) DEFAULT 'QUEUED',
    submitted_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    completed_at TIMESTAMPTZ,
    results JSONB
);
```

## Error Handling

### Error Categories and Strategies

| Category | Strategy | Example |
|----------|----------|---------|
| Data Source Unavailable | Exponential backoff retry (5 attempts), alert after exhaustion | ILS feed disconnection |
| Malformed Data | Quarantine + log + continue | Invalid transponder frame |
| Processing Failure | Dead letter queue + retry | Flink task failure |
| AI Model Timeout | Fallback to rule-based detection, queue for async re-scoring | Triton timeout |
| CFD Job Failure | Mark failed + notify user, retain partial results | OpenFOAM divergence |
| Storage Write Failure | Buffered retry with circuit breaker | TimescaleDB overload |
| API Errors | Standard HTTP error codes, structured error responses | 400/404/500 responses |

### Circuit Breaker Pattern

All inter-service communication uses circuit breakers:
- **Closed**: Normal operation
- **Open**: After 5 consecutive failures, stop calling for 30 seconds
- **Half-Open**: Allow one probe request, close circuit on success

### Dead Letter Queue

Failed messages are routed to dedicated DLQ topics:
- `flight.dlq.ingestion` - Failed ingestion records
- `flight.dlq.processing` - Failed processing records
- `flight.dlq.anomaly` - Failed anomaly detection runs

### Graceful Degradation

- If AI model serving is unavailable: Fall back to rule-based anomaly detection only
- If FlightRadar24 API is unavailable: Continue with direct instrument data sources
- If CFD service is overloaded: Queue jobs, do not block core flight tracking
- If BI/Map service is down: Core data pipeline continues unaffected

## Testing Strategy

### Unit Tests
- **Scope:** Individual functions, data transformations, anomaly detection algorithms
- **Framework:** pytest (Python services), JUnit (Flink jobs)
- **Coverage Target:** 80% code coverage on business logic
- **Focus Areas:**
  - Data normalization and validation logic
  - Anomaly threshold calculations
  - Anti-pattern clustering algorithms
  - API request/response serialization

### Integration Tests
- **Scope:** Service-to-service communication, Kafka message flow, database operations
- **Framework:** pytest + testcontainers (Docker-based test dependencies)
- **Focus Areas:**
  - Ingestion → Kafka → Processing pipeline
  - Anomaly Detection → AI Model invocation
  - API Gateway → Backend services
  - Database read/write correctness

### End-to-End Tests
- **Scope:** Full pipeline from data ingestion to anomaly display on map
- **Framework:** pytest + Selenium (for map UI) + synthetic flight data generators
- **Scenarios:**
  - Normal approach flight (no anomalies expected)
  - Approach with glideslope deviation (anomaly expected)
  - Takeoff with speed deviation (anomaly expected)
  - Multiple concurrent flights processing

### Performance Tests
- **Scope:** Throughput, latency, resource utilization under load
- **Framework:** Locust (API load testing), custom Kafka producer stress tests
- **Targets:**
  - 10,000 data points/second ingestion sustained for 1 hour
  - Anomaly detection latency <5 seconds at p99
  - API response time <200ms at p95 under 100 concurrent users
  - Map rendering with 1,000 simultaneous flight tracks

### CFD Validation Tests
- **Scope:** Mesh generation correctness, solver convergence, coefficient accuracy
- **Method:** Compare results against published wind tunnel data for ATR-72 and Boeing aircraft
- **Acceptance:** Lift/drag coefficients within 5% of reference values

### Model Validation Tests
- **Scope:** AI model accuracy, precision, recall on labeled anomaly datasets
- **Method:** Hold-out test set evaluation before model promotion
- **Acceptance:** F1 score > 0.85 on anomaly classification, AUC-ROC > 0.90 on autoencoder
