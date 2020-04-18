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
    - common:
        dependenciesPath: ./package.json

functions:
  hello:
    handler: handler.hello
```