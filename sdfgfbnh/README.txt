

Train model
python train.py

 Run API
uvicorn main:app --reload

 Docker build
docker build -t ml-api .

 Run container
docker run -p 8000:8000 ml-api

 Endpoints
GET /
POST /predict