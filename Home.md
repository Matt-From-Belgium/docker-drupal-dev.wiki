# docker-drupal-dev
This is a template for creating Drupalprojects with composer and using docker to develop.

- This project depends on https://github.com/drupal/recommended-project to get all dependencies
- The project consists of 
  a webservercontainer that is built and can be customized per project
  a MySQL server based on the official container image
  a PhpMyAdmin container based on the official container image

# How to use this image
## Prerequisites
You need to have Docker Engine and Docker-compose installed.

## new projects
You can create a new repository by using this repo as a template
After cloning your new repository you can use docker-compose up to start the containers

- When a container is first run composer will install dependencies, and install drupal in the minimal profile

## Existing projects
You can add the contents of the docker folder and docker-compose.yaml to your project to use this project. 
Don't use the composer.json included in this project or you will be reset to basic dependencies for a new drupal site and that might break things.

The installer will import your existing configuration in /config while installing drupal.

## Where is everything?
- the drupalsite is on http://localhost:80. You can login with user admin and password admin
- phpmyadmin can be used on http://localhost:5000
- the MySQL server is on localhost port 3306