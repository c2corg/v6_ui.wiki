# Howto - Contribute

### Install Docker

Docker installer is available for many platforms, installation is straghtforward and well documented on https://docs.docker.com/:
* [MacOS](https://store.docker.com/editions/community/docker-ce-desktop-mac)
* [Windows](https://store.docker.com/editions/community/docker-ce-desktop-windows)
* [Ubuntu](https://store.docker.com/editions/community/docker-ce-server-ubuntu)
* [Debian](https://store.docker.com/editions/community/docker-ce-server-debian)
* [CentOS](https://store.docker.com/editions/community/docker-ce-server-centos)
* [Fedora](https://store.docker.com/editions/community/docker-ce-server-fedora)

(not recommended: if you're running Ubuntu or Debian you may also skip Docker and install the UI directly in your system by following the instuctions at https://github.com/c2corg/v6_ui#requirements)

### Clone v6_ui somewhere

```bash
cd ~/workspace
git clone https://github.com/c2corg/v6_ui.git
cd v6_ui
```

### Get the containers up !

```bash
docker-compose up
```

### Updating the code and containers

If you already have installed the UI formerly, you may have to update the code and/or the Docker container:

```bash
cd ~/workspace/v6_ui
git pull
docker pull c2corg/v6_ui:dev_environment
```

### Running commands inside the Docker container

```bash
cd ~/workspace/v6_ui
docker-compose exec ui bash
# Then to build the CSS:
make less
# Or the JS
make build
# Or run the unit tests
make check
# The list of available makefile targets is available using
make help
```

### Browse from http://localhost:6553/

![](https://user-images.githubusercontent.com/1516110/32844813-8aaa27ea-ca23-11e7-86a6-96933f4e7d4d.png)

### Fork https://github.com/c2corg/v6_ui

![](https://user-images.githubusercontent.com/1516110/32844251-30601dae-ca22-11e7-85af-701dff7ef13c.png)


### Add your fork locally

Replace `{my_github_username}` by your github username
```bash
git remote add myfork git@github.com:{my_github_username}/v6_ui.git
```

### Create a new branch for your feature

```bash
git checkout -b my_awesome_branch_for_a_great_feature
```

### Code ! & Commit
```bash
git commit -m "I've just added a great feature to c2c UI"
```

### Push on your fork
```bash
git push myfork my_awesome_branch_for_a_great_feature
```

### And open a pull request

![](https://user-images.githubusercontent.com/1516110/32844573-13e98696-ca23-11e7-95c7-c36facc7f45a.png)

# Troubleshooting
## Issue with new dependency

If you're working on a branch that needs a new package, `docker-compose up` will fail. Here is the workaround (not yet tested): 

* Checkout master branch
* Add your package into requirements.txt
* `docker-compose exec ui bash`
* `make upgrade`
* Remove your package from requirements.txt
* checkout your branch
* `docker-compose up`

## Issue on `docker-compose up` 

On `docker-compose up`, you may have this message : 

```bash
ui_1  | make: *** No rule to make target 'c2corg_ui/static/lib/angular-bootstrap/ui-bootstrap-custom-1.3.2.min.js', needed by 'c2corg_ui/static/build/deps.js'.  Stop.`
v6ui_ui_1 exited with code 2`
```

Try to update your docker environement : 

```bash
docker pull c2corg/v6_ui:dev_environment
```

## Issue on `make build`

On `make build` inside docker command, you may have this message : 

```bash
ERR! compile in thread "main" java.lang.UnsupportedClassVersionError: com/google/javascript/jscomp/CommandLineRunner : Unsupported major.minor version 51.0
```

... Solution to come