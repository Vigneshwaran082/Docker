RUN THE BELOW COMMAND TO MAKE THE DOCKER UP AND RUNNING 

# ****** APPLICATION  BUILDING *******
cd D:\Learning\k8n\Docker\ui

docker build --no-cache -t book_lib_ui -f Dockerfile .

# SERVER
cd D:\Learning\k8n\Docker\server

docker build --no-cache -t book_lib -f Dockerfile .

# ***** CREATING NETWORK *******
docker network create vignesh-docker-network

# **** APPLICATION RUNNING ******
docker run -d -p 8080:8080 --network vignesh-docker-network --name booklib booklib:latest

docker run -d -p 8085:80 --network vignesh-docker-network --name booklibui booklibui:latest
