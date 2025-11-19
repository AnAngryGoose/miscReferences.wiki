Docker 


# 📦 Docker Compose Reference & Workflow Guide

# **Quick Reference**
| Action | Command |
|---|---|
| Initial Deploy | `docker compose up -d` | 
| View Status | `docker compose ps` | 
| Verify Logs | `docker compose logs -f` | 
| Check Health | `docker inspect [container_name]` | 
| Force Recreate | `docker compose up -d --force-recreate` (Destroys and rebuilds containers, useful for loading new environment variables (.env) |
| Update Images | `docker compose pull` |
| Stop Stack | `docker compose stop` |
| Clean Shutdown | `docker compose down` |
| !! Full Removal !! | `docker compose down -v` (DESTRUCTIVE, REMOVES EVERYTHING)| 



# **1. Core Concepts and Architecture**
Docker Compose is a tool for defining and running multi-container Docker applications. It uses YAML files (compose.yaml) to configure all service dependencies, networks, and volumes in a single file.
| Term | Definition | Use Case |
|---|---|---|
| Service | A containerized application (e.g., portainer, mariadb). | Defined under the services: key. |
| Stack | The entire application defined by the compose.yaml file. | "Core," "Media," or "Testing" setups. |
| Network | The virtual connection allowing services to talk to each other via their service names. | Crucial for connecting bookstack (app) to bookstack_db (database). |
| Volume | Persistent storage (Bind Mounts or Named Volumes). | Saving wiki pages or configuration files. |


## **2. Standard Workflow (The compose.yaml Lifecycle)**
## 2.1 Creation and Launch
Always run commands from the directory containing compose.yaml file.

| Action | Command | Purpose |
|---|---|---|
| Initial Deploy | `docker compose up -d` | Builds images (if needed), creates networks/volumes, and starts services in the background. |
| View Status | `docker compose ps` | Displays the state of all services in the current stack. |
| Verify Logs | `docker compose logs -f` | Displays combined real-time logs for all services in the stack. |
| Check Health | `docker inspect [container_name]` | Provides detailed health check status and configuration data. |

## 2.2 Maintenance and Updates
Whenever you modify the compose.yaml file or the associated .env file, use the following commands.
| Action | Command | Purpose |
|---|---|---|
| Refresh Config | `docker compose up -d` | Recreates only services where configuration (compose.yaml) has changed. |
| Force Recreate | `docker compose up -d --force-recreate` | Destroys and rebuilds containers, useful for loading new environment variables (.env) or troubleshooting deep issues. Best practice after changing .env files. |
| Update Images | `docker compose pull` | Downloads the latest image for all services defined in the file. |

## 2.3 Stop and Removal
| Action | Command | Purpose |
|---|---|---|
| Stop Stack | `docker compose stop` | Stops all running containers in the stack but keeps them defined (State: Exited). |
| Clean Shutdown | `docker compose down` | Stops containers, removes containers, and removes the stack's default network. Crucially, it preserves Named Volumes and Bind Mounts. |
| Full Removal | `docker compose down -v` | Stops, removes containers, network, AND all Named Volumes defined in the file. (DATA DESTRUCTIVE—USE WITH CAUTION) |
# **3. Configuration Best Practices**
## 3.1 Environment Variables
Use the env_file directive to load secrets from a separate file (.env) which is safely ignored by Git.
``` services:
  app:
    # Loads environment variables from the .env file in the same directory
    env_file:
      - .env
    environment:
      # Reference the variable defined in .env
      - DB_PASS=${MYSQL_PASSWORD} 
```

## 3.2 Permissions (PUID/PGID)
The best practice for applications writing data to the host (volumes) is to specify the user ID (PUID) and group ID (PGID) to avoid permission denied errors.
```
services:
  app:
    environment:
      # Obtain these values by running 'id $USER' on the host
      - PUID=1000 
      - PGID=1000
```

## 3.3 Networking (Service-to-Service Communication)
Services within the same compose.yaml file can communicate with each other using their service name (the key name).
 * Example: In the block below, the app container can reach the database using the hostname db.
<!-- end list -->
```
services:
  app:
    depends_on:
      - db
    environment:
      - DB_HOST=db  # The service name is the hostname
  
  db:
    image: mariadb:latest
    # ...
```
## 3.4 Volumes


### Named Volumes vs. Bind Mounts: 

The core distinction between storage types comes down to **management** and **access**.

  * **<u>Named Volumes:</u>** For persistent, application-controlled data (e.g., databases) you access via the container's UI. **Docker manages the location.**

  * **<u>Bind Mounts:</u>** For configuration files, code, or assets you need to **manually edit** on the host. **You manage the location.**

### 1\. Named Volume Example: Portainer (Docker-Managed Data)

**Portainer** needs a persistent place to store its internal database, user data, and configurations. This data is **critical**, but you don't typically need to browse or edit these files manually on your host.

| Component | Host Side (Named Volume) | Container Side (Internal Path) |
| :--- | :--- | :--- |
| **Storage Type** | **`portainer_data`** | `/data` |

### `compose.yaml` Snippet for Portainer

```yaml
services:
  portainer:
    image: portainer/portainer-ce:latest
    container_name: portainer
    ports:
      - "9000:9000"
    volumes:
      # Named Volume: Docker manages 'portainer_data' volume persistence
      - portainer_data:/data 
      # Bind Mount: Required to give Portainer access to Docker on the host
      - /var/run/docker.sock:/var/run/docker.sock:ro 
    restart: unless-stopped

# Volume Definition: Defines the volume to be managed by Docker
volumes:
  portainer_data:
```

### Why a Named Volume is Used (`portainer_data:/data`)

  * **Data Integrity:** The data in `/data` is the entire state of Portainer. It is **safer** to let Docker manage where and how this data is stored and ensure consistency.
  * **Non-Config Data:** The files (database, user settings) are binary or internal, not meant to be manually edited by the host user.
  * **Portability:** This configuration works the same on any OS running Docker without worrying about specific host paths.

-----

## 2\. Bind Mount Example: Homepage (Host-Managed Configuration)

**Homepage** (or any application with YAML/INI configs) needs access to files that you will **frequently modify, edit, and back up** directly from your host machine.

| Component | Host Side (Bind Mount) | Container Side (Internal Path) |
| :--- | :--- | :--- |
| **Storage Type** | **`./homepage/config`** (Relative Path) | `/app/config` |

### `compose.yaml` Snippet for Homepage

```yaml
services:
  homepage:
    image: ghcr.io/gethomepage/homepage:latest
    container_name: homepage
    ports:
      - "3000:3000"
    volumes:
      # Bind Mount: The local host directory is linked directly into the container
      - ./homepage/config:/app/config 
      # Bind Mount: Access to the Docker socket for seeing other containers
      - /var/run/docker.sock:/var/run/docker.sock:ro
    restart: unless-stopped
```

### Why Bind Mounts are Used (`./homepage/config:/app/config`)

  * **Host Editability (Real-time Sync):** If you edit a YAML config file in the `./homepage/config` directory on your host, the running container instantly reflects that change. This is essential for configuration and development.
  * **Easy Backup & Versioning:** The configuration files are easily accessible for manual backup, sync, or committed to a Git repository directly from the host.
  * **Specific Control:** You choose the exact location on your host where these important config files reside.

-----

## 💡 Summary: The Storage Syntax

The syntax used in `volumes:` directly indicates the storage type and the management responsibility.

| Syntax | Storage Type | Host Path (Left Side) | Management Responsibility |
| :--- | :--- | :--- | :--- |
| `name:/path/in/container` | **Named Volume** | An identifier (name) defined in the `volumes:` block. | **Docker** (Recommended for application data) |
| `host-path:/path/in/container` | **Bind Mount** | A specific directory path (`./`, `/home/user/`, etc.) on the host. | **Host User** (Recommended for configuration/code) |




# **4\. Operational Resilience & Control**

## 4.1 Container Restart Policies (Crucial for Reliability)

The `restart` policy dictates how a container behaves when it stops, either due to an internal error or a host reboot. **For nearly all production services, you should set a restart policy.**

| Policy | Behavior | Use Case |
|---|---|---|
| `no` | Never restart automatically (Default). | Short-lived jobs/scripts where a non-zero exit is normal. |
| `always` | Always restart the container if it stops. | Critical services that *must* always be running. If you stop it manually, it will restart upon daemon restart. |
| `unless-stopped` | Always restart unless explicitly stopped by `docker stop` or `docker compose stop`. | **Recommended for most production services.** It survives host reboots but respects manual shutdowns. |
| `on-failure` | Restart only if the container exits with a non-zero (error) exit code. | Applications that exit cleanly after completing a task, but you want them to recover from crashes. |

**Example in `compose.yaml`**

```yaml
services:
  web:
    image: nginx:latest
    # Recommended for critical services
    restart: unless-stopped 
  
  db:
    image: mariadb:latest
    restart: always
```

-----

## 4.2 Advanced Dependency Control with Healthchecks

While `depends_on` ensures services start in order, it doesn't wait for a service to be truly **ready** (e.g., a database is listening for connections). For this, combine `healthcheck` and the expanded `depends_on` condition.

  * **`healthcheck`**: Defines a command that Docker can run periodically to check if a service is operational.
  * **`depends_on: condition: service_healthy`**: The dependent service (e.g., `app`) won't start until the dependency (e.g., `db`) reports a healthy status.

**Example in `compose.yaml`**

```yaml
services:
  app:
    image: my-app:latest
    depends_on:
      db:
        # App will wait until the 'db' service is healthy
        condition: service_healthy 
  
  db:
    image: postgres:latest
    # ... other config ...
    healthcheck:
      # Command that returns exit 0 when the service is ready
      test: ["CMD-SHELL", "pg_isready -U postgres"] 
      interval: 10s # Check every 10 seconds
      timeout: 5s
      retries: 5
```

-----

## **5\. Logging and Debugging Best Practices**

### 5.1 Controlling Log Output

The `docker compose logs` command is powerful. You can refine its output for better debugging:

| Action | Command | Purpose |
|---|---|---|
| Show Specific Service | `docker compose logs -f web` | Tail logs for *only* the `web` service. |
| Show Last N Lines | `docker compose logs --tail 50 app` | Show the last 50 lines of logs for the `app` service. |
| Show Timestamps | `docker compose logs -t` | Prepend an official timestamp to every log line. |
| Filter by Time | `docker compose logs --since 1h` | Show logs generated only in the last hour. |

### 5.2 Configuring a Logging Driver

By default, Docker uses the `json-file` driver, which stores logs locally and can consume significant disk space over time. For production, consider using a centralized logging solution (like Splunk, ELK, or a cloud provider's logs). You can also implement local log rotation:

```yaml
services:
  app:
    # ...
    logging:
      driver: "json-file"
      options:
        # Maximum size of a log file
        max-size: "10m" 
        # Maximum number of log files to keep
        max-file: "5" 
```

# **Example Stack:** 

That sounds like a great idea\! Here is a comprehensive `compose.yaml` example using the best practices discussed, including restart policies, environment variables, and advanced healthcheck dependencies.

## Docker Compose Stack Example (Web App + Database)

This example defines a simple three-tier stack:

1.  **`db`**: A PostgreSQL database (the dependency).
2.  **`web`**: A custom application that connects to the database.
3.  **`proxy`**: An Nginx reverse proxy to handle external traffic.

-----

### **1. The `.env` File (Environment Variables)**

This file stores sensitive credentials and configuration data. It should be placed in the same directory as `compose.yaml`.

```text
# .env
# Database Credentials
POSTGRES_USER=app_user
POSTGRES_PASSWORD=supersecretpassword
POSTGRES_DB=app_db

# Host/App Configuration
HOST_PORT=8080
PUID=1000
PGID=1000
```

-----

## **2. The `compose.yaml` File**

```yaml
version: '3.8'

services:
  # --- 1. The Database Service ---
  db:
    image: postgres:16-alpine
    container_name: example_db
    env_file:
      - .env # Loads POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DB
    volumes:
      # Named Volume for persistent data storage
      - postgres_data:/var/lib/postgresql/data 
    restart: unless-stopped # CRUCIAL: Ensures DB restarts on host reboot
    
    # Define a robust health check for dependency control
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 5s
      timeout: 5s
      retries: 5
      start_period: 10s # Give the DB time to start up before checking

  # --- 2. The Web Application Service ---
  web:
    image: my-custom-app:latest # Assume this image is built or pulled
    container_name: example_web
    env_file:
      - .env # Loads PUID/PGID and other variables
    environment:
      # Map DB variables to the app's expected environment variables
      - DB_HOST=db             # Uses the service name as the hostname
      - DB_USER=${POSTGRES_USER}
      - DB_PASS=${POSTGRES_PASSWORD}
      - DB_NAME=${POSTGRES_DB}
      # Set Permissions
      - PUID=${PUID}
      - PGID=${PGID}
      
    restart: unless-stopped
    
    # Advanced Dependency Control: Wait until the 'db' service reports 'healthy'
    depends_on:
      db:
        condition: service_healthy
    
    # Exposed to the proxy, not the host directly
    expose: 
      - 8000 
  
  # --- 3. The Reverse Proxy Service ---
  proxy:
    image: nginx:stable-alpine
    container_name: example_proxy
    volumes:
      # Assume you have a configuration file for Nginx to route to the 'web' service
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro 
    ports:
      # Map the host port (from .env) to Nginx's port 80
      - ${HOST_PORT}:80 
    restart: always
    depends_on:
      # Proxy only needs the web container to start
      - web

# --- 4. Volumes Definition (For Persistent Storage) ---
volumes:
  # Define the named volume used by the 'db' service
  postgres_data: 
    driver: local

```

-----

## **3. Summary**

1.  **Deployment:** Run **`docker compose up -d`** for initial deployment.
2.  **Configuration Change:** If you change the `compose.yaml` (e.g., adding a volume or port), run **`docker compose up -d`**.
3.  **Environment Change:** If you change the `.env` file (e.g., updating `POSTGRES_PASSWORD`), run **`docker compose up -d --force-recreate`** to ensure the new variables are loaded.
4.  **Resilience:** Because of `restart: unless-stopped` and `restart: always`, the services will automatically restart if they crash or after a server reboot.
5.  **Synchronization:** The `web` service uses `depends_on: condition: service_healthy` to **wait** until the `db` is fully accepting connections, preventing application startup errors.

