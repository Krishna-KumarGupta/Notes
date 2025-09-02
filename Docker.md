# 🐳 Docker Cheat Sheet for Rocky Linux 9

A concise, well-structured, and interview-ready guide to Docker, tailored for Rocky Linux 9. Each command is explained clearly, with minimal fluff and maximum clarity.

***

## 📘 Table of Contents

- [🐳 Docker Cheat Sheet for Rocky Linux 9](#-docker-cheat-sheet-for-rocky-linux-9)
  - [📘 Table of Contents](#-table-of-contents)
  - [📋 Handy Linux Commands](#-handy-linux-commands)
  - [🐳 Docker Basics](#-docker-basics)
  - [🧱 Managing Docker Containers](#-managing-docker-containers)
  - [📂 Working with Docker Images](#-working-with-docker-images)
  - [🌐 Container Networking](#-container-networking)
  - [🗃 Data Persistence with Volumes](#-data-persistence-with-volumes)
  - [🛠 Useful Linux Commands Inside Containers](#-useful-linux-commands-inside-containers)
  - [🖥 Docker Exec vs Attach vs Run](#-docker-exec-vs-attach-vs-run)
  - [🌍 Running a Web Server in Docker](#-running-a-web-server-in-docker)
  - [🛢 Running MySQL/MariaDB in Docker](#-running-mysqlmariadb-in-docker)
    - [Option 1: MariaDB on Rocky Linux Host](#option-1-mariadb-on-rocky-linux-host)
    - [Option 2: MySQL via Docker](#option-2-mysql-via-docker)
      - [1. **Basic MySQL Run:**](#1-basic-mysql-run)
      - [2. **Advanced MySQL Run (Recommended):**](#2-advanced-mysql-run-recommended)
      - [3. **MySQL Client from Another Container (Not Recommended):**](#3-mysql-client-from-another-container-not-recommended)
      - [4. **Accessing MySQL Inside the Container:**](#4-accessing-mysql-inside-the-container)
      - [5. **Useful MySQL Container Commands:**](#5-useful-mysql-container-commands)
  - [🛠️ WordPress + MySQL Setup via Docker (with Explanations)](#️-wordpress--mysql-setup-via-docker-with-explanations)
      - [1. MySQL Container Setup (with Volume)](#1-mysql-container-setup-with-volume)
      - [2. WordPress Container Setup (with Link to Database)](#2-wordpress-container-setup-with-link-to-database)
      - [3. Inspect the Database Container](#3-inspect-the-database-container)
    - [🔗 Linking Containers: Use and Best Practices](#-linking-containers-use-and-best-practices)
      - [The `--link` Flag](#the---link-flag)
      - [Best Practice: Container Names Over IPs](#best-practice-container-names-over-ips)
      - [Directionality Caveat](#directionality-caveat)
    - [🌐 Modern Alternative: User-defined Docker Networks](#-modern-alternative-user-defined-docker-networks)
  - [🧹 Cleanup \& Exit Commands](#-cleanup--exit-commands)

***

## 📋 Handy Linux Commands

```bash
touch hi.txt                 # Create an empty file
cat hi.txt                   # Display file contents
cat > hi.txt                 # Create/write to file (Ctrl + D to save)
echo hi                     # Print text
echo $(date)                # Print current date/time
pwd                         # Print current working directory
lscpu                       # Show CPU architecture and info
df -h                       # Show disk space usage in human-readable form
ls -ld /code                # Verify directory existence and permissions
history                     # Show command history
!216                        # Execute command #216 from history
```

***

## 🐳 Docker Basics

```bash
docker ps                    # List running containers
docker ps -a                # List all containers (including stopped)
docker ps -a -q             # List only container IDs
docker images               # List downloaded Docker images
docker info                 # Show Docker system info
systemctl status docker     # Check Docker service status
docker stats                # Real-time resource usage stats
docker stats -h             # Help for stats

docker run -it ubuntu:version           # Run interactive container
docker run -it [image]                  # Start new container in interactive mode
docker run -it --name [name] [image]   # Start container with custom name
docker run -dit [image]                 # Run in detached (background) mode

docker rmi [image]             # Remove a Docker image (only if no containers use it)
docker rm [container]          # Remove a container
docker rm -f [container]       # Force remove a container (even if running)

docker start [container]       # Start a stopped container
docker stop [container]        # Stop a running container

docker attach [container]              # Attach to a running container's terminal
docker exec -it [container] [command] # Execute a command inside container (interactive)

docker logs [container]                # View container logs
docker inspect [container/image]       # Inspect detailed info

Ctrl + P + Q                 # Detach from container without stopping it
exit                        # Exit and stop the container
```

***

## 🧱 Managing Docker Containers

```bash
docker run -it --name mycontainer ubuntu:version  # Start container with a name
docker start [container_name]      # Start a stopped container
docker stop [container_name]       # Stop a running container
docker rm [container_name/id]      # Remove container (must be stopped)
docker rm -f [container_name/id]   # Force remove even if running
docker rm -f $(docker ps -a -q)    # Remove all containers forcefully
```

***

## 📂 Working with Docker Images

```bash
docker pull image_name            # Pull image from Docker Hub
docker pull httpd                # Pull official httpd image
docker pull mysql                # Pull official MySQL image
docker rmi image_name            # Remove an image
```

🔸 You can't remove an image if containers are using it.

***

## 🌐 Container Networking

```bash
ifconfig                          # Show container IP (requires net-tools)
yum install net-tools             # Install if missing
curl http://172.17.0.2           # Access another container via IP
netstat -tnlp                    # Show ports in use (e.g. 80 for http)
```

Expose container ports to the host:

```bash
docker run -it --name web -p 1234:80 -v /code:/var/www/html rockylinux:9
```

📌 Useful for cases like AWS/public VM, where direct IP access is needed.

***

## 🗃 Data Persistence with Volumes

```bash
mkdir /data
cd /data
docker run -it --name OS1 -v /data:/var/www/html/posts rockylinux:9
```

🧠 Maps host `/data` to container’s `/var/www/html/posts`. Files created in that path inside the container will persist even if the container is deleted.

***

## 🛠 Useful Linux Commands Inside Containers

```bash
touch hi.txt                  # Create empty file
cat hi.txt                   # View file contents
cat > hi.txt                 # Create & write to file (Ctrl + D to save)
echo hi                     # Print text
echo $(date)                # Print current date
pwd                         # Print working dir
lscpu                       # CPU info
df -h                       # Disk usage
ls -ld /code                # Check if /code exists
history                     # Show previous commands
!216                        # Re-run command with ID 216
```

Split long commands:

```bash
cal 2 \
2022
```

***

## 🖥 Docker Exec vs Attach vs Run

```bash
docker attach container          # Attach to running container (Ctrl + P + Q to detach)
docker exec container cmd        # Run a command in running container
docker run -it image             # Start new container and run command
```

📌 `exec` is safer and isolated; `attach` shares the terminal. `run` starts a new container.

***

## 🌍 Running a Web Server in Docker

1. **Install HTTPD:**

```bash
yum install httpd -y
```

2. **Create HTML File:**

```bash
cd /var/www/html
cat > krishna.html
# write content, Ctrl + D to save
```

🔸 Alternatively, create it using `touch krishna.html` and edit with `vim` or `nano`.

3. **Start Server:**

```bash
httpd
```

4. **Verify:**

```bash
ps -aux | grep httpd
```

5. **Client Access (from another container):**

```bash
curl http://172.17.0.2/krishna.html
```

🔸 Ensure the container hosting `krishna.html` is properly mapped with a volume using `-v /code:/var/www/html`, and that the file has actual content.  
🔸 Simply using `touch` will create a blank file. To access meaningful content via `curl`, use `cat >` or a text editor inside the container.

***

## 🛢 Running MySQL/MariaDB in Docker

### Option 1: MariaDB on Rocky Linux Host

```bash
yum install mariadb-server -y
```

***

### Option 2: MySQL via Docker

#### 1. **Basic MySQL Run:**

```bash
docker run -dit --name db1 -e MYSQL_ROOT_PASSWORD=redhat mysql
```

This sets up a simple MySQL server with a root user and password.

#### 2. **Advanced MySQL Run (Recommended):**

```bash
docker run -dit --name db123 \
-e MYSQL_ROOT_PASSWORD=redhat \
-e MYSQL_USER=krishna \
-e MYSQL_PASSWORD=redhat \
-e MYSQL_DATABASE=lwstudent \
mysql
```

🔍 This command creates a full environment for working with MySQL:

* Sets the root password  
* Creates user `krishna` with the password `redhat`  
* Creates a new database `lwstudent`  
* Grants privileges to `krishna` on the `lwstudent` DB  

✅ Ideal for bootstrapping development databases or CI/CD.

#### 3. **MySQL Client from Another Container (Not Recommended):**

```bash
yum install mysql -y
mysql -h 172.17.0.2 -u root -p
```

❌ This may fail due to missing libraries such as:

* `libncurses.so`  
* `libaio.so`  
* `libtinfo.so`  

📌 Better to connect directly inside the database container.

#### 4. **Accessing MySQL Inside the Container:**

```bash
docker exec -it db1 bash
mysql -u root -p
```

✅ This method avoids external dependency issues.

#### 5. **Useful MySQL Container Commands:**

```bash
docker inspect db1          # View container metadata
```



***

## 🛠️ WordPress + MySQL Setup via Docker (with Explanations)

#### 1. MySQL Container Setup (with Volume)

```bash
docker run -dit --name db \
  -e MYSQL_ROOT_PASSWORD=redhat \
  -e MYSQL_DATABASE=mydb \
  -e MYSQL_USER=vimal \
  -e MYSQL_PASSWORD=redhat \
  -v /mydata:/var/lib/mysql \
  mysql:latest
```
- **--name db**: Assigns the container the name `db` for easier networking/linking.  
- **-e MYSQL_ROOT_PASSWORD=redhat**: Sets MySQL root user's password.  
- **-e MYSQL_DATABASE=mydb**: Automatically creates a database named `mydb`.  
- **-e MYSQL_USER=vimal** and **-e MYSQL_PASSWORD=redhat**: Creates a normal user named `vimal` with password `redhat`.  
- **-v /mydata:/var/lib/mysql**: Maps (persists) database files to `/mydata` on your host. All database data survives container deletion.  
- **mysql:latest**: Uses the official MySQL image.  

#### 2. WordPress Container Setup (with Link to Database)

```bash
docker run -dit --name mywp -p 8080:80 --link db wordpress:latest
```
- **--name mywp**: Assigns the container the name `mywp`.  
- **-p 8080:80**: Maps host port 8080 to the WordPress Apache webserver’s port 80.  
- **--link db**: Links this container to the `db` container. Environment variables relating to the MySQL container are injected, and `/etc/hosts` is updated for name-based access.  
- **wordpress:latest**: Uses the official WordPress image.  

#### 3. Inspect the Database Container

```bash
docker inspect db
```
- Shows metadata: networking config, environment variables, mounts, IP address, status, and more for troubleshooting or review.

***

### 🔗 Linking Containers: Use and Best Practices

#### The `--link` Flag  
- With `--link <container-name>`, you allow a container (like `mywp`) to access another (`db`) by **name**.  
- Links update `/etc/hosts` and environment variables for seamless internal communication **without hardcoding IPs**.

```bash
docker run -dit --name os2 --link od1 ubuntu:14.04
```
- This runs a new Ubuntu container (`os2`) linked to `od1` (one-way: `os2` can connect to `od1`, but not vice versa).

#### Best Practice: Container Names Over IPs  
- **Container name linking is more robust and secure than using raw IPs.**  
- **IPs can change** when restarting containers; **names are consistent** and under your control.

#### Directionality Caveat  
- `--link` only configures communication from the new container to the linked one.  
- Example: After linking `os2` to `od1`, pinging `od1` from `os2` works, but not vice versa.

***

### 🌐 Modern Alternative: User-defined Docker Networks

Instead of `--link`, prefer a custom Docker network:

```bash
docker network create mynet
docker run -dit --name db --network mynet mysql
docker run -dit --name mywp --network mynet wordpress
```
- **All containers on `mynet` can communicate by name, both directions.**  
- Easier, scalable, and preferred for production scenarios.

***

## 🧹 Cleanup & Exit Commands

```bash
exit                        # Exit and stop the container
```

To inspect and clean up processes:

```bash
ps -aux                    # View running processes
kill -9 <PID>              # Kill specific process by its PID
```