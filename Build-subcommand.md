## `yb build`

To perform a build, you need to download the CLI and create a `.yourbase.yml` file in your project. For example, the `yb` project declares the following YAML:

```
dependencies:
  build:
    - go:1.12.6
  runtime:
    - go:1.12.6

build_targets:
  - name: default
    commands:
      - go build

  - name: release
    build_after:
      - default
    commands:
      - bash release.sh 

  - name: linux
    build_after: 
      - default
    tags:
      os: linux
    environment: 
      - GOOS=linux
      - GOARCH=amd64
    commands:
      - go build -o yb-linux-amd64

  - name: darwin
    tags:
      os: darwin
    environment:
      - GOOS=darwin
      - GOARCH=amd64
    commands:
      - go build -o yb-darwin-amd64
```

With this YAML and the CLI, we now have four build targets we can execute: `default`, `release`, `linux` and `darwin`. In order to execute a build use the `yb build` command followed by an optional target (if no target is specified then `default` will be built). This will download and configure the version of Go specified, and then run the commands listed in the `default` build target. 

### Example run

```
jewart@jewart-devbox:~/work/yb$ yb build                                                                                                                                                       

 === BUILD HOST ===

GoOS: linux
Kernel: Linux
Core: 4.15.0-54-generic
Platform: x86_64
OS: GNU/Linux
Hostname: jewart-devbox
CPUs: 16
Build started at 18:59:49 UTC
Building package yb in /home/jewart/work/yb...


 === ENVIRONMENT SETUP ===

Package build root in /home/jewart/.yourbase/workspaces/6145574af159/build
Configuring build tool: go:1.12.6
Golang v1.12.6 located in /home/jewart/.yourbase/tools/go/1.12.6/go!
Setting PATH to /home/jewart/.yourbase/tools/go/1.12.6/go/bin:/home/jewart/.bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games
Setting PATH to /home/jewart/.yourbase/workspaces/6145574af159/build/bin:/home/jewart/.yourbase/tools/go/1.12.6/go/bin:/home/jewart/.bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games
Setting PATH to /home/jewart/work/yb/bin:/home/jewart/.yourbase/workspaces/6145574af159/build/bin:/home/jewart/.yourbase/tools/go/1.12.6/go/bin:/home/jewart/.bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games
Setting GOROOT to /home/jewart/.yourbase/tools/go/1.12.6/go
Setting GOPATH to /home/jewart/.yourbase/workspaces/6145574af159/build

Dependency setup happened in 134.669µs



 === BUILD ===

Going to build targets in the following order:
   - default


 -- Build target: default --

Setting target environment variables...
Executing build steps...

Running: go build in /home/jewart/work/yb
Completed 'go build' in 505.862107ms

Resetting target environment variables...

Build finished at 18:59:50 UTC, taking 519.090592ms

          Start            End        Elapsed                  Target   Command
   18:59:49 UTC   18:59:49 UTC       15.333µs        dependency_setup   go:1.12.6 [install]
   18:59:49 UTC   18:59:49 UTC         51.3µs        dependency_setup   go:1.12.6 [setup]
   18:59:49 UTC   18:59:50 UTC   505.862107ms                 default   go build

                                 519.090592ms   TOTAL
```

See also [[Run subcommand]] and [[Exec subcommand]]