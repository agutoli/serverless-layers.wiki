This library is an abstraction to setup AWS layers on [ServerlessJS](https://serverless.com/) framework. 

## Why use it?

There are some advantages and improvements which makes it more efficient if compares with native layers support.

* It attaches layers automatically for all functions.
* It checks if dependencies were changed before deployment.
  - If not has changed, It skip create a new layer.
* It supports Python, Ruby and NodeJs.
* It installs and pack dependencies when changed.
* It deploys local folders/directory as a library.
  - It creates a checksum of the whole target folders and store it, later on, to compare if something changes. 
  - Very useful when you want to share a specific directory on your project as a layer shared with different functions.
