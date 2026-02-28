# DevOps CI/CD Project

A production-ready Node.js application built to demonstrate a full CI/CD pipeline.

## Project Structure

```
devops-cicd-project/
│
├── app/
│   ├── app.js          # Express application
│   └── package.json    # Node dependencies
│
├── Dockerfile          # Optimized production Docker image
├── .dockerignore       # Docker build exclusions
├── .gitignore          # Git exclusions
└── README.md           # Project documentation
```

## Application Endpoints

| Endpoint  | Method | Description              |
|-----------|--------|--------------------------|
| `/`       | GET    | Returns JSON status      |
| `/health` | GET    | Health check (returns OK)|

## Running Locally

```bash
cd app
npm install
npm start
```

App will be available at `http://localhost:3000`

## Docker

### Build the image
```bash
docker build -t devops-cicd-app .
```

### Run the container
```bash
docker run -p 3000:3000 devops-cicd-app
```

### Using a custom port
```bash
docker run -p 8080:8080 -e PORT=8080 devops-cicd-app
```

## Docker Image Highlights

- **Base**: `node:18-alpine` — minimal footprint
- **Non-root user**: Runs as `node` for security
- **Production deps only**: `--only=production` flag
- **Layered caching**: `package.json` copied before source for faster rebuilds

## Environment Variables

| Variable | Default | Description    |
|----------|---------|----------------|
| `PORT`   | `3000`  | Server port    |