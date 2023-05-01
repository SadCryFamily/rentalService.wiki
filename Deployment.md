# Deployment

There are two ways to deploy the Spring Boot application: locally and remotely.

- [Local Deployment](https://github.com/SadCryFamily/rentalService/wiki/_new#local-deployment)
- [Remote Deployment](https://github.com/SadCryFamily/rentalService/wiki/_new#remote-deployment)

## Local Deployment

**To deploy the application locally, follow these steps:**

1. Download the repository from the link

2. Navigate to project root directory

3. Start a Docker container with `Redis` database by running the following command

```cd
docker run -d -p 6363:6379 --name=redis_db redis redis-server --requirepass "ssdTestRecourseRedisDatabase23asfASQ"
```

4. Build the application executable `.jar` file 

```cd
./mvnw clean package
```

5. Once the Redis database is running, you can run tests and other local development tasks. To stop the Redis database, run the following command

```cd
docker stop redis_db && docker rm redis_db
```

6. Finally, launch the `docker-compose.yml` to deploy the application and create three containers: the application container, a Redis container, and a PostgreSQL container. Use the following command:

```cmd
docker-compose up -d --build
```

Once the command completes, the application will be accessible at `http://0.0.0.1:8080`, which is redirected to port `8080` inside the application container. The `Redis` and `PostgreSQL` containers will be isolated from external interactions and will only be accessible to the application container.

## Remote Deployment

**To deploy the application locally, follow these steps:**

1. Provision a server or use an existing one that supports containerization.

2. Install Docker on the server.

3. Deploy the `rentalService` image to the Docker Hub registry using the following commands. Note that you must set your own credentials from Docker Hub in the placeholders `<username>` and `<password>`. After the image is built, tag it with any word in the `<tag> `placeholder. Finally, run the push command to deploy the image to Docker Hub.

```cmd
docker login -u <username> -p <password>
docker tag rentalservice-app <username>/rentalservice-app:<tag>
docker push <username>/rentalservice-app:<tag>
```

4. Attach the updated `docker-compose.yml` file to the server, which pulls all services from Docker Hub. Here is an example

```yaml
version: '3'

services:
  postgres_db:
    image: 'postgres:14-alpine'
    container_name: 'postgres_db'
    environment:
      - 'POSTGRES_USER=postgres'
      - 'POSTGRES_PASSWORD=<postgres_password>'
      - 'POSTGRES_DB=project'
    networks:
      - 'rental-network'

  redis_db:
    image: 'redis'
    container_name: 'redis_db'
    command: 'redis-server --requirepass <redis_password>'
    depends_on:
      - 'postgres_db'
    networks:
      - 'rental-network'

  app:
    image: '<username>/rentalservice-app:<tag>'
    container_name: 'spring_main'
    depends_on:
      - 'redis_db'
    ports:
      - "8080:8080"
    networks:
      - 'rental-network'


networks:
  rental-network:
    driver: 'bridge'
```

7. Finally, the application will be deployed successfully on the specified server.