Pheromon exposes by default a public API enabling anyone to get and reuse the open-data we are generating.

# How to query the API

The API uses different routes to answers the demands:

- `GET` routes that can be queried directly from the browser by pasting the correct url:

```

```
- `POST` routes that need json data from the client to answer. For these, either you write some code within your app or you can `curl` the proper urls:

```
curl -X POST -H "Content-Type: application/json"  -d '{"types":["wifi"],"sims":["89332401000001798152"]}' 'https://pheromon.ants.builders/measurements/sensors'
```

# Public routes

Here is a list of the routes available by anyone (Open-data):

- `/sensor/get/:sim` in `GET`
- `/place/get/:id` in `GET`
- `/place/getAll` in `GET`
- `/placeLatestMeasurement/:place/:type` in `GET`
- `/placesLatestMeasurement/:type` in `GET`
- `/sensorsLatestMeasurement/` in `POST`
- `/measurements/places` in `POST`
- `/measurements/sensors` in `POST`
- `/measurements/sensor/raw` 
        var sim = req.body.sim;
        var type = req.body.type;
        var start = req.body.start;
        var end = req.body.end;
- `/measurements/place/raw`
        var place_id = req.body.place_id;
        var type = req.body.type;
        var start = req.body.start;
        var end = req.body.end;
- `/allPlacesInfos` in `GET`