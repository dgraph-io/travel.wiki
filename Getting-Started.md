## Requirements

This project contains a data gathering app (Travel-Data), web service (Travel-Api) and a UI (Travel-App) and uses Dgraph as the database. Docker is required to run this software on your local machine.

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
$ cd $GOPATH/src/github.com/dgraph-io/travel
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

Navigate to the root of the project and use the `makefile` to run all of the services.

```
$ cd $HOME/code/travel
$ make up
```

The `make up` command will leverage Docker Compose to run all the services, including the 3rd party services. The first time you run this command, Docker will download the required images for the 3rd party services.

Default configuration is set for the developer environment which should be valid for most systems. Use the `docker-compose.yaml` file to configure the services differently if necessary. 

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

### Seeding The Database

To do anything, the database schema needs to be created and the database needs to be seeded with data.

```
$ make seed
```

This requires that `make up` has been run already.

### Running The UI

A basic browser based UI exists. This requires that `make up` and `make seed` has been run already.

To run the website use `http://localhost`
![](https://github.com/dgraph-io/travel/blob/master/ui.jpeg?v2)