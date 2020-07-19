Welcome to the docker-mysql-spring-boot-example wiki!

Installing and working with Docker on Amazon Linux 2 ==> Spring Boot+MySQL+DOCKER Example
========================================
Launch Ec2 instance

sudo yum update -y

sudo amazon-linux-extras install docker

sudo service docker start

sudo usermod -a -G docker ec2-user


docker run --name mysql-standalone -e MYSQL_ROOT_PASSWORD=password -e MYSQL_DATABASE=test -e MYSQL_USER=sa -e MYSQL_PASSWORD=password -d mysql:5.6


***



In the Spring Boot Application, use the same container name of the mysql instance in the application.properties

spring.datasource.url = jdbc:mysql://mysql-standalone:3306/test

	Sample Dopcker File
	-------------------
	FROM openjdk:8
	ADD ./users-mysql.jar users-mysql.jar
	EXPOSE 8086
	ENTRYPOINT ["java", "-jar", "users-mysql.jar"]


docker build . -t users-mysql

docker run -p 8086:8086 --name users-mysql --link mysql-standalone:mysql -d users-mysql


docker exec -it mysql-standalone bash

mysql -u sa -p

show databases

use test

=============================================
***

Alternative Approach using Network:

docker network create my-net

docker run --name mysql-standalone --network my-net -e MYSQL_ROOT_PASSWORD=password -e MYSQL_DATABASE=test -e MYSQL_USER=sa -e MYSQL_PASSWORD=password -d mysql:5.6

docker run --name users-mysql --network my-net -p 8086:8086  -d users-mysql


***
Alternative Approach using Docker-compose:
-----------------------------------------
Install docker-compose
sudo curl -L "https://github.com/docker/compose/releases/download/1.26.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

Give Permissions
sudo chmod +x /usr/local/bin/docker-compose

docker-compose --version

Create docker-compose.yml file in the current directory
--------------------------------------------------------

version: "3"
services:
  users-mysql:
    image: users-mysql
    ports:
      - "8086:8086"
    networks:
      - my-net
    depends_on:
      - mysql-standalone
 
  mysql-standalone:
    image: mysql:5.6
    networks:
      - my-net
    environment:
      - MYSQL_ROOT_PASSWORD=password
      - MYSQL_DATABASE=test
      - MYSQL_USER=sa
      - MYSQL_PASSWORD=password

networks:
  my-net:
--------------------------------------------------------
docker-compose up -d


