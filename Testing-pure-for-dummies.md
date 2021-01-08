### Design Principles 

Tests are run in a Docker image, based on the [`andreiborisov/docker-fish`][docker-image] (a fellow contributor).

For technical details refer to [Dockerfile][Dockerfile].

#### Requirements

* [`fishtape`][fishtape]: TAP-based test runner for `fish`
* [`docker`](https://docs.docker.com/install/): container solution

#### Why docker? 

To:
* prevent pollution of user's environment who run tests (we manipulate universal variables) ;
* have identical context between the developer and continuous integration environments ;
* work against multiple `fish` versions ;
* provide a way to reproduce the bug in a controlled environment ;
* quickly debug for a given version.

### Usage

* :skull: Running tests outside the container is possible but will temper with your `pure` configuration. Instead, **use our [makefile][makefile]**.
* For each action you can specify a [supported `fish` version][docker-image-tags] using `FISH_VERSION` variable.
* Live usage are available in our [Github's workflows][ci-config]).

#### **Build** `pure`

Build against a specific `fish` version:

    make build-pure-on FISH_VERSION=3.0.0

#### **Test** `pure`

Run tests against a specific `fish` version you already built (_cf._ above section):

    make test-pure-on FISH_VERSION=3.0.0

#### **Develop** `pure`

Create a container with source directory mounted:

    make dev-pure-on FISH_VERSION=3.0.0

[fishtape]: https://github.com/jorgebucaran/fishtape
[docker-image]: https://github.com/andreiborisov/docker-fish
[Dockerfile]: https://github.com/rafaelrinaldi/pure/blob/master/Dockerfile
[makefile]: https://github.com/rafaelrinaldi/pure/blob/master/makefile
[ci-config]: https://github.com/rafaelrinaldi/pure/blob/master/.github/workflows/ci.yml
[docker-image-tags]: https://hub.docker.com/r/andreiborisov/fish/tags