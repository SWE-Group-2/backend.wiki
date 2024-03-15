## Docker Compose
Docker Compose allows you to run multi-container applications while managing networks/storage/config from a single file. This way, we can bring containers for frontend/backend/database up in one command. In our Docker Compose file, you will see
- Services -- essentially one 'part' of your application. For our project, we have the `frontend`, `backend`, and `postgres` (database) services. 
- Each service has a specified port that is used to access it (in the form of `LOCAL_MACHINE_PORT:CONTAINER_PORT`).
- Some services may depend on others, for example, the `backend` service cannot run without the `postgres` (database) service.
- Services can also be given networks, which allow them to communicate with each other. Our Docker Compose has two: `back_office` (for database and backend to communicate) and `front_office` (for frontend and backend to communicate). Why? Well, we don't really want/need frontend talking with database (especially since all manner of users are interacting with frontend).
- Services can also have environment variables, which can be read in the code.
The `docker-compose.yaml` should be in a directory containing all components of the project, i.e.,
```
project/
- docker-compose.yaml
- backend/
    - Dockerfile
- frontend/
    - Dockerfile
```
Note that the parent directory does not need to be named `project/`. It could be `spongebob/` or... whatever. We'll stick with `project/` for this.
## Running the Containers
In the `project/` directory, you can run
```
docker compose up -d --build
```
This will bring the containers up (while also rebuilding them). The `-d` flag (meaning detached) means the containers will run in the background. Note that the first time you build it may be quite slow, however, it will be much faster during later builds since it will only rebuild things that have changed. You can bring containers down using
```
docker compose down
```
## Checking Container Status and Logs
If an exception occurs, one of your containers may go down. For example, you forget to close a string in backend, then when Docker runs the code in the container, it won't run. You can check this by running
```
docker ps -a
```
The importing things are container ID, image, and status. If one of the containers is down, you can check its logs / output by running
```
docker logs <container_id>
```
Note that you do not have to type out the full ID, just the first couple of letters works.
## Where Is All My Disk Space?!?
Eventually you may find yourself having tons of unused images and volumes. You can remove them using
```
docker image prune
docker volume prune
```
If you want something more extreme, you can just delete every single image and volume regardless of whether they are used or not (maybe at the end of the project). Make sure all containers are stopped though
```
docker rmi $(docker images -aq)
docker volume rm $(docker volume ls -q)
```
## Accessing Your Containers
You can also run commands in your containers. For example, if you wanted to get a terminal in the backend container, you'd run
```
docker exec -it <container_id> bash
```