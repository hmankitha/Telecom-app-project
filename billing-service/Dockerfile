FROM python:3.9-slim

WORKDIR /app
COPY . .
RUN pip install -r requirements.txt

EXPOSE 5001
CMD ["python", "app.py"]
docker tag customer-service:latest 123456789012.dkr.ecr.ap-south-1.amazonaws.com/customer-service:latest
docker tag billing-service:latest 123456789012.dkr.ecr.ap-south-1.amazonaws.com/billing-service:latest
