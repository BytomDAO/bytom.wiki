# Developers' Guide

This document is the entry point for developers of the Go implementation of Bytom. 

## Installation Instructions

If you just want to run bytom, use the normal [Installation Instructions](https://github.com/Bytom/bytom/wiki/Build-and-Install)

## Building and Testing

### Go Environment

We assume that you have [`go` v1.8 or higher installed](https://golang.org/doc/install), and `GOPATH` is set.

**Note**:You must have your working copy under `$GOPATH/src/github.com/bytom`.

Since `go` does not use relative path for import, working in any other directory will have no effect, since the import paths will be appended to `$GOPATH/src`, and if the lib does not exist, the version at master HEAD will be downloaded.

Most likely you will be working from your fork of `bytom`, let's say from `github.com/nirname/bytom`. Clone or move your fork into the right place:

```
git clone git@github.com:nirname/bytom.git $GOPATH/src/github.com/bytom
```

### Building Executables
Switch to the bytom repository root directory.
```bash
$ cd $GOPATH/src/github.com/bytom
$ make bytomd    # build bytomd
$ make bytomcli  # build bytomcli
```
When successfully building the project, the `bytom` and `bytomcli` binary should be present in `cmd/bytomd` and `cmd/bytomcli` directory, respectively.


### Testing

Testing one library:

```
go test -v -cpu 4 ./account 
```

Using options `-cpu` (number of cores allowed) and `-v` (logging even if no error) is recommended.

Testing only some methods:

```
go test -v -cpu 4 ./account -run TestCreateAccount
```

**Note**: here all tests with prefix _TestMethod_ will be run, so if you got TestMethod, TestMethod1, then both!

Running benchmarks, eg.:
Switch to test directory.
```bash
cd $GOPATH/src/github.com/bytom/test
go test -v -cpu 4 -bench=. -benchtime=3s -run=none
```

Using options `-bench` to specify test directory, and `-benchtime` to specify the test time.

for more see [go test flags](http://golang.org/cmd/go/#hdr-Description_of_testing_flags)



## Contributing

Thank you for considering to help out with the source code! We welcome contributions from
anyone on the internet, and are grateful for even the smallest of fixes!

GitHub is used to track issues and contribute code, suggestions, feature requests or
documentation.

If you'd like to contribute to bytom, please fork, fix, commit and send a pull
request (PR) for the maintainers to review and merge into the main code base. 

PRs need to be based on and opened against the `master` branch (unless by explicit
agreement, you contribute to a complex feature branch).

We encourage a PR early approach, meaning you create the PR the earliest even without the
fix/feature. This will let core devs and other volunteers know you picked up an issue.
These early PRs should indicate 'in progress' status.
