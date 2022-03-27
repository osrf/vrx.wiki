# Manually Run Your Container 

If the container is exiting too quickly to log into it.
If you want to test a change without running a whole trial.

Using the run command:
```
docker run -it <container_id>
```
If your container launches and stays up, you can now open a bash session from another terminal using:
```
docker exec -it bash <container_id>
```

Overriding the entrypoint:

If your container is exiting too quickly to examine, you may want to override the startup command so it launches an interactive bash session instead.
```
docker run -it --entrypoint="/bin/bash" <container_id>
```



Coming Soon!


|Back: [Examine a Running Container](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_examine) | Top: [VRX Docker Image Overview](https://github.com/osrf/vrx/wiki/tutorials-vrx_competitor_image) | Next: [Run a Trial Manually](https://github.com/osrf/vrx/wiki/tutorials-vrx_docker_manual_trial)|
|:--|:-:|--:|
