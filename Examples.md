### Python 

```yaml
dependencies:
  build:
    - python:3.6.3

build_targets:
  - name: default
    commands:
      - pip install -r requirements.txt
      - python tests.py 
```

### Golang 

```yaml
dependencies:
  - go:1.12.1

build_targets:
  - name: default
    commands:
      - go get
      - go build
      - go test ./...
```

### Ruby 
   
```yaml
dependencies:
  - ruby:2.6.0

build_targets:
  - name: default
    commands:
      - gem install bundler
      - bundle install 
      - bundle exec rake test
```

### NodeJS 
   
```yaml
dependencies:
  - node:10.15.1

build_targets:
  - name: default
    environment:
      - NODE_ENV=development
    commands:
      - npm install 
      - npm run
```

