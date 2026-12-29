# IoT gateway with load balancing and cloud anomaly detection

A distributed system for collecting temperature readings from many IoT sensors. Simulated sensors
publish over MQTT, a group of edge gateways shares the load, and a cloud side stores measurements
and trains a model that flags unusual temperatures.

Team project for a distributed systems course, 2026.

## Architecture

```
 IoT nodes (5) ──MQTT──► Mosquitto broker ──shared subscription──► Edge gateways (2)
                               ▲
                          Coordinator (watches broker load)

 Database API ──► Cassandra

 Cloud API ──► PostgreSQL (measurements)
     └───────► MLflow + MinIO (models) ◄── Trainer
```

The planned design is in [`architecture.drawio`](architecture.drawio).

| Part | Folder | What it does |
|---|---|---|
| IoT node | `src/IoT_node` | simulates a temperature sensor with yearly, periodic and random variation; publishes to `sensor/<id>/temperature` every second |
| Edge gateway | `src/edge_gateway` | receives sensor messages and logs its load every 10 seconds |
| Coordinator | `src/coordinator` | follows the broker's own traffic statistics |
| Database API | `database_api` | HTTP service that stores and reads measurements in Cassandra, with configurable replication and consistency |
| Trainer | `cloud/trainer` | trains the anomaly model and registers it in MLflow |
| Cloud API | `cloud/api` | FastAPI service for predictions, model downloads and measurements |

**Load balancing:** the gateways use an MQTT shared subscription (`$share/gateways/sensor/#`), so the
broker sends each message to only one of them. More gateways can be added without changing the code.

**Anomaly detection:** a small PyTorch autoencoder learns normal combinations of month, day, hour and
temperature. A reading is an anomaly if its reconstruction error is more than four standard
deviations above the mean error on the training data.

## Status

The sensor-to-gateway part, the database API and the cloud part each have their own Compose file and
run separately. Still to do:

- gateways count messages, but do not yet forward them to a database or run the model
- the coordinator does not yet scale the gateways up or down

## Run

You need Docker with Compose.

**Sensors, broker, gateways and coordinator**, from the main folder:

```bash
docker compose up -d --build
docker compose logs -f gateway
docker compose up -d --scale gateway=4    # try more gateways
docker compose down
```

**Database API**, on port 8000. Cassandra takes a while to start, and the API restarts until it is ready:

```bash
cd database_api
docker compose up -d --build
```

| Endpoint | Purpose |
|---|---|
| `POST /insert_measurements` | store one measurement |
| `GET /day_measurements` | read one sensor's measurements for a day (JSON body) |

**Cloud part**, also on port 8000, so stop the database API first or change one of the ports:

```bash
cd cloud
docker compose up -d --build postgres minio mlflow
```

Open MinIO at `http://localhost:9001`, create the buckets `mlflow` and `datasets`, and upload the
training data to `datasets` as `training_v1.csv`. The data is not included. It needs the columns
`Month`, `Day`, `Time [UTC]` and `Average temperature [°C]`. Then train the model and start the API:

```bash
docker compose up --build trainer
docker compose up -d --build api
```

| Endpoint | Purpose |
|---|---|
| `POST /predict` | check one temperature reading for an anomaly |
| `GET /v1/models/latest` | version of the model in production |
| `GET /v1/models/download` | temporary links to the model, scaler and threshold |
| `POST /measurements/`, `GET /measurements/` | store and list measurements |
| `GET /health` | service status |

MLflow runs at `http://localhost:5000`. The passwords in the Compose files are defaults for local use
only; change them before running this anywhere public.
