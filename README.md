# sighthound-images

The arm64 build of the Sighthound robot stack's container image (ROS 2 Jazzy, Cyclone DDS,
Unitree's messages and SDK), for a Jetson without internet. A push to `main` builds it natively on
GitHub's arm64 runner and publishes it as the `stack-arm64` release: the gzipped `docker save` tar
in parts.

```bash
gh release download stack-arm64 --repo Adyansh04/sighthound-images
sha256sum -c SHA256SUMS
cat sighthound-stack-arm64.tar.gz.part* | gunzip | docker load
```
