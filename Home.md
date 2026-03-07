# Step 0: Setup

[Github > Settings > Developer Settings > Personal access tokens > Tokens (classic)](https://github.com/settings/tokens)

```powershell
# Connect to GHCR
echo <github-personal-access-token> | docker login ghcr.io -u <github-username> --password-stdin

# Enable multiarch builder
docker buildx create --use
```

# Step 1: Build

```bash
docker buildx build --platform linux/amd64,linux/arm64 -f noble.Dockerfile -t jmgirard/rstudio2u:latest -t jmgirard/rstudio2u:noble --push .
```
