## Requests

### Base request
Request to get meta data from the server:  
`GET /`  
The answer is a json document containing the meta data.  
[[meta.json]]

### City request
Request to get data about a specific city:  
`GET /<city_id>/`  
The answer is a json document containing the city data.  
[[city.json]]

### Timespan request
Request to get data about a specific timespan:  
`GET /<city_id>/<lot_id>/timespan?from=yyyy-mm-ddThh:MM:ss&to=yyyy-mm-ddThh:MM:ss`  
The answer is a json document containing the timespan data.  
[[timespan.json]]

