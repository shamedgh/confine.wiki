# Step by Step Guide to Harden the Nginx Docker Image

In this page we will walk through the steps required to generate a Seccomp
profile for the Nginx Docker image. 

**NOTE: It is supposed that the [installation steps](Installation-Guide.md) have been 
followed. Reading
the [User Guide](User-Guide.md) prior to performing these steps is advised.**

1. Change your current working directory the root of the respository.
2. Create a customized JSON file to specifiy the Docker images you would like
to harden. You can name it as you like. We will use *myimages.json* as the
name of this file. Change accordingly if you use anything else.
3. Write the following to the file you suggest created, using your favorite
text editor (e.g. vim, nano)
```
{
    "nginx": {
        "enable": "false",
        "image-name": "nginx",
        "image-url": "nginx"
    }
}

```
