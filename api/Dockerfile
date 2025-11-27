# 1) Image de base
FROM python:3.11-slim

# 2) Définir le répertoire de travail
WORKDIR /app

# 3) Copier requirements.txt
COPY requirements.txt .

# 4) Installer les dépendances
RUN pip install --no-cache-dir -r requirements.txt

# 5) Copier le code source
COPY app/ ./app/

# 6) Exposer le port 8000
EXPOSE 8000

# 7) Lancer le serveur FastAPI avec Uvicorn
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
