To deploy your family tree with the Gramps Web API to the web, the most convenient option at present is to use Docker.

## Deploy with docker

A continuously updated image with all the necessary ingredients is provided on [Docker Hub](https://hub.docker.com/r/dmstraub/gramps-webapi). You can run it with 

```
docker run -d --name=gramps-webapi --restart=always \
  -v /path/to/config.cfg:/app/config/config.cfg \
  -v /path/to/grampsdb:/root/.gramps/grampsdb \
  -v /path/to/gramps_media:/app/media \
  -v gramps_users:/app/users \
  -v gramps_index:/app/indexdir \
  -v gramps_thumb_cache:/app/thumbnail_cache \
  -p 80:5000 \
  dmstraub/gramps-webapi:latest
```

This will generate three named volumes to make sure that the user database, search index, and thumbnail cache will persist, and will mount the configuration file, Gramps database directory, and the directory holding your media files into the container (the paths on the left-hand side of the colon `:` refer to your host machine, the ones on the right hand side to the container and should not be changed).

**To be continued.**