# FOSDEM 2026 - Who's reproducing the reproducible images

* Event: https://fosdem.org/2026/schedule/event/RYM8SF-repro-build/
* [slides.pdf](./slides.pdf)

## Build

```
podman run -e MARP_USER="$(id -u):$(id -g)" --rm --init \
  -v $PWD:/home/marp/app -e LANG=$LANG -p 8080:8080 -p 37717:37717 \
  docker.io/marpteam/marp-cli -s .  --allow-local-files
```

Go to http://localhost:8080 and see the slides from there, or download a PDF.
