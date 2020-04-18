###  Minimal
Most simple way to setup that plugin with default functionality.

```yml
plugins:
  - serverless-layers

functions:
  hello:
    handler: handler.hello
```

### With options
It's possible to specify options.

```yml
plugins:
  - serverless-layers

custom:
  serverless-layers:
    common:
      dependenciesPath: ./package.json

functions:
  hello:
    handler: handler.hello
```

### Multiple Layers

There are two ways to specify your settings options:

A) Single layer

```yml
plugins:
  - serverless-layers

custom:
  serverless-layers:
    mySingleLayer:
      dependenciesPath: ./package.json

functions:
  hello:
    handler: handler.hello
```

B) List of layers

```yml
plugins:
  - serverless-layers

custom:
  serverless-layers:
    - myLayer1:
        dependenciesPath: ./path_foo/package.json
    - myLayer2:
        dependenciesPath: ./path_bar/package.json

functions:
  hello:
    handler: handler.hello
```