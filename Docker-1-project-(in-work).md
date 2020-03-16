## [Subject](https://github.com/eldarknz/21school_projects/blob/master/subjects/docker.en.pdf)

## Navigation
**[00_how_to_docker](https://github.com/eldarknz/21school_projects/wiki/Docker-1-project-(in-work)#how-to-docker)**<br>
-- [01. Create a virtual machine with docker-machine using the virtualbox driver, and named Char](https://github.com/eldarknz/21school_projects/wiki/Docker-1-project#01-create-a-virtual-machine-with-docker-machine-using-the-virtualbox-driver-and-named-char)<br>
-- [02. Get the IP address of the Char virtual machine.](https://github.com/eldarknz/21school_projects/wiki/Docker-1-project#02-get-the-ip-address-of-the-char-virtual-machine)<br>
-- [03. Define the variables needed by your virtual machine Char in the general env of your terminal, so that you can run the docker ps command without errors. You have to fix all four environment variables with one command, and you are not allowed to use your shell’s builtin to set these variables by hand.](https://github.com/eldarknz/21school_projects/wiki/Docker-1-project#03-define-the-variables-needed-by-your-virtual-machine-char-in-the-general-env-of-your-terminal-so-that-you-can-run-the-docker-ps-command-without-errors-you-have-to-fix-all-four-environment-variables-with-one-command-and-you-are-not-allowed-to-use-your-shells-builtin-to-set-these-variables-by-hand)<br>
-- [04. ]()<br>
-- [05. ]()<br>
-- [06. ]()<br>
-- [07. ]()<br>
-- [08. ]()<br>
-- [09. ]()<br>
-- [10. ]()<br>
-- [11. ]()<br>
-- [12. ]()<br>
-- [13. ]()<br>
-- [14. ]()<br>
-- [15. ]()<br>
-- [16. ]()<br>
-- [17. ]()<br>
-- [18. ]()<br>
-- [19. ]()<br>
-- [20. ]()<br>
-- [21. ]()<br>
-- [22. ]()<br>
-- [23. ]()<br>
-- [24. ]()<br>
-- [25. ]()<br>
-- [26. ]()<br>
-- [27. ]()<br>
-- [28. ]()<br>
-- [29. ]()<br>
-- [30. ]()<br>
-- [31. ]()<br>
-- [32. ]()<br>
-- [33. ]()<br>
-- [34. ]()<br>
<br>
**[01_dockerfiles](https://github.com/eldarknz/21school_projects/wiki/Docker-1-project-(in-work)#dockerfiles)**<br>
-- [Exercise 00: vim/emacs](https://github.com/eldarknz/21school_projects/wiki/Docker-1-project-(in-work)#exercise-00-vimemacs)<br>
-- [Exercise 01: BYOTSS](https://github.com/eldarknz/21school_projects/wiki/Docker-1-project-(in-work)#exercise-01-byotss)<br>
-- [Exercise 02: Dockerfile in a Dockerfile... in a Dockerfile ?](https://github.com/eldarknz/21school_projects/wiki/Docker-1-project-(in-work)#exercise-02-dockerfile-in-a-dockerfile-in-a-dockerfile-)<br>
-- [Exercise 03: ... and bacon strips ... and bacon strips ...](https://github.com/eldarknz/21school_projects/wiki/Docker-1-project-(in-work)#exercise-03--and-bacon-strips--and-bacon-strips-)<br>
<br>
02_bonus<br>

## Docker installation via Homebrew

```bash
$ brew install docker docker-machine
```

```bash
$ docker --version
```

## If all Docker commands fail with "unable to resolve docker endpoint"

[https://github.com/docker/for-win/issues/1746#issuecomment-494042246](https://github.com/docker/for-win/issues/1746#issuecomment-494042246)

> Simple solution for unsetting
>
>```bash
>$ eval "$(docker-machine env -u)"
>```

> Check after unset
>```bash
>env | grep DOCKER
>```

## How to docker
### 01. Create a virtual machine with docker-machine using the `virtualbox` driver, and named `Char`.

**Answer**

```bash
$ docker-machine create -d virtualbox Char
```
_Explanation_

[docker-machine create | Docker Documentation](https://docs.docker.com/machine/reference/create/)

How to check result?

```bash
$ docker-machine ls
```

### 02. Get the IP address of the `Char` virtual machine.

**Answer**

```bash
$ docker-machine ip Char
```

_Explanation_

[docker-machine ip | Docker Documentation](https://docs.docker.com/machine/reference/ip/)

### 03. Define the variables needed by your virtual machine `Char` in the general env of your terminal, so that you can run the docker ps command without errors. You have to fix all four environment variables with one command, and you are not allowed to use your shell’s builtin to set these variables by hand.

**Answer**

```bash
$ eval $(docker-machine env Char)
```
_Explanation_

[docker-machine create | Docker Documentation](https://docs.docker.com/machine/reference/create/)

How to check result?

```bash
$ docker-machine ls
```

### 04. Get the hello-world container from the Docker Hub, where it’s available.

**Answer**

```bash
$ docker pull hello-world:latest
```

_Explanation_

[docker pull | Docker Documentation](https://docs.docker.com/engine/reference/commandline/pull/)

How to check result?

```bash
$ docker images
```

or

```bash
$ docker image ls
```

### 05. Launch the hello-world container, and make sure that it prints its welcome message, then leaves it.

**Answer**

```bash
$ docker run hello-world
```

If the command is completed successfully, you will see something like the following:

```
Hello from Docker!
This message shows that your installation appears to be working correctly.

...

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

Then you can see the list of running containers:

```bash
$ docker ps -a
```

### 06. Launch an nginx container, available on Docker Hub, as a background task. It should be named `overlord`, be able to restart on its own, and have its 80 port attached to the 5000 port of `Char`. You can check that your container functions properly by visiting http://<ip-de-char>:5000 on your web browser.

**Answer**

```bash
$ docker run --name overlord -d -p 5000:80 --restart=always nginx
```

_Explanation_

[docker run | Docker Documentation](https://docs.docker.com/engine/reference/commandline/run/)

### 07. Get the internal IP address of the overlord container without starting its shell and in one command.

**Answer**

```bash
$ docker inspect -f '{{.NetworkSettings.IPAddress}}' overlord
```

or

```bash
$ docker inspect overlord | grep IPAddress | tail -n1 | awk '{print $2}' | cut -d"\"" -f2
```

_Explanation_

[docker inspect | Docker Documentation](https://docs.docker.com/engine/reference/commandline/inspect/)

### 08. Launch a shell from an `alpine` container, and make sure that you can interact directly with the container via your terminal, and that the container deletes itself once the shell’s execution is done.

**Answer**

```bash
$ docker run -it --rm alpine /bin/sh
```

_Explanation_

> `-i` Interactive mode (Keep STDIN open even if not attached) <br> `-t` Allocate a pseudo-TTY <br> `--rm` Automatically remove the container when it exits (docker run --help) <br> Usually, an Alpine Linux image doesn't contain bash, Instead you can use `/bin/ash`, `/bin/sh`, ash or only sh.

### 09. From the shell of a debian container, install via the container’s package manager everything you need to compile C source code and push it onto a git repo (of course, make sure before that the package manager and the packages already in the container are updated). For this exercise, you should only specify the commands to be run directly in the container.

**Answer**

```bash
$ apt-get update -y && apt-get upgrade -y
$ apt-get install build-essential -y
$ apt-get install git vim -y
```

_Explanation_

First, run the container:
```bash
$ docker run -it debian bash
```

How to check result?

```bash
$ gcc --version
```

[InstallingCompilers](https://help.ubuntu.com/community/InstallingCompilers)

> `build-essential` contains a list of packages which are essential for building Ubuntu packages including gcc compiler, make and other required tools.

### 10. Create a volume named `hatchery`.

**Answer**

```bash
$ docker volume create --name hatchery
```

_Explanation_

[docker volume create | Docker Documentation (https://docs.docker.com/engine/reference/commandline/volume_create/)

[Use volumes | Docker Documentation](https://docs.docker.com/storage/volumes/)

How to check result?

```bash
$ docker volume ls
```

### 11. List all the Docker volumes created on the machine. Remember. VOLUMES.

**Answer**

```bash
$ docker volume ls
```

[docker volume ls | Docker Documentation (https://docs.docker.com/engine/reference/commandline/volume_ls/)

### 12. Launch a mysql container as a background task. It should be able to restart on its own in case of error, and the root password of the database should be `Kerrigan`. You will also make sure that the database is stored in the `hatchery` volume, that the container directly creates a database named `zerglings`, and that the container itself is named `spawning-pool`.

**Answer**

```bash
$ docker run -d --name spawning-pool --restart=on-failure:10 -e MYSQL_ROOT_PASSWORD=Kerrigan -e MYSQL_DATABASE=zerglings -v hatchery:/var/lib/mysql mysql --default-authentication-plugin=mysql_native_password
```

_Explanation_

```bash
$ docker run --help:
```

> `-e`, `--env list` — Set environment variables.

[How to Run MySQL in a Docker Container on macOS with Persistent Local Data:](https://medium.com/@crmcmullen/how-to-run-mysql-in-a-docker-container-on-macos-with-persistent-local-data-58b89aec496a)

> `/var/lib/mysql` is the default directory where MySQL container writes its files.

[mysql | Docker hub:](https://hub.docker.com/_/mysql)

>`MYSQL_ROOT_PASSWORD`<br>
>This variable is mandatory and specifies the password that will be set for the MySQL root superuser account.

>`MYSQL_DATABASE`<br>
>This variable is optional and allows you to specify the name of a database to be created on image startup. If a user/password was supplied (see below) then that user will be granted superuser access (corresponding to GRANT ALL) to this database.

[Wordpress latest does not works with MySQL lastest container:](https://github.com/docker-library/wordpress/issues/313)

MySQL 8 changed the password authentication method. You're looking for the mysql_native_password plugin [https://dev.mysql.com/doc/refman/8.0/en/native-pluggable-authentication.html](https://dev.mysql.com/doc/refman/8.0/en/native-pluggable-authentication.html), [https://dev.mysql.com/doc/mysql-installation-excerpt/8.0/en/docker-mysql-getting-started.html](https://dev.mysql.com/doc/mysql-installation-excerpt/8.0/en/docker-mysql-getting-started.html)

Or you could use mysql 5.7

**Alternative answer**

```bash
$ docker run -d --name spawning-pool --restart=on-failure:10 -e MYSQL_ROOT_PASSWORD=Kerrigan -e MYSQL_DATABASE=zerglings -v hatchery:/var/lib/mysql mysql:5.7
```

If you want to try alternative answer (after checking main answer) you need to recreate volume `hatchery`. In another way you can get errors.

### 13. Print the environment variables of the `spawning-pool` container in one command, to be sure that you have configured your container properly.

**Answer**

```bash
$ docker exec spawning-pool env
```

**Alternative answer**

```bash
$ docker inspect -f '{{.Config.Env}}' spawning-pool
```

### 14. Launch a `wordpress` container as a background task, just for fun. The container should be named `lair`, its 80 port should be bound to the 8080 port of the virtual machine, and it should be able to use the `spawning-pool` container as a database service. You can try to access `lair` on your machine via a web browser, with the IP address of the virtual machine as a URL. Congratulations, you just deployed a functional Wordpress website in two commands!

**Answer**

```bash
$ docker network create appnet
$ docker run -d --name lair --network appnet -p 8080:80 wordpress
$ docker network connect appnet spawning-pool
```

_Explanation_

Since docker `--link` deprecated

[Container links | Docker Documentation](https://docs.docker.com/network/links/)

We connecting wordpress container with mysql container using bridge networks.

[Bridge networks | Docker Documentation](https://docs.docker.com/network/bridge/)

```bash
$ docker run --help
```

> `--network` — Connect a container to a network.

### 15. Launch a `phpmyadmin` container as a background task. It should be named `roach-warden`, its 80 port should be bound to the 8081 port of the virtual machine and it should be able to explore the database stored in the `spawning-pool` container.

**Answer**

About the network, see task 14 above.

```bash
$ docker run -d --name roach-warden --network=appnet -p 8081:80 phpmyadmin/phpmyadmin
```

### 16. Look up the `spawning-pool` container’s logs in real time without running its shell.

**Answer**

```bash
$ docker logs -f spawning-pool
```
_Explanation_

[How do I view real time logging of Docker containers?](https://success.docker.com/article/view-realtime-container-logging)

> To view the logs of a Docker container in real time, use the following command:
> ```bash
> docker logs -f <CONTAINER>
> ```
> The `-f` or `--follow` option will show live log output.

### 17. Display all the currently active containers on the `Char` virtual machine.

**Answer**

```bash
$ docker ps
```

_Explanation_

```bash
$ docker ps --help
```

> Usage:	
> ```bash
> docker ps [OPTIONS]
> ```
> List containers<br>
><br>
> Options:<br>
>   -a, --all             Show all containers (default shows just running)<br>
>   -f, --filter filter   Filter output based on conditions provided<br>
>       --format string   Pretty-print containers using a Go template<br>
>   -n, --last int        Show n last created containers (includes all states) (default -1)<br>
>   -l, --latest          Show the latest created container (includes all states)<br>
>       --no-trunc        Don't truncate output<br>
>   -q, --quiet           Only display numeric IDs<br>
>   -s, --size            Display total file sizes

### 18. Relaunch the overlord container.

**Answer**

```bash
$ docker restart overlord
```

_Explanation_

```bash
$ docker restart --help
```

> Usage:	
>```bash
>docker restart [OPTIONS] CONTAINER [CONTAINER...]
>```
> Restart one or more containers<br>
><br>
> Options:<br>
>   `-t`, `--time` int   Seconds to wait for stop before killing the container (default 10)

### 19. Launch a container name `Abathur`. It will be a `Python` container, 2-slim version, its `/root` folder will be bound to a HOME folder on your host, and its 3000 port will be bound to the 3000 port of your virtual machine. You will personalize this container so that you can use the `Flask` micro-framework in its latest version. You will make sure that an html page displaying "Hello World" with \<h1\> tags can be served by `Flask`. You will test that your container is properly set up by accessing, via curl or a web browser, the IP address of your virtual machine on the 3000 port. You will also list all the necessary commands in your repository.

**Answer**

```bash
$ docker run -d --name Abathur -v ~/:/root -p 3000:3000 -it python:2-slim
$ docker exec Abathur pip install flask
$ echo 'from flask import Flask\n\napp = Flask(__name__)\n\n@app.route("/")\n@app.route("/index")\ndef index():\n    return "<h1 style=\"color: red\">Hello World!</h1>"\n\nif __name__ == "__main__":\n    app.run(host="0.0.0.0", port=3000)' > ~/app.py
$ docker exec Abathur python /root/app.py
```

_Explanation_

[python | Docker hub](https://hub.docker.com/_/python)

[docker exec | Docker Documentation](https://docs.docker.com/engine/reference/commandline/exec/)

[Flask - Quickstart](https://flask-russian-docs.readthedocs.io/ru/latest/quickstart.html)

How to check result?

in browser:

```
$ [ip Char]:3000
```

or 

```bash
$ curl $(docker-machine ip Char):3000
```

### 20. Create a local swarm, the `Char` virtual machine should be its manager.

**Answer**

```bash
$ docker swarm init --advertise-addr $(docker-machine ip Char)
```

_Explanation_

[Swarm tutorial | Docker Documentation](https://docs.docker.com/engine/swarm/swarm-tutorial/)

> `--advertise-addr` - address other nodes in the Docker swarm use to connect into your node. You need to provide an IP address of your host, or a network interface which Docker will use to lookup your IP address.

[Whats docker swarm --advertise-addr?](https://boxboat.com/2016/08/17/whats-docker-swarm-advertise-addr/)

### 21. Create another virtual machine with docker-machine using the `virtualbox` driver, and name it `Aiur`.

**Answer**

```bash
$ docker-machine create -d virtualbox Aiur
```

_Explanation_

[docker-machine create | Docker Documentation](https://docs.docker.com/machine/reference/create/)

### 22. Turn `Aiur` into a slave of the local swarm in which Char is leader (the command to take control of `Aiur` is not requested).

**Answer**

```bash
$ docker swarm join-token worker
```

_Output:_

```
To add a worker to this swarm, run the following command:

    docker swarm join --token SWMTKN-1-1epwmg4t2xuv0l4utxbsfs75v3c20cc7r3tw52lb5af50r6j1w-b80jah33w41d6yezxr9m6tyln 192.168.99.107:2377

```

Then copy `docker swarm join --token your_swarm_token manager_node_ip_address:2377`

Connect to Aiur from your local machine:

```bash
$ docker-machine ssh Aiur
```

Then paste the line copied above.

After the command has been executed successfully, you’ll see this response:

```
This node joined a swarm as a worker.
```

_Explanation_

[docker-machine ssh | Docker Documentation:](https://docs.docker.com/engine/swarm/join-nodes/)

[Join nodes to a swarm | Docker Documentation:](https://docs.docker.com/engine/swarm/join-nodes/#join-as-a-worker-node)

[docker swarm join-token | Docker Documentation](https://docs.docker.com/engine/reference/commandline/swarm_join-token/)

[How to Create a Cluster of Docker Containers](https://www.digitalocean.com/community/tutorials/how-to-create-a-cluster-of-docker-containers-with-docker-swarm-and-digitalocean-on-ubuntu-16-04)

**Alternative answer**

```bash
$ docker-machine ssh Aiur "docker swarm join --token $(docker swarm join-token worker -q) $(docker-machine ip Char):2377"
```

How to check result?

```bash
$ docker node ls
```

### 23. Create an overlay-type internal network that you will name `overmind`.

**Answer**

```bash
$ docker network create -d overlay overmind
```

_Explanation_

[use overlay networks | Docker Documentation](https://docs.docker.com/network/overlay/)

How to check result?

```bash
$ docker network ls
```

### 24. Launch a `rabbitmq` SERVICE that will be named orbital-command. You should define a specific user and password for the RabbitMQ service, they can be whatever you want. This service will be on the `overmind` network.

**Answer**

```bash
$ docker service create -d --name orbital-command --network overmind -e RABBITMQ_DEFAULT_USER=root -e RABBITMQ_DEFAULT_PASS=123 rabbitmq
```

_Explanation_

[rabbitmq | Docker hub](https://hub.docker.com/_/rabbitmq)

[docker service create | Docker Documentation](https://docs.docker.com/engine/reference/commandline/service_create/)

[How to Create a Cluster of Docker Containers | Step 6](https://www.digitalocean.com/community/tutorials/how-to-create-a-cluster-of-docker-containers-with-docker-swarm-and-digitalocean-on-ubuntu-16-04)

How to check result?

```bash
$ docker service ls
```

or

```bash
$ docker service ps [name_service]
```

### 25. List all the services of the local swarm.

**Answer**

```bash
$ docker service ls
```

_Explanation_

[docker service | Docker Documentation](https://docs.docker.com/engine/reference/commandline/service/)

### 26. Launch a `42school/engineering-bay` service in two replicas and make sure that the service works properly (see the documentation provided at hub.docker.com). This service will be named `engineering-bay` and will be on the `overmind` network.

**Answer**

```bash
$ docker service create -d --name engineering-bay --network overmind --replicas 2 -e OC_USERNAME=root -e OC_PASSWD=123 42school/engineering-bay
```

_Explanation_

[42school/engineering-bay service | Docker hub](https://hub.docker.com/r/42school/engineering-bay)

### 27. Get the real-time logs of one the tasks of the engineering-bay service.

**Answer**

```bash
$ docker service logs -f $(docker service ps engineering-bay -f "name=engineering-bay.1" -q)
```

_Explanation_

[docker service ps | Docker Documentation](https://docs.docker.com/engine/reference/commandline/service_ps/)

[docker service logs | Docker Documentation](https://docs.docker.com/engine/reference/commandline/service_logs/)

> The name filter matches on task names.
> ```bash
> $ docker service ps -f "name=redis.1" redis
> ```

### 28. ... Damn it, a group of zergs is attacking `orbital-command`, and shutting down the `engineering-bay` service won’t help at all... You must send a troup of Marines to eliminate the intruders. Launch a `42school/marine-squad` in two replicas, and make sure that the service works properly (see the documentation provided at hub.docker.com). This service will be named... marines and will be on the `overmind` network.

**Answer**

```bash
$ docker service create -d --name marines --replicas 2 --network overmind -e OC_USERNAME=root -e OC_PASSWD=123 42school/marine-squad
```

_Explanation_

[42school/marine-squad service | Docker hub](https://hub.docker.com/r/42school/marine-squad)

### 29. Display all the tasks of the marines service.

**Answer**

```bash
$ docker service ps marines
```

_Explanation_

[docker service ps | Docker Documentation](https://docs.docker.com/engine/reference/commandline/service_ps/)

### 30. Increase the number of copies of the marines service up to twenty, because there’s never enough Marines to eliminate Zergs. (Remember to take a look at the tasks and logs of the service, you’ll see, it’s fun.).

**Answer**

```bash
$ docker service scale -d marines=20
```

_Explanation_

> `scale` — Scale one or multiple replicated services.

[docker service scale | Docker Documentation](https://docs.docker.com/engine/reference/commandline/service_scale/)

> Usage:
>
>```bash
> docker service scale SERVICE=REPLICAS [SERVICE=REPLICAS...]
>```
>
> `--detach` , `-d` — Exit immediately instead of waiting for the service to converge.

### 31. Force quit and delete all the services on the local swarm, in one command.

**Answer**

```bash
$ docker service rm $(docker service ls -q)
```

_Explanation_

[docker service rm | Docker Documentation](https://docs.docker.com/engine/reference/commandline/service_rm/)

[docker service ls | Docker Documentation](https://docs.docker.com/engine/reference/commandline/service_ls/)

### 32. Force quit and delete all the containers (whatever their status), in one command.

**Answer**

```bash
$ docker rm -f $(docker ps -a -q)
```

_Explanation_

[docker rm | Docker Documentation](https://docs.docker.com/engine/reference/commandline/rm/)

[docker ps | Docker Documentation](https://docs.docker.com/engine/reference/commandline/ps/)

### 33. Delete all the container images stored on the Char virtual machine, in one command as well.

**Answer**

```bash
$ docker rmi $(docker images -a -q)
```

_Explanation_

[docker rmi | Docker Documentation](https://docs.docker.com/engine/reference/commandline/rmi/)

[docker images | Docker Documentation](https://docs.docker.com/engine/reference/commandline/images/)

### 34. Delete the Aiur virtual machine without using rm -rf.

**Answer**

```bash
$ docker-machine rm Aiur -y
```

_Explanation_

[docker-machine rm | Docker Documentation](https://docs.docker.com/machine/reference/rm/)

***
## Dockerfiles
### Exercise 00: vim/emacs

> **Description**
>
> From an `alpine` image you’ll add to your container your favorite text editor, `vim` or `emacs`, that will launch along with your container.

**Answer**

```
# set the base image to alpine
FROM alpine

# set file author
MAINTAINER hkayla

# update and install tools required for project
RUN apk update && apk upgrade && apk add vim

# set the default app that will be executed when the container starts
ENTRYPOINT vim 
```

```bash
# How to build it?
# docker build -t ex00 .

# How to run it?
# docker run --rm -ti ex00
```

> Useful links:
>
> [Dockerfile reference | Docker Documenation](https://docs.docker.com/engine/reference/builder/)
>
> [Alpine Linux apk command examples](https://www.cyberciti.biz/faq/10-alpine-linux-apk-command-examples/)

### Exercise 01: BYOTSS

> **Description**
>
> From a `debian` image you will add the appropriate sources to create a `TeamSpeak` server, that will launch along with your container. It will be deemed valid if at least one user can connect to it and engage in a normal discussion (no far-fetched setup), so be sure to create your `Dockerfile` with the right options. Your program should get the sources when it builds, they cannot be in your repository.

**!!!ATTENTION!!!**
>For the smarty-pants using the official docker image of TeamSpeak is strictly FORBIDDEN, and will get you -42.

**Answer**

```
Dockerfile

# set the base image to alpine
FROM debian

# set file author
MAINTAINER hkayla

# set variables
ENV TS3SERVER_LICENSE=accept
ENV TS_DIRECTORY=/opt/teamspeak

# update, download and install tools required for project
RUN apt-get update -y && apt-get upgrade -y && apt-get install bzip2 w3m wget -y && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* && \
  TS3SERVER_VERSION="$(w3m -dump https://www.teamspeak.com/downloads | grep -m 1 'Server 64-bit ' | awk '{print $NF}')" && \
  wget https://files.teamspeak-services.com/releases/server/${TS3SERVER_VERSION}/teamspeak3-server_linux_amd64-${TS3SERVER_VERSION}.tar.bz2 -O /tmp/teamspeak.tar.bz2 && \
  tar jxf /tmp/teamspeak.tar.bz2 -C /opt && \
  mv /opt/teamspeak3-server_* ${TS_DIRECTORY} && \
  rm /tmp/teamspeak.tar.bz2 && \
  apt-get purge -y bzip2 w3m wget && \
  apt-get autoremove -y && \
  apt-get clean -y && \
  rm -rf /var/lib/apt/lists/*

# Load in all of our config files.
ADD entrypoint.sh /entrypoint.sh

# Forward the following ports to allow connections to your TeamSpeak 3 Server using EXPOSE
# 9987  default voice
# 10011 server query
# 30033 file transport
EXPOSE 9987/udp 10011 30033 

# set the default app that will be executed when the container starts
ENTRYPOINT [ "/entrypoint.sh" ]
```

```
entrypoint.sh

# Run the teamspeak server
export LD_LIBRARY_PATH=/opt/teamspeak
cd /opt/teamspeak
./ts3server
```

```bash
# How to build it?
# docker build -t ex01 .

# How to run it?
# docker run --rm -p 9987:9987/udp -p 10011:10011 -p 30033:30033 ex01
```

> Useful links:
>
> [Install teamspeak server](https://community.hetzner.com/tutorials/install-teamspeak3-server)
>
> [How to Install Teamspeak 3 Server on Ubuntu 16.04 64-bit](https://www.vultr.com/docs/how-to-install-teamspeak-3-server-on-ubuntu-16-04-64-bit)

### Exercise 02: Dockerfile in a Dockerfile... in a Dockerfile ?

> **Description**
>
> You are going to create your first Dockerfile to containerize Rails applications. That’s a special configuration: this particular Dockerfile will be generic, and called in another Dockerfile, that will look something like this:
> ```
> FROM ft-rails:on-build
>
> EXPOSE 3000
> CMD ["rails", "s", "-b", "0.0.0.0", "-p", "3000"]
> ```
> Your generic container should install, via a ruby container, all the necessary dependencies and gems, then copy your rails application in the /opt/app folder of your container. Docker has to install the approtiate gems when it builds, but also launch the migrations and the db population for your application. The child Dockerfile should launch the rails server (see example below). If you don’t know what commands to use, it’s high time to look at the Ruby on Rails documentation.

**Answer**

### Exercise 03: ... and bacon strips ... and bacon strips ... 

> **Description**
>
>Docker can be useful to test an application that’s still being developed without polluting your libraries. You will have to design a Dockerfile that gets the development version of Gitlab - Community Edition installs it with all the dependencies and the necessary configurations, and launches the application, all as it builds. The container will be deemed valid if you can access the web client, create users and interact via GIT with this container (HTTPS and SSH). Obviously, you are not allowed to use the official container from Gitlab, it would be a shame...

**Answer**

***
_References:_

https://habr.com/ru/company/flant/blog/336654/

https://cloud.croc.ru/blog/byt-v-teme/docker-upravlenie-dannymi/

https://medium.com/@crmcmullen/how-to-run-mysql-in-a-docker-container-on-macos-with-persistent-local-data-58b89aec496a

https://linux-notes.org/rabota-s-tomami-volumes-v-docker/

https://habr.com/ru/company/ruvds/blog/438796/

https://rominirani.com/docker-tutorial-series-a7e6ff90a023

https://medium.com/bb-tutorials-and-thoughts/understanding-docker-volumes-with-an-example-d898cb5e40d7

https://dker.ru/

https://medium.com/@backslash112/start-a-remote-mysql-server-with-docker-quickly-9fdff22d23fd

https://docs.docker.com/network/bridge/

https://habr.com/ru/company/redmadrobot/blog/318866/

https://medium.com/devschacht/praveen-durairaj-an-exhaustive-guide-to-writing-dockerfiles-for-node-js-web-apps-7b033bcc0b4f

https://habr.com/ru/company/ruvds/blog/439980/

https://kapeli.com/cheat_sheets/Dockerfile.docset/Contents/Resources/Documents/index

***

**[Return to navigation](https://github.com/eldarknz/21school_projects/wiki/Docker-1-project-(in-work)#navigation)**