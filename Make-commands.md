On windows/MAc, you mist run this command before using make : 

```bash
docker-compose exec ui bash
````

Here is the list of make commands : 

```bash
# build the CSS:
make less

# build the JS
make build

# Run the unit tests
make check

# Serve
make -f config/{user} serve

# The list of available makefile targets is available using
make help
```
