## `yb run` 

In addition to building your project you can use the CLI to run commands using the buildpacks as part of your runtime environment. This means you will get the right binaries for the project front-loaded in your PATH along with any required environment variables to make things work. 

### Example: Node.JS

For example, in a Node application, the buildpack sets up the `PATH` and `NODE_PATH` environment variables as well as conveniently adding the `node_modules/.bin` directory to your `PATH` so that you can access any binaries you've installed using NPM. 

```
jewart@jewart-devbox:~/work/react_ui$ yb run which npm                                                                                                                               

Setting up dependencies...
Package build root in /home/jewart/.yourbase/workspaces/4b1a79b9fa77/build
Configuring build tool: node:10.15.1
Node v10.15.1 located in /home/jewart/.yourbase/tools/nodejs/node-v10.15.1-linux-x64!
Setting PATH to /home/jewart/.yourbase/tools/nodejs/node-v10.15.1-linux-x64/bin:/home/jewart/.bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games
Setting NODE_PATH to /home/jewart/work/react_ui
Setting PATH to /home/jewart/work/react_ui/node_modules/.bin:/home/jewart/.yourbase/tools/nodejs/node-v10.15.1-linux-x64/bin:/home/jewart/.bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games
Configuring build tool: heroku:latest
Running which npm from /home/jewart/work/react_ui

/home/jewart/.yourbase/tools/nodejs/node-v10.15.1-linux-x64/bin/npm
```

Or, given the following binaries in the `node_modules/.bin` directory: 

```
jewart@jewart-devbox:~/work/react_ui$ ls node_modules/.bin                                                                                                                           acorn         autoprefixer  csv2json     dsv2dsv    esgenerate  handlebars            is-ci         jsesc     json5         mkdirp         rc             sane    smee          svgo      uglifyjs  webpack-dev-server
ansi-html     babylon       csv2tsv      dsv2json   eslint      he                    jest          json2csv  loose-envify  multicast-dns  react-scripts  semver  sshpk-conv    terser    uuid      which
ansi-to-html  browserslist  detect       errno      esparse     html-minifier         jest-runtime  json2dsv  miller-rabin  parser         regjsparser    serve   sshpk-sign    tsv2csv   watch
atob          cssesc        detect-port  escodegen  esvalidate  import-local-fixture  js-yaml       json2tsv  mime          prettier       rimraf         sha.js  sshpk-verify  tsv2json  webpack
```

We can run `serve` in this project: 

```
jewart@jewart-devbox:~/work/react_ui$ yb run serve

...  .... 

Running serve from /home/jewart/work/react_ui
UPDATE AVAILABLE The latest version of `serve` is 11.1.0

   ┌────────────────────────────────────────────────────┐
   │                                                    │
   │   Serving!                                         │
   │                                                    │
   │   - Local:            http://localhost:5000        │
   │   - On Your Network:  http://159.65.110.157:5000   │
   │                                                    │
   │   Copied local address to clipboard!               │
   │                                                    │
   └────────────────────────────────────────────────────┘
```                                                                                                                          