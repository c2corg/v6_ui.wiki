# Howto - Contribute from Mac OS with docker

### Install Docker for mac

Download .dmg file from [https://store.docker.com/editions/community/docker-ce-desktop-mac](https://store.docker.com/editions/community/docker-ce-desktop-mac)
Install it :)

### Clone v6_ui somewhere

```bash
cd ~/workspace
git clone git@github.com:c2corg/v6_ui.git
cd v6_ui
```

### Get the containers up !

```bash
cd ~/workspace/v6_ui
docker-compose up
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