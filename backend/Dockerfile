FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /app

# Install dependencies first so this layer is cached until pyproject.toml changes.
COPY pyproject.toml ./
RUN mkdir app && touch app/__init__.py && pip install . && rm -rf app

COPY . .
RUN pip install --no-deps .

# Run as non-root. OpenShift (Carolina CloudApps) replaces this with a random
# UID anyway, so nothing in the image may depend on a specific user.
USER 1001
# That user has no home directory, so HOME would be "/", which it can't write to. The Hugging
# Face downloader that fetches the embedding model writes its own files under HOME, so point
# HOME and its cache somewhere any user can write.
ENV HOME=/tmp \
    HF_HOME=/tmp/huggingface

EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
