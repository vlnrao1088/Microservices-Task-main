Node.js Microservices with Docker Compose
Project Overview
This project demonstrates a microservices architecture using Node.js and Docker Compose.

Services
Service	Port
User Service	3000
Product Service	3001
Order Service	3002
Gateway Service	3003
Project Structure
Microservices/
│
├── docker-compose.yml
│
├── user-service/
│   ├── Dockerfile
│   ├── app.js
│   └── package.json
│
├── product-service/
│   ├── Dockerfile
│   ├── app.js
│   └── package.json
│
├── order-service/
│   ├── Dockerfile
│   ├── app.js
│   └── package.json
│
└── gateway-service/
    ├── Dockerfile
    ├── app.js
    └── package.json
Prerequisites
Node.js
Docker Desktop
Docker Compose
Git
Docker Compose Configuration
services:
  user-service:
    build:
      context: ./user-service
    container_name: user-service
    ports:
      - "3000:3000"

  product-service:
    build:
      context: ./product-service
    container_name: product-service
    ports:
      - "3001:3001"

  order-service:
    build:
      context: ./order-service
    container_name: order-service
    ports:
      - "3002:3002"

  gateway-service:
    build:
      context: ./gateway-service
    container_name: gateway-service
    ports:
      - "3003:3003"
Build Docker Images
Execute the following command from the project root folder:

docker compose build
All service images will be built successfully. 【1-499fad】

Start the Services
Foreground Mode
docker compose up
Detached Mode
docker compose up -d
The following containers will be created and started:

user-service
product-service
order-service
gateway-service
【1-499fad】

Verify Running Containers
docker ps
View Service Logs
User Service
docker compose logs user-service
Product Service
docker compose logs product-service
Order Service
docker compose logs order-service
Gateway Service
docker compose logs gateway-service
All services were verified to be running on their respective ports. 【1-499fad】

Health Check Endpoints
User Service
curl http://localhost:3000/health
Response:

{
  "status": "User Service is healthy"
}
Product Service
curl http://localhost:3001/health
Response:

{
  "status": "Product Service is healthy"
}
Order Service
curl http://localhost:3002/health
Response:

{
  "status": "Order Service is healthy"
}
Gateway Service
curl http://localhost:3003/health
Response:

{
  "status": "Gateway Service is healthy"
}
Health checks for all four services were successfully validated. 【1-499fad】

Stop Services
docker compose down
Docker Images Created
The following Docker images are built:

microservices-user-service
microservices-product-service
microservices-order-service
microservices-gateway-service
【1-499fad】

Technologies Used
Node.js
Express.js
Docker
Docker Compose
REST APIs
Author
Lakshmi Veguru
