# Cont 

To see what is inside of your container, you can run:

```
docker run --name my_container <USERNAME>/<IMAGE_REPOSITORY_NAME>:<TAG>
```

Then in a different terminal, you can run:

```
docker exec -it my_container bash
```

This allows you to enter the running container and investigate:

```
source /opt/ros/noetic/setup.bash
rostopic list

/left_thrust_cmd
/right_thrust_cmd
/rosout
/rosout_agg

rostopic echo /left_thrust_cmd

data: 2.0
---
data: 2.0
---

```

You can exit with 

```
exit
``` 

To kill the container from outside the container, you can run:

```
docker kill my_container
```
