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

This mechanism provides a _non-jitter_ behavior for safety decisions.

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
* Requires 5 readings to decide if it is safe
* Has a minimal value of 0 (by default) and a maximal value of 40 (by configuration)
* It gets the data from the ``wind_speed`` datum ``davis`` weather station
# Decision time

* Each ``sensor``'s safety value is calcullated whenever an API query that involves the ``sensor`` is received