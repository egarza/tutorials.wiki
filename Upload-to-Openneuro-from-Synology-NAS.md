# Upload to Openneuro from Synology NAS

## Using Docker

After Docker was installed, I then installed [Deno](https://github.com/denoland/deno_docker) and the [Openneuro CLI](https://docs.openneuro.org/packages/openneuro-cli.html).

## Uploading dataset

First we need to go inside the container using. 

```
sudo docker run -it --rm -v /volume1/data/sudmex-tms/Bids:/data denoland/deno:latest bash
```

Inside you run 

```
deno run -A jsr:@openneuro/cli login
```

And get the API key from Openneuro. Seems you can also make it a variable.

Finally we need to run this

```
deno run -A jsr:@openneuro/cli upload --dataset ds003037 /data
```

`ds003037` is an example dataset.

If it works you should get the QC

