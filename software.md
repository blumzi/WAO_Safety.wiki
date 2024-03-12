# The ``last-safety-daemon`` service

It runs on **last0**.  As for any Linux service we can use the following commands to control it.

## Status
To see what's the satus:
```bash
$ sudo systemctl status last-safety-daemon
```
will produce, assuming the service is running:
```bash
ocs@last0:~$ systemctl status last-safety-daemon
● last-safety-daemon.service - LAST safety data-gathering service
     Loaded: loaded (/etc/systemd/system/last-safety-daemon.service; enabled; vendor preset: enabled)
     Active: active (running) since Tue 2024-03-12 10:11:14 UTC; 39min ago
   Main PID: 425244 (last-safety-dae)
      Tasks: 74 (limit: 76902)
     Memory: 206.8M
     CGroup: /system.slice/last-safety-daemon.service
             ├─425244 /bin/bash /home/ocs/python/WAO_Safety/bin/last-safety-daemon start
             ├─425248 python3 /home/ocs/python/WAO_Safety/main.py
             ├─425313 /home/ocs/python/WAO_Safety/venv/bin/python3 -c from multiprocessing.resource_tracker import main;main(4)
             └─425314 /home/ocs/python/WAO_Safety/venv/bin/python3 -c from multiprocessing.spawn import spawn_main; spawn_main(tracker_fd=5, pipe_handle=7) --multiprocessing-fork
```

## Stop
To stop the service use:
```bash
$ sudo systemctl stop last-safety-daemon
```

## Restart
To restart the service (e.g. after modifying the configuration file)
```bash
$ sudo systemctl restart last-safety-daemon
```

## Logs
The safety daemon writes a daily log in ``/var/log/last/<date>/safety-daemon.txt``.  To see the whole fun part, as it happens, use:
```bash
$ tail -f /var/log/last/2024-03-12/safety-daemon.txt
```
To see stuff like:
```
2024-03-12 10:54:17,651 - DEBUG    - {station:latest_readings:425314:loop-thread:140392875943680} -  datum 'dew_point': all values: [-2.33, -2.33, -2.33, -2.33, -2.33], latest values: [-2.33, -2.33, -2.33, -2.33, -2.33]
2024-03-12 10:54:17,652 - DEBUG    - {station:calculate_sensors:425314:loop-thread:140392875943680} -  last   : sensor 'dew-point': values: [-2.33, -2.33, -2.33, -2.33, -2.33], is not safe, reasons: sensor 'dew-point': 5 out of 5 are out of range (min=0, max=15), values=[-2.33, -2.33, -2.33, -2.33, -2.33]
2024-03-12 10:54:17,652 - DEBUG    - {station:latest_readings:425314:loop-thread:140392875943680} -  datum 'dew_point': all values: [-2.33, -2.33, -2.33, -2.33, -2.33], latest values: [-2.33, -2.33, -2.33, -2.33, -2.33]
2024-03-12 10:54:17,652 - DEBUG    - {station:calculate_sensors:425314:loop-thread:140392875943680} -  mast   : sensor 'dew-point': values: [-2.33, -2.33, -2.33, -2.33, -2.33], is not safe, reasons: sensor 'dew-point': 5 out of 5 are out of range (min=0, max=15), values=[-2.33, -2.33, -2.33, -2.33, -2.33]
2024-03-12 10:54:17,652 - DEBUG    - {station:latest_readings:425314:loop-thread:140392875943680} -  datum 'dew_point': all values: [-2.33, -2.33, -2.33, -2.33, -2.33], latest values: [-2.33, -2.33, -2.33, -2.33, -2.33]
2024-03-12 10:54:17,652 - DEBUG    - {station:calculate_sensors:425314:loop-thread:140392875943680} -  wfast  : sensor 'dew-point': values: [-2.33, -2.33, -2.33, -2.33, -2.33], is not safe, reasons: sensor 'dew-point': 5 out of 5 are out of range (min=0, max=15), values=[-2.33, -2.33, -2.33, -2.33, -2.33]
2024-03-12 10:54:17,652 - DEBUG    - {station:latest_readings:425314:loop-thread:140392875943680} -  datum 'dew_point': all values: [-2.33, -2.33, -2.33, -2.33, -2.33], latest values: [-2.33, -2.33, -2.33, -2.33, -2.33]
2024-03-12 10:54:17,652 - DEBUG    - {station:calculate_sensors:425314:loop-thread:140392875943680} -  past   : sensor 'dew-point': values: [-2.33, -2.33, -2.33, -2.33, -2.33], is not safe, reasons: sensor 'dew-point': 5 out of 5 are out of range (min=0, max=15), values=[-2.33, -2.33, -2.33, -2.33, -2.33]
2024-03-12 10:54:17,717 - ERROR    - {cyclope:fetcher:425314:loop-thread:140392867550976} -  ['x.y.z.w':12345], Exception: [Errno -2] Name or service not known
2024-03-12 10:54:19,614 - DEBUG    - {inside-arduino:fetcher:425314:loop-thread:140392884336384} -  reading: {'datums': {'temperature_in': 26.25, 'pressure_in': None, 'visible_lux_in': 0.0, 'presence': 0, 'flame': 339, 'co2': 400, 'raw_h2': 13678, 'raw_ethanol': 19126, 'voc': 0}, 'tstamp': datetime.datetime(2024, 3, 12, 10, 54, 19, 614884)}

```
Your enjoyment is guaranteed :-)
