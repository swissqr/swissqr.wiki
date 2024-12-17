# Preconditions

Build the jar library first with Maven: Check the date/time of the jar file in the docker directory to make sure that you use the latest updates.

# Build New Image
If you plan to push the image to your own Dockerhub account update the docker-compose.yml file and replace the swissqr use with your account: (e.g. yourid/swissqr)

Build a new local image (e.g. swissqr/swissqr:latest)
```
cd docker
docker compose build
```

List images
```
docker image ls
```

# Deploy New Images

Push image to Dockerhub (only by swissqr user)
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



