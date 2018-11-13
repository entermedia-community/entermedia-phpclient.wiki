# Install

To create your **Drupal 7.59** and **MariaDB** containers, please run the following commands:

`git clone https://github.com/entermedia-community/entermedia-phpclient.git`

`cd entermedia-phpclient/docker/scripts/`

`sudo bash ./drupal-docker.sh drupal 110`

`sudo bash ./mariadb-docker.sh mariadb 112 my_dbname my_user my_password`


**# Built-in scripts**

`/media/emsites/[INSTANCE]/[NODE]/bash.sh`

This script connects to your running Drupal container.

`/media/emsites/[INSTANCE]/[NODE]/start.sh`

This script starts the Drupal container.

`/media/emsites/[INSTANCE]/[NODE]/stop.sh`

This script stops the Drupal container.

`/media/emsites/[INSTANCE]/[NODE]/logs.sh`

This script prints the logs on the screen, it includes Docker and Tomcat logs.

`/media/emsites/[INSTANCE]/[NODE]/rebuild.sh`

This script downloads the latest EnterMedia-Drupal Docker image and rebuild your local container.


# **MariaDB ONLY**

`/media/emsites/[INSTANCE]/[NODE]/db-dump.sh`

Dump your database into an SQL file located under **/media/emsites/[INSTANCE]/services/**