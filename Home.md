Welcome to the DataTransferKit wiki!

# Continous Integration
## Build status on Travis CI
We use a pre-built Docker image that has all the prerequisites for building DTK.
This image is tagged as ``dalg24/dtk-stack`` and is hosted [here](https://hub.docker.com/r/dalg24/dtk-stack) on Docker hub.
It is built by reading the instruction from the Dockerfile [``docker/Dockerfile_stack``](https://github.com/ORNL-CEES/DataTransferKit/blob/master/docker/Dockerfile_stack) that is to be found in the DTK repository. It is a text document that contains all the command-line instructions that were used to assemble the image.
You may notice a call to the script [``docker/configure_trilinos.sh``](https://github.com/ORNL-CEES/DataTransferKit/blob/master/docker/configure_trilinos.sh) to configure Trilinos, ideally with all the dependencies that DTK is relying on, in order to reduce the build time when running the unit tests.

We use Travis CI to build DTK and run the unit tests. The [``.travis.yml``](https://github.com/ORNL-CEES/DataTransferKit/blob/master/.travis.yml) in the DTK repository tells Travis CI what to do. We configured the project such that both commits we push to Github and pull requests trigger a build on Travis CI. Check the [build status](https://travis-ci.org/ORNL-CEES/DataTransferKit) page to see if your build passes or fails.

## Collaborating using issues and pull requests
The new preferred way to push changes to the DTK repository is via pull requests on Github. Each developer/contributor is expected to work out of his own fork of the project. He or she create branches to implement new features or fix bugs and open pull requests to have the set of proposed changes reviewed by others. A pull request initiate a discussion between its author and the reviewer(s). It is a place to discuss things like whether the coding style matches the project guidelines or whether the change is missing unit tests. Ultimately, only developers are able to accept the pull request and merge into the DTK repository.

Pull requests trigger builds on Travis CI. Sometimes, when experimenting changes, it may be useful to open a PR even though the changes are not ready to be integrated in the mainline yet. As a convention, the author will then indicate to others that his PR is not ready for merge yet by prepending "[WIP]" in the title when he submits it. This is most useful when the PR is tied to an issue and allow others to follow progression in task lists with checkboxes.
