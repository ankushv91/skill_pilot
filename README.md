# Minimal FastAPI app

A small FastAPI application with a single `GET /hello` endpoint.

## Run with Docker

Build the image:

```powershell
docker build -t minimal-fastapi .
```

Start the container:

```powershell
docker run --rm -p 8000:8000 minimal-fastapi
```

In another terminal, test the endpoint:

```powershell
curl.exe http://localhost:8000/hello
```

Expected response:

```json
{"message":"Hello, World!"}
```

## Run locally

Install the dependencies and start the development server:

```powershell
python -m pip install fastapi uvicorn
python -m uvicorn main:app --reload
```

The app is then available at `http://localhost:8000/hello`. Interactive API docs are at `http://localhost:8000/docs`.
