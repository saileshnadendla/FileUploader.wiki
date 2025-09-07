# End-to-End Network Issue Handling (Upload + Processing + Updates)

```mermaid
sequenceDiagram
    participant User as User (WPF)
    participant Client as FileUploaderClient
    participant Queue as Offline Queue
    participant Redis as Redis
    participant Worker as Worker Process
    participant UI as WPF UI

    %% --- Upload Phase ---
    User ->> Client: Select file for upload
    Client ->> Redis: Push job metadata
    Redis --x Client: Connection failed
    Client ->> Queue: Store job in offline queue
    note over Client: Retry timer keeps retrying...
    Redis -->> Client: Connection restored
    Client ->> Redis: Flush queued jobs
    Redis -->> Client: Ack

    %% --- Worker Processing Phase ---
    Worker ->> Redis: Fetch job
    Redis --x Worker: Connection failed
    Worker ->> Worker: Retry 3 times with backoff
    note over Worker: If still down, job stays in Redis
    Redis -->> Worker: Connection restored
    Worker ->> Redis: Successfully fetch job
    Worker ->> Redis: Publish progress update
    Worker ->> Redis: Push completed job

    %% --- Subscription Phase ---
    Client ->> Redis: Subscribe to updates
    Redis ->> Client: Send progress update
    Client ->> UI: Update progress
    Redis --x Client: Connection lost
    note over Client: Subscription inactive
    Client ->> Client: Retry health check
    Redis -->> Client: Connection restored
    Client ->> Redis: Re-subscribe
    Redis ->> Client: Resume updates
    Client ->> UI: Update completion
