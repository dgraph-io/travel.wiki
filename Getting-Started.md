## Requirements

This project contains a data gathering app (Travel-Data), web service (Travel-Api) and a UI (Travel-App) and uses Dgraph as the database. Docker is required to run this software on your local machine.

You will need to get a Google Key for both the Places API and the Maps Javascript API. Information on getting a key can be found [here](https://developers.google.com/maps/documentation/embed/get-api-key).

The code also uses the OpenWeather API. A key is provided that gives the project free but limited access. If you would like to generate your own key, that information can be found [here](https://openweathermap.org/api).

## Downloading The Project

You can use the traditional `go get` command to clone this project into your configured [GOPATH](https://www.ardanlabs.com/blog/2016/05/installing-go-and-your-workspace.html). For this to work, Go Modules needs to be turned off.

```
$ GO111MODULE=off go get -d github.com/dgraph-io/travel
```

The recommended option is to use the git clone command and clone the project anywhere on disk.

```
$ cd $HOME
$ mkdir code
$ cd code
$ git clone https://github.com/dgraph-io/travel
$ cd travel
```

## Installing Docker

Once the project is cloned, it is important to validate the installation. This project requires the use of Docker since images are created and run in a Docker-Compose environment.

[Installing Docker](https://docs.docker.com/install/)

If you are having problems installing docker reach out or jump on [Gopher Slack](http://invite.slack.golangbridge.org/) for help.

## Running Tests

With Docker installed, navigate to the root of the project and run the test suite.

```
$ cd $HOME/code/travel
$ make test
```

You will need to wait for Docker to pull 3rd party images and then the tests should begin. If the tests fail, contact Bill Kennedy at bill@ardanlabs.com

## Building And Running

A `makefile` has also been provide to allow building, running and testing the software easier.

### Building The Project

Navigate to the root of the project and use the `makefile` to build all of the services.

```
$ cd $HOME/code/travel
$ make all
```

### Running The Project

You will need to enter your keys in the docker compose file for the browser based UI to work.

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

You will also want to export the key to an environment variable so the database can be seeded.

```
export DATA_API_KEYS_MAPS_KEY=<ENTER_KEY_HERE>
```

The `make run` command will leverage Docker Compose to run all the services, including the 3rd party services. The first time you run this command, Docker will download the required images for the 3rd party services. The command will also create a schema in the database and seed the database with test data.

```
$ make run
```

Contact Bill Kennedy at bill@ardanlabs.com if you are having issues getting the project running.

### Stopping The Project

The `make down` command will shutdown the running Docker Compose environment.

```
$ make down
```

### Seeing The Logs

The `make logs` command will tail the logs from the running Docker Compose environment.

```
$ make logs
```

This requires that `make up` has been run already.

### Running The UI

A basic browser based UI exists and is started by the `make run` command. To manually run the website use the `make ui` command.

![](https://github.com/dgraph-io/travel/blob/master/ui.png?v3)