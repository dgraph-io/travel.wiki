## Requirements

This project has been written to use Dgraph's new cloud based environment called [Slash](https://dgraph.io/slash-graphql). In order to use Slash, you will need to signup for the early access program and be given credits. Please request an invite using the [project's invite form](https://slash.dgraph.io/invite.html?id=0x27ef) and the project will provide you access with 5000 credits.

## Slash Configuration

Once you login into your Slash environment, you will create a deployment and then create an API Key. The URL to your employment and the API key need to be configured inside the `compose-slash-config.yaml` file which is located under `zarf/compose` directory.

_**NOTE: Do not use quotes when setting these values. It will cause problems.**_

```
travel-api:
  environment:
    - TRAVEL_DGRAPH_URL=
    - TRAVEL_DGRAPH_AUTH_HEADER_NAME=X-Auth-Token
    - TRAVEL_DGRAPH_AUTH_TOKEN=

travel-ui:
  environment:
    - TRAVEL_DGRAPH_URL=
    - TRAVEL_DGRAPH_AUTH_HEADER_NAME=X-Auth-Token
    - TRAVEL_DGRAPH_AUTH_TOKEN=
    - TRAVEL_DGRAPH_BROWSER_URL=
```

Add a `.slash` file to the root of the project to hold this information. The `.gitignore` file is configured to ignore this file.

Example `.slash` file:

```
#!/bin/sh
export TRAVEL_DGRAPH_URL=https://12060636-087e-4a09-818a-47fd1eb4f0af.us-west-2.aws.cloud.dgraph.io
export TRAVEL_DGRAPH_AUTH_HEADER_NAME=X-Auth-Token
export TRAVEL_DGRAPH_AUTH_TOKEN=nFkWz8OUfiU....pIIr9GP/cw=
export TRAVEL_DGRAPH_BROWSER_URL=https://12060636-087e-4a09-818a-47fd1eb4f0af.us-west-2.aws.cloud.dgraph.io
```

You will want to `source` this file before creating a schema or seeding the database with the `travel-admin` tooling.

```
$ source .slash
```

## Maps Configuration

The [Google Maps Key](https://github.com/dgraph-io/travel/wiki/google-map-keys) needs to be configured inside the `compose-slash-config.yaml` file located under the `zarf/compose` directory.
```
travel-api:
  environment:
    - TRAVEL_API_KEYS_MAPS_KEY=

travel-ui:
  environment:
    - TRAVEL_API_KEYS_MAPS_KEY=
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

A `makefile` has also been provide to allow for the building, running, and testing the project. It is accessible from the root of the project.

```
$ cd $HOME/code/travel
```

### `make slash-run`

This command will attempt to seed the Slash database with data. Then it will open a tab in the browser for the UI and start the UI browser application.

```
$ make slash-run
```

That is equivalent to running.

```
$ make slash-up
$ make seed
$ make slash-browse

docker-compose -f zarf/compose/compose-slash.yaml -f zarf/compose/compose-slash-config.yaml up --detach --remove-orphans
go run cmd/travel-admin/main.go schema
go run cmd/travel-admin/main.go seed
python -m webbrowser "http://localhost"
```

### `make slash-up`

This command will start the running Docker Compose environment.

```
$ make slash-up

docker-compose -f zarf/compose/compose-slash.yaml up --detach --remove-orphans
```

### `make slash-down`

This command will shutdown the running Docker Compose environment.

```
$ make slash-down

docker-compose -f zarf/compose/compose-slash.yaml down --remove-orphans
```

### Rebuilding Images and Restarts

If you make a code change to either the `travel-api` or `travel-ui` services, run the following commands to restart the compose enviorment.

```
$ make travel-api  or  $ make travel-ui
$ make slash-up
```

If you make a change to the schema, then run following command to update the schema.

```
$ make schema

go run app/travel-admin/main.go schema
```

### `make slash-logs`

This command will tail the logs from the running Docker Compose environment.

```
$ make slash-logs

docker-compose -f zarf/compose/compose-slash.yaml logs -f
```

### `make slash-browse`

This command will start the browser based UI on port 80.

```
$ make slash-browse

python -m webbrowser "http://localhost"
```

![](https://github.com/dgraph-io/travel/blob/master/wiki/ui.png)