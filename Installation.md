libretime-docker is a docker image that aims at delivering a simple installation of the libretime radio service.
This wiki page aims at helping you using the image.

## Pulling the image

`docker pull odclive/libretime-docker:v0.1`, **avoid using the tag** `latest` as it can be used for testing purposes.

Once done with the pull, you can run the image with `docker run -p 80:80 -p 8000:8000 odclive/libretime-docker:v0.1`. This will start every service so you can open your browser and follow the installation process.
When the install requires you to `sudo service` things, simply enter the docker container and run `/libre-start.sh`. This command will start every service needed.

Thanks for using libretime-docker.