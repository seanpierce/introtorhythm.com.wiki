# System Monitoring

Introduced in Intro to Rhythm **v1.4.0**, the System Monitor provides live server performance metrics directly on the Django administration dashboard. It uses [SysMon](https://github.com/seanpierce/sysmon), a standalone Python system monitoring utility, and integrates with the existing Django Unfold interface.

## Features

- Live CPU, memory and disk utilization.
- System uptime since the last reboot.
- A rolling five-minute CPU and memory performance graph.
- Automatic polling approximately every five seconds while the dashboard is visible.
- Connection status and last successful update time.
- Responsive layout with light/dark mode and Unfold's configured primary accent color.
- Access restricted to active staff superusers.

The monitoring feature is independent of the public Vue frontend and does not modify the existing streaming services.

## Architecture

```mermaid
flowchart TD
    A["Django Unfold admin /admin/"] --> B["Dashboard HTML, CSS and JavaScript"]
    B -->|"GET — approx. every 5 seconds"| C["/admin/system-metrics/"]
    C --> D["Django view — permission check"]
    D --> E["SysMon Python API — get_metrics()"]
    E --> F["psutil / host operating system"]
    E -->|"Selected metrics"| C
    C -->|"JSON"| B
```

The dashboard collects individual measurements on demand rather than running a separate monitoring daemon. Django imports SysMon as a Python library; it does not execute the SysMon CLI as a subprocess.

### Dependencies

| Dependency | Version used in v1.4.0 | Purpose |
| --- | --- | --- |
| `seanpierce-sysmon` | 0.2.0 | Public Python system monitoring API |
| `django-unfold` | 0.110.1 | Django admin interface |
| `psutil` | Installed through SysMon | Operating system measurements |

The dashboard uses vanilla JavaScript and the browser's native Canvas API. No additional charting library, Node build step, database table, or background worker is required.

## Application Structure

The monitoring implementation is isolated in a dedicated Django application:

```text
introtorhythm_backend/
├── admin_monitoring/
│   ├── __init__.py
│   ├── apps.py
│   ├── views.py
│   ├── tests.py
│   ├── static/
│   │   └── admin_monitoring/
│   │       ├── dashboard.css
│   │       └── dashboard.js
│   └── templates/
│       └── admin_monitoring/
│           └── index.html
├── introtorhythm_backend/
│   ├── settings.py
│   ├── urls.py
│   └── configs/
│       └── unfold_config.py
├── manage.py
└── requirements.txt
```

The `admin_monitoring` app is registered in `INSTALLED_APPS`. The project's URL configuration selects the custom index template and registers the metrics endpoint before the main admin URL pattern:

```python
from admin_monitoring.views import system_metrics

admin.site.index_template = "admin_monitoring/index.html"

# Entries in urlpatterns:
path("admin/system-metrics/", system_metrics, name="system_metrics"),
path("admin/", admin.site.urls),
```

The custom template extends Unfold's existing admin index and preserves its original content using `block.super`. The dashboard's styles are scoped to its own container.

## Metrics API

```text
GET /admin/system-metrics/
```

The endpoint uses the SysMon Python API:

```python
from sysmon import get_metrics

metrics = get_metrics(cpu_interval=0.25)
```

It returns a limited set of fields needed by the dashboard.

Example response (illustrative):

```json
{
  "timestamp": "2026-12-22T07:20:00+00:00",
  "cpu_usage": 2.4,
  "ram_usage": 51.3,
  "disk_usage": 41.7,
  "uptime_seconds": 1406040
}
```

| Field | Description |
| --- | --- |
| `timestamp` | Timezone-aware ISO 8601 response timestamp |
| `cpu_usage` | CPU utilization percentage over the sampling interval |
| `ram_usage` | Memory utilization percentage |
| `disk_usage` | Disk utilization percentage reported by SysMon |
| `uptime_seconds` | System uptime in seconds |

These are operating system metrics visible to the Django process, not measurements exclusive to Intro to Rhythm. In a virtualized environment, their scope depends on the environment in which SysMon runs.

### Access and Error Handling

The endpoint uses Django session authentication and requires an authenticated, active staff superuser. Hiding the dashboard in the template is supplementary; access is enforced independently by the view.

| HTTP status | Description |
| --- | --- |
| 200 | Metrics successfully collected |
| 403 | Permission denied |
| 405 | Unsupported request method (including HEAD and POST) |
| 503 | Metrics temporarily unavailable due to a handled collection error |

Metrics responses are not cached. The dashboard validates the response and retains the last successful values if a request fails, while showing a disconnected status.

## Performance and Resource Usage

The implementation is designed to minimize additional infrastructure and resource consumption.

- **Server:** Metrics are collected inside existing Django/Gunicorn workers only when requested. Each sample uses a 250 ms CPU sampling interval, which can occupy a synchronous worker while the measurement is taken.
- **Polling:** A request is scheduled approximately five seconds after the preceding request finishes. Requests do not overlap within one dashboard instance. Polling is suspended while the browser tab is hidden and resumes when it becomes visible.
- **Browser:** The five-minute graph history contains approximately 60 samples per dashboard tab. Graph rendering occurs on the client.
- **Storage:** No metrics are written to the database or to historical monitoring files.
- **Idle behavior:** With no dashboard polling or other clients requesting metrics, the feature performs no scheduled collection. Imported modules can remain resident in the web worker's memory.

Actual memory overhead depends on Python, imported dependencies, and the deployment configuration. No measured per-worker overhead or production benchmark is asserted here.

To estimate the standalone SysMon memory footprint on Linux, activate the project's virtual environment and compare the following peak RSS measurements:

```bash
/usr/bin/time -f 'Peak RSS: %M KB' python -c 'pass'
/usr/bin/time -f 'Peak RSS: %M KB' python -c 'from sysmon import get_metrics'
/usr/bin/time -f 'Peak RSS: %M KB' python -c 'from sysmon import get_metrics; get_metrics(cpu_interval=0.25)'
```

These are standalone Python process measurements, not exact measurements of retained or incremental Gunicorn worker memory.

## Deployment

From the backend directory on the production server, with the correct virtual environment activated:

```bash
git pull --ff-only origin main
source venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
python manage.py check
python manage.py collectstatic --noinput
```

Restart the Gunicorn service serving Intro to Rhythm after deploying Python code or dependency changes. No database migrations or new Nginx configuration are required for this feature under the existing deployment layout.

### Static Files

The application source CSS and JavaScript must be committed to Git. The backend's top-level `static/` directory is generated by `collectstatic` and is not the source directory.

In the backend's `.gitignore`, the rule is anchored to the backend root:

```gitignore
/static/
```

A broad rule such as `static/` can accidentally exclude Django applications' nested static directories.

If the dashboard appears unstyled or remains at "Connecting...", check that Django can discover and collect the assets:

```bash
python manage.py findstatic admin_monitoring/dashboard.css
python manage.py findstatic admin_monitoring/dashboard.js
python manage.py collectstatic --noinput
ls -lah static/admin_monitoring/
```

Verify that the production static URLs return the correct asset types, then hard-refresh the admin page.

## Testing

Run the monitoring application's regression tests:

```bash
python manage.py test admin_monitoring -v 2
```

Run the full project test suite:

```bash
python manage.py test -v 2
```

The monitoring tests mock SysMon to verify permissions, successful responses, method restrictions, collection error handling, and disabled caching without relying on actual machine utilization.

An unauthenticated production check can be performed without passing any credentials:

```bash
curl -i https://introtorhythm.com/admin/system-metrics/
```

The expected result is HTTP 403 with `{"error": "Permission denied."}`. Use a GET request for this check; `curl -I` sends HEAD and is expected to return HTTP 405.

To verify authenticated functionality, sign into the admin as a superuser, confirm that live metric values appear, and leave the dashboard open long enough to see the chart populate.

## Limitations

- The graph does not retain history across page reloads.
- Data collection pauses when the dashboard tab is hidden; missing samples are not backfilled.
- The initial graph fills gradually over approximately five minutes.
- The endpoint reports point-in-time system metrics; it is not an alerting or long-term observability service.

## Future Development

Potential enhancements include service health checks for Gunicorn, Nginx, Icecast and Ezstream; resource-intensive process lists; persistent historical metrics; and a reusable Django monitoring package for other projects.

These are potential enhancements, not features of the v1.4.0 release.

## Related Projects

- [Intro to Rhythm](https://github.com/seanpierce/introtorhythm.com)
- [SysMon source code](https://github.com/seanpierce/sysmon)
- [SysMon Wiki](https://github.com/seanpierce/sysmon/wiki)
- [SysMon on PyPI](https://pypi.org/project/seanpierce-sysmon/)
- [Django Unfold](https://github.com/unfoldadmin/django-unfold)
