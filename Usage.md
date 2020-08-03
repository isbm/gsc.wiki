# Usage of gsc

## Clone

Package is cloned in OBS and Git the following way:

```
gsc clone <PROJECT> <PACKAGE> <GIT-REPO>
```

A basic example. Given: 
- an empty repository, e.g. `github.com/isbm/test`
- Project `mystuff:somewhere`
- Package `test`

The command line would look like this:

```
gsc clone mystuff:somewhere test github.com/isbm/test
```

The command above will fetch a package `test` from `mystuff:somewhere` project on OBS, initialise a new Git repository, add an origin `git@github.com/isbm/test.git` and will add all the files of the OBS package. At this point, package is ready to be committed.