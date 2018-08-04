## Docker MySQL Activities

docker run --name mysql -v /home/ankur/DockerVolumn/MySQL:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=root -d mysql

CREATE USER 'tsys'@'localhost' IDENTIFIED WITH caching_sha2_password BY '*****';

CREATE USER 'tsys'@'%' IDENTIFIED WITH caching_sha2_password BY '*****';

GRANT ALL PRIVILEGES ON * . * TO 'tsys'@'localhost';

GRANT ALL PRIVILEGES ON * . * TO 'tsys'@'%';

FLUSH PRIVILEGES;

How to change user password on mysql:

ALTER USER 'userName'@'localhost' IDENTIFIED BY 'New-Password-Here';

DELETE FROM mysql.user WHERE user = 'admin';

## # Project Setup and Jenkins Execution

echo "Remove docker exited process."
docker rm $(docker ps -qa --no-trunc --filter "status=exited")

echo "Running Jenkins docker."
docker run --name jenkins-master -d -p 8080:8080 -p 50000:50000 -v /home/ankur/Jenkins:/var/jenkins_home jenkins/jenkins

echo "Running selenium hub:"
docker run -d -p 4444:4444 --name selenium-hub selenium/hub

echo "Running selenium firefox node:"
docker run -d --link selenium-hub:hub -p 5555:5555 --name selenium-firefox selenium/node-firefox-debug

echo "Running selenium chrome node:"
docker run -d --link selenium-hub:hub -p 5556:5556 --name selenium-chrome selenium/node-chrome-debug

echo "Running MySQL docker"
docker run --name mysql -v /home/ankur/DockerVolumn/MySQL:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=root -p 3306:3306 -d mysql

echo "Running Jenkins Slave"
docker run --name jenkins-slave --link jenkins-master -d -p 4244:22 -v /home/ankur/DockerVolumns/jenkins-slave1:/home/jenkins ankurjais/jenkins-slave1:latest
