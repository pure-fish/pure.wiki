## Design Principles 

> **Tests are run in a [Docker image`][docker-image]**

### Why docker? 

To:
* prevent pollution of user's environment who run tests (we manipulate universal variables) ;
* have identical context between the developer and continuous integration environments ;
* work against multiple `fish` versions ;
* provide a way to reproduce the bug in a controlled environment ;
* quickly debug for a given version.

## Usage

**requirements:** [`docker`](https://docs.docker.com/install/).

* :bulb: We recommend you to **use our [makefile][makefile]** (see below).
* :skull: Running tests outside the container _is possible_, but will temper with your `pure` configuration. 
* For each action, you can specify a [supported `fish` version][docker-image-tags] using `FISH_VERSION` variable.
* Live usage are available in our [Github's workflows][ci-config]).

### IDE / DevContainers

For vscode users, you can leverage the [devcontainer][vscode-devcontainer] config we provide.

### **Build** `pure`

Build against a specific `fish` version:

    make build-pure-on FISH_VERSION=3.5.1

### **Test** `pure`

Run tests against a specific `fish` version you already built (_cf._ above section):

    make test-pure-on FISH_VERSION=3.5.1

### **Develop** `pure`

Create a container with source directory mounted:

    make dev-pure-on FISH_VERSION=3.5.1

## Credits

We use [`pure-fish/docker-fish`][docker-image], a reboot of [@andreiborisov' project][andreiborisov-docker], that provides common versions of Fish.

[fishtape]: https://github.com/jorgebucaran/fishtape
[docker-image]: https://github.com/pure-fish/docker-fish
[Dockerfile]: https://github.com/rafaelrinaldi/pure/blob/master/Dockerfile
[makefile]: https://github.com/rafaelrinaldi/pure/blob/master/makefile
[ci-config]: https://github.com/rafaelrinaldi/pure/blob/master/.github/workflows/ci.yml
[docker-image-tags]: https://hub.docker.com/r/andreiborisov/fish/tags
[andreiborisov-docker]: https://github.com/andreiborisov/docker-fish
[vscode-devcontainer]: https://code.visualstudio.com/docs/devcontainers/