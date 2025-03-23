## Setup

```powershell
# Authenticate for GHCR
echo <github-personal-access-token> | docker login ghcr.io -u <github-username> --password-stdin
```

## Build on Windows for linux/amd64

```powershell
# Set version number
$VER="noble"

# Build and push to dockerhub.io
docker build --no-cache -f ${VER}.Dockerfile -t jmgirard/rstudio2u:${VER}-amd64 .
docker push jmgirard/rstudio2u:${VER}-amd64

# Retag and push to ghcr.io
docker tag jmgirard/rstudio2u:${VER}-amd64 ghcr.io/jmgirard/rstudio2u:${VER}-amd64
docker push ghcr.io/jmgirard/rstudio2u:${VER}-amd64
```

## Build on Mac (Apple Silicon) for linux/arm64

```sh
# Set version number
VER="noble"

# Build and push to dockerhub.io
docker buildx build --platform linux/arm64 --load --no-cache -f ${VER}.Dockerfile -t jmgirard/rstudio2u:${VER}-arm64 .
docker push jmgirard/rstudio2u:${VER}-arm64

# Retag and push to ghcr.io
docker tag jmgirard/rstudio2u:${VER}-arm64 ghcr.io/jmgirard/rstudio2u:${VER}-arm64
docker push ghcr.io/jmgirard/rstudio2u:${VER}-arm64
```

## Create multi-architecture manifest list

```powershell
# Create and push multiarchitecture manifest list for dockerhub.io
docker manifest rm jmgirard/rstudio2u:${VER}
docker manifest create jmgirard/rstudio2u:${VER} jmgirard/rstudio2u:${VER}-amd64 jmgirard/rstudio2u:${VER}-arm64
docker manifest annotate jmgirard/rstudio2u:${VER} jmgirard/rstudio2u:${VER}-amd64 --arch amd64
docker manifest annotate jmgirard/rstudio2u:${VER} jmgirard/rstudio2u:${VER}-arm64 --arch arm64
docker manifest push jmgirard/rstudio2u:${VER}
docker manifest rm jmgirard/rstudio2u:latest
docker manifest create jmgirard/rstudio2u:latest jmgirard/rstudio2u:${VER}-amd64 jmgirard/rstudio2u:${VER}-arm64
docker manifest annotate jmgirard/rstudio2u:latest jmgirard/rstudio2u:${VER}-amd64 --arch amd64
docker manifest annotate jmgirard/rstudio2u:latest jmgirard/rstudio2u:${VER}-arm64 --arch arm64
docker manifest push jmgirard/rstudio2u:latest
```

```powershell
# Create and push multiarchitecture manifest list for ghcr.io
docker manifest rm ghcr.io/jmgirard/rstudio2u:${VER}
docker manifest create ghcr.io/jmgirard/rstudio2u:${VER} ghcr.io/jmgirard/rstudio2u:${VER}-amd64 ghcr.io/jmgirard/rstudio2u:${VER}-arm64
docker manifest annotate ghcr.io/jmgirard/rstudio2u:${VER} ghcr.io/jmgirard/rstudio2u:${VER}-amd64 --arch amd64
docker manifest annotate ghcr.io/jmgirard/rstudio2u:${VER} ghcr.io/jmgirard/rstudio2u:${VER}-arm64 --arch arm64
docker manifest push ghcr.io/jmgirard/rstudio2u:${VER}
docker manifest rm ghcr.io/jmgirard/rstudio2u:latest
docker manifest create ghcr.io/jmgirard/rstudio2u:latest ghcr.io/jmgirard/rstudio2u:${VER}-amd64 ghcr.io/jmgirard/rstudio2u:${VER}-arm64
docker manifest annotate ghcr.io/jmgirard/rstudio2u:latest ghcr.io/jmgirard/rstudio2u:${VER}-amd64 --arch amd64
docker manifest annotate ghcr.io/jmgirard/rstudio2u:latest ghcr.io/jmgirard/rstudio2u:${VER}-arm64 --arch arm64
docker manifest push ghcr.io/jmgirard/rstudio2u:latest
```
