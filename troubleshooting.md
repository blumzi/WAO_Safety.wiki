# Troubleshooting

## Services

There are three services involved with the weather system.  They all run on **last0**.
* The `last-safety-daemon` gathers data from the weather stations, saves the data to the database and calculates the current status.
* The `postgresql `service maintains the database
* The `grafana `service queries the database and renders the various graphs

To get the currents status of the three services use:

    systemctl status postgresql grafana-server last-safety-daemon

Below is the output you'd get when all of them are running.

```bash
ocs@last0:~$ systemctl status postgresql grafana-server last-safety-daemon

● postgresql.service - PostgreSQL RDBMS
     Loaded: loaded (/lib/systemd/system/postgresql.service; enabled; vendor preset: enabled)
     Active: active (exited) since Sun 2024-09-01 13:47:53 UTC; 6 days ago
   Main PID: 4869 (code=exited, status=0/SUCCESS)
      Tasks: 0 (limit: 76902)
     Memory: 0B
     CGroup: /system.slice/postgresql.service

● grafana-server.service - Grafana instance
     Loaded: loaded (/lib/systemd/system/grafana-server.service; enabled; vendor preset: enabled)
     Active: active (running) since Sun 2024-09-01 13:47:53 UTC; 6 days ago
       Docs: http://docs.grafana.org
   Main PID: 4870 (grafana-server)
      Tasks: 69 (limit: 76902)
     Memory: 170.3M
     CGroup: /system.slice/grafana-server.service
             └─4870 /usr/sbin/grafana-server --config=/etc/grafana/grafana.ini --pidfile=/run/grafana/grafana-server.pid --packaging=deb cfg:default.paths.logs=/var/log/grafana cfg:default.paths.data=/var/lib/grafana cfg:default.paths.plugins=/var/lib/grafana/plugins cfg:default.paths.provisioning=/etc/grafana/provisioning

● last-safety-daemon.service - LAST safety data-gathering service
     Loaded: loaded (/lib/systemd/system/last-safety-daemon.service; enabled; vendor preset: enabled)
     Active: active (running) since Tue 2024-09-03 11:51:25 UTC; 4 days ago
   Main PID: 1224267 (last-safety-dae)
      Tasks: 74 (limit: 76902)
     Memory: 193.5M
     CGroup: /system.slice/last-safety-daemon.service
             ├─1224267 /bin/bash /home/ocs/python/WAO_Safety/bin/last-safety-daemon start
             ├─1224271 python3 /home/ocs/python/WAO_Safety/main.py
             ├─1224337 /home/ocs/python/WAO_Safety/venv/bin/python3 -c from multiprocessing.resource_tracker import main;main(4)
             └─1224338 /home/ocs/python/WAO_Safety/venv/bin/python3 -c from multiprocessing.spawn import spawn_main; spawn_main(tracker_fd=5, pipe_handle=7) --multiprocessing-fork

```

## Log file

The last-safety-daemon has a log file in `/var/log/last/<date>/safety-daemon.txt`

Here is a sample of the contents
```
2024-09-08 09:35:55,577 - INFO     - {outside-arduino:fetcher:1224338:loop-thread:140590587049728} -  got sensor readings
2024-09-08 09:36:43,094 - ERROR    - {cyclope:fetcher:1224338:loop-thread:140590578657024} -  ['x.y.z.w':12345], Exception: [Errno -2] Name or service not known
2024-09-08 09:36:43,877 - DEBUG    - {tessw:fetcher:1224338:loop-thread:140590570264320} -  Exception [Errno -2] Name or service not known (url=http://x.y.z.w:12345)
2024-09-08 09:36:44,741 - INFO     - {inside-arduino:fetcher:1224338:loop-thread:140590667024128} -  got sensor readings
2024-09-08 09:36:49,120 - DEBUG    - {davis:fetcher:1224338:loop-thread:140590675678976} -  got LOOP packet
```

This shows that at about 09:35 on 2024-09-08 the daemon polled the five defined stations and managed getting readings from three of them.

## Restarting
If any of the services is NOT **active** (e.g. the `grafana-server`) you can restart it by using:
```bash
systemctl restart grafana-service
```