## Delivr
#### Logistics microservice built with Spring Boot. 
Scope: Food Delivery, Email Notification, Vendor Validation, JWT Authentication, Payment Processing, AWS EC2, AWS S3

Authentication: JWT

Database: Postgres

### Run

    mvnw clean package

to create jar

then run using docker compose (needs your env file)

    docker-compose up --build

or run with the java cli

    java -jar target/delivr-api-1.0-SNAPSHOT.jar

 Visit: http://localhost:8000/swagger-ui.html
The 'rider' section is in progress
