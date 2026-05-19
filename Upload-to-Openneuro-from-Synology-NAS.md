# Upload to Openneuro from Synology NAS

## Using Docker

After Docker was installed, I then installed [Deno](https://github.com/denoland/deno_docker) and the [Openneuro CLI](https://docs.openneuro.org/packages/openneuro-cli.html).

## Uploading dataset

First we need to go inside the container using. 

```
sudo docker run -it --rm -v /volume1/data/sudmex-tms/Bids:/data denoland/deno:latest bash
```

