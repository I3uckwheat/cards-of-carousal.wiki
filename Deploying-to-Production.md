COC is deployed to production via Docker.

The `Dockerfile` in the root directory is used to build and publish the `cardsofcarousal/backend` image. Once published to docker hub, there is a listener on the server that will see the docker image has been updated and rotate the container so that the new image is used.

The same thing happens with the frontend code, but as of 2021-04-04 there is no automated build and publish process. To build and publish the image you'll need to run the following commands:

```
$ cd frontend

## NOTE: Be sure to include that last period otherwise this command won't work!
$ docker build -t cardsofcarousal/frontend .  

$ docker push cardsofcarousal/frontend
```

This should publish the image to docker hub and, again, the listener on the server will detect the change and update the image.