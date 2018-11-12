# Install

To create your **Drupal 7.59** and **MariaDB** containers, please run the following commands:

`cd docker/scripts/`

`sudo bash ./drupal-docker.sh drupal 110`

`sudo bash ./mariadb-docker.sh mariadb 112`


**# Built-in scripts**

`/media/emsites/[INSTANCE]/[NODE]/rebuild.sh`

This script downloads the latest EnterMedia Docker image and rebuild your local container.

`/media/emsites/[INSTANCE]/[NODE]/stop.sh`

This script stops the EnterMedia container.

`/media/emsites/[INSTANCE]/[NODE]/bash.sh`

This script connects to your running EnterMedia container.

`/media/emsites/[INSTANCE]/[NODE]/logs.sh`

This script prints the logs on the screen, it includes Docker and Tomcat logs.

# **MariaDB ONLY**

`/media/emsites/[INSTANCE]/[NODE]/db-dump.sh`

Dump your database into an SQL file located under _/media/emsites/[INSTANCE]/services/_