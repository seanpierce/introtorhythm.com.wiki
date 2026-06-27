I'm documenting processes and procedures here so that I remember what the heck to do when something (eventually) goes wrong. 

## Services

All long-running processes and services use `systemd` to ensure uptime. Processes include:

* Nginx
* Gunicorn
* PM2 (the chat server)
* ezstream (the background stream when not live streaming)

To stop, start, restart the `systemd` processes, run: `sudo systemd [start, stop, restart] [service]`

To check the status of a service, run: `sudo systemctl status [service]`

To view the logs from these services, run: `sudo journalctl -u [service] -n 10 --no-pager`
