# This version (2.4.0) contains Python 3.11
FROM pytorch/pytorch:2.4.0-cuda12.1-cudnn9-runtime

WORKDIR /app

# The .dockerignore is working perfectly! (Transfer dropped from 1GB to 5MB)
COPY requirements.txt .

# This will now work because we are using Python 3.11
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["python", "main.py"]