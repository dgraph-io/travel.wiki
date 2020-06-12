## Maps Configuration

The [Google Maps Key](https://github.com/dgraph-io/travel/wiki/google-map-keys) needs to be configured inside the `compose.yaml` file to this environment variable for both the `travel-api` and `travel-ui`.

```
environment:
    - TRAVEL_API_KEYS_MAPS_KEY=<ENTER_API_KEY>
```

Add a `.keys` file to the root of the project to hold this information. The `.gitignore` file is configured to ignore this file.

Example `.keys` file:

```
#!/bin/sh
export TRAVEL_API_KEYS_MAPS_KEY=<ENTER_KEY_HERE>
```

You will want to `source` this file before creating a schema or seeding the database with the `travel-admin` tooling.

```
$ source .keys
```

## Commands

A `makefile` has been provide to allow for the building, running, and testing the project. It is accessible from the root of the project.

```
$ cd $HOME/code/travel
```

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

### Rebuilding Images and Restarts

If you make a code change to either the `travel-api` or `travel-ui` services, run the following commands to restart the compose enviorment.

```
$ make travel-api  or  $ make travel-ui
$ make up
```

If you make a change to the schema, then run following command to update the schema.

```
$ make schema
```

### `make down`

This command will shutdown the running Docker Compose environment.

```
$ make down

docker-compose -f compose.yaml down --remove-orphans
```

### Rebuilding Images and Restarts

If you make a code change to either the `travel-api` or `travel-ui` services, run the following commands to restart the compose enviorment.

```
$ make travel-api  or  $ make travel-ui
$ make up
```

If you make a change to the schema, then run following command to update the schema.

```
$ make schema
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