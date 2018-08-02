## Requirements 

* Windows 10 Pro/Enterprise 64 bits, or Mac
* Docker, installation is straghtforward and well documented on [docker store](https://store.docker.com/search?offering=community&type=edition).
* Git ([Windows](https://git-scm.com/download/win), [Mac](https://git-scm.com/download/mac))

## Clone v6_ui somewhere

```bash
cd ~/workspace
git clone https://github.com/c2corg/v6_ui.git
cd v6_ui
```

## Get the containers up !

```bash
docker-compose up
```

Et voila! **<http://localhost:6553>** 🚀 

## Develop 

Once you're contribution done, testing it is quite painful, as you have to restart docker (several minutes) : 

* Kill docker-compose with CTRL+C
* and relaunch it