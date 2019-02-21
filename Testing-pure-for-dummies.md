### Design Principles 

Tests are run in a Docker image, based on the [`oh-my-fish`](https://github.com/oh-my-fish/dockerfiles/) one.

For technical details refer to [tools/pure-on-fish.Dockerfile](https://github.com/rafaelrinaldi/pure/blob/master/tools/pure-on-fish.Dockerfile).

#### Requirements

* [`fishtape`](https://github.com/jorgebucaran/fishtape): TAP-based test runner for `fish`
* [`docker`](https://docs.docker.com/install/): container solution

#### Why docker? 

To:
* prevent pollution of user's environment who run tests ;
* have identical context between the developer and continuous integration environments ;
* work against multiple `fish` versions ;
* provide a way to reproduce the bug in a controlled environment ;
* quickly debug for a given version.

### Usage

* Running tests outside of the container is possible but will temper with your `pure` configuration. Instead, **use our [makefile](https://github.com/rafaelrinaldi/pure/blob/master/makefile)**.
* For each action you can specify a [supported `fish` version](https://hub.docker.com/r/ohmyfish/fish/tags) using `FISH_VERSION` variable.
* Live usage are available in our [_.travis.yml_](https://github.com/rafaelrinaldi/pure/blob/master/.travis.yml).

#### **Build** `pure`

Build against a specific `fish` version:

    make build-pure-on FISH_VERSION=3.0.0

#### **Test** `pure`

Run tests against a specific `fish` version you already built (_cf._ above section):

    make test-pure-on FISH_VERSION=3.0.0

#### **Develop** `pure`

Create a container with source directory mounted:

    make dev-pure-on FISH_VERSION=3.0.0
