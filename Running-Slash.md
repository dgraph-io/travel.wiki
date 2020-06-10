## Requirements

This project has been written to use Dgraph's new cloud based environment called [Slash](https://dgraph.io/slash-graphql). In order to use Slash, you will need to signup for the early access program and be given credits. Please request an invite using the [project's invite form](https://slash.dgraph.io/invite.html?id=0x27ef) and the project will provide you access with 5000 credits.

## Environment Changes

Once you login into your Slash environment, you will create a deployment and then create an API Key. The URL to your employment and the API key need to be configured to these environment variables.

```
#!/bin/sh
export TRAVEL_DGRAPH_URL="https://12060636-087e-4a09-818a-47fd1eb4f0af.us-west-2.aws.cloud.dgraph.io"
export TRAVEL_DGRAPH_AUTH_HEADER_NAME="X-Auth-Token"
export TRAVEL_DGRAPH_AUTH_TOKEN="nFkWz8OUfiU....pIIr9GP/cw="
export TRAVEL_DGRAPH_BROWSER_URL="https://12060636-087e-4a09-818a-47fd1eb4f0af.us-west-2.aws.cloud.dgraph.io"
```

I personally add a `.slash` file to the root of the project to hold and export this information. The `.gitignore` file is configured to ignore this file. With the existence of this file, you can `source` these values into your terminal.

```
$ source .slash
```

## Note

The use of the Send Email functionality from inside the UI will not work in this configuation. The Travel-Api service is not started and there is no way for the database (running inside the Slash) to reach the service running locally at this time.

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

## Commands

### `make run-slash`

This command will attempt to seed the Slash database with data. Then it will open a tab in the browser for the UI and start the UI browser application.

```
$ make run-slash
```

That is equivalent to running.

```
$ make seed
$ make browser-local
$ make ui-local

go run cmd/travel-data/main.go
python -m webbrowser "http://localhost:81"
cd cmd/travel-ui
go run main.go --web-ui-host=0.0.0.0:81
```

### Shutting Down

Just hit <ctrl> C to stop the browser based UI service.

### `make ui-local`

This command will re-start the browser based UI service.

```
$ make ui-local

cd cmd/travel-ui
go run main.go --web-ui-host=0.0.0.0:81
```

### `make browser-local`

This command will re-start the browser based UI on port 81. 

```
$ make browser-local

python -m webbrowser "http://localhost:81"
```

![](https://github.com/dgraph-io/travel/blob/master/wiki/ui.png)

