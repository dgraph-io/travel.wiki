## Requirements

This project has been configured to run in a Kubernetes (k8s) environment. A decision was made to use [KIND](https://kind.sigs.k8s.io/) for the local k8s environment. Any k8s environment would work after careful setup of your k8s cluster. This section is not going to talk about installing your own k8s environment. Instead, it will focus on using KIND for your k8s environment, setting up your cluster there and deploying and running the project locally. The project also uses Kustomize to help manage k8s configuration files.

To install KIND follow these [instructions](https://kind.sigs.k8s.io/docs/user/quick-start/).

To install the K8s kubectl client follow these [instructions](https://kubernetes.io/docs/tasks/tools/install-kubectl/).

To install the Kustomize client follow these [instructions](https://kubernetes-sigs.github.io/kustomize/installation/).

## Configuration

You will need to enter your [Google Maps Key](https://github.com/dgraph-io/travel/wiki/google-map-keys) in the `travel-config.yaml` file for the browser based UI to work. This file can be located under `zarf/k8s/dev`.

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: travel
data:
  dgraph_url: "http://localhost:8080"
  map_key: ""                           <-- LOOK HERE
```

You will also want to export the Google Map key to your terminal session so when the `travel-admin` application is run locally, the database can be seeded. If you created the `.keys` file as described in getting started, then remember to source that file to begin.

```
$ export TRAVEL_API_KEYS_MAPS_KEY=<ENTER_KEY_HERE>

or

$ source ../../.keys
```

## Commands

Run these commands in the order they are presented.

### `make all`

This command builds all the containers for use in the K8s cluster.

```
$ make all
```

### `make kind-up`

This command will start the cluster via Docker. It assigns the name `dgraph-travel-cluster` to the cluster and configures the cluster is run a single Node for simplicity. It also opens all ports for easy development access.

```
$ make kind-up

kind create cluster --image kindest/node:v1.20.0 --name dgraph-travel-cluster --config z/k8s/dev/kind-config.yaml
```

### `make kind-down`

This command will delete the KIND cluster and everything inside of it.

```
$ make kind-down

kind delete cluster --name dgraph-travel-cluster
```

### `make kind-load`

This command loads the `travel-api` and `travel-ui` containers into the k8s environment. The Dgraph container doesn't need to be loaded since K8s can find them in the Docker registery.

```
$ make kind-load

kind load docker-image travel-ui-amd64:1.0 --name dgraph-travel-cluster
kind load docker-image travel-api-amd64:1.0 --name dgraph-travel-cluster
```

### `make kind-services`

This command deploys three PODS into the single node. A POD is created for the Dgraph Zero Service, a second POD is created for the Dgraph Alpha Service and the final POD runs the travel API and UI services.

```
$ make services

kustomize build zarf/k8s/dev | kubectl apply -f -
```

### `make kind-status`

The command provides status information about the cluster. It is useful when loading new instances of the serivces.

```
$ make kind-status

kubectl get nodes
kubectl get pods --watch
```

### `make kind-status-full`

The command provides detailed information about the services running inside the sales-api pod. Useful for debugging loading issues.

```
$ make kind-status-full

kubectl describe pod -lapp=travel
```

### `make kind-api`

This command provides a mechanism for building, loading and updating code changes from the `travel-api` service inside the running k8s environment.
```
$ make kind-api

-- Builds new docker image for the `travel-api`
kind load docker-image travel-api-amd64:1.0 --name dgraph-travel-cluster
kubectl delete pods -lapp=travel
```

### `make kind-ui`

This command provides a mechanism for building, loading and updating code changes from the `travel-ui` service inside the running k8s environment.
```
$ make kind-ui

-- Builds new docker image for the `travel-ui`
kind load docker-image travel-ui-amd64:1.0 --name dgraph-travel-cluster
kubectl delete pods -lapp=travel
```

### `make kind-logs`

If you want to see the logs from the `travel-api` or `travel-ui` services this command will provide them.

```
$ make kind-logs

kubectl logs -lapp=travel --all-containers=true -f
```

### `make kind-seed`

This command will seed the database just like when working in your local development environment.

```
$ make kind-seed

go run app/travel-admin/main.go schema --custom-functions-upload-feed-url=http://localhost:3000/v1/feed/upload
go run app/travel-admin/main.go seed 
```

### `make browser`

This command will launch the browser based UI on port 80.

```
$ make browser

python -m webbrowser "http://localhost"
```