## Makefile

A `makefile` has been provide to allow for the building, running, and testing the project. It is accessible from the root of the project.

```
$ cd $HOME/code/travel
```

## Configuration

You will need to enter your [Google Maps Key](https://github.com/dgraph-io/travel/wiki/google-map-keys) in the `compose.yaml` file for the browser based UI to work fully.

```
# This is the core service API.
travel-ui:
  container_name: travel-ui
  networks:
    - shared-network
  image: travel-ui-amd64:1.0
  ports:
    - 80:80 # API
    - 4080:4080 # DEBUG API
  init: true
  depends_on:
    - dgraph
  environment:
    - TRAVEL_API_KEYS_MAPS_KEY=<ENTER_KEY_HERE>   <---- LOOK HERE
    - TRAVEL_DGRAPH_URL=dgraph-alpha:8080

# This is the core service API.
  travel-ui:
    container_name: travel-ui
    networks:
      - shared-network
    image: travel-ui-amd64:1.0
    ports:
      - 80:80 # API
      - 4080:4080 # DEBUG API
    depends_on:
      - dgraph-alpha
    environment:
      - TRAVEL_API_KEYS_MAPS_KEY=<ENTER_API_KEY>   <---- LOOK HERE
      - TRAVEL_DGRAPH_URL=http://dgraph-alpha:8080
      # - GODEBUG=gctrace=1
```

You will also want to export the Google Map key to your terminal session so when the `travel-admin` application is run locally, the database can be seeded. If you created the `.keys` file as described in getting started, then remember to source that file to begin.

```
$ export TRAVEL_API_KEYS_MAPS_KEY=<ENTER_KEY_HERE>
```

or

```
$ source .keys
```

## Commands

### `make all`

This command will build the `travel-api` and `travel-ui` images.

```
$ make all
```

### `make run`

This command will leverage Docker Compose to run all the services, including the 3rd party services. The first time you run this command, Docker will download the required images for the 3rd party services. The command will also create a schema in the database and seed the database with test data then launch the browser based UI.

```
$ make run
```

That is equivalent to running.

```
$ make up
$ make seed
$ make browse

docker-compose -f compose.yaml up --detach --remove-orphans
go run cmd/travel-admin/main.go schema
go run cmd/travel-admin/main.go seed
python -m webbrowser "http://localhost"
```

### `make down`

This command will shutdown the running Docker Compose environment.

```
$ make down

docker-compose -f compose.yaml down --remove-orphans
```

### `make logs`

This command will tail the logs from the running Docker Compose environment.

```
$ make logs-compose

docker-compose -f compose.yaml logs -f
```

### `make browse`

This command will start the browser based UI on port 80.

```
$ make browser

python -m webbrowser "http://localhost"
```

![](https://github.com/dgraph-io/travel/blob/master/wiki/ui.png)