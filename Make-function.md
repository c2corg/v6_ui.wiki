On windows/MAc, you mist run this command before using make : 


```bash
cd ~/workspace/v6_ui
docker-compose exec ui bash

### Running commands inside the Docker container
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
