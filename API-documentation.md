Pheromon exposes, by default, a public API enabling anyone to get and reuse the open-data we are generating.

# How to query the API

The API uses different routes to answers the demands:

- `GET` routes that can be queried directly from the browser by pasting the correct url
- `POST` routes that need json data from the client to be answered. For these, either you write some code within your app or you can `curl` the proper urls:

```
curl -X POST -H "Content-Type: application/json"  -d '{"types":["wifi"],"sims":["89332401000001798152"]}' 'https://pheromon.ants.builders/measurements/sensors'
```

# Public routes

Here is a list of the routes available by anyone (Open-data):

- `/sensor/get/:sim` in `GET`: knowing the id of a sensor, get all its info
- `/place/get/:id` in `GET`: knowing the id of a place, get all its info
- `/place/getAll` in `GET`: get all the places registered
- `/sensor/getAll` in `GET`: get all the sensors registered (with their sim)
- `/placeLatestMeasurement/:place/:type` in `GET`: get latest measurement of one type for one place
- `/placesLatestMeasurement/:type` in `GET`: get latest measurement of one type for all places
- `/sensorsLatestMeasurement/` in `POST` with arguments `type`and `sims`: get latest measurement of one type for some sensors
- `/measurements/places` in `POST` with arguments `ids`, `types`, `start` and `end`: get various measurements of various types for various place
- `/measurements/sensors` in `POST` with arguments `ids`, `types`, `start` and `end`: get various measurements of various types for various sensors
- `/measurements/sensor/raw` with arguments `ids`, `types`, `start` and `end`: get sensor measurements of a specified type without any processing.
- `/measurements/place/raw` with arguments `ids`, `types`, `start` and `end`: get place measurements of a specified type without any processing.
- `/allPlacesInfos` in `GET` get all places

# Examples

from the browser, get all the sensors:

![pheromon api in the browser](https://docs.google.com/drawings/d/1McqJkmFt61f3Mur89SzFg_C3rtNbIiVk4dqWKlMBcSM/pub?w=932&h=497)

and then get the latest raw measurements from on sensors:

```
$ curl -X POST -H "Content-Type: application/json"  -d '{"types":["wifi"],"sims":["89332401000001798152"]}' 'https://pheromon.ants.builders/measurements/sensors'
[{"sim":"89332401000001798152","date":"2015-11-05T08:52:00.000Z","type":"wifi","entry":33,"value":[-85,-85,-83,-79,-76,-73,-72,-72,-70,-70,-69,-69,-67,-67,-66,-65,-63,-63,-63,-62,-61,-58,-57,-49,-42,-41,-38,-33,-31,-17,-1,-1,-1]}]
```