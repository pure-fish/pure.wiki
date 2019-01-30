### Design Principles 

Tests are run in a Docker image based on the one from  [`oh-my-fish`](https://github.com/oh-my-fish/docker files), where we specify the fish version to use. 
Then, we install 'fishtape' and run the tests suite with it. For details refer to [tools/pure-on-fish.Dockerfile](https://github.com/rafaelrinaldi/pure/blob/master/tools/pure-on-fish.Dockerfile) 

### Requirements 

* `fishtape` ;
* `Docker`. 

#### Why docker? 

This allow us to run tests against multiple versions as well a easily debug for specific version. 
We do not recommend to run tests outside of the container as it will conflict with your `pure` configuration. 

### Usage

You can also use the container locally thanks to the [makefile](https://github.com/rafaelrinaldi/pure/blob/master/makefile). 

##### Build

First build the required image

    make build-on-pure FISH_VERSION=2.7.1

##### Test

    make test-on-pure FISH_VERSION=2.7.1

You can have a look at the [.travis.yml](https://github.com/rafaelrinaldi/pure/blob/master/.travis.yml) to see how you can specify a fish version

The strategy was to test every file/method we have