# Step 0: Enable Multi-arch Builder (once per machine)

```
docker buildx create --use
```

# Step 1: Build for amd64 and arm64 (once per version)

```
docker buildx build --no-cache --platform linux/amd64,linux/arm64 -f noble.Dockerfile -t jmgirard/rstudio2u:latest -t jmgirard/rstudio2u:noble --push .
docker buildx build --no-cache --platform linux/amd64,linux/arm64 -f resolute.Dockerfile -t jmgirard/rstudio2u:resolute --push .
```
