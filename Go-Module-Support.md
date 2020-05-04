## Downloading New Dependencies

If you require the use of any new dependencies, then from within the project, you must use the `go get` command to download a copy of that dependency.
```
$ cd $HOME/code/travel
$ go get -d URL
```

To learn more about `go get` with Module support, read this [link](https://github.com/golang/go/wiki/Modules#daily-workflow).

## Updating Dependencies

Using the `go mod tidy` and `go mod vendor` commands will keep your dependencies up to date. It is recommended this is done on a reasonable cadence. There are lots if way to target specific dependencies to update as well.

[Modules Wiki](https://github.com/golang/go/wiki/Modules)

To quickly update and vendor all the dependencies, run these commands.

```
$ cd $HOME/code/travel
$ make deps-upgrade
```