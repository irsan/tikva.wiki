Dockers in river.sweethope.life

## Mongo
    docker run -d -v /home/core/mongo/db:/data/db --restart always --name mongo mongo

## Redis
    docker run -d --restart always --name redis redis

## Jenkins
    docker run -d -p 8080:8080 -p 50000:50000 -v /home/core/jenkins:/var/jenkins_home --name jenkins jenkins