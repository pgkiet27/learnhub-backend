# LearnHub Backend

Backend of **LearnHub**, an AI-powered online learning platform (graduation thesis). Microservices architecture:
7 Spring Boot services (Java 25) + 1 AI service (Python/FastAPI), communicating over internal REST and RabbitMQ,
with every request from the frontend going through an API Gateway.

```
Frontend (Next.js) ──► API Gateway :8080 ──► identity / user / course / enrollment / payment / assessment / ai
                                                     │             ▲
                                     RabbitMQ (learnhub.events)    │ internal REST (/api/v1/internal/**)
                                                     ▼             │
                                          notification-service ────┘
```

## Services

| Service | Port | Database | Responsibility |
|---|---|---|---|
| `api-gateway` | 8080 | — | Verifies JWT, sets `X-User-Id`/`X-User-Role`, routes to services, CORS |
| `identity-service` | 8081 | identity_db (5433) | Sign-in via AWS Cognito, issues LearnHub JWTs, records sign-in activity |
| `user-service` | 8082 | user_db (5434) | Profiles, wishlist, notification settings, support tickets |
| `course-service` | 8083 | course_db (5435) | Courses, lessons, Q&A, reviews, coupons, course review, S3 uploads |
| `enrollment-service` | 8084 | enrollment_db (5436) | Enrollments, progress, nightly **dropout risk (churn) scoring job** |
| `payment-service` | 8085 | payment_db (5437) | Stripe payments, webhooks, revenue sharing, refunds |
| `notification-service` | 8086 | — | Sends study reminder emails to students with high dropout risk |
| `assessment-service` | 8087 | assessment_db (5439) | Multiple-choice quizzes, automatic grading, attempt history |
| `ai-service` (Python) | 8000 | ai_db + pgvector (5438) | RAG chatbot, lesson summaries, churn prediction (scikit-learn) |

`common` is the shared library (`ApiResponse` DTO, exceptions, RabbitMQ events, gateway authentication filter).

### AI feature: Student Churn Prediction

1. `enrollment-service` runs a nightly job (at 2:00, guarded by **ShedLock** so it is safe with multiple replicas) that computes 8 features for
   each active student: progress, days since last study, % of video watched last week, time to complete the latest lesson
   (enrollment-service), sign-in days & sign-in trend (identity-service), failed quiz attempts (assessment-service),
   support ticket count (user-service).
2. Features are sent in batches to `ai-service` (`/api/v1/internal/ai/churn/predict-batch`), and `churn_score` and `churn_risk_level` are stored.
3. High-risk students → `churn.high_risk` event → `notification-service` sends a study reminder email (7-day cooldown,
   respecting the "Study reminders" setting).
4. Instructors see students grouped by risk level at `/instructor/courses/{id}/students`.

## Requirements

- Docker Desktop (Docker Compose v2)
- JDK 25: only needed to build/run services on your machine instead of in Docker (Maven Wrapper `./mvnw` included)
- Node.js 20+: to run the data seed scripts
- Python 3.12: only needed to run `ai-service` on your machine

## Configuration

1. **`docker/.env`** (shared by Compose): create the file with these variables:

   ```
   POSTGRES_USER=learnhub
   POSTGRES_PASSWORD=learnhub123
   REDIS_PASSWORD=
   RABBITMQ_USER=guest
   RABBITMQ_PASSWORD=guest
   JWT_SECRET=<secret string ≥ 256 bits, must be the same in the gateway and identity-service>
   ```

2. **Each service's `.env`**: copy from `.env.example` in the service folder and fill in real values:

   | File | Required values |
   |---|---|
   | `identity-service/.env` | Cognito: `COGNITO_USER_POOL_ID`, `COGNITO_CLIENT_ID`, `COGNITO_CLIENT_SECRET`, `COGNITO_REGION` |
   | `course-service/.env` | S3: `AWS_PROFILE` (AWS SSO), `AWS_REGION`, `AWS_S3_BUCKET` |
   | `payment-service/.env` | Stripe: `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` |
   | `ai-service/.env` | `GEMINI_API_KEY` (get one at aistudio.google.com/apikey), `LLM_PROVIDER` |
   | `notification-service/.env` | Not required for dev (emails go to Mailpit); fill in real SMTP settings to send emails externally |

   The `.env` files are already in `.gitignore`. **Do not commit secrets.**

## Run with Docker Compose (recommended)

Run inside the `docker/` folder:

```bash
# Everything: databases, Redis, RabbitMQ + all services + Jaeger + Mailpit
docker compose -f docker-compose.apps.yml up -d --build

# Infrastructure only (DB, Redis, RabbitMQ): when you want to run services on your machine for debugging
docker compose up -d

# View logs / stop
docker compose -f docker-compose.apps.yml logs -f enrollment-service
docker compose -f docker-compose.apps.yml down          # add -v to also delete DB data
```

The first build takes a while because Maven downloads dependencies inside Docker.

### Seed sample data

```bash
# 1. Sample courses (reads the test_data_courses/ folder next to the backend/ folder)
node docker/seed/seed-courses.js

# 2. Index lesson content into the vector DB for the chatbot (uses Gemini quota; rerun to resume)
docker compose -f docker/docker-compose.apps.yml exec ai-service python index_from_course_db.py

# 3. (Optional) 8 demo students with different learning behaviors for churn prediction
node docker/seed/seed-churn-demo.js            # add --remove to delete them
```

### Run the churn job now (without waiting for 2:00)

```bash
curl -X POST http://localhost:8084/api/v1/internal/churn/run
```

### Churn training data (MLOps)

Each time the job runs, the features of every enrollment are saved to the `churn_feature_snapshots` table (enrollment_db). After 14 days, a snapshot is labeled `churn` (1 = no lessons studied in 14 days and the course is not completed). Set `CHURN_EXPORT_ENABLED=true` and `CHURN_EXPORT_BUCKET` in `enrollment-service/.env` to push them to S3:

```
s3://<bucket>/churn/features/dt=YYYY-MM-DD/part-0.jsonl.gz   # right after each run
s3://<bucket>/churn/labels/dt=YYYY-MM-DD/part-0.jsonl.gz     # dt = snapshot date, written after 14 days
```

Re-export a single day (for example after an S3 failure):

```bash
curl -X POST "http://localhost:8084/api/v1/internal/churn/export?date=2026-10-03"
```

By default the churn model runs inside ai-service (files in `churn_prediction/models`). Once the model is deployed to SageMaker, set `CHURN_MODEL_BACKEND=sagemaker` and `CHURN_SAGEMAKER_ENDPOINT` in `ai-service/.env`: ai-service forwards requests to the endpoint, and enrollment-service needs no changes. The endpoint's request/response format and packaging are described in `churn_prediction/churn_inference.py`.

## Run a single service on your machine (dev)

```bash
# Infrastructure runs in Docker, the service runs with Maven
docker compose -f docker/docker-compose.yml up -d
./mvnw install -N -DskipTests && ./mvnw install -pl common -DskipTests
./mvnw -pl enrollment-service spring-boot:run
```

Each service reads the `.env` in its own folder and connects to `localhost` by default (ports in the table above).

`ai-service`:

```bash
cd ai-service
python -m venv venv && venv\Scripts\activate          # macOS/Linux: source venv/bin/activate
pip install -r requirements-dev.txt                    # requirements.txt if you only need the API
uvicorn app.main:app --reload --port 8000              # Swagger: http://localhost:8000/docs
python gradio_app.py                                    # demo UI: http://localhost:7860
python -m churn_prediction.train_model                  # retrain the churn model
```

## Tests

```bash
./mvnw test                                   # unit tests
./mvnw verify -pl enrollment-service -am      # + integration tests (Testcontainers, requires Docker)
```

## Local tools

| Tool | URL |
|---|---|
| Swagger for each service | `http://localhost:<port>/swagger-ui.html` (ai-service: `/docs`) |
| RabbitMQ Management | http://localhost:15672 |
| Mailpit (view sent emails) | http://localhost:8025 |
| Jaeger (tracing) | http://localhost:16686 |

## CI/CD

Each service has its own workflow in `.github/workflows/` (`<service>-ci.yml`): build & test → build Docker image →
Trivy scan → push to Docker Hub → update the image tag in the `learnhub-infra` repo → ArgoCD deploys to Kubernetes automatically.

## Folder structure

```
backend/
├── common/                 # shared library
├── api-gateway/
├── identity-service/  user-service/  course-service/  enrollment-service/
├── payment-service/   assessment-service/  notification-service/
├── ai-service/             # Python: app/ (RAG chatbot), churn_prediction/ (model + MLOps scripts)
├── docker/                 # docker-compose.yml (infrastructure), docker-compose.apps.yml (everything), seed/
└── .github/workflows/      # CI for each service
```
