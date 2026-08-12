# OpenCode Isolate

```bash
docker run -it --rm -v $(pwd):/tests/config \
  -e OPENCODE_CONFIG_DIR=/tests/config/.opencode \
  -e OPENCODE_SERVER_USERNAME=opencode \
  -e OPENCODE_SERVER_PASSWORD=password \
  -e CAMER_DIGITAL_API_KEY=<your-api-key> \
  --workdir /tests/config \
  -p 14096:14096 ghcr.io/anomalyco/opencode serve --hostname 0.0.0.0 --port 14096
```