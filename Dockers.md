Dockers in river.sweethope.life

## Mongo
    docker run -d -v /home/core/mongo/db:/data/db --restart always --name mongo mongo

## Redis
    docker run -d --restart always --name redis redis

## Tikva
    docker run -d --name tikva --link mongo --link redis --workdir /opt/tikva -e MODE=tikva tikva-node /root/start.sh

## Nginx
    docker run -d --name tikva-nginx -v /home/core/nginx/conf.d:/etc/nginx/conf.d --link tikva -p 80:80 -p 443:443 tikva-nginx

## Jenkins
    docker run -d -p 8080:8080 -p 50000:50000 -v /home/core/jenkins:/var/jenkins_home --name jenkins jenkins

