FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Code source
COPY predict_api.py .
COPY train_model.py .
COPY insert_data.py .
COPY insert_data_eq.py .

# Modèles — chemins relatifs depuis files/
COPY outputs/ ./files/outputs/
COPY models/  ./files/models/

EXPOSE 5001

CMD ["python", "predict_api.py"]