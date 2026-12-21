# kubectl

This image provides the command-line tools for KubeClipper's web terminal.

## Publish an update

Edit the tool versions in the Dockerfile and merge the change into main.
Every push to main builds one Linux amd64/arm64 image and publishes it to
Docker Hub and GHCR under both `latest` and the Dockerfile's `KUBECTL_VERSION`.
No Git tag is required.

For example, with `ARG KUBECTL_VERSION=v1.37.4`, both registries receive
`latest` and `v1.37.4`. Updating another tool refreshes both tags even when
the kubectl version stays the same. Use a digest to pin an exact build.

Pushes to release branches publish the Dockerfile version only. Git tag
pushes publish the requested tag. Manual imports copy an existing Docker Hub
version to GHCR. These paths leave `latest` unchanged.
