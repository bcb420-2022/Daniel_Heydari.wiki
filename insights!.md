1. Docker Basics 
* `docker run -e PASSWORD=changeit
  -v "$(pwd)":/home/rstudio/projects 
  -p 8787:8787
  risserlin/bcb420-base-image:winter2022`

* With this command, you run docker with the bcb420 base image.
* You also assign your current directory to the directory /home/rstudio/projects on your container. (Volumes)
* You also assign the port 8787 in this case. (Port forwarding)
