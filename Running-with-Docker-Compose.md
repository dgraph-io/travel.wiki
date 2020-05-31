## Makefile

A `makefile` has also been provide to allow for the building, running, and testing the project. It is accessible from the root of the project.

```
$ cd $HOME/code/travel
```

### Building The Images

This command will build the `travel-api` and `travel-ui` images.

```
$ make all
```

### Running The Project

You will need to enter your [Google Maps Key](https://github.com/dgraph-io/travel/wiki/create-google-map-keys) in the docker compose file for the browser based UI to work.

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
    - UI_API_KEYS_MAPS_KEY=<ENTER_KEY_HERE>   <---- LOOK HERE
    - UI_DGRAPH_API_HOST_INSIDE=dgraph:8080
```

You will also want to export the Google Map key to your terminal session so when the `travel-data` application is run locally, the database can be seeded. If you created the `.keys` file as described in getting started, then remember to source that file to begin.

```
export DATA_API_KEYS_MAPS_KEY=<ENTER_KEY_HERE>

or

source .keys
```

The `make run-compose` command will leverage Docker Compose to run all the services, including the 3rd party services. The first time you run this command, Docker will download the required images for the 3rd party services. The command will also create a schema in the database and seed the database with test data.

```
$ make run-compose
```

### Stopping The Project

The `make down-compose` command will shutdown the running Docker Compose environment.

```
$ make down-compose
```

### Seeing The Logs

The `make logs-compose` command will tail the logs from the running Docker Compose environment.

```
$ make logs-compose
```

### Running The UI

A basic browser based UI exists and is started by the `make run-compose` command. To manually run the website use the `make ui-compose` command.

![](https://github.com/dgraph-io/travel/blob/master/wiki/ui.png)

### Having Problems

Contact Bill Kennedy at bill@ardanlabs.com if you are having issues getting the project running.