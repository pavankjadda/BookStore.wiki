Create Dockerfile
```
# Base Alpine Linux based image with OpenJDK JRE only
FROM openjdk:8-jre-alpine

# copy application WAR (with libraries inside)
COPY target/bookstore-*.war /bookstore.war
COPY target/BookStore-*.war /bookstore.war

# specify default command
CMD ["/usr/bin/java", "-jar", "/bookstore.war"]
```
#Build image  
`docker build -f Dockerfile -t <hub-user>/<image name>:<version> .`

#Push to Registry
```
docker push <hub-user>/<repo-name>:<tag>
```

#Run Image
```
docker run <hub-user>/<repo-name>
```

### Integrated Docker Registry commands:
```
docker build -f Dockerfile -t $(minishift openshift registry)/myproject/bookstore:latest .
docker tag  docker.io/bookstore  $(minishift openshift registry)/myproject/bookstore:latest
docker push   $(minishift openshift registry)/myproject/bookstore:latest
```