An authoritative list can be found in the `buildpacks` directory: https://github.com/yourbase/yb/tree/master/buildpacks
For a list of the name to buildpack mapping see `buildpack_loader.go`. 

Which buildpacks are used is defined in your `.yourbase.yml` in the `dependencies` section. The `yb build` command loads the list of buildpacks in the `build` section, where `yb run` and `yb exec` use the `runtime` dependencies. 

```yaml
dependencies:
  build: 
    - name:version
  runtime:
    - name:version
```

Example for Go and Heroku:

```yaml
dependencies:
  build:
    - go:1.12.1
  runtime: 
    - heroku:latest
```


