# Minimal FastAPI Service

A small Python 3.11 FastAPI service that returns a greeting from `GET /hello`.

## Run with Docker

Build and start the container:

```powershell
docker build -t minimal-fastapi .
docker run --rm -p 8000:8000 minimal-fastapi
```

Test the endpoint in another terminal:

```powershell
curl.exe http://localhost:8000/hello
```

Expected response:

```json
{"message":"Hello, World!"}
```

Interactive API documentation: [http://localhost:8000/docs](http://localhost:8000/docs).

## Run locally

Install the pinned dependencies and start the development server:

```powershell
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

The app and API docs are available at `http://localhost:8000/hello` and `http://localhost:8000/docs`.
