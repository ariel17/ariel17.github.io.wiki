## Serve content using Docker

Source: https://github.com/envygeeks/jekyll-docker/blob/master/README.md

```bash
docker run -it --mount type=bind,source=${PWD},target=/srv/jekyll -p 127.0.0.1:4000:4000 jekyll/jekyll:3 jekyll serve
```