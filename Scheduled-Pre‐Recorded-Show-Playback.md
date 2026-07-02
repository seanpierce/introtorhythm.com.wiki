# Scheduled Pre-Recorded Show Playback

## Overview

The pre-recorded show scheduler allows a scheduled audio file to temporarily replace the live stream by launching a dedicated `ezstream` process.

The scheduler is designed to be executed automatically by a cron job once per hour.

## Workflow

1. Cron executes `run_scheduler.sh` (or `staging_run_scheduler.sh`).
2. The script sends an authenticated `GET` request to the internal scheduler API.
3. The API validates the request using the internal API key.
4. The scheduler locates the `Show` scheduled for the current date and hour.
5. If the show contains a pre-recorded audio file:
    - Any existing scheduler `ezstream` process is stopped.
    - A new `scheduler.xml` configuration is generated.
    - A new `ezstream` process is started.
6. The recording is streamed once to Icecast.
7. The primary live `ezstream` process continues running uninterrupted throughout the process.

---

## Architecture

```text
Cron
    ▼
run_scheduler.sh
    ▼
GET /api/schedule/initiate-show/
    ▼
Internal API Authentication
    ▼
Locate scheduled Show
    ▼
Generate scheduler.xml
    ▼
Launch dedicated ezstream process
    ▼
Icecast
```

---

## Scheduler Files

| File | Purpose |
|------|---------|
| `scheduler.xml` | Temporary ezstream configuration generated for the scheduled recording. |
| `scheduler.pid` | Stores the PID of the scheduler-managed `ezstream` process. |
| `scheduler-ezstream.log` | Combined log containing cron activity, scheduler output, and `ezstream` messages. |

---

## Process Management

The scheduler intentionally manages **only** the temporary `ezstream` process used for pre-recorded shows.

Before terminating a process, the scheduler:

1. Reads the stored PID.
2. Verifies the process still exists.
3. Confirms the process is an `ezstream` instance running with the generated `scheduler.xml` configuration by inspecting `/proc/<pid>/cmdline`.
4. Sends `SIGTERM` for graceful shutdown.
5. Falls back to `SIGKILL` only if the process fails to exit.
6. Removes the PID file.

This validation prevents accidentally terminating the application's primary live streaming process.

---

## Cron Job

The scheduler is executed once per hour by the user's crontab.

```cron
0 * * * * <dir>/run_scheduler.sh
```

The shell script performs the authenticated API request and appends output to the scheduler log.

---

## API Endpoint

```
GET /api/schedule/initiate-show/
```

Authentication is performed using the internal `X-API-Key` header.

Example:

```bash
curl \
    -X POST \
    -H "X-API-Key: <secret>" \
    <url>/api/schedule/initiate-show/
```

---

## Requirements

A scheduled recording will only be started when all of the following conditions are met:

- A `Show` exists for the current date and hour.
- The show is marked as active.
- A pre-recorded audio file has been uploaded.
- The audio file exists on disk.

If any condition fails, the scheduler exits without starting a new `ezstream` process.

---

## Logging

All scheduler activity is written to:

```
uploads/scheduler/scheduler-ezstream.log
```

The log contains:

- Cron execution timestamps
- Scheduler events
- API responses
- `ezstream` output and connection messages

This provides a single location for troubleshooting scheduled playback.