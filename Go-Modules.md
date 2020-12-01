## Updating Dependencies

Using the `go get`, `go mod tidy` and `go mod vendor` commands will keep your dependencies up to date. It is recommended this is done on a reasonable cadence. There are lots of ways to target specific dependencies to update as well.

See these resources for more information:

- [Modules Wiki](https://github.com/golang/go/wiki/Modules)
- [Modules Part 03: Minimal Version Selection: Upgrading Dependencies](https://www.ardanlabs.com/blog/2019/12/modules-03-minimal-version-selection.html#upgrading-dependencies)

To quickly update all the dependencies to latest versions, run these commands.

```
$ cd $HOME/code/service
$ make deps-upgrade
```