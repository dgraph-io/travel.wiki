## Makefile

A `makefile` has also been provide to allow for the building, running, and testing the project. It is accessible from the root of the project.

```
$ cd $HOME/code/travel
```

### Running The Database and Seeding Data

You will need to export the [Google Maps Key](https://github.com/dgraph-io/travel/wiki/create-google-map-keys) to environment variables for the UI and Data tooling to work. If you created the `.keys` file as described in getting started, then remember to `source` that file to begin.

```
export DATA_API_KEYS_MAPS_KEY=<ENTER_KEY_HERE>
export UI_API_KEYS_MAPS_KEY=<ENTER_KEY_HERE>

or

source .keys
```

The `make run-local` command will leverage Docker to run the database. Once the database is started, the command will attempt to seed the database with data. Then it will open a tab in the browser for the UI and start the UI browser application.

```
$ make run-local
```

### Stopping The Project

The `make down-local` command will shutdown the database and any other containers that are running.

```
$ make down-local
```

### Seeing The Logs

The `make logs` command will tail the logs from the running Docker Compose environment.

```
$ make logs
```

### Running The UI

A basic browser based UI exists and is started by the `make run-local` command. To manually run the website use the `make ui-local` command.

![](https://github.com/dgraph-io/travel/blob/master/wiki/ui.png)

### Having Problems

Contact Bill Kennedy at bill@ardanlabs.com if you are having issues getting the project running.
