## Primeros pasos en [Gitpod](https://gitpod.io)

Si ya nos hemos registrado en gitpod, y deseamos empezar a trabajar con un repositorio.

- [![Open in Gitpod](https://gitpod.io/button/open-in-gitpod.svg)](https://gitpod.io#/https://github.com/cpp-review-dune/hdnum) `hdnum` repository.
- [![Open in Gitpod](https://gitpod.io/button/open-in-gitpod.svg)](https://gitpod.io#/https://github.com/cpp-review-dune/dune-basics) `dune-basics` repository.

![New workspace](https://i.imgur.com/QilPJ3M.png)

Abra la terminal y escriba la secuencia de comandos de abajo.

```bash
gitpod /workspace/dune-basics $ sudo apt-mark hold docker-ce
gitpod /workspace/dune-basics $ sudo apt update
gitpod /workspace/dune-basics $ sudo apt dist-upgrade
gitpod /workspace/dune-basics $ sudo apt auto-remove
```
Esto nos permitió actualizar el sistema operativo, excepto [`docker`](https://docs.docker.com/engine/reference/commandline/cli). Ahora activaremos el [daemon](https://es.wikipedia.org/wiki/Daemon_(inform%C3%A1tica)) de docker.

```bash
gitpod /workspace/dune-basics $ sudo docker-up
sent tapfd=5 for tap0
received tapfd=5
Starting slirp
* MTU:             65520
* Network:         10.0.2.0
* Netmask:         255.255.255.0
* Gateway:         10.0.2.2
* DNS:             10.0.2.3
* Recommended IP:  10.0.2.100
* API Socket:      /tmp/slirp4netns-api893444320
```

![docker-up](https://i.imgur.com/yNVzBQZ.png)

Abra una segunda terminal (haga click en abrir nueva terminal, en el menú superior Terminal) e inicie el contenedor con la imagen respectiva desde nuestra organización en GitHub con [`docker run`](https://docs.docker.com/engine/reference/commandline/run). Además, montaremos dentro del contenedor nuestro espacio de trabajo.

### `dune:latest`

```bash
gitpod /workspace/dune-basics $ docker run -it --rm -v $(pwd):$HOME/work ghcr.io/cpp-review-dune/introductory-review/dune
```

### `hdnum:latest`

```bash
gitpod /workspace/dune-basics $ docker run -it --rm -v $(pwd):$HOME/work ghcr.io/cpp-review-dune/introductory-review/hdnum
```

Luego de haber practicado C++, no se olvide de apagar su espacio de trabajo desde gitpod.io.

![Stop](https://i.imgur.com/Me5ko4p.png)

## Nota importante

Para poder subir sus cambios desde Gitpod hacia GitHub necesita habilitar los permisos de escritura en [https://gitpod.io/access-control](https://gitpod.io/access-control) y luego dar click en el botón verde Authorize gitpod-io.

![Enable write permissions](https://i.imgur.com/3cryi5K.jpg)

![Enabled access](https://i.imgur.com/ctHlnsQ.jpg)

![Permissions updated](https://i.imgur.com/2R0Pn6q.jpg)

Asegúrese que el archivo `make.def` tenga el siguiente contenido o escriba el siguiente comando en la terminal:

```bash
$ echo -e "CC = clang++\nCCFLAGS = -I\$(HDNUMPATH) -std=c++17 -O3\nGMPCCFLAGS = -DHDNUM_HAS_GMP=1 -I/usr/include\nLFLAGS = -lm\nGMPLFLAGS = -L/usr/lib -lgmpxx -lgmp" > make.def
```