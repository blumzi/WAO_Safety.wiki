# Configuration

## The configuration file
The ``last-safety-daemon`` service is configured by the ``~ocs/python/WAO_Safety/config/safety.toml`` [TOML](https://toml.io/en/) file.

The file is maintained via ``git``, so everytime we modify it we can keep a history of the changes.

As the file is a ``.toml`` file (a rigurous format based on the veteran Windows ``.ini`` format), it is editable with any text editor.
Please keep it clean and (if possible) adequately commented.

In order to make the service aware of any changes to the configuration it needs to be [restarted](software#restart).

## What can (or should) be configured

### Stations
* New ones cannot be added to the configuration files, as software drivers need to be added for new stations.
* An existing station can be enabled/disabled using the ``enabled = true/false`` attribute.  When a station is disabled, all the sensors using its datum will get automatically disabled
* The ``timeout`` value may be changed
* The ``interval`` value may be changed.  This will make the fetching of readings from the station either more or less frequent.

### Sensors
* Can be ``enabled`` or disabled.  A disabled sensor will not affect the ``is_safe`` value.
* New sensors may be added, as long as they use a datum from an existing station.  See example below.
* ``nreadings``, ``min``, ``max`` and ``settling`` values may be changed
* ``settling`` may be commented out.  The respective sensor will no longer have a settling period.

Example:<br>
Let's add a ``rain`` sensor, with the following attributes:
* The source will be the ``rain_rate`` datum from the ``davis`` station
* The ``rain_rate`` contains _rain-click_ counts (1count == 2mm/hour).  So we may want a ``min`` of ``0`` and a ``max`` of ``1``.  This will make the sensor ``safe`` only if there's no rain at all.
* The ``davis`` station is read once every 30 seconds, so we may want just 2 ``unsafe`` readings to declare the sensor as ``unsafe``
* After there was no rain for two consecutive readings we want a settling period of 15 minutes

The following configuration will do it:
```toml
[sensors.wind-speed]    # [km/h]
    enabled = true
    min = 0
    max = 1
    source = "davis:rain_rate"
    nreadings = 2
    settling = 800
```
Remember, the service needs to be [restarted](software#restart) to re-read the configuration file.

## The current configuration

We can ask the ``last-safety-daemon`` service itself to dump the configuration _as-currently-in-use_ by querying ``http://10.23.1.25:8001/docs``.

We may get something like (_be brave, you asked for it_ ...):


```javascript
{
  "projects": [
    "last",
    "mast",
    "wfast",
    "past"
  ],
  "station_settings": {
    "davis": {
      "enabled": true,
      "interval": 60,
      "nreadings": 7,
      "datums": [
        "barometer",
        "inside_temperature",
        "inside_humidity",
        "outside_temperature",
        "wind_speed",
        "wind_direction",
        "outside_humidity",
        "rain_rate",
        "uv",
        "solar_radiation"
      ],
      "serial": "/dev/ttyUSB0",
      "baud": 19200,
      "timeout": 5,
      "write_timeout": 2
    },
    "inside-arduino": {
      "enabled": true,
      "interval": 60,
      "nreadings": 1,
      "datums": [
        "temperature_in",
        "pressure_in",
        "visible_lux_in",
        "presence",
        "flame",
        "co2",
        "raw_h2",
        "raw_ethanol",
        "voc"
      ],
      "serial": "/dev/ttyUSB1",
      "baud": 115200,
      "timeout": 2,
      "write_timeout": 2
    },
    "outside-arduino": {
      "enabled": true,
      "interval": 60,
      "nreadings": 5,
      "datums": [
        "temperature_out",
        "humidity_out",
        "pressure_out",
        "dew_point",
        "visible_lux_out",
        "ir_luminosity",
        "wind_speed",
        "wind_direction"
      ],
      "serial": "/dev/ttyACM0",
      "baud": 115200,
      "timeout": 2,
      "write_timeout": 2
    },
    "cyclope": {
      "enabled": true,
      "interval": 60,
      "nreadings": 1,
      "datums": [
        "seeing_zenith",
        "R0"
      ],
      "host": "x.y.z.w",
      "port": 12345
    },
    "tessw": {
      "enabled": true,
      "interval": 60,
      "nreadings": 3,
      "datums": [
        "cover"
      ],
      "host": "x.y.z.w",
      "port": 12345
    },
    "internal": {
      "enabled": true,
      "interval": 30,
      "nreadings": 1,
      "datums": [
        "sun-elevation",
        "human-intervention"
      ]
    }
  },
  "sensors": {
    "default": [
      {
        "name": "sun",
        "settings": {
          "enabled": true,
          "project": "default",
          "source": "internal:sun-elevation",
          "station": "internal",
          "datum": "sun-elevation",
          "became_safe": "0001-01-01T00:00:00",
          "dawn": -13,
          "dusk": -14.3
        },
        "values": 56.73190317998351,
        "reasons": [
          "sensor 'sun': elevation 56.73 [deg] is higher than the dawn (AM) elevation setting (-13.00 [deg])"
        ],
        "safe": false
      },
      {
        "name": "human-intervention",
        "settings": {
          "enabled": true,
          "project": "default",
          "source": "internal:human-intervention",
          "station": "internal",
          "datum": "human-intervention",
          "became_safe": "0001-01-01T00:00:00",
          "human_intervention_file": null
        },
        "values": false,
        "reasons": [],
        "safe": true
      },
      {
        "name": "humidity",
        "settings": {
          "enabled": true,
          "project": "default",
          "source": "davis:inside_humidity",
          "station": "davis",
          "datum": "inside_humidity",
          "became_safe": "0001-01-01T00:00:00",
          "min": 0,
          "max": 90,
          "settling": 600,
          "nreadings": 3
        },
        "values": [
          30,
          30,
          30
        ],
        "reasons": null,
        "settling_delta": 600,
        "safe": true
      },
      {
        "name": "wind-speed",
        "settings": {
          "enabled": true,
          "project": "default",
          "source": "davis:wind_speed",
          "station": "davis",
          "datum": "wind_speed",
          "became_safe": "0001-01-01T00:00:00",
          "min": 0,
          "max": 40,
          "settling": 800,
          "nreadings": 5
        },
        "values": [
          1.8641182099494202,
          5.592354629848261,
          4.349609156548647,
          2.485490946599227,
          2.485490946599227
        ],
        "reasons": null,
        "settling_delta": 800,
        "safe": true
      },
      {
        "name": "cloud-cover",
        "settings": {
          "enabled": true,
          "project": "default",
          "source": "tessw:cover",
          "station": "tessw",
          "datum": "cover",
          "became_safe": "0001-01-01T00:00:00",
          "min": 0,
          "max": 45,
          "settling": 600,
          "nreadings": 3
        },
        "values": [],
        "reasons": [],
        "settling_delta": 600
      },
      {
        "name": "dew-point",
        "settings": {
          "enabled": true,
          "project": "default",
          "source": "outside-arduino:dew_point",
          "station": "outside-arduino",
          "datum": "dew_point",
          "became_safe": "0001-01-01T00:00:00",
          "min": 0,
          "max": 15,
          "settling": 600,
          "nreadings": 5
        },
        "values": [
          -235.66,
          -235.66,
          -235.66,
          -235.66,
          -235.66
        ],
        "reasons": [
          "sensor 'dew-point': 5 out of 5 are out of range (min=0, max=15), values=[-235.66, -235.66, -235.66, -235.66, -235.66]"
        ],
        "settling_delta": 600,
        "safe": false,
        "started_settling": "0001-01-01T00:00:00"
      }
    ],
    "last": [
      {
        "name": "sun",
        "settings": {
          "enabled": true,
          "project": "last",
          "source": "internal:sun-elevation",
          "station": "internal",
          "datum": "sun-elevation",
          "became_safe": "0001-01-01T00:00:00",
          "dawn": -13,
          "dusk": -14.3
        },
        "values": 56.73190774278565,
        "reasons": [
          "sensor 'sun': elevation 56.73 [deg] is higher than the dawn (AM) elevation setting (-13.00 [deg])"
        ],
        "safe": false
      },
      {
        "name": "human-intervention",
        "settings": {
          "enabled": true,
          "project": "last",
          "source": "internal:human-intervention",
          "station": "internal",
          "datum": "human-intervention",
          "became_safe": "0001-01-01T00:00:00",
          "human_intervention_file": null
        },
        "values": false,
        "reasons": [],
        "safe": true
      },
      {
        "name": "humidity",
        "settings": {
          "enabled": true,
          "project": "last",
          "source": "davis:inside_humidity",
          "station": "davis",
          "datum": "inside_humidity",
          "became_safe": "0001-01-01T00:00:00",
          "min": 0,
          "max": 90,
          "settling": 600,
          "nreadings": 3
        },
        "values": [
          30,
          30,
          30
        ],
        "reasons": null,
        "settling_delta": 600,
        "safe": true
      },
      {
        "name": "wind-speed",
        "settings": {
          "enabled": true,
          "project": "last",
          "source": "davis:wind_speed",
          "station": "davis",
          "datum": "wind_speed",
          "became_safe": "0001-01-01T00:00:00",
          "min": 0,
          "max": 35,
          "settling": 800,
          "nreadings": 7
        },
        "values": [
          5.592354629848261,
          4.349609156548647,
          1.8641182099494202,
          5.592354629848261,
          4.349609156548647,
          2.485490946599227,
          2.485490946599227
        ],
        "reasons": null,
        "settling_delta": 800,
        "safe": true
      },
      {
        "name": "cloud-cover",
        "settings": {
          "enabled": true,
          "project": "last",
          "source": "tessw:cover",
          "station": "tessw",
          "datum": "cover",
          "became_safe": "0001-01-01T00:00:00",
          "min": 0,
          "max": 45,
          "settling": 600,
          "nreadings": 3
        },
        "values": [],
        "reasons": [],
        "settling_delta": 600
      },
      {
        "name": "dew-point",
        "settings": {
          "enabled": true,
          "project": "last",
          "source": "outside-arduino:dew_point",
          "station": "outside-arduino",
          "datum": "dew_point",
          "became_safe": "0001-01-01T00:00:00",
          "min": 0,
          "max": 15,
          "settling": 600,
          "nreadings": 5
        },
        "values": [
          -235.66,
          -235.66,
          -235.66,
          -235.66,
          -235.66
        ],
        "reasons": [
          "sensor 'dew-point': 5 out of 5 are out of range (min=0, max=15), values=[-235.66, -235.66, -235.66, -235.66, -235.66]"
        ],
        "settling_delta": 600,
        "safe": false,
        "started_settling": "0001-01-01T00:00:00"
      }
    ],
    "mast": [
      {
        "name": "sun",
        "settings": {
          "enabled": true,
          "project": "mast",
          "source": "internal:sun-elevation",
          "station": "internal",
          "datum": "sun-elevation",
          "became_safe": "0001-01-01T00:00:00",
          "dawn": -12,
          "dusk": -17
        },
        "values": 56.73191174282465,
        "reasons": [
          "sensor 'sun': elevation 56.73 [deg] is higher than the dawn (AM) elevation setting (-12.00 [deg])"
        ],
        "safe": false
      },
      {
        "name": "human-intervention",
        "settings": {
          "enabled": true,
          "project": "mast",
          "source": "internal:human-intervention",
          "station": "internal",
          "datum": "human-intervention",
          "became_safe": "0001-01-01T00:00:00",
          "human_intervention_file": null
        },
        "values": false,
        "reasons": [],
        "safe": true
      },
      {
        "name": "humidity",
        "settings": {
          "enabled": true,
          "project": "mast",
          "source": "davis:inside_humidity",
          "station": "davis",
          "datum": "inside_humidity",
          "became_safe": "0001-01-01T00:00:00",
          "min": 0,
          "max": 90,
          "settling": 600,
          "nreadings": 3
        },
        "values": [
          30,
          30,
          30
        ],
        "reasons": null,
        "settling_delta": 600,
        "safe": true
      },
      {
        "name": "wind-speed",
        "settings": {
          "enabled": true,
          "project": "mast",
          "source": "davis:wind_speed",
          "station": "davis",
          "datum": "wind_speed",
          "became_safe": "0001-01-01T00:00:00",
          "min": 0,
          "max": 40,
          "settling": 800,
          "nreadings": 5
        },
        "values": [
          1.8641182099494202,
          5.592354629848261,
          4.349609156548647,
          2.485490946599227,
          2.485490946599227
        ],
        "reasons": null,
        "settling_delta": 800,
        "safe": true
      },
      {
        "name": "cloud-cover",
        "settings": {
          "enabled": true,
          "project": "mast",
          "source": "tessw:cover",
          "station": "tessw",
          "datum": "cover",
          "became_safe": "0001-01-01T00:00:00",
          "min": 0,
          "max": 45,
          "settling": 600,
          "nreadings": 3
        },
        "values": [],
        "reasons": [],
        "settling_delta": 600
      },
      {
        "name": "dew-point",
        "settings": {
          "enabled": true,
          "project": "mast",
          "source": "outside-arduino:dew_point",
          "station": "outside-arduino",
          "datum": "dew_point",
          "became_safe": "0001-01-01T00:00:00",
          "min": 0,
          "max": 15,
          "settling": 600,
          "nreadings": 5
        },
        "values": [
          -235.66,
          -235.66,
          -235.66,
          -235.66,
          -235.66
        ],
        "reasons": [
          "sensor 'dew-point': 5 out of 5 are out of range (min=0, max=15), values=[-235.66, -235.66, -235.66, -235.66, -235.66]"
        ],
        "settling_delta": 600,
        "safe": false,
        "started_settling": "0001-01-01T00:00:00"
      }
    ],
    "wfast": [
      {
        "name": "sun",
        "settings": {
          "enabled": true,
          "project": "wfast",
          "source": "internal:sun-elevation",
          "station": "internal",
          "datum": "sun-elevation",
          "became_safe": "0001-01-01T00:00:00",
          "dawn": -13,
          "dusk": -14.3
        },
        "values": 56.731915660008276,
        "reasons": [
          "sensor 'sun': elevation 56.73 [deg] is higher than the dawn (AM) elevation setting (-13.00 [deg])"
        ],
        "safe": false
      },
      {
        "name": "human-intervention",
        "settings": {
          "enabled": true,
          "project": "wfast",
          "source": "internal:human-intervention",
          "station": "internal",
          "datum": "human-intervention",
          "became_safe": "0001-01-01T00:00:00",
          "human_intervention_file": null
        },
        "values": false,
        "reasons": [],
        "safe": true
      },
      {
        "name": "humidity",
        "settings": {
          "enabled": true,
          "project": "wfast",
          "source": "davis:inside_humidity",
          "station": "davis",
          "datum": "inside_humidity",
          "became_safe": "0001-01-01T00:00:00",
          "min": 0,
          "max": 90,
          "settling": 600,
          "nreadings": 3
        },
        "values": [
          30,
          30,
          30
        ],
        "reasons": null,
        "settling_delta": 600,
        "safe": true
      },
      {
        "name": "wind-speed",
        "settings": {
          "enabled": true,
          "project": "wfast",
          "source": "davis:wind_speed",
          "station": "davis",
          "datum": "wind_speed",
          "became_safe": "0001-01-01T00:00:00",
          "min": 0,
          "max": 40,
          "settling": 800,
          "nreadings": 5
        },
        "values": [
          1.8641182099494202,
          5.592354629848261,
          4.349609156548647,
          2.485490946599227,
          2.485490946599227
        ],
        "reasons": null,
        "settling_delta": 800,
        "safe": true
      },
      {
        "name": "cloud-cover",
        "settings": {
          "enabled": true,
          "project": "wfast",
          "source": "tessw:cover",
          "station": "tessw",
          "datum": "cover",
          "became_safe": "0001-01-01T00:00:00",
          "min": 0,
          "max": 45,
          "settling": 600,
          "nreadings": 3
        },
        "values": [],
        "reasons": [],
        "settling_delta": 600
      },
      {
        "name": "dew-point",
        "settings": {
          "enabled": true,
          "project": "wfast",
          "source": "outside-arduino:dew_point",
          "station": "outside-arduino",
          "datum": "dew_point",
          "became_safe": "0001-01-01T00:00:00",
          "min": 0,
          "max": 15,
          "settling": 600,
          "nreadings": 5
        },
        "values": [
          -235.66,
          -235.66,
          -235.66,
          -235.66,
          -235.66
        ],
        "reasons": [
          "sensor 'dew-point': 5 out of 5 are out of range (min=0, max=15), values=[-235.66, -235.66, -235.66, -235.66, -235.66]"
        ],
        "settling_delta": 600,
        "safe": false,
        "started_settling": "0001-01-01T00:00:00"
      }
    ],
    "past": [
      {
        "name": "sun",
        "settings": {
          "enabled": true,
          "project": "past",
          "source": "internal:sun-elevation",
          "station": "internal",
          "datum": "sun-elevation",
          "became_safe": "0001-01-01T00:00:00",
          "dawn": -13,
          "dusk": -14.3
        },
        "values": 56.73191974867133,
        "reasons": [
          "sensor 'sun': elevation 56.73 [deg] is higher than the dawn (AM) elevation setting (-13.00 [deg])"
        ],
        "safe": false
      },
      {
        "name": "human-intervention",
        "settings": {
          "enabled": true,
          "project": "past",
          "source": "internal:human-intervention",
          "station": "internal",
          "datum": "human-intervention",
          "became_safe": "0001-01-01T00:00:00",
          "human_intervention_file": null
        },
        "values": false,
        "reasons": [],
        "safe": true
      },
      {
        "name": "humidity",
        "settings": {
          "enabled": true,
          "project": "past",
          "source": "davis:inside_humidity",
          "station": "davis",
          "datum": "inside_humidity",
          "became_safe": "0001-01-01T00:00:00",
          "min": 0,
          "max": 90,
          "settling": 600,
          "nreadings": 3
        },
        "values": [
          30,
          30,
          30
        ],
        "reasons": null,
        "settling_delta": 600,
        "safe": true
      },
      {
        "name": "wind-speed",
        "settings": {
          "enabled": true,
          "project": "past",
          "source": "davis:wind_speed",
          "station": "davis",
          "datum": "wind_speed",
          "became_safe": "0001-01-01T00:00:00",
          "min": 0,
          "max": 40,
          "settling": 800,
          "nreadings": 5
        },
        "values": [
          1.8641182099494202,
          5.592354629848261,
          4.349609156548647,
          2.485490946599227,
          2.485490946599227
        ],
        "reasons": null,
        "settling_delta": 800,
        "safe": true
      },
      {
        "name": "cloud-cover",
        "settings": {
          "enabled": true,
          "project": "past",
          "source": "tessw:cover",
          "station": "tessw",
          "datum": "cover",
          "became_safe": "0001-01-01T00:00:00",
          "min": 0,
          "max": 45,
          "settling": 600,
          "nreadings": 3
        },
        "values": [],
        "reasons": [],
        "settling_delta": 600
      },
      {
        "name": "dew-point",
        "settings": {
          "enabled": true,
          "project": "past",
          "source": "outside-arduino:dew_point",
          "station": "outside-arduino",
          "datum": "dew_point",
          "became_safe": "0001-01-01T00:00:00",
          "min": 0,
          "max": 15,
          "settling": 600,
          "nreadings": 5
        },
        "values": [
          -235.66,
          -235.66,
          -235.66,
          -235.66,
          -235.66
        ],
        "reasons": [
          "sensor 'dew-point': 5 out of 5 are out of range (min=0, max=15), values=[-235.66, -235.66, -235.66, -235.66, -235.66]"
        ],
        "settling_delta": 600,
        "safe": false,
        "started_settling": "0001-01-01T00:00:00"
      }
    ]
  },
  "stations_in_use": [
    "internal",
    "davis",
    "tessw",
    "outside-arduino"
  ],
  "toml": {
    "server": {
      "host": "0.0.0.0",
      "port": 8001
    },
    "global": {
      "projects": [
        "last",
        "mast",
        "wfast",
        "past"
      ],
      "stations": [
        "davis",
        "insuide-arduino",
        "outside-ardino",
        "cyclope",
        "tessw",
        "internal"
      ]
    },
    "location": {
      "longitude": 35.041,
      "latitude": 30.053,
      "elevation": 415.4
    },
    "database": {
      "host": "last0",
      "name": "last_operational",
      "user": "ocs",
      "password": "physics",
      "schema": "sensors"
    },
    "stations": {
      "davis": {
        "datums": [
          "barometer",
          "inside_temperature",
          "inside_humidity",
          "outside_temperature",
          "wind_speed",
          "wind_direction",
          "outside_humidity",
          "rain_rate",
          "uv",
          "solar_radiation"
        ],
        "serial": "/dev/ttyUSB0",
        "baud": 19200,
        "timeout": 5,
        "interval": 60,
        "enabled": true
      },
      "inside-arduino": {
        "datums": [
          "temperature_in",
          "pressure_in",
          "visible_lux_in",
          "presence",
          "flame",
          "co2",
          "raw_h2",
          "raw_ethanol",
          "voc"
        ],
        "serial": "/dev/ttyUSB1",
        "baud": 115200,
        "timeout": 2,
        "interval": 60,
        "enabled": true
      },
      "outside-arduino": {
        "datums": [
          "temperature_out",
          "humidity_out",
          "pressure_out",
          "dew_point",
          "visible_lux_out",
          "ir_luminosity",
          "wind_speed",
          "wind_direction"
        ],
        "serial": "/dev/ttyACM0",
        "baud": 115200,
        "timeout": 2,
        "interval": 60,
        "enabled": true
      },
      "cyclope": {
        "datums": [
          "seeing_zenith",
          "R0"
        ],
        "host": "x.y.z.w",
        "port": 12345,
        "interval": 60,
        "enabled": true
      },
      "tessw": {
        "datums": [
          "cover"
        ],
        "host": "x.y.z.w",
        "port": 12345,
        "interval": 60,
        "enabled": true
      },
      "internal": {
        "datums": [
          "sun-elevation",
          "human-intervention"
        ],
        "enabled": true,
        "interval": 30,
        "human-intervention-file": "config/human_intervention.json"
      }
    },
    "sensors": {
      "sun": {
        "enabled": true,
        "source": "internal:sun-elevation",
        "dusk": -14.3,
        "dawn": -13,
        "station": "internal",
        "datum": "sun-elevation"
      },
      "human-intervention": {
        "enabled": true,
        "source": "internal:human-intervention",
        "filename": "config/human_intervention.json",
        "station": "internal",
        "datum": "human-intervention"
      },
      "humidity": {
        "enabled": true,
        "max": 90,
        "source": "davis:inside_humidity",
        "nreadings": 3,
        "settling": 600,
        "station": "davis",
        "datum": "inside_humidity"
      },
      "wind-speed": {
        "enabled": true,
        "max": 40,
        "source": "davis:wind_speed",
        "nreadings": 5,
        "settling": 800,
        "station": "davis",
        "datum": "wind_speed"
      },
      "cloud-cover": {
        "enabled": true,
        "max": 45,
        "source": "tessw:cover",
        "nreadings": 3,
        "settling": 600,
        "station": "tessw",
        "datum": "cover"
      },
      "dew-point": {
        "enabled": true,
        "max": 15,
        "source": "outside-arduino:dew_point",
        "nreadings": 5,
        "settling": 600,
        "station": "outside-arduino",
        "datum": "dew_point"
      }
    },
    "last": {
      "sensors": {
        "wind-speed": {
          "enabled": true,
          "max": 35,
          "nreadings": 7,
          "source": "davis:wind_speed",
          "settling": 800
        }
      }
    },
    "mast": {
      "sensors": {
        "sun": {
          "enabled": true,
          "source": "internal:sun-elevation",
          "dusk": -17,
          "dawn": -12
        }
      }
    }
  },
  "enabled_stations": [
    "davis",
    "inside-arduino",
    "outside-arduino",
    "cyclope",
    "tessw",
    "internal"
  ],
  "filename": "config/safety.toml",
  "database": {
    "host": "last0",
    "name": "last_operational",
    "user": "ocs",
    "password": "physics",
    "schema": "sensors"
  },
  "server": {
    "host": "0.0.0.0",
    "port": 8001
  },
  "location": {
    "longitude": 35.041,
    "latitude": 30.053,
    "elevation": 415.4
  },
  "_initialized": true
}
```