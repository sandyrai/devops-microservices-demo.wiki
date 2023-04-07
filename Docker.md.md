## Dockerfile

Sample docker file :

```Dockerfile
FROM openjdk:17-jdk-slim
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} app.jar
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "/app.jar"]
```


The `Dockerfile` in this repository is used to build a Docker container for the project. It starts from the `openjdk:17-jdk-slim` base image and copies the compiled JAR file into the container. The container exposes port `8081` and runs the JAR file using the command `java -jar /app.jar`.

To build and push the Docker image to Docker Hub, follow these steps:
1. Make sure you have an account on Docker Hub.
2. Open a terminal window and navigate to the root directory of the project.
3. Log in to Docker Hub by running the following command:
   docker login
4. Build the Docker image by running the following command:
   docker build -t <docker-hub-username>/<image-name>:<tag> 
   Replace `<docker-hub-username>` with your Docker Hub username, `<image-name>` with a name for your Docker image, and `<tag>` with a version or tag for your Docker image.
5. Push the Docker image to Docker Hub by running the following command:
   docker push <docker-hub-username>/<image-name>:<tag>
6. After the image has been pushed to Docker Hub, you can deploy the container to your environment of choice.

Note: Make sure to update the `ARG JAR_FILE` line in the `Dockerfile` to match the name of your compiled JAR file. 

For more information on how to use Docker, see the [Docker documentation](https://docs.docker.com/). 

## Docker Networking for Microservices

When deploying microservices using Docker containers, it is crucial to set up proper network communication between the containers. In this case, we have app1, app2, Eureka server, and API gateway containers that need to communicate with each other.

To set up the network configuration for these containers, follow these steps:

1. Create a Docker network:
    ```docker network create my-network```
   This command creates a new network named `my-network`.

2. Run the Eureka server container with the `--network my-network` flag and a custom hostname:
   ```docker run --network my-network --name eurekaServerContainer --hostname eureka-server -p 8761:8761 -it <eureka-server-image> -d```
    Replace `<eureka-server-image>` with the Docker image for your Eureka server.

3. Update the `application.properties` files of app1 and app2 to use the custom hostname for the Eureka server:
   eureka.client.serviceUrl.defaultZone=http://eureka-server:8761/eureka
   Rebuild the images for app1 and app2 after updating the `application.properties` files.

4. Run app1 and app2 containers with the `--network my-network` flag:
   docker run --network my-network --name app1Container -it <app1-image> -d
   docker run --network my-network --name app2Container -it <app2-image> -d
   
   Replace `<app1-image>` and `<app2-image>` with the Docker images for app1 and app2, respectively.

5. Run the API gateway container with the `--network my-network` flag:
   docker run --network my-network --name apigatewayContainer -p 8083:8083 -it <apigateway-image> -d
   
   Replace `<apigateway-image>` with the Docker image for your API gateway.
   Now, the containers are connected to the same network (`my-network`), and they can communicate with each other using their respective hostnames and ports.

For more information on Docker networking, see the [Docker networking documentation](https://docs.docker.com/network/).



