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

Push image to Dockerhub (only by swissqr user)
```
docker push swissqr/swissqr
```

Create new version tag
```
docker image tag e2b962baf4cc swissqr/swissqr:1.07```
```

Push image to Dockerhub (only by swissqr user)
```
docker push swissqr/swissqr:1.07
```



