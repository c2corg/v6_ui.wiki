# Howto - Contribute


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
