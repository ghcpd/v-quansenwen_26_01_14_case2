# TaskFlow - Distributed Task Processing System

TaskFlow is a lightweight, distributed task processing framework designed for handling background jobs in Python applications. It provides priority-based task queuing, automatic retries with exponential backoff, scheduled task execution, and support for multiple storage backends.

## Features

- **Priority Queues**: Tasks can be assigned priorities (critical, high, normal, low) or custom numeric values
- **Automatic Retries**: Failed tasks are automatically retried with exponential backoff
- **Multiple Backends**: In-memory, Redis, and PostgreSQL storage options
- **Worker Pools**: Concurrent task processing with configurable worker counts
- **Task Scheduling**: Support for delayed execution and recurring tasks
- **Simple API**: Easy-to-use Python API for submitting and managing tasks
- **CLI Tools**: Command-line interface for running workers

## Installation

### Requirements

- Python 3.8+
- Redis (optional, for Redis backend)
- PostgreSQL (optional, for PostgreSQL backend)

### Install from Source

1. Clone the repository:
```bash
git clone <repository-url>
cd taskflow
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Install TaskFlow:
```bash
pip install -e .
```

## Quick Start

### Basic Usage

```python
from taskflow import TaskQueue, Task

# Create a task queue
queue = TaskQueue()

# Submit a task
task = Task(
    handler="myapp.tasks.send_email",
    payload={"to": "user@example.com", "subject": "Hello"}
)
task_id = queue.submit(task)

# Check task status
status = queue.get_status(task_id)
print(f"Task status: {status}")
```

### Running Workers

Start workers to process tasks:

```bash
# Start with default settings (4 workers, memory backend)
python -m taskflow.worker

# Start with custom settings
python -m taskflow.worker --workers 8 --backend redis
```

### Task Handlers

Create handler functions that will process your tasks:

```python
# myapp/tasks.py
def send_email(payload):
    """Send an email notification."""
    import smtplib
    
    # Extract data from payload
    to = payload['to']
    subject = payload['subject']
    body = payload.get('body', '')
    
    # Send email logic here...
    print(f"Sending email to {to}: {subject}")
    return {"status": "sent"}
```

## Configuration

TaskFlow can be configured via environment variables:

### Core Settings

- `TASKFLOW_WORKERS`: Number of worker processes (default: 4)
- `TASKFLOW_BACKEND`: Storage backend - "memory", "redis", or "postgres" (default: "memory")
- `TASKFLOW_RETRY_LIMIT`: Maximum retry attempts per task (default: 3)
- `TASKFLOW_PRIORITY_MODE`: Priority handling mode (default: "standard")

### Redis Backend

- `REDIS_URL`: Redis connection URL (default: "redis://localhost:6379/0")

### PostgreSQL Backend

- `DATABASE_URL`: PostgreSQL connection URL

### Environment Settings

- `TASKFLOW_ENV`: Environment mode - "development" or "production" (default: "development")
- `TASKFLOW_METRICS`: Enable metrics collection (default: false)
- `TASKFLOW_STRICT`: Enable strict validation mode (default: false)

## API Reference

### Task

Represents a unit of work to be processed.

```python
@dataclass
class Task:
    handler: str                    # Dotted path to handler function
    payload: Dict[str, Any] = {}    # Data passed to handler
    priority: Union[str, int] = "normal"  # Task priority
    task_id: Optional[str] = None   # Auto-generated if not provided
    max_retries: Optional[int] = None  # Override global retry limit
    timeout: Optional[int] = None   # Task timeout in seconds
    scheduled_at: Optional[float] = None  # Unix timestamp for delayed execution
    metadata: Dict[str, Any] = {}   # Additional task metadata
```

**Priority Levels:**
- "critical": 100
- "high": 75  
- "normal": 50
- "low": 25

### TaskQueue

Main interface for submitting and managing tasks.

```python
class TaskQueue:
    def __init__(self, backend: Backend = None):
        # Initialize with optional custom backend
    
    def submit(self, task: Task) -> str:
        # Submit a task, returns task ID
    
    def submit_batch(self, tasks: List[Task]) -> List[str]:
        # Submit multiple tasks efficiently
    
    def get_task(self, task_id: str) -> Optional[Task]:
        # Retrieve task by ID
    
    def get_status(self, task_id: str) -> Optional[str]:
        # Get current task state
    
    def cancel(self, task_id: str) -> bool:
        # Cancel a pending task
    
    def retry(self, task_id: str) -> bool:
        # Manually retry a failed task
    
    def list_pending(self, limit: int = 100) -> List[Task]:
        # List pending tasks
    
    def list_failed(self, limit: int = 100) -> List[Task]:
        # List failed tasks
    
    def get_queue_depth(self) -> int:
        # Get number of pending tasks
```

### Worker

Processes tasks from the queue.

```python
class Worker:
    def __init__(
        self,
        worker_id: str = None,
        queue: TaskQueue = None,
        poll_interval: float = 1.0,
        max_tasks: int = None,
    ):
        # Initialize worker
    
    def start(self):
        # Start processing tasks (blocking)
    
    def stop(self):
        # Signal worker to stop
```

### WorkerPool

Manages multiple workers.

```python
class WorkerPool:
    def __init__(self, num_workers: int = None):
        # Initialize pool
    
    def start(self):
        # Start all workers
    
    def stop(self):
        # Stop all workers
    
    def wait(self, timeout: float = None):
        # Wait for workers to finish
    
    def get_stats(self) -> Dict[str, Any]:
        # Get pool statistics
```

### Scheduler

Manages scheduled and recurring tasks.

```python
from taskflow.scheduler import Scheduler, Schedule, ScheduleType

# Create scheduler
scheduler = Scheduler(queue=queue)

# One-time delayed task
delayed = Schedule(
    schedule_type=ScheduleType.ONCE,
    handler="myapp.tasks.cleanup",
    payload={"max_age": 3600},
    delay=300,  # 5 minutes from now
)
scheduler.add_schedule("cleanup", delayed)

# Recurring task
recurring = Schedule(
    schedule_type=ScheduleType.INTERVAL,
    handler="myapp.tasks.backup",
    interval=3600,  # Every hour
    max_runs=24,    # Run 24 times
)
scheduler.add_schedule("hourly-backup", recurring)

# Run scheduler (call periodically)
scheduler.run_pending()
```

## Backends

### Memory Backend

Default backend for development and testing. Data is lost when the process exits.

```python
from taskflow.queue import MemoryBackend, TaskQueue

backend = MemoryBackend()
queue = TaskQueue(backend=backend)
```

### Redis Backend

Production-ready backend with persistence and multi-worker support.

```python
from taskflow.queue import RedisBackend, TaskQueue

backend = RedisBackend(url="redis://localhost:6379/0")
queue = TaskQueue(backend=backend)
```

**Requirements:** `pip install redis`

### PostgreSQL Backend

Production backend using PostgreSQL for storage.

*Note: PostgreSQL backend is not yet implemented. Coming soon.*

## Task States

Tasks progress through the following states:

- `pending`: Task submitted but not yet started
- `running`: Task is currently being processed
- `completed`: Task finished successfully
- `failed`: Task failed and cannot be retried
- `cancelled`: Task was cancelled before completion
- `timeout`: Task exceeded its timeout limit

## Error Handling

### Automatic Retries

Failed tasks are automatically retried with exponential backoff:

- Base delay: 2 seconds
- Formula: delay = 2^attempt
- Maximum delay: 1 hour
- Default max retries: 3

### Handler Errors

Handler functions should raise exceptions for failures:

```python
def process_payment(payload):
    try:
        # Process payment logic
        charge_card(payload['card'], payload['amount'])
        return {"status": "success"}
    except CardDeclinedError:
        raise  # Will trigger retry
    except InvalidCardError:
        raise ValueError("Invalid card details")  # Will fail immediately
```

### Timeouts

Tasks have a default timeout of 300 seconds (5 minutes). Override per task:

```python
task = Task(
    handler="myapp.tasks.long_running",
    timeout=1800,  # 30 minutes
)
```

## Examples

See the `examples/` directory for complete working examples:

- `basic_usage.py`: Basic task submission and processing
- `scheduled_tasks.py`: Delayed and recurring tasks
- `handlers.py`: Example handler functions

## Troubleshooting

### Common Issues

**Tasks not processing:**
- Ensure workers are running: `python -m taskflow.worker`
- Check backend configuration
- Verify handler functions are importable

**Handler import errors:**
- Use dotted paths: `"myapp.tasks.process"`
- Ensure modules are in Python path
- Check for typos in handler names

**Redis connection issues:**
- Verify Redis is running
- Check `REDIS_URL` environment variable
- Ensure Redis version >= 4.0

**High memory usage:**
- Use Redis or PostgreSQL backend instead of memory
- Configure appropriate worker limits
- Monitor queue depth

### Debugging

Enable debug logging:

```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

Check task states:

```python
# List failed tasks
failed_tasks = queue.list_failed()
for task in failed_tasks:
    print(f"Failed: {task.task_id} - {task._error}")
```

### Performance Tuning

- Increase worker count for high throughput
- Use Redis backend for production
- Adjust poll intervals based on latency requirements
- Monitor queue depth and worker utilization

## Contributing

1. Fork the repository
2. Create a feature branch
3. Add tests for new functionality
4. Ensure all tests pass
5. Submit a pull request

## License

[License information]