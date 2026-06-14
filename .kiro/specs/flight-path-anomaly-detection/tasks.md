# Implementation Plan

- [ ] 1. Set up project structure and shared infrastructure code
  - [ ] 1.1 Create monorepo directory structure with service directories, shared libraries, and deployment manifests
    - Create top-level directories: `services/`, `shared/`, `deploy/`, `models/`, `cfd/`, `frontend/`
    - Create service subdirectories: `ingestion/`, `processing/`, `anomaly-detection/`, `anti-pattern/`, `cfd-service/`, `api-gateway/`, `map-service/`
    - Add shared Python package with common models, utilities, and configuration helpers
    - _Requirements: 8.1, 8.5_

  - [ ] 1.2 Implement shared data models and schemas
    - Write Python dataclasses/Pydantic models for Flight, FlightDataPoint, Anomaly, AntiPattern, CFDJob
    - Implement Avro/JSON schema definitions for Kafka message serialization
    - Create database migration scripts (Alembic) for PostgreSQL and TimescaleDB schemas
    - _Requirements: 2.3, 3.5, 4.2_

  - [ ] 1.3 Create Docker base images and service Dockerfiles
    - Write base Dockerfile for Python services (FastAPI, dependencies)
    - Write Dockerfile for Flink job (Java/Scala)
    - Write Dockerfile for CFD service (OpenFOAM)
    - Write Dockerfile for frontend (Node.js build + nginx)
    - Create docker-compose.yml for local development
    - _Requirements: 8.1_

- [ ] 2. Implement the Ingestion Service
  - [ ] 2.1 Create FastAPI application skeleton with health check and configuration
    - Set up FastAPI app with structured logging, OpenTelemetry instrumentation, and Prometheus metrics
    - Implement `/health` endpoint and readiness/liveness probes
    - Load configuration from environment variables (Kafka brokers, source endpoints, API keys)
    - _Requirements: 8.1, 9.1, 9.2, 9.3_

  - [ ] 2.2 Implement data source adapters for ILS, VOR/DME, and transponder feeds
    - Write TCP/UDP socket listener adapter for ILS data (localizer deviation, glideslope deviation, marker beacons)
    - Write adapter for VOR/DME data ingestion (radial, distance)
    - Write ADS-B/Mode S decoder using pyModeS library for transponder data
    - Implement data normalization to common FlightDataPoint schema
    - _Requirements: 1.1, 1.2, 1.3_

  - [ ] 2.3 Implement FlightRadar24 API client
    - Write async HTTP client for FlightRadar24 API with configurable polling intervals
    - Implement response parsing and transformation to FlightDataPoint schema
    - Add rate limiting and error handling for API quota management
    - _Requirements: 1.4_

  - [ ] 2.4 Implement Kafka producer with retry and error handling
    - Write Kafka producer publishing to raw data topics (flight.raw.ils, flight.raw.vor-dme, flight.raw.transponder, flight.raw.flightradar24)
    - Implement exponential backoff retry logic (up to 5 attempts) on source connection failures
    - Implement alerting on retry exhaustion
    - Add dead letter queue routing for malformed records
    - _Requirements: 1.5, 2.2, 2.4_

  - [ ]* 2.5 Write unit tests for ingestion service
    - Test data normalization logic for each source type
    - Test retry and error handling behavior
    - Test FlightRadar24 API response parsing
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5_

- [ ] 3. Implement the Stream Processing Service (Apache Flink)
  - [ ] 3.1 Set up Flink job project with Kafka source/sink connectors
    - Create Flink job project (Java/Scala) with Kafka consumer for raw topics
    - Configure deserialization schemas for each raw data topic
    - Set up Flink sink to TimescaleDB via JDBC connector
    - _Requirements: 2.1, 2.2_

  - [ ] 3.2 Implement data enrichment and correlation logic
    - Write aircraft ID correlation function (match transponder, ILS, VOR/DME data to same flight)
    - Implement flight phase detection (approach vs. takeoff based on altitude profile and airport proximity)
    - Compute derived metrics: rate of descent, lateral deviation rate, speed trend, distance to threshold
    - _Requirements: 1.2, 2.3_

  - [ ] 3.3 Implement windowed flight segment aggregation
    - Define tumbling/session windows for flight segment completion
    - Aggregate data points into flight segments with start/end timestamps
    - Publish completed segments to `flight.processed.segment` topic
    - Publish real-time enriched data to `flight.processed.realtime` topic
    - Maintain per-aircraft ordering guarantees
    - _Requirements: 2.1, 2.3, 3.1_

  - [ ]* 3.4 Write integration tests for Flink pipeline
    - Test data enrichment with mock multi-source data
    - Test segment windowing and ordering guarantees
    - Test derived metric calculations
    - _Requirements: 2.1, 2.3_

- [ ] 4. Implement the Anomaly Detection Service
  - [ ] 4.1 Create FastAPI application with Kafka consumer for processed segments
    - Set up service with structured logging, metrics, and tracing
    - Implement Kafka consumer for `flight.processed.segment` topic
    - Wire up anomaly detection pipeline triggered on segment arrival
    - _Requirements: 3.1, 9.1, 9.2, 9.3_

  - [ ] 4.2 Implement rule-based anomaly detection algorithms
    - Write glideslope deviation detector (threshold: >1 dot)
    - Write localizer deviation detector (threshold: >1 dot)
    - Write speed deviation detector (threshold: >10 knots from reference speed by aircraft type)
    - Write altitude and rate-of-climb deviation detectors
    - Implement anomaly classification by type and severity scoring
    - _Requirements: 3.2, 3.3, 3.4, 3.5_

  - [ ] 4.3 Implement statistical anomaly detection (Z-score based)
    - Write Z-score calculator for glideslope and localizer deviation time series
    - Implement sliding baseline statistics computation per route/aircraft type
    - Combine statistical scores with rule-based results
    - _Requirements: 3.1, 3.2, 3.3_

  - [ ] 4.4 Implement AI model client for ML-based anomaly classification
    - Write gRPC client for Triton Inference Server / TensorFlow Serving
    - Implement input preprocessing (feature extraction from flight segment data)
    - Parse model output and integrate ML confidence score into anomaly record
    - Implement fallback to rule-based detection when model service is unavailable
    - _Requirements: 6.2, 3.5_

  - [ ] 4.5 Implement anomaly persistence and API endpoints
    - Write anomaly records to PostgreSQL with all classification metadata
    - Expose REST endpoints: GET /anomalies, GET /anomalies/{flight_id}, POST /anomalies/detect
    - Publish anomaly events to Kafka topic for downstream consumers
    - _Requirements: 3.1, 3.5_

  - [ ]* 4.6 Write unit tests for anomaly detection algorithms
    - Test threshold detection with synthetic flight segments (normal and anomalous)
    - Test severity classification logic
    - Test fallback behavior when AI model is unavailable
    - _Requirements: 3.2, 3.3, 3.4, 3.5_

- [ ] 5. Implement the Anti-Pattern Service
  - [ ] 5.1 Create FastAPI application with anomaly aggregation logic
    - Set up service skeleton with database connection to PostgreSQL
    - Implement scheduled analysis job (triggered when 50+ flights accumulated per route)
    - _Requirements: 4.1, 9.1_

  - [ ] 5.2 Implement anti-pattern identification algorithms
    - Write anomaly grouping by aircraft type, airport, runway, and time-of-day
    - Implement occurrence rate calculation (anomaly count / total flights per group)
    - Write pattern detection logic with configurable threshold (default: 15%)
    - Generate anti-pattern reports with contributing factors
    - _Requirements: 4.2, 4.3_

  - [ ] 5.3 Implement anti-pattern API endpoints
    - Expose REST endpoints: GET /patterns, GET /patterns/{id}, POST /patterns/analyze
    - Store pattern records in PostgreSQL
    - _Requirements: 4.1, 4.2, 4.3_

  - [ ]* 5.4 Write unit tests for pattern identification
    - Test grouping and threshold logic with synthetic anomaly datasets
    - Test report generation
    - _Requirements: 4.2, 4.3_

- [ ] 6. Implement the CFD Service
  - [ ] 6.1 Create Flask application with job management
    - Set up Flask app with job queue (Celery + Redis)
    - Implement job submission, status tracking, and cancellation endpoints
    - Store job metadata in PostgreSQL
    - _Requirements: 5.2_

  - [ ] 6.2 Implement OpenFOAM integration for mesh generation and simulation
    - Write mesh generation scripts for ATR-72-600 geometry (clean, flaps 15°, flaps 30°)
    - Write mesh generation scripts for Boeing 737-800 geometry (multiple flap configurations)
    - Create parametric OpenFOAM case templates (boundary conditions from input parameters)
    - Implement simulation execution wrapper with progress monitoring
    - _Requirements: 5.1, 5.2_

  - [ ] 6.3 Implement post-processing and results storage
    - Write result extraction scripts (lift/drag/moment coefficients, pressure distribution)
    - Implement flow separation point detection
    - Store results and visualization files in MinIO/S3 object storage
    - Associate results with aircraft type and flight conditions
    - _Requirements: 5.3, 5.4_

  - [ ] 6.4 Implement CFD-anomaly correlation endpoint
    - Write endpoint to query CFD results relevant to observed flight conditions during anomalies
    - Enable lookup by aircraft type + flight condition parameters
    - _Requirements: 5.4_

  - [ ]* 6.5 Write validation tests for CFD pipeline
    - Test mesh generation produces valid OpenFOAM meshes
    - Test solver convergence on known test cases
    - _Requirements: 5.1, 5.2, 5.3_

- [ ] 7. Implement AI Model Serving Infrastructure
  - [ ] 7.1 Set up Triton Inference Server configuration
    - Write model repository structure for Triton
    - Create model configuration files for anomaly classifier, autoencoder, and trajectory predictor
    - Implement model versioning directory structure
    - _Requirements: 6.1, 6.3_

  - [ ] 7.2 Implement model validation and deployment pipeline
    - Write model validation script (evaluate against reference dataset, compute F1 and AUC-ROC)
    - Implement A/B routing logic (traffic split between model versions)
    - Write deployment script for promoting validated models
    - _Requirements: 6.3, 6.4_

  - [ ] 7.3 Create training pipeline scaffolding
    - Write data extraction scripts (pull labeled anomaly data from PostgreSQL/TimescaleDB)
    - Create LSTM autoencoder training script (PyTorch/TensorFlow)
    - Create gradient-boosted classifier training script (XGBoost/LightGBM)
    - Implement model export to Triton-compatible format
    - _Requirements: 6.1, 6.2_

  - [ ]* 7.4 Write tests for model serving and validation
    - Test model loading and inference with sample inputs
    - Test validation pipeline with mock model outputs
    - _Requirements: 6.3, 6.4_

- [ ] 8. Implement the API Gateway
  - [ ] 8.1 Create FastAPI application with REST and GraphQL endpoints
    - Set up FastAPI with Strawberry GraphQL integration
    - Implement JWT authentication and authorization middleware
    - Add rate limiting middleware
    - _Requirements: 7.1, 9.1_

  - [ ] 8.2 Implement flight data query endpoints
    - Write GET /flights endpoint with filtering (date, aircraft type, airport, status)
    - Write GET /flights/{id}/track endpoint returning GeoJSON flight track
    - Write GET /flights/{id}/anomalies endpoint
    - Implement Redis caching for frequently accessed flight data
    - _Requirements: 7.1, 7.3, 7.4_

  - [ ] 8.3 Implement map data and analytics endpoints
    - Write GET /maps/tracks endpoint returning GeoJSON/MVT for map layers
    - Write GET /analytics/dashboard endpoint with aggregated metrics
    - Implement WebSocket endpoint for live flight position streaming
    - _Requirements: 7.2, 7.5_

  - [ ] 8.4 Implement GraphQL schema and resolvers
    - Define GraphQL types for flights, anomalies, patterns, and CFD results
    - Write resolvers with data loader pattern for N+1 query prevention
    - _Requirements: 7.1, 7.3_

  - [ ]* 8.5 Write integration tests for API Gateway
    - Test authentication flow
    - Test data query endpoints with seeded data
    - Test WebSocket live data streaming
    - _Requirements: 7.1, 7.2, 7.3_

- [ ] 9. Implement the Map Visualization Frontend
  - [ ] 9.1 Create React application with map component
    - Set up React app with TypeScript, Deck.gl and Mapbox GL JS
    - Implement base map with airport markers and runway overlays
    - _Requirements: 7.2_

  - [ ] 9.2 Implement flight track rendering with anomaly color coding
    - Write flight track layer using GeoJSON line rendering
    - Implement color-coding by anomaly status (green=normal, yellow=low, orange=medium, red=high)
    - Add flight track selection interaction with detail panel display
    - _Requirements: 7.2, 7.3_

  - [ ] 9.3 Implement filtering controls and live tracking
    - Build filter panel (date range, aircraft type, airport, runway, anomaly type)
    - Implement WebSocket connection for live position updates (5-second refresh)
    - Add real-time track animation
    - _Requirements: 7.4, 7.5_

  - [ ] 9.4 Implement flight detail panel and BI dashboard integration
    - Write flight detail component (metadata, anomaly timeline, CFD correlation link)
    - Create embeddable dashboard panels compatible with Grafana/Superset iframe embedding
    - _Requirements: 7.1, 7.3_

  - [ ]* 9.5 Write component tests for map frontend
    - Test filter state management
    - Test flight track data transformation
    - _Requirements: 7.2, 7.4_

- [ ] 10. Implement Kubernetes deployment and observability
  - [ ] 10.1 Create Helm charts for all service components
    - Write Helm chart with templates for each service deployment, service, HPA, and ingress
    - Define values.yaml with configurable replicas, resource limits, and environment variables
    - Implement ConfigMaps for application config and Secrets references for credentials
    - Create namespace definitions (ingestion, processing, analytics, storage, visualization, observability)
    - _Requirements: 8.2, 8.5_

  - [ ] 10.2 Implement health checks and auto-scaling configuration
    - Add liveness and readiness probe definitions to all deployment templates
    - Configure Horizontal Pod Autoscaler for processing and API services (CPU/memory thresholds)
    - Write PodDisruptionBudgets for high-availability services
    - _Requirements: 8.3, 8.4_

  - [ ] 10.3 Implement observability stack deployment
    - Write Helm values/configs for Prometheus (scrape configs for all services)
    - Configure Grafana dashboards (ingestion rate, processing latency, anomaly counts, error rates)
    - Deploy OpenTelemetry Collector with trace export configuration
    - Implement alerting rules (error rate >1% over 5-minute window)
    - _Requirements: 9.1, 9.2, 9.3, 9.4_

  - [ ] 10.4 Create CI/CD pipeline configuration
    - Write GitHub Actions / GitLab CI pipeline for building and pushing Docker images
    - Implement automated Helm deployment to staging environment
    - Add integration test stage in pipeline
    - _Requirements: 8.1, 8.2_

  - [ ]* 10.5 Write infrastructure tests
    - Test Helm chart rendering with different value overrides
    - Validate Kubernetes manifest correctness with kubeval/kubeconform
    - _Requirements: 8.2, 8.3_
