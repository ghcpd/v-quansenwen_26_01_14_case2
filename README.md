# TaskFlow - Distributed Task Processing System

A lightweight, production-ready framework for background job processing with priority queues, automatic retries, and task scheduling.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Core Concepts](#core-concepts)
- [Usage Guide](#usage-guide)
- [Configuration](#configuration)
- [API Reference](#api-reference)
- [Advanced Features](#advanced-features)
- [Architecture & Storage Backends](#architecture--storage-backends)
- [Error Handling & Retries](#error-handling--retries)
- [Monitoring & Metrics](#monitoring--metrics)
- [Examples](#examples)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

## Overview

TaskFlow is a distributed task processing framework designed for developers who need reliable background job execution without the complexity of larger systems. It provides:

- **Priority-based task execution**: Tasks can be prioritized (critical, high, normal, low)
- **Automatic retries with exponential backoff**: Failed tasks are automatically retried with configurable backoff strategies
- **Delayed execution & scheduling**: Submit tasks to run at specific times or on recurring schedules
- **Multiple storage backends**: In-memory (development), Redis (production), or custom backends
- **Metrics & monitoring**: Track task execution, success rates, and performance
- **Graceful shutdown**: Workers finish current tasks before stopping

### Version
Current version: 0.9.3

## Features

- ✅ Task queuing with priority support
- ✅ Automatic retry with exponential backoff
- ✅ Scheduled and recurring task execution
- ✅ Multiple storage backends (Memory, Redis, extensible architecture)
- ✅ Thread-based worker pools with graceful shutdown
- ✅ Handler discovery and dynamic loading
- ✅ Task state tracking (pending, running, completed, failed, cancelled)
- ✅ Metrics collection and monitoring
- ✅ Configuration via environment variables
- ✅ Comprehensive timeout support

## Installation

### Requirements
- Python 3.7+
- Redis (for production use)
- PostgreSQL (optional, for advanced deployments)

### Install from source

```bash
git clone <repository-url>
cd taskflow
pip install -e .
```

### Install dependencies

```bash
pip install -r requirements.txt
```

Required dependencies:
- `redis>=4.0.0` - Redis client for distributed backends
- `psycopg2-binary>=2.9.0` - PostgreSQL adapter (optional)
- `pydantic>=1.10.0` - Data validation
- `python-dotenv>=0.19.0` - Environment configuration loading

## Quick Start

### 1. Define a Task Handler

Create a Python module with your task handlers:

```python
# myapp/tasks.py
def send_email(payload):
    """Send an email notification."""
    to = payload.get("to")
    subject = payload.get("subject")
    body = payload.get("body")
    
    # Your email sending logic here
    print(f"Sending email to {to}")
    return {"status": "sent"}

def process_order(payload):
    """Process an order."""
    order_id = payload.get("order_id")
    
    # Your order processing logic here
    return {"order_id": order_id, "status": "processed"}
```

### 2. Submit Tasks

```python
from taskflow import TaskQueue, Task

# Create a queue
queue = TaskQueue()

# Submit a task
task = Task(
    handler="myapp.tasks.send_email",
    payload={
        "to": "user@example.com",
        "subject": "Welcome",
        "body": "Welcome to our service!"
    },
    priority="high"
)

queue.submit(task)
print(f"Task submitted: {task.task_id}")
```

### 3. Process Tasks with Workers

```python
from taskflow import Worker

# Create and start a worker
worker = Worker(worker_id="worker-1")
worker.start()  # Blocks until stopped
```

### 4. Run Multiple Workers

```python
from taskflow.worker import WorkerPool

# Create a pool of 4 workers
pool = WorkerPool(num_workers=4)
pool.start()  # Blocks until stopped
pool.wait()   # Wait for all workers to finish
```

## Core Concepts

### Tasks

A `Task` represents a unit of work to be processed. Tasks contain:

- **handler**: Dotted path to the handler function (e.g., "myapp.tasks.send_email")
- **payload**: Dictionary of data passed to the handler
- **priority**: Task priority level (critical, high, normal, low)
- **task_id**: Unique identifier (auto-generated)
- **max_retries**: Maximum retry attempts (uses config default if None)
- **timeout**: Task execution timeout in seconds (uses config default if None)
- **scheduled_at**: Unix timestamp for delayed execution
- **metadata**: Additional tracking metadata

### Task States

Tasks progress through these states:

- **pending**: Waiting to be processed
- **running**: Currently being executed by a worker
- **completed**: Successfully finished
- **failed**: Encountered an error during execution
- **cancelled**: Manually cancelled (only from pending state)

### Queues

A `TaskQueue` manages task submission and retrieval. You can:

- Submit tasks with `submit(task)`
- Get task status with `get_status(task_id)`
- Monitor queue depth with `get_queue_depth()`
- Query task statistics

### Workers

A `Worker` polls the queue for tasks and executes them. Workers:

- Poll the queue at configurable intervals
- Load and execute handlers dynamically
- Handle timeouts and failures
- Manage retries automatically
- Can be gracefully stopped

### Backends

Backends provide persistent storage for tasks:

- **MemoryBackend**: In-memory storage (development only)
- **RedisBackend**: Production-grade distributed storage
- Custom backends can be implemented by extending the `Backend` class

## Usage Guide

### Basic Task Submission

```python
from taskflow import TaskQueue, Task

queue = TaskQueue()

# Simple task
task = Task(
    handler="myapp.tasks.simple_task",
    payload={"param": "value"}
)
queue.submit(task)

# Task with priority
task = Task(
    handler="myapp.tasks.urgent_task",
    payload={"data": "important"},
    priority="critical"
)
queue.submit(task)

# Task with custom retry limit
task = Task(
    handler="myapp.tasks.resilient_task",
    payload={},
    max_retries=5
)
queue.submit(task)

# Task with custom timeout
task = Task(
    handler="myapp.tasks.long_running_task",
    payload={},
    timeout=600  # 10 minutes
)
queue.submit(task)
```

### Delayed Task Execution

Execute a task at a specific time:

```python
import time
from taskflow import TaskQueue, Task

queue = TaskQueue()

# Execute 1 hour from now
task = Task(
    handler="myapp.tasks.send_reminder",
    payload={"user_id": 123},
    scheduled_at=time.time() + 3600
)
queue.submit(task)
```

### Checking Task Status

```python
# Get task status
status = queue.get_status(task.task_id)
print(f"Task state: {status['state']}")
print(f"Attempts: {status['attempt']}")
print(f"Error: {status['error']}")

# Monitor queue depth
depth = queue.get_queue_depth()
print(f"Tasks waiting: {depth}")
```

### Scheduled & Recurring Tasks

```python
from taskflow.scheduler import Scheduler, Schedule, ScheduleType

queue = TaskQueue()
scheduler = Scheduler(queue=queue)

# One-time delayed task
schedule = Schedule(
    schedule_type=ScheduleType.ONCE,
    handler="myapp.tasks.cleanup",
    payload={"max_age": 86400},
    delay=300  # Run in 5 minutes
)
scheduler.add_schedule("daily-cleanup", schedule)

# Recurring task (every hour)
schedule = Schedule(
    schedule_type=ScheduleType.INTERVAL,
    handler="myapp.tasks.health_check",
    payload={},
    interval=3600,  # Every hour
    max_runs=None  # Run indefinitely
)
scheduler.add_schedule("hourly-health-check", schedule)

# Run scheduler in background (typically in a separate process)
scheduler.run_pending()  # Call periodically
```

### Error Handling in Handlers

```python
def resilient_handler(payload):
    """Example handler with proper error handling."""
    try:
        # Attempt the work
        result = do_something(payload)
        return result
    except TemporaryError as e:
        # This will be retried automatically
        raise e
    except PermanentError as e:
        # This should not be retried
        # Return a specific error format instead of raising
        return {"status": "failed", "reason": str(e)}
```

## Configuration

TaskFlow is configured via environment variables with sensible defaults:

### Environment Variables

```bash
# Worker configuration
TASKFLOW_WORKERS=4              # Number of worker threads (default: 4)
TASKFLOW_BACKEND=memory         # Storage backend: memory|redis|postgres

# Retry configuration
TASKFLOW_RETRY_LIMIT=3          # Max retry attempts (default: 3)

# Queue settings
TASKFLOW_PRIORITY_MODE=standard # Priority mode (default: standard)

# Backend URLs
REDIS_URL=redis://localhost:6379/0
DATABASE_URL=postgresql://user:password@localhost/taskflow

# Environment mode
TASKFLOW_ENV=development        # development|production (default: development)

# Features
TASKFLOW_METRICS=false          # Enable metrics collection
TASKFLOW_STRICT=false           # Enable strict validation mode
```

### Configuration in Code

```python
from taskflow.config import Config

config = Config()
print(f"Workers: {config.workers}")
print(f"Backend: {config.backend}")
print(f"Retry limit: {config.retry_limit}")

# Environment detection
if config.is_production():
    print("Running in production mode")
```

### Priority Levels

Tasks support four priority levels:

- **critical** (100): Highest priority, processed first
- **high** (75): Above normal
- **normal** (50): Default priority
- **low** (25): Lowest priority

Custom numeric priorities are also supported:

```python
task = Task(
    handler="myapp.tasks.custom",
    payload={},
    priority=999  # Custom high priority
)
```

## API Reference

### Task Class

```python
Task(
    handler: str,
    payload: Dict[str, Any] = {},
    priority: Union[str, int] = "normal",
    task_id: Optional[str] = None,
    max_retries: Optional[int] = None,
    timeout: Optional[int] = None,
    scheduled_at: Optional[float] = None,
    metadata: Dict[str, Any] = {}
)
```

**Methods:**

- `is_ready() -> bool`: Check if task is ready to be processed
- `is_active() -> bool`: Check if task is currently active
- `can_retry() -> bool`: Determine if task can be retried
- `get_retry_delay() -> float`: Calculate retry delay
- `mark_started()`: Mark task as started (called by worker)
- `mark_completed()`: Mark task as successfully completed
- `mark_failed(error: str)`: Mark task as failed
- `mark_cancelled()`: Mark task as cancelled
- `reset_for_retry()`: Reset state for retry
- `to_dict() -> Dict`: Serialize task
- `from_dict(data: Dict) -> Task`: Deserialize task

**Properties:**

- `state: str`: Current task state
- `attempt: int`: Current attempt number (0-indexed)
- `priority_value: int`: Numeric priority value

### TaskQueue Class

```python
TaskQueue(backend: Backend = None)
```

**Methods:**

- `submit(task: Task) -> str`: Submit a task, returns task ID
- `get_status(task_id: str) -> Dict`: Get task status
- `get_queue_depth() -> int`: Get number of pending tasks
- `add_hook(event: str, callback: Callable)`: Register event hooks

### Worker Class

```python
Worker(
    worker_id: str = None,
    queue: TaskQueue = None,
    poll_interval: float = 1.0,
    max_tasks: int = None
)
```

**Methods:**

- `start()`: Start worker loop (blocking)
- `stop()`: Signal worker to stop
- `get_stats() -> Dict`: Get worker statistics

### WorkerPool Class

```python
WorkerPool(num_workers: int = None)
```

**Methods:**

- `start()`: Start all workers
- `stop()`: Stop all workers
- `wait(timeout: float = None)`: Wait for workers to finish
- `get_stats() -> Dict`: Get aggregated worker statistics

### Scheduler Class

```python
Scheduler(queue: TaskQueue = None)
```

**Methods:**

- `add_schedule(schedule_id: str, schedule: Schedule) -> str`: Add a schedule
- `remove_schedule(schedule_id: str) -> bool`: Remove a schedule
- `run_pending()`: Process due schedules
- `list_schedules() -> List[Dict]`: List all schedules
- `get_schedule(schedule_id: str) -> Optional[Schedule]`: Get schedule details

### Schedule Class

```python
Schedule(
    schedule_type: ScheduleType,
    handler: str,
    payload: Dict[str, Any] = None,
    delay: float = 0,
    interval: float = None,
    cron: str = None,
    priority: str = "normal",
    max_retries: int = None,
    max_runs: int = None,
    end_time: float = None
)
```

## Advanced Features

### Custom Backends

Create a custom backend by extending the `Backend` class:

```python
from taskflow.queue import Backend
from taskflow.task import Task

class CustomBackend(Backend):
    def push(self, task: Task) -> str:
        # Store task
        return task.task_id
    
    def pop(self, worker_id: str) -> Optional[Task]:
        # Retrieve next task
        return None
    
    def get(self, task_id: str) -> Optional[Task]:
        # Get task by ID
        return None
    
    def update(self, task: Task) -> bool:
        # Update task state
        return True
    
    def delete(self, task_id: str) -> bool:
        # Remove task
        return True
    
    def list_tasks(self, state: Optional[str] = None, limit: int = 100) -> List[Task]:
        # List tasks
        return []
```

### Retry Policies

Different retry strategies are available:

```python
from taskflow.retry import ExponentialBackoff, LinearBackoff

# Exponential backoff (default)
policy = ExponentialBackoff(
    base=2,        # Base for exponential calculation
    max_delay=3600,  # Max delay between retries
    jitter=True    # Add randomness to prevent thundering herd
)

# Linear backoff
policy = LinearBackoff(
    increment=60,   # Seconds to add per attempt
    max_delay=3600
)

# Determine if should retry
should_retry = policy.should_retry(task, error)

# Get delay before next attempt
delay = policy.get_delay(task)
```

### Metrics Collection

Enable and access task metrics:

```python
from taskflow.metrics import MetricsCollector

# Get metrics instance (singleton)
metrics = MetricsCollector()

# Record task metrics
metrics.record_start(task_id, handler)
metrics.record_success(task_id)
# or
metrics.record_failure(task_id, error_message)

# Get handler statistics
stats = metrics.get_handler_stats("myapp.tasks.send_email")
print(f"Total: {stats['count']}, Success: {stats['success']}, Failure: {stats['failure']}")

# Get all metrics
all_metrics = metrics.get_all_stats()
```

### Event Hooks

Register hooks to react to task events:

```python
from taskflow import TaskQueue

queue = TaskQueue()

def on_task_completed(task):
    print(f"Task {task.task_id} completed!")

def on_task_failed(task):
    print(f"Task {task.task_id} failed: {task._error}")

queue.add_hook("after_complete", on_task_completed)
queue.add_hook("after_failure", on_task_failed)
```

## Architecture & Storage Backends

### Memory Backend (Development)

Use in-memory storage for development and testing:

```python
from taskflow import TaskQueue
from taskflow.queue import MemoryBackend

backend = MemoryBackend()
queue = TaskQueue(backend=backend)
```

**Characteristics:**
- Data lost on process restart
- Not suitable for production
- No external dependencies
- Good for testing and development

### Redis Backend (Production)

Use Redis for production deployments:

```python
from taskflow import TaskQueue
from taskflow.queue import RedisBackend

backend = RedisBackend(url="redis://localhost:6379/0")
queue = TaskQueue(backend=backend)
```

**Characteristics:**
- Distributed, persistent storage
- Supports multiple workers
- High performance
- Requires Redis server

**Configuration:**
```bash
REDIS_URL=redis://localhost:6379/0
# or for Redis with password
REDIS_URL=redis://:password@localhost:6379/0
```

### Threading Model

TaskFlow uses Python threading (not multiprocessing) for:

- Worker threads: Each worker runs in its own thread
- Background operations: Scheduler runs in a background thread

**Note:** Due to Python's Global Interpreter Lock (GIL), this is suitable for I/O-bound tasks but not CPU-bound tasks. For CPU-bound work, consider using the multiprocessing module or running multiple TaskFlow processes.

## Error Handling & Retries

### Automatic Retry Behavior

Failed tasks are automatically retried with exponential backoff:

1. **Max Retries**: Configurable per-task or globally (default: 3)
2. **Backoff Strategy**: Exponential (delay = 2^attempt, max 1 hour)
3. **Retryable States**: Tasks in `failed` or `timeout` state can be retried
4. **Jitter**: Random delay added to prevent thundering herd

### Retry Configuration

```python
from taskflow import Task, TaskQueue

queue = TaskQueue()

# Use global retry limit
task1 = Task(handler="myapp.tasks.job", payload={})

# Override retry limit for specific task
task2 = Task(
    handler="myapp.tasks.critical_job",
    payload={},
    max_retries=5  # Allow more retries
)

queue.submit(task1)
queue.submit(task2)
```

### Non-Retryable Failures

Some failures should not be retried. Return an error result instead of raising:

```python
def handler_with_permanent_error(payload):
    """Demonstrate permanent vs transient errors."""
    try:
        result = risky_operation()
        return result
    except ConnectionError:
        # Transient - will be retried
        raise
    except ValidationError as e:
        # Permanent - return error instead of raising
        return {"status": "error", "reason": str(e)}
```

### Retry Delays

Retry delays follow exponential backoff:

- Attempt 1: 2^1 = 2 seconds
- Attempt 2: 2^2 = 4 seconds
- Attempt 3: 2^3 = 8 seconds
- Attempt 4: 2^4 = 16 seconds (capped at 1 hour max)

### Handling Timeouts

Tasks that exceed their timeout are marked as failed and may be retried:

```python
task = Task(
    handler="myapp.tasks.long_operation",
    payload={},
    timeout=600  # 10 minutes
)

# If handler doesn't complete in 10 minutes:
# 1. Task is interrupted
# 2. Marked as failed with timeout error
# 3. Eligible for retry
```

## Monitoring & Metrics

### Queue Monitoring

```python
from taskflow import TaskQueue

queue = TaskQueue()

# Get queue depth (pending tasks)
depth = queue.get_queue_depth()
print(f"Tasks waiting: {depth}")

# Get task status
status = queue.get_status(task_id)
print(f"State: {status['state']}")
print(f"Attempt: {status['attempt']}")
print(f"Error: {status['error']}")
```

### Worker Monitoring

```python
from taskflow.worker import WorkerPool

pool = WorkerPool(num_workers=4)
pool.start()

# Get statistics
stats = pool.get_stats()
print(f"Workers: {stats['workers']}")
print(f"Processed: {stats['tasks_processed']}")
print(f"Active: {stats['active_tasks']}")
```

### Metrics Collection

Enable metrics to track performance:

```bash
export TASKFLOW_METRICS=true
```

```python
from taskflow.metrics import MetricsCollector

metrics = MetricsCollector()

# Get statistics for a handler
stats = metrics.get_handler_stats("myapp.tasks.send_email")
print(f"Success rate: {stats['success'] / stats['count'] * 100:.1f}%")
print(f"Avg duration: {stats['total_duration'] / stats['count']:.2f}s")
```

## Examples

See the `examples/` directory for complete, runnable examples:

- **basic_usage.py**: Submitting tasks and processing with workers
- **handlers.py**: Example task handler implementations
- **scheduled_tasks.py**: Delayed and recurring task scheduling

Run examples:

```bash
# Basic usage
python examples/basic_usage.py

# Scheduled tasks
python examples/scheduled_tasks.py
```

## Troubleshooting

### Tasks Not Processing

**Problem:** Tasks submitted but not being processed.

**Solutions:**
1. Verify workers are running: `python -m taskflow --workers 4`
2. Check backend configuration: `export TASKFLOW_BACKEND=redis`
3. Verify Redis is running (if using Redis backend)
4. Check for handler load errors in worker logs

### Handler Not Found Errors

**Problem:** `HandlerNotFoundError: Cannot load handler 'module.function'`

**Solutions:**
1. Verify handler path is correct and importable
2. Ensure the module is in PYTHONPATH
3. In production mode, fully qualified paths are required (e.g., `myapp.tasks.send_email`, not just `send_email`)

### Tasks Timing Out

**Problem:** Tasks are consistently timing out.

**Solutions:**
1. Increase timeout for task: `Task(..., timeout=600)`
2. Optimize handler performance
3. Check system resource usage
4. Verify handler is not deadlocked

### High Memory Usage

**Problem:** Memory usage growing unbounded.

**Solutions:**
1. Switch from MemoryBackend to RedisBackend for production
2. Enable task cleanup: `backend.cleanup_old_tasks(max_age_seconds=86400)`
3. Reduce log verbosity if logging to disk

### Retry Loop

**Problem:** Tasks repeatedly failing and retrying.

**Solutions:**
1. Review handler error logs
2. Check external service availability (databases, APIs)
3. Disable retries for debugging: `Task(..., max_retries=0)`
4. Return error result instead of raising for permanent failures

### Workers Not Stopping Gracefully

**Problem:** Workers continue running after stop signal.

**Solutions:**
1. Send SIGTERM signal: `kill -TERM <pid>`
2. Wait for current tasks to complete before force terminating
3. Implement timeout in consumer process: `pool.wait(timeout=30)`

## Contributing

Contributions are welcome! Please follow these guidelines:

1. Write tests for new features
2. Follow existing code style
3. Update documentation
4. Ensure all tests pass: `pytest`
5. Check for issues documented in code (search for TODO comments)

## License

See LICENSE file for details.

## Support

For issues and questions:

1. Check the troubleshooting section
2. Review examples in `examples/` directory
3. Check existing documentation
4. File an issue with reproduction steps