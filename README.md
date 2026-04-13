# The Apache Software Foundation - Privacy Website

This is the source code for the website at [privacy.apache.org](https://privacy.apache.org).

## Develop this website

To develop content for this website, you need to make sure you have
Docker installed.

### Using Docker Compose (recommended)

Copy the example environment file and adjust if needed:

```
cp .env.example .env
```

Then start the development server:

```
docker compose up --build
```

### Using Docker directly

Build the Docker image:

```
$> cd <your project folder>
$> docker build -t apache/privacy_apache_org .
```

Whenever you change something in the Docker dependencies, you have to recreate
the docker image.

To run the website in serve mode (running a server to quickly check your code)
you'll have to run this command:

```
docker run --rm -p 4000:4000 --mount type=bind,src=$PWD,dst=/root/build -it apache/privacy_apache_org serve --watch --incremental
```

Once it runs, you can reach your website at:

```
http://localhost:4000/
```

Jekyll will regenerate content as you change it and you can see all changes with
hitting refresh.

If you find it necessary to connect to your Docker instance while working, you can run
and connect to it with this command:

```
docker run --rm -p 4000:4000 --mount type=bind,src=$PWD,dst=/root/build -it --entrypoint "/bin/bash" apache/privacy_apache_org
```
