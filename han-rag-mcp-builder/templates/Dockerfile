FROM python:3.12-slim

WORKDIR /app

RUN pip install --no-cache-dir uv

COPY pyproject.toml uv.lock* ./
RUN uv sync --frozen --no-dev || uv sync --no-dev

COPY . .

ENV HF_HOME=/models
EXPOSE 8000

# Replace <pkg> with the Python package name (same as src/<pkg>).
CMD ["uv", "run", "uvicorn", "<pkg>.api.main:app", "--host", "0.0.0.0", "--port", "8000"]
