## Makefile

A `makefile` has also been provide to allow for the building, running, and testing the project. It is accessible from the root of the project.

```
$ cd $HOME/code/travel
```

## Configuration

You will need to export the [Google Maps Key](https://github.com/dgraph-io/travel/wiki/google-map-keys) to environment variables for the UI and Data tooling to work. If you created the `.keys` file as described in getting started, then remember to `source` that file to begin.

```
export TRAVEL_API_KEYS_MAPS_KEY=<ENTER_KEY_HERE>
```

or

```
source .keys
```

## Note

The use of the `Send Email` functionality from inside the UI will not work in this configuation. The `Travel-Api` service is not started and there is no way for the database (running inside the container) to reach the service running outside of the container.

## Commands

### `make run-local`

This command will leverage Docker to run the database. Once the database is started, the command will attempt to seed the database with data. Then it will open a tab in the browser for the UI and start the UI browser application.

```
$ make run-local
```

That is equivalent to running.

```
$ make up-local
$ make seed
$ make browser-local
$ make ui-local

docker run -it -d -p 8080:8080 dgraph/standalone:v20.03.1
go run cmd/travel-data/main.go
python -m webbrowser "http://localhost:81"
cd cmd/travel-ui
go run main.go --web-ui-host=0.0.0.0:81
```

### `make down-local`

This command will shutdown the database and any other containers that are running.

```
$ make down-local

docker stop $(shell docker ps -aq)
docker rm $(shell docker ps -aq)
```

### `make logs-local`

This command will tail the logs from the running Docker Compose environment.

```
$ make logs

docker logs -f
```

### `make ui-local`

This command will start the browser based UI service.

```
$ make ui-local

cd cmd/travel-ui
go run main.go --web-ui-host=0.0.0.0:81
```

### `make browser-local`

This command will start the browser based UI on port 81. 

```
$ make browser-local

python -m webbrowser "http://localhost:81"
```

![](https://github.com/dgraph-io/travel/blob/master/wiki/ui.png)
