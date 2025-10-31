# Docker-basic-1

## Étape 0 - Vérification de la configuration Docker

### Commande `docker version`

```bash
docker version
```

**Sortie :**

```
Client:
 Version:           28.5.1
 API version:       1.51
 Go version:        go1.24.8
 Git commit:        e180ab8
 Built:             Wed Oct  8 12:16:17 2025
 OS/Arch:           darwin/arm64
 Context:           desktop-linux

Server: Docker Desktop 4.49.0 (208700)
 Engine:
  Version:          28.5.1
  API version:      1.51 (minimum version 1.24)
  Go version:       go1.24.8
  Git commit:       f8215cc
  Built:            Wed Oct  8 12:18:25 2025
  OS/Arch:          linux/arm64
  Experimental:     false
 containerd:
  Version:          1.7.27
  GitCommit:        05044ec0a9a75232cad458027ca83437aae3f4da
 runc:
  Version:          1.2.5
  GitCommit:        v1.2.5-0-g59923ef
 docker-init:
  Version:          0.19.0
  GitCommit:        de40ad0
```

### Commande `docker info`

```bash
docker info
```

**Sortie :**

```
Client:
 Version:    28.5.1
 Context:    desktop-linux
 Debug Mode: false
 Plugins:
  ai: Docker AI Agent - Ask Gordon (Docker Inc.)
    Version:  v1.9.11
    Path:     /Users/alaix/.docker/cli-plugins/docker-ai
  buildx: Docker Buildx (Docker Inc.)
    Version:  v0.29.1-desktop.1
    Path:     /Users/alaix/.docker/cli-plugins/docker-buildx
  compose: Docker Compose (Docker Inc.)
    Version:  v2.40.3-desktop.1
    Path:     /Users/alaix/.docker/cli-plugins/docker-compose
  debug: Get a shell into any image or container (Docker Inc.)
    Version:  0.0.45
    Path:     /Users/alaix/.docker/cli-plugins/docker-debug
  desktop: Docker Desktop commands (Docker Inc.)
    Version:  v0.2.0
    Path:     /Users/alaix/.docker/cli-plugins/docker-desktop
  extension: Manages Docker extensions (Docker Inc.)
    Version:  v0.2.31
    Path:     /Users/alaix/.docker/cli-plugins/docker-extension
  init: Creates Docker-related starter files for your project (Docker Inc.)
    Version:  v1.4.0
    Path:     /Users/alaix/.docker/cli-plugins/docker-init
  mcp: Docker MCP Plugin (Docker Inc.)
    Version:  v0.24.0
    Path:     /Users/alaix/.docker/cli-plugins/docker-mcp
  model: Docker Model Runner (Docker Inc.)
    Version:  v0.1.46
    Path:     /Users/alaix/.docker/cli-plugins/docker-model
  offload: Docker Offload (Docker Inc.)
    Version:  v0.5.1
    Path:     /Users/alaix/.docker/cli-plugins/docker-offload
  sandbox: Docker Sandbox (Docker Inc.)
    Version:  v0.3.1
    Path:     /Users/alaix/.docker/cli-plugins/docker-sandbox
  sbom: View the packaged-based Software Bill Of Materials (SBOM) for an image (Anchore Inc.)
    Version:  0.6.0
    Path:     /Users/alaix/.docker/cli-plugins/docker-sbom
  scout: Docker Scout (Docker Inc.)
    Version:  v1.18.3
    Path:     /Users/alaix/.docker/cli-plugins/docker-scout

Server:
 Containers: 3
  Running: 1
  Paused: 0
  Stopped: 2
 Images: 21
 Server Version: 28.5.1
 Storage Driver: overlayfs
  driver-type: io.containerd.snapshotter.v1
 Logging Driver: json-file
 Cgroup Driver: cgroupfs
 Cgroup Version: 2
 Plugins:
  Volume: local
  Network: bridge host ipvlan macvlan null overlay
  Log: awslogs fluentd gcplogs gelf journald json-file local splunk syslog
 CDI spec directories:
  /etc/cdi
  /var/run/cdi
 Discovered Devices:
  cdi: docker.com/gpu=webgpu
 Swarm: inactive
 Runtimes: io.containerd.runc.v2 runc
 Default Runtime: runc
 Init Binary: docker-init
 containerd version: 05044ec0a9a75232cad458027ca83437aae3f4da
 runc version: v1.2.5-0-g59923ef
 init version: de40ad0
 Security Options:
  seccomp
   Profile: builtin
  cgroupns
 Kernel Version: 6.10.14-linuxkit
 Operating System: Docker Desktop
 OSType: linux
 Architecture: aarch64
 CPUs: 8
 Total Memory: 3.828GiB
 Name: docker-desktop
 ID: adb79218-8976-4fa2-b643-594545cde3b0
 Docker Root Dir: /var/lib/docker
 Debug Mode: false
 HTTP Proxy: http.docker.internal:3128
 HTTPS Proxy: http.docker.internal:3128
 No Proxy: hubproxy.docker.internal
 Labels:
  com.docker.desktop.address=unix:///Users/alaix/Library/Containers/com.docker.docker/Data/docker-cli.sock
 Experimental: false
 Insecure Registries:
  hubproxy.docker.internal:5555
  ::1/128
  127.0.0.0/8
 Live Restore Enabled: false
```

## Étape 1 - Premiers tests avec Docker

### 1. Test de la configuration avec hello-world

> Observe le téléchargement (pull) et la sortie du programme.

```bash
docker run hello-world
```

**Sortie :**

```
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
198f93fd5094: Pull complete 
Digest: sha256:56433a6be3fda188089fb548eae3d91df3ed0d6589f7c2656121b911198df065
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (arm64v8)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

### 2. Lancement d'un shell éphémère en Alpine

> Dans le conteneur, liste `/`, crée un fichier, puis quitte (Ctrl+D). Confirme que le fichier n'existe pas en relançant le conteneur.

```bash
docker run -it --rm alpine:3.20 sh
```

### 3. Liste des images et des conteneurs

#### Liste des images

```bash
docker image ls
```

**Sortie :**

```
REPOSITORY                     TAG       IMAGE ID       CREATED             SIZE
quotegen                       1.1.1     46e4ce2e5eb0   44 minutes ago      225MB
registry.local:5000/quotegen   1.1.0     3696c01ce47c   About an hour ago   225MB
quotegen                       1.1.0     3696c01ce47c   About an hour ago   225MB
quotegen                       latest    3696c01ce47c   About an hour ago   225MB
nginx                          latest    f547e3d0d5d0   2 days ago          244MB
alpine                         3.20      765942a40399   3 weeks ago         13.6MB
soxoj/maigret                  latest    a94a9192950a   5 weeks ago         766MB
odoo16-sk-odoo                 latest    2e0317d465c0   5 weeks ago         2.93GB
warmcream-laravel-php          latest    1d7e910c8bbc   7 weeks ago         565MB
warmcream-web                  latest    efff2bd98c54   7 weeks ago         190MB
odoo                           16        0f36a5002a20   7 weeks ago         2.52GB
odoo                           16.0      0f36a5002a20   7 weeks ago         2.52GB
mysql                          8.4       6e60ad6d61d8   7 weeks ago         1.07GB
postgres                       13        fb11a641ba92   7 weeks ago         641MB
postgres                       15        1cd9dd548427   7 weeks ago         650MB
postgres                       14        e84397672fce   7 weeks ago         645MB
composer                       2         68e926a47700   2 months ago        306MB
odoo                           18.0      8e262fde438a   2 months ago        3.03GB
postgres                       16        66a5efb5677f   2 months ago        659MB
nginx                          alpine    42a516af16b8   2 months ago        80.2MB
hello-world                    latest    56433a6be3fd   2 months ago        16.9kB
phpmyadmin                     latest    06cf0af50c04   9 months ago        820MB
nginx                          1.25      a484819eb602   18 months ago       275MB
```

#### Liste des conteneurs

```bash
docker ps -a
```

**Sortie :**

```
CONTAINER ID   IMAGE            COMMAND                  CREATED             STATUS                           PORTS     NAMES
13ddce898673   hello-world      "/hello"                 2 minutes ago       Exited (0) 2 minutes ago                   unruffled_hoover
d63b748a10bf   quotegen:1.1.1   "gunicorn --bind 0.0…"   45 minutes ago      Exited (0) 3 seconds ago                   quotegen
46233ac53a96   nginx            "/docker-entrypoint.…"   About an hour ago   Exited (0) 57 minutes ago                  pedantic_shaw
2ea9812e090b   nginx            "/docker-entrypoint.…"   About an hour ago   Exited (127) About an hour ago             optimistic_almeida
```

## Étape 2 - Conteneurisation d'une application Python

### 1. Comparaison entre exécution locale et conteneurisée

> Garde une trace de la sortie pour comparer avec la version conteneurisée.

#### Exécution locale

```bash
python3 welcome.py
```

**Sortie :**

```
/Users/alaix/workspace/docker-basic-1/welcome.py:7: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).
  f"Date et heure : {datetime.datetime.utcnow().isoformat()}Z\n"
Bonjour Docker !
Date et heure : 2025-10-31T10:02:10.437864Z
Système : Darwin 25.0.0
```

#### Exécution dans un conteneur

```bash
docker run --rm welcome:1.0.0
```

**Sortie :**

```
/app/welcome.py:7: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).
  f"Date et heure : {datetime.datetime.utcnow().isoformat()}Z\n"
Bonjour Docker !
Date et heure : 2025-10-31T10:04:26.252804Z
Système : Linux 6.10.14-linuxkit
```

> Note la différence de date/heure et de plateforme. Explique pourquoi dans le rapport (indice : horodatage et noyau du host).

**Explication :**

La date/heure change car le script s'exécute à des moments différents, et le système passe de Darwin (macOS) à Linux, car le conteneur tourne sur le noyau Linux utilisé par Docker.

### 2. Observation des métadonnées

```bash
docker inspect welcome_app | jq '.[0].Config.Env'
```

**Sortie :**

```json
[
  "PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
  "LANG=C.UTF-8",
  "GPG_KEY=7169605F62C751356D054A26A821E680E5FA6305",
  "PYTHON_VERSION=3.12.12",
  "PYTHON_SHA256=fb85a13414b028c49ba18bbd523c2d055a30b56b18b92ce454ea2c51edc656c4"
]
```

### 3. Différence entre suppression d'un conteneur et suppression d'une image

**Question :** Explique la différence entre supprimer un conteneur (`docker rm`) et supprimer une image (`docker image rm`).

**Réponse :**

`docker rm` supprime seulement le conteneur (l'instance en cours d'une image), tandis que `docker image rm` supprime l'image de base utilisée pour créer les conteneurs.
