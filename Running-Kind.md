## Requirements

This project has been configured to run in a Kubernetes (k8s) environment. A decision was made to use [KIND](https://kind.sigs.k8s.io/) for the local k8s environment. Any k8s environment would work after careful setup of your k8s cluster. This section is not going to talk about installing your own k8s environment. Instead, it will focus on using KIND for your k8s environment, setting up your cluster there and deploying and running the project locally.

To install KIND follow these [instructions](https://kind.sigs.k8s.io/docs/user/quick-start/).

To install the K8s kubectl client follow these [instructions](https://kubernetes.io/docs/tasks/tools/install-kubectl/).

## Makefile

A `makefile` has also been provide to allow for the building, running, and testing the project. It is accessible under the `K8s/kind` folder.

```
$ cd $HOME/code/travel/k8s/kind
```

## Configuration

You will need to enter your [Google Maps Key](https://github.com/dgraph-io/travel/wiki/google-map-keys) in the `deploy-travel-ui.yaml` file for the browser based UI to work.

```
containers:
- name: travel-ui
  image: travel-ui-amd64:1.0
  env:
  - name: UI_API_KEYS_MAPS_KEY
    value: <ENTER_KEY_HERE>        <--- LOOK HERE
```

You will also want to export the Google Map key to your terminal session so when the `travel-data` application is run locally, the database can be seeded. If you created the `.keys` file as described in getting started, then remember to source that file to begin.

```
$ export DATA_API_KEYS_MAPS_KEY=<ENTER_KEY_HERE>

or

$ source .keys
```

## Steps

### 01: make all

The `make all` command builds all the containers for use in the K8s cluster.

```
$ make all
```

### 02: make up

The `make up` command will start the cluster via Docker. It assigns the name `dgraph-travel-cluster` to the cluster and configures the cluster is run a single Node for simplicity. It also opens all ports for easy development access.

```
$ make up

kind create cluster --name dgraph-travel-cluster --config kind-config.yaml
```

### 03: make load

The `make load` command loads the `travel-api` and `travel-ui` containers into the k8s environment. The Dgraph container doesn't need to be loaded since K8s can find them in the Docker registery.

```
$ make load

kind load docker-image travel-ui-amd64:1.0 --name dgraph-travel-cluster
kind load docker-image travel-api-amd64:1.0 --name dgraph-travel-cluster
```

### 04: make services

The `make services` command deploys three PODS into the single node. One POD is for the Dgraph database, the second POD contains the `travel-ui` and the third POD is the `travel-ui` service.

```
$ make services

kubectl create -f deploy-dgraph.yaml
kubectl create -f deploy-travel-ui.yaml
kubectl create -f deploy-travel-api.yaml
```

### 05: Logs

If you want to see the logs from the `travel-api` or `travel-ui` you need to get information about the pods. You will need to use the `kubectl` command to see the pod names.

```
$ kubectl get pods

NAME                          READY   STATUS    RESTARTS   AGE
dgraph-alpha-0                1/1     Running   0          53s
dgraph-zero-0                 1/1     Running   0          53s
travel-api-7c7f56664b-lx26n   1/1     Running   0          53s
travel-ui-855ccbf98f-wx2lh    1/1     Running   0          53s
```

With the pod name, you can run this command to see the logs.
```
$ kubectl logs -f travel-ui-855ccbf98f-wx2lh
```

### 06: make seed

The `make seed` command will seed the database just like when working in your local development environment.

You will need to export the Google Map key to your terminal session so when the `travel-data` application is run locally, the database can be seeded. If you created the `.keys` file as described in getting started, then remember to source that file to begin.

```
$ export DATA_API_KEYS_MAPS_KEY=<ENTER_KEY_HERE>
$ make seed

go run ../cmd/travel-data/main.go
```

or
```
$ source ../.keys
$ make seed

go run ../cmd/travel-data/main.go
```

### 07: make browser

The `make browser` command will launch the browser based UI.

```
$ make browser

python -m webbrowser "http://localhost"
```

### 08: make down

The `make down` command will delete the KIND cluster and everything inside of it.

```
$ make down

kind delete cluster --name dgraph-travel-cluster
```

### 09: make run

The `make run` command wil get the entire system up and running quickly in one command.

```
$ make run
```

That is equivalent to running.

```
$ make up
$ make load
$ make services
$ make seed
$ make browser

kind create cluster --name dgraph-travel-cluster --config kind-config.yaml
kind load docker-image travel-ui-amd64:1.0 --name dgraph-travel-cluster
kind load docker-image travel-api-amd64:1.0 --name dgraph-travel-cluster
kubectl create -f deploy-dgraph.yaml
kubectl create -f deploy-travel-ui.yaml
kubectl create -f deploy-travel-api.yaml
go run ../cmd/travel-data/main.go
python -m webbrowser "http://localhost:81"
```