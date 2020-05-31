This project contains a data gathering app (Travel-Data), web service (Travel-Api) and a UI (Travel-App) and uses Dgraph as the database.

### Docker
This project uses Docker and it's required to run this software on your local machine. Information on installing Docker can be found [here](https://docs.docker.com/install/).

### Staticcheck
This project uses Staticcheck as the linter for code correctness and Go idioms. Running tests will require the use of Staticcheck. Information on installing Staticcheck can be found [here](https://staticcheck.io/docs).

### Google Map Key
You will need to get a Google Key for both the Places API and the Maps Javascript API. Information on generating a key can be found [here](https://github.com/dgraph-io/travel/wiki/create-google-map-keys).

### OpenWeather Key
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

## Pre-Commit Hooks

There is a git pre-commit hook to catch commits for files that contain the Google Map Key. To install the hook, use the `make install-hook` command.

```
$ cd $HOME/code/travel
$ make install-hook
```

## Keys File

The project is configured for a `.keys` file to exist at the root of the project. This file will be ignored by git. To create the initial file run this script in the terminal at the root of the project.

```
$ cd $HOME/code/travel
$cat <<'EOF'>> .keys
#!/bin/sh
export DATA_API_KEYS_MAPS_KEY=<ENTER_KEY_HERE>
export UI_API_KEYS_MAPS_KEY=<ENTER_KEY_HERE>
EOF
```

Once the file is created you can update your keys in the file. Then use the `source` command when you need to set the environment variables in your terminal session.

```
$ cd $HOME/code/travel
$ source .keys
```