# Stage 1: Build frontend
FROM node:20-alpine AS frontend-build
WORKDIR /app/frontend
COPY frontend/package.json frontend/package-lock.json ./
RUN npm ci
COPY frontend/ ./
RUN npm run build

# Stage 2: Python dependencies
FROM python:3.12-slim AS python-deps
WORKDIR /app
COPY backend/pyproject.toml backend/uv.lock ./
RUN python -m venv /tmp/lock-tools && \
    /tmp/lock-tools/bin/pip install --no-cache-dir --only-binary=:all: uv==0.13.12 && \
    /tmp/lock-tools/bin/uv export --locked --no-default-groups --no-emit-project \
      --quiet --output-file /tmp/runtime-requirements.txt && \
    /tmp/lock-tools/bin/uv pip install --system --no-build --no-deps --require-hashes \
      -r /tmp/runtime-requirements.txt

# Stage 3: Production
FROM python:3.12-slim AS production

# Install nginx and supervisor
RUN apt-get update && \
    apt-get install -y --no-install-recommends nginx supervisor && \
    rm -rf /var/lib/apt/lists/*

# Copy Python packages from deps stage
COPY --from=python-deps /usr/local/lib/python3.12/site-packages /usr/local/lib/python3.12/site-packages
COPY --from=python-deps /usr/local/bin /usr/local/bin

# Copy frontend build
COPY --from=frontend-build /app/frontend/dist /app/static

# Copy nginx config
COPY nginx/nginx.conf /etc/nginx/nginx.conf

# Copy backend code
COPY backend/ /app/backend/
WORKDIR /app/backend

# Copy supervisord config
COPY backend/supervisord.conf /etc/supervisor/conf.d/supervisord.conf

EXPOSE 80

CMD ["supervisord", "-c", "/etc/supervisor/conf.d/supervisord.conf"]
