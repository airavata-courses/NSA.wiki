# Welcome to the NSA wiki! 

This wiki is the main source of documentation for developers working with this project.

## 1. Kafka and Zookeper server setup

Start Kafka and Zookeper servers by running the command

        docker-compose up -d

this should create a kafka broker listening on localhost:9092

## 2. Data Retrieval Service

## 3. Post Processing Service

## 4. Session management:

### Mongo DB setup:

1. Install MongoDB from official website based on your OS
https://docs.mongodb.com/manual/administration/install-community/

2. Once the setup is done, create database using command:

        mongo>
        use weather_prediction

3. To list if the database is created:

        show dbs

### Service setup:

1. Install Nodejs and npm package (can be installed from https://nodejs.org/en/ any version greater than 9. Follow the instructions to download nodejs and npm)

2. Go to session-management folder:

        cd session-management

3.  And run below commands:

        npm install
        npm install nodemon --save-dev
        npm install uuid
        npm start

## 5. User Management