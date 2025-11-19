
# Operational queries
These queries are intended for regular operations.  Automatic safety monitors or humans may query at any given time and use the response to decide (for example) whether to start, continue or terminate observing sessions.

## The global safety value
By querying the URL ``http://10.23.1.25:8001/is_safe`` we get the _compound-wise_ safety value

## The project-specific safety value
The **WAO** hosts a series of projects, each of them able to define which sensors (and what sensor values) influence their safety decision.

The project-specific URLs are ``http://10.23.1.25:8001/project-name/is_safe`` with the following projects currently recognized:
* last
* mast
* past
* wfast

## Responses
All the operational queries provide a **JSON** response.

When conditions are safe the query:
```bash
wget -o /dev/null -O - --no-proxy http://10.23.1.25:8001/is_safe | jq
```
produces:

```javascript
{
  "value": {
    "value": {
      "safe": false,
      "reasons": [
        "sensor 'sun': elevation 35.32 [deg] is higher than the dawn (AM) elevation setting (-13.00 [deg])"
      ]
    },
    "errors": null,
    "api_version": "1.0"
  },
  "errors": null,
  "api_version": "1.0"
}
```

When the conditions are **_NOT_** safe, the same query produces:

```javascript
{
  "safe": false,
  "reasons": [
    "sensor 'sun': elevation 50.99 [deg] is higher than the dawn (AM) elevation setting (-13.00 [deg])",
    "sensor 'human-intervention', reason='just so', from=2024-02-18T09:41:31.285081",
    "sensor 'wind-speed': only 5 (out of 7) are available: [4.97, 2.49, 1.86, 2.49, 1.86]",
    "sensor 'dew-point': 5 out of 5 are out of range (min=0, max=15), values=[-235.66, -235.66, -235.66, -235.66, -235.66]"
  ]
}
```
The response includes a list of reasons as to why it is currently not safe, in this case:
* The 'sun' sensor is not safe since the query was run in the morning (AM) and Sun elevation is 50.99 degrees, which is higher than the dawn setting (-13.0 degrees)
* There currently is a 'human-intervention' (the date/time and reason are shown)
* The 'wind-speed' sensor is not ready yet (thus not-safe) as only 5 (out of the required 7) readings are available
* The 'dew-point' sensor is not safe since all its 5 readings are not within the safety range

# Querying for a specific sensor (for a specific project)
Assuming we need the `wind-speed` as configured for the `mast` project, we can use:
```bash
wget --no-proxy -o /dev/null -O - http://10.23.1.25:8001/mast/sensor/wind-speed | jq
```
and get:
```javascript
{
  "api_version": "1.0",
  "value": {
    "project": "mast",
    "sensor": {
      "name": "wind-speed",
      "station": null,
      "safe": true,
      "settings": {
        "enabled": true,
        "project": "mast",
        "source": "davis:wind_speed",
        "station": "davis",
        "datum": "wind_speed",
        "min": 0,
        "max": 40,
        "settling": 800,
        "nreadings": 5
      },
      "readings": [
        {
          "value": 1.60934,
          "time": "2025-09-02T08:15:51.324239Z"
        },
        {
          "value": 1.60934,
          "time": "2025-09-02T08:16:51.384909Z"
        },
        {
          "value": 1.60934,
          "time": "2025-09-02T08:17:51.403117Z"
        },
        {
          "value": 0.0,
          "time": "2025-09-02T08:18:51.462753Z"
        },
        {
          "value": 6.43736,
          "time": "2025-09-02T08:19:51.523149Z"
        }
      ],
      "reasons_for_not_safe": null,
      "started_settling": null,
      "settling_delta": 800.0
    },
    "interval": 60
  },
  "errors": null,
  "exception": null
}
```
# Web interface
The URL ``http://10.23.1.25:8001/docs`` provides an OpenAPI interface to the service.

# Graphs
The ``last-safety-daemon`` service inserts the data gathered from the various stations into a ``postgress`` database on **last0**.

Our [_**Grafana**_](http://10.23.1.25:3000/d/dk8DxsWVz/neot-smadar-weather) pages get their information by querying the database and producing those fabulous graphs.