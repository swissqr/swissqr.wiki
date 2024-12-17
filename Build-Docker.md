# Preconditions

Build the jar library first with Maven: Check the date/time of the jar file in the docker directory to make sure that you use the latest updates.

# Build New Image

Build a new local image swissqr/swissqr:latest
```
cd docker
docker compose build
```

List images
```
docker image ls
```

# Deploy New Images

Push image to Dockerhub (only by swissqr user, otherwise tag the latest image starting with your user and replace the first swissqr with your own Dockerhub userid)
```
docker push swissqr/swissqr
```

Create new version tag
```
docker image tag e2b962baf4cc swissqr/swissqr:1.07```
```

Push image with new Version Tag to Dockerhub 
```
docker push swissqr/swissqr:1.07
```



