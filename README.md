# API Benchmarking Suite

A full-stack platform for monitoring and benchmarking REST APIs under configurable workloads.

## Overview

API Benchmarking Suite provides a way to define, run, and analyze performance tests against REST APIs. It lets users configure workload parameters — such as request volume, concurrency, and duration — and view the resulting performance metrics through a web dashboard, making it easier to evaluate API reliability and performance under varying levels of load.

## Architecture

```text
User
    | Configures workload
    v
React Frontend
    | Submits benchmark request
    v
FastAPI Backend
    | Executes configurable load
    v
Target REST API
    | Responses
    v
FastAPI Backend
    | Aggregates latency, throughput, error rate
    v
Results Store
    | Metrics data
    v
FastAPI Backend
    | Serves results
    v
React Frontend
    | Displays dashboards and reports
    v
User

Sample APIs (used for local testing)
```

## Core concepts

- Configurable Workloads — Define request volume, concurrency, and duration for a benchmark run.
- Target APIs — Benchmark any REST API endpoint, including the bundled sample APIs for local testing without external dependencies.
- Performance Metrics — Capture and aggregate key indicators such as latency, throughput, and error rate across a run.
- Monitoring Dashboard — Review benchmark results through the frontend interface.

## Tech stack

| Layer | Technologies |
|-------|--------------|
| Backend | FastAPI |
| Frontend | React |
| Testing targets | Bundled sample REST APIs (FastAPI demo and Flask demo) |

## Project structure

```
api_benchmarking_suite/
│
├── backend/              FastAPI service (workload execution and metrics API)
│   ├── app/
│   │   ├── main.py       App entry point
│   │   ├── api/
│   │   │   └── benchmark.py   Benchmark API routes
│   │   ├── database/
│   │   │   ├── database.py    SQLAlchemy engine and session
│   │   │   └── schemas.py     Database schemas
│   │   ├── models/
│   │   │   └── benchmark.py   Pydantic models
│   │   ├── repository/
│   │   │   └── benchmark_repository.py
│   │   ├── services/
│   │   │   ├── async_load_generator.py
│   │   │   ├── benchmark_service.py
│   │   │   ├── load_generator.py
│   │   │   └── metrics_service.py
│   │   ├── utils/
│   │   │   ├── charts.py
│   │   │   ├── exporter.py
│   │   │   ├── latency.py
│   │   │   └── validator.py
│   │   └── websocket/
│   │       └── live_metrics.py
│   └── requirements.txt  Python dependencies
│
├── frontend/             Web dashboard (React + Vite)
│   ├── package.json
│   ├── vite.config.js
│   ├── index.html
│   └── src/
│
├── sample_apis/          Sample REST APIs for local benchmarking
│   ├── fastapi_demo/     Sample FastAPI demo API
│   └── flask_demo/       Sample Flask demo API
│
├── LICENSE
└── README.md
```

## Local setup

### 1. Clone the repository

```bash
git clone https://github.com/Harshan07-web/api_benchmarking_suite.git
cd api_benchmarking_suite
```

### 2. Backend setup

```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload
```

The API will be available at `http://localhost:8000`. Interactive docs at `http://localhost:8000/docs`.

The backend configures CORS to allow requests from `http://localhost:5173` (the Vite dev server).

### 3. Frontend setup

```bash
cd frontend
npm install
npm run dev     # http://localhost:5173
npm run build   # production build
npm run preview # preview production build
npm run lint    # run oxlint
```

### 4. Sample APIs (optional, for local benchmarking)

Two sample APIs are included for local testing without external dependencies:

#### FastAPI demo
```bash
cd sample_apis/fastapi_demo
# Refer to the README inside that folder for run instructions
```

#### Flask demo
```bash
cd sample_apis/flask_demo
# Refer to the README inside that folder for run instructions
```

## Usage

1. Start the backend and frontend services.
2. Optionally start one of the sample APIs as a local benchmarking target.
3. Open the dashboard in your browser.
4. Configure a benchmark run by specifying the target API endpoint and workload parameters (concurrency, duration, request rate).
5. Start the benchmark and monitor live or aggregated results.
6. Review latency, throughput, and error-rate metrics for the completed run.

Example benchmark request payload:

```json
{
  "url": "https://jsonplaceholder.typicode.com/posts",
  "total_requests": 100,
  "concurrency": 20,
  "timeout": 15
}
```

### API endpoints

```
POST /benchmark              Run a new benchmark
GET  /benchmark/all          List all benchmark runs
GET  /benchmark/{id}         Get details of a specific benchmark run
```

## Future improvements

- Historical comparison across benchmark runs
- Support for authenticated API endpoints
- Configurable alerting on performance thresholds
- Export of benchmark reports (CSV/PDF)
- Distributed load generation for higher-scale testing

## License

This project is licensed under the MIT License.

## Author

Harshan — https://github.com/Harshan07-web

---

### Items you may want to add

- Add a `.env` file template for backend configuration (database URL, CORS origins, port).
- Add a `docker-compose.yml` to run backend, frontend, and sample APIs together.
- Add a `CONTRIBUTING.md` with guidelines for adding new metrics or exporters.
- Add documentation for the websocket live-metrics endpoint (`/ws` or similar) if it is implemented.
- Add screenshots of the dashboard showing a benchmark run and results.
- Add a `requirements-dev.txt` with test dependencies if you add tests.
