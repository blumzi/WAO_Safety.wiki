# Theory of operation

## Contact point
There is one and only-one point of access to the safety information at the **WAO**, the ``last-safety-daemon`` service running on the machine named **last0** (_10.23.1.25:8001_).  When asked, it will provide an answer to whether it is safe to operate, either the whole compound or a specific project on the compound.

## Stations
* A ``station`` can be enabled/disabled in its configuration section.
* It defines how it is contacted (serial port, HTTP url, TCP port, etc)
* For each enabled ``station`` the service runs ``fetcher()`` thread.
* The ``fetcher()`` periodically tries to contact its ``station`` and get a ``reading``.  The interval (in seconds) between readings is in the ``station``'s configuration section.
* If a ``station`` is disabled (with ``enabled = false``) there will be no corresponding ``fetcher``.
* All the ``sensors`` configured with ``source`` on the disabled ``station`` will be disabled accordingly.
* The ``station``'s configuration section declares all the ``datum``s (data points) that it provides.
* If the ``station``'s ``fetcher()`` method succeeds and there is a ``saver()`` method, it will be called to save the reading (usually to the database)

Let's look at one station, the VantagePro2 by Davis Instruments, through its configuration:
```toml
[stations.davis]
     datums = [
        "barometer", "inside_temperature", "inside_humidity",
        "outside_temperature", "wind_speed", "wind_direction",
        "outside_humidity", "rain_rate", "uv", "solar_radiation"
    ]
    serial = "/dev/ttyUSB0"
    baud = 19200
    timeout = 5
    interval = 60
    enabled = true
```

* The station's ``fetcher()`` thread will contact the station via the ``/dev/ttyUSB0`` serial port, at ``19200`` baud rate, every ``60`` seconds.
* A ``read`` timeout of ``5`` seconds will be enforced, i.e. if the station does not answer within ``5`` seconds the ``fetch`` will fail.
* The station will remember the last **_N_** readings, where **_N_** is the maximal number of readings required for any of the sensors that use the station as their ``source``
* **_NOTE_**: If any of the station's datums is faulty (e.g. the wind vane gets broken) we can simply delete the related datums (i.e ``wind_speed`` and ``wind_direction`` from the ``datums`` list.  If any sensor uses ``davis:wind_speed`` or ``davis:wind_direction`` as its ``source``, it will get automatically disabled

## Sensors
``Sensors`` (either global or project-specific) are defined in the configuration file
* In order for the current conditions to be considered ``safe``, **ALL** the enabled sensors **MUST** be safe.
* Each ``sensor`` defines the number of readings (``nreadings`` in the configuration section) it needs in order to decide whether it is ``safe`` or not.
* The ``sensor`` defines``min``  (default: 0) and ``max`` (default: max-float) values.  The ``sensor`` will be safe _if-and-only-if_ all the last ``nreadings`` are within this safety range.

### Settling
If a sensor has a ``settling`` value (in seconds) then:
* As usual, the sensor will be safe as long as all its readings are within the safety range
* As soon as at least one reading is ``unsafe`` the sensor will be ``unsafe``
* When **ALL** the readings become ``safe`` again the sensor will enter its ``settling`` period

During the settling period the ``sensor`` will stay ``unsafe``.  It will return to ``safe`` **ONLY** after a whole stretch of ``settling`` time will pass without **ANY** ``unsafe`` readings.

This mechanism provides an _anti-jitter_ feature for safety decisions.

As an example, let's sa we have a ``wind-speed`` sensor with the configuration:
```toml
[sensors.wind-speed]    # [km/h]
    enabled = true
    max = 40
    source = "davis:wind_speed"
    nreadings = 5
    settling = 800
```

The sensor:
* Is enabled
* Requires ``5`` readings to decide if it is safe
* Has a minimal value of ``0`` (by default) and a maximal value of ``40`` (by configuration)
* It gets the data from the ``wind_speed`` datum ``davis`` weather station
* It has a settling period of ``800`` seconds (15 minutes).
* A reading is taken from the station every ``30`` seconds (from the ``davis`` station configuration)

Let's assume the sensor has been safe for a while, i.e. all the latest 5 readings were less than 40 km/h.<br>
The wind picks up and stays above 40 km/h for a while.  A few readings will be ``unsafe`` so the sensor will be ``unsafe``<br>
In order for the sensor to become ``safe`` again:
* 5 consecutive readings need to be ``safe`` to start the settling period
* At least 15 minutes need to pass during which the wind stays below 40 km/h.  If at most one reading is above that, the sensor will become ``unsafe`` and the whole cycle will be reinitiated.
* To summarize, the sensor will only return to ``safe`` after a period of ``2.5 + 15 = 17.5`` minutes of consecutive ``safe`` readings.

# When are decisions made

The ``is_safe`` value is calcullated upon request, i.e. when an API request is made either to the global or the project-specific URL

* Each ``sensor``'s safety value is calcullated according to its defined number of readings, safety range and settling period
* A collective ``is_safe`` value is calcullated by logically ``AND``-ing all the sensors
* The collective ``is_safe`` value is returned, including (in case it is not safe) the list of reasons why.
