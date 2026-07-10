# Celery FastAPI Demo with Nginx Gateway

A distributed task queue system demonstrating Celery with FastAPI, featuring an Nginx reverse proxy and a web UI.

**Features:**

- Single command deployment with `docker-compose up`
- Services run in isolated Docker containers
- Web UI for task submission (HTML/JavaScript)
- Nginx reverse proxy gateway
- Separate task queues with concurrency control
- Real-time task monitoring via Flower

## Architecture Diagram

```mermaid
graph TB
    Browser["🌐 Browser<br/>Port: 80"]
    
    Browser -->|HTTP Request<br/>GET / POST| Nginx["🔀 Nginx Gateway<br/>Port: 80"]
    
    Nginx -->|Route /| WebApp["💻 Web App<br/>Port: 3000<br/>HTML/CSS/JS"]
    Nginx -->|Route /api| API["⚡ FastAPI<br/>Port: 8081<br/>REST Endpoints"]
    
    API -->|Publish<br/>Task| RabbitMQ["🐰 RabbitMQ<br/>Port: 5672<br/>Message Broker"]
    API -->|Get/Store<br/>Result| Redis["📦 Redis<br/>Port: 6379<br/>Result Backend"]
    
    RabbitMQ -->|queue_add<br/>queue_multiply| WorkerAdd["👷 Worker Add<br/>Task: x + y"]
    RabbitMQ -->|queue_multiply| WorkerMultiply["👷 Worker Multiply<br/>Task: x * y"]
    
    WorkerAdd -->|Store Result| Redis
    WorkerMultiply -->|Store Result| Redis
    
    WebApp -->|Poll<br/>/api/check| API
    
    API -->|Monitor Tasks| Flower["🌸 Flower<br/>Port: 5555<br/>Task Monitor"]
    RabbitMQ -->|Monitor Broker| Flower
    
    RabbitMQAdmin["⚙️ RabbitMQ Admin<br/>Port: 15672<br/>Management UI"]
    RabbitMQ -.->|Manage| RabbitMQAdmin
    
    style Browser fill:#e1f5ff
    style Nginx fill:#fff3e0
    style WebApp fill:#f3e5f5
    style API fill:#e8f5e9
    style RabbitMQ fill:#fce4ec
    style Redis fill:#fff8e1
    style WorkerAdd fill:#e0f2f1
    style WorkerMultiply fill:#e0f2f1
    style Flower fill:#f1f8e9
    style RabbitMQAdmin fill:#ede7f6
```

## Service Communication Flows

### Flow 1: Task Submission (Web → API)
```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant Nginx
    participant WebApp as Web App<br/>Port 3000
    participant API as FastAPI<br/>Port 8081
    
    User->>Browser: Enter numbers & click "Add"
    Browser->>Nginx: HTTP POST /api/add?x=5&y=3
    Nginx->>API: Forward request
    API->>Browser: Return {task_id: "abc-123"}
    Browser->>WebApp: Display task_id
```

### Flow 2: Task Execution (API → RabbitMQ → Workers → Redis)
```mermaid
sequenceDiagram
    participant API as FastAPI<br/>Port 8081
    participant RabbitMQ as RabbitMQ<br/>Port 5672
    participant Worker as Celery Worker
    participant Redis as Redis<br/>Port 6379
    
    API->>RabbitMQ: Send task: add(5, 3)
    RabbitMQ->>RabbitMQ: Queue task in queue_add
    Worker->>RabbitMQ: Consume task
    Worker->>Worker: Execute: 5 + 3 = 8
    Worker->>Redis: Store result {status: SUCCESS, result: 8}
    RabbitMQ->>Worker: Task acknowledged
```

### Flow 3: Result Polling (Web → API → Redis)
```mermaid
sequenceDiagram
    participant Browser
    participant WebApp as Web App<br/>Port 3000
    participant Nginx
    participant API as FastAPI<br/>Port 8081
    participant Redis as Redis<br/>Port 6379
    
    Browser->>WebApp: Start polling every 1s
    loop Poll for result
        WebApp->>Nginx: GET /api/check/abc-123
        Nginx->>API: Forward request
        API->>Redis: Get task result
        Redis-->>API: {status: PENDING, result: Not ready}
        API-->>WebApp: Return status
        WebApp-->>Browser: Update UI: Status = PENDING
        Note over Browser: Wait 1 second...
    end
    
    Note over API,Redis: Task completes
    WebApp->>Nginx: GET /api/check/abc-123
    Nginx->>API: Forward request
    API->>Redis: Get task result
    Redis-->>API: {status: SUCCESS, result: 8}
    API-->>WebApp: Return result
    WebApp-->>Browser: Display Result: 8
```

## Services Overview

| Service | Port | Purpose |
|---------|------|---------|
| **Nginx** | 80 | Reverse proxy gateway |
| **Web App** | 3000 | HTML/JS UI (internal) |
| **FastAPI** | 8081 | REST API endpoints |
| **RabbitMQ** | 5672 | Message broker |
| **RabbitMQ Admin** | 15672 | Management UI |
| **Redis** | 6379 | Result backend (internal) |
| **Flower** | 5555 | Task monitoring |
| **Worker Add** | - | Celery worker for add tasks |
| **Worker Multiply** | - | Celery worker for multiply tasks |

## Quick Start

**Launch the demo:**

```bash
docker-compose up -d
```

**Access the application:**

- **Web UI**: http://localhost (user-friendly interface)
- **FastAPI Docs**: http://localhost:8081/docs (API documentation)
- **Flower**: http://localhost:5555 (task monitoring)
- **RabbitMQ Admin**: http://localhost:15672 (credentials: guest/guest)

## API Endpoints

### Simple Tasks
- `POST /api/add?x=5&y=3` - Queue add task
- `POST /api/multiply?x=4&y=7` - Queue multiply task
- `GET /api/check/{task_id}` - Get task result

### Group Tasks
- `POST /api/multiply_and_add?x=6&y=2` - Queue group task (multiply + add in parallel)
- `GET /api/check_group/{group_task_id}` - Get group task results

## Workflow

1. Open http://localhost in your browser
2. Enter two numbers and click a button (Add, Multiply, or Multiply & Add)
3. Web app sends request through Nginx to FastAPI
4. FastAPI queues the task in RabbitMQ
5. Browser polls for result every 1 second
6. Celery worker picks up and executes the task
7. Result is stored in Redis
8. Web app displays the result when ready
9. Monitor progress in Flower: http://localhost:5555

## Logs

```bash
docker-compose logs -f api              # API logs
docker-compose logs -f worker_add       # Add worker logs
docker-compose logs -f worker_multiply  # Multiply worker logs
docker-compose logs -f nginx            # Nginx logs
docker-compose logs -f webapp           # Web app logs
```

## Stop Services

```bash
docker-compose down
```