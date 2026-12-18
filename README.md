# Hanya Adnan — Personal Portfolio

A responsive personal portfolio built with HTML, CSS, and JavaScript.

## Contents

- `index.html` — website structure and content
- `style.css` — styling and responsive layout
- `script.js` — interactive features
- `assets/` — images, icons, and animation files
- `Dockerfile` — Docker configuration for running the website with Nginx

## Run Locally

Extract the project ZIP and open `index.html` in a web browser.

## Run with Docker

Make sure Docker engine is installed and running on ubuntu

Build the Docker image:
sudo docker build -t hanya-portfolio .

Run the container:
sudo docker run -d -p 8082:80 --name hanya-portfolio-container hanya-portfolio


Open this address in your browser:

http://localhost:8082


To stop and remove the container:

sudo docker stop hanya-portfolio-container
sudo docker rm hanya-portfolio-container

To remove the built image:

sudo docker rmi hanya-portfolio


## Technologies

- HTML5
- CSS3
- JavaScript
- Docker
- Nginx
