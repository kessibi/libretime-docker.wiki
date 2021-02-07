# Welcome to the libretime-docker wiki!

This project is made to ease the installation of Libretime on your vps or local machine.
In this wiki page will be described some issues you may run into and how to possibly fix them.
For installation, check the [README](https://github.com/kessibi/libretime-docker/blob/master/README.md) and [sample installation](https://github.com/kessibi/libretime-docker/wiki/Sample-installation).

## Issues you may run into

### Exposing to another port than default (80)

Libretime expects you to visit its web content on port 80 by default and can prevent you from visiting it from any other port/URL because the URL is not in the allowed CORS URLs. You have two tested solutions to work around this:

1. Load it up to port 80 a first time, install and in _Settings > General_ you should changed the _allowed CORS URLs_. Add `http://localhost` / `libretime.example.org` / ... (See screenshot below).

![libre_screen](https://user-images.githubusercontent.com/7735022/72552330-ed8e5780-3896-11ea-94aa-ead375b9da1a.png)

2. Refer to [issue #7](https://github.com/kessibi/libretime-docker/issues/7), where tweaking the Docker `EXPOSE`, `airtime.conf` and also _allowed CORS URLs_ did the trick.

### Updating liquidsoap conf files

With this docker image, you have the ability to change the files in `usr/local/lib/python3.7/dist-packages/airtime_playout-1.0-py3.7.egg/liquidsoap`, and mostly one called `ls_script.liq` which you can edit to change rotations, ads, fail-over behaviors. You don't have to edit it from inside the container as it is exposed (ex: can access from `${USERDIR}/docker/libretime/liquidsoap` in the sample `docker-compose.yml`).

The important information is that you need to restart airtime-liquidsoap when doing so. The easiest way of doing that is by running `docker exec libretime sh /libre_start.sh`.