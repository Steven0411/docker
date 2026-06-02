- [Day 1](#day-1)
  - [Task 1: Run and pull your first image](#task-1-run-and-pull-your-first-image)
  - [Task 2: Run nginx web server in a Docker container](#task-2-run-nginx-web-server-in-a-docker-container)
  - [Task 3: Remove a container](#task-3-remove-a-container)
  - [Task 4: Modify our nginx default page in our running container](#task-4-modify-our-nginx-default-page-in-our-running-container)
  - [Task 5: Run a different container on a different port](#task-5-run-a-different-container-on-a-different-port)
  - [Task 6: Push host-custom-static-webpage container image to Docker Hub](#task-6-push-host-custom-static-webpage-container-image-to-docker-hub)
  - [Task 7: Automate docker image creation using a Dockerfile](#task-7-automate-docker-image-creation-using-a-dockerfile)
- [Day 2](#day-2)
  - [Task 1: Run Sparta test app in a container](#task-1-run-sparta-test-app-in-a-container)
  - [Task 2: Research Docker Compose](#task-2-research-docker-compose)
  - [Task 3: Use Docker Compose to run app and database containers](#task-3-use-docker-compose-to-run-app-and-database-containers)

# Day 1

## Task 1: Run and pull your first image

1. `docker images` - shows all docker images on local machine
2. `docker pull hello-world` - downloads the "hello-world" image
3. `docker run hello-world` - creates a container from the "hello-world" image

## Task 2: Run nginx web server in a Docker container

1. `docker pull nginx` - downloads nginx image
2. run `docker run -d -p 80:80 nginx` to run nginx on port 80
   * the -d means detached and allows it to run in the background
   * the -p 80 specifies port number for nginx to run on
   * the :80 is the container port number 80 is nginx defualt

## Task 3: Remove a container

1. Start a container e.g. `docker run --name [name] -d -p 80:80 nginx`
   * run `docker ps`
   * ![docker output](../Images/docker-ps.PNG)
   * the output should resemble this
2. Run `docker rm [name]`
   * should get: 
     * Error response from daemon: cannot remove container [name]: container is running: stop the container before removing or force remove
3. Run `docker rm [name] -f`
   * -f means force it will remove the container even if its running

## Task 4: Modify our nginx default page in our running container

1. run nginx using previous command
2. go to nginx homepage in your browser
3. use `docker exec -it nginx bash` to create a bash terminal in the nginx container
4. run update and upgrade on the container terminal
5. run `apt install sudo` and `apt install nano` so you can edit files and temporarily get super user priviledge
6. cd into `/usr/share/nginx/html` and nano int index.html
7. change the text on the page
8. check the nginx homepage
![alt-homepage](../Images/nginx-alt-homepage.PNG)

## Task 5: Run a different container on a different port

1. run `docker pull daraymonsta/nginx-257:dreamteam`
   * this gets the new image
2. run `docker run --name nginx-257 -d -p 80:80 daraymonsta/nginx-257:dreamteam` to run a container from the image on port 80
   * This will give an error since nginx is already running on port 80 and 2 processes can't be running on the same port
3. remove the errored container using docker rm [name]
4. rerun the command but change the port number
   * e.g. `docker run --name nginx-257 -d -p 90:80 daraymonsta/nginx-257:dreamteam`
5. then go to http://localhost:[port] (in this case 90)
6. check the webpage
![nginx-dream](../Images/nginx-dream.PNG)

## Task 6: Push host-custom-static-webpage container image to Docker Hub 

1. run `docker commit nginx [name]` 
   * this creates a container from the running nginx image - [name] is the name of the container
2. run `docker tag [name] [username]/[name]`
   * this tags the container as yours - [username] is your docker username
3. run `docker login`
   * this logs in to your docker account
4. run `docker push [username]/[name]`
   * this pushes the image to your docker account
5. run `docker run --name nginx-257 -d -p 80:80 [username]/[name]`
   * this runs the image from the container
6. check the webpage to see if it works
![my-nginx-image](../Images/my-nginx.PNG)

## Task 7: Automate docker image creation using a Dockerfile

1. create a new folder 
   * within this folder create a dockerfile and a html file
   * the dockerfile used like is in the tech603-mod-nginx-dockerfile folder
2. in your terminal window cd into the folder you created
3. run `docker build -t [name] . 
   * [name] is the name of the image you made before
4. run the image on port 80 using the smae command as before
5. check the webpage to see if your html page is being displayed
![custom-image-from-dockerfile](../Images/custom-html.PNG)

# Day 2

## Task 1: Run Sparta test app in a container

1. create a new folder
   * create a new dockerfile and copy the app folder from the sparta ttt app into this folder
   * the dockerfile used with comments is in the tech603-sparta-app folder
2. run `docker build -t sparta-app .`
   * this builds the image from the dockerfile
3. run `docker run --name sparta-app -d -p 3000:3000 sparta-app:latest`
   * this runs the app on port 3000
![sparta-app](../Images/sparta-app.PNG)

## Task 2: Research Docker Compose

* Why use it?
  * docker compose is a tool for defining and running mulit-container applications
* How to use it?
  * What do you need to install for it to work? 
    * docker desktop
    * docker engine and docker CLI (docker desktop include these)
  * How to store your docker compose file? 
    * docker compose files are written in yaml

* Find out about these docker compose commands to: 
  * start the application (without detached mode) - `docker compose up`
  * start the application (in detached mode) - `docker compse up -d`
  * what is the difference between running your application with or without detached mode
    * detached mode allows applications to run in the background so doesn't take up the terminal
  * stop the application - `docker compose stop`
  * run your application in detached mode - `docker compose run -d`
  * check services running with docker compose - `docker compose ps`
  * view logs in real-time - `docker compose logs -f`
  * view docker compose images - `docker compose images`

## Task 3: Use Docker Compose to run app and database containers 

1. create a docker compose file for your app and database
   * the docker compose file used is in the tech603-sparta-app folder
2. create a service for each (one for the app one for the database)
   * when setting up the db configuring the bindIp is uneeded since the db and app are running on the same machine and you can just open it on port 27017
3. run `docker compose up -d`
   * this runs the docker compose file starting both the app and db
4. go to the webpage to see if it worked
5. if it worked run `docker exec -it app node seeds/seed.js` to seed the database
![2-tier](../Images/2-tier-sparta-app.PNG)