# CodeAlpha Task 4 - Web Server using Docker

## About
In this task, I learned Docker containerization basics and deployed a web server inside a Docker container using Nginx.

## What I Did
- Created my own web page (index.html)
- Created a Dockerfile to build the image
- Built the Docker image
- Ran the container and opened the website in the browser
- Checked the running container

## Files
- index.html : My web page
- Dockerfile : Builds the Docker image

## How to Run
docker build -t monika-docker .
docker run -d -p 8080:80 monika-docker

Then open http://localhost:8080 in the browser.


Docker Running
<img width="1833" height="991" alt="image" src="https://github.com/user-attachments/assets/18105eb5-f628-4e07-8f4a-4088156a48b8" />

<img width="1891" height="1068" alt="image" src="https://github.com/user-attachments/assets/4b3d7ff5-101b-4a17-a759-faa11ceada7b" />


website screenshot
<img width="1411" height="892" alt="image" src="https://github.com/user-attachments/assets/77b5c31a-7abe-4309-b0a5-3d06d17086bd" />
