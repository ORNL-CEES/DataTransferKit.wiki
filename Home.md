Welcome to the DataTransferKit wiki!

# Continous Integration
We use a pre-built Docker image that has all the prerequisites for building DTK.
This image is tagged as ``dalg24/dtk-stack`` and is hosted on [Docker hub](https://hub.docker.com/r/dalg24/dtk-stack).
It is built by reading the instruction from the Dockerfile [``docker/Dockerfile_stack``](https://raw.githubusercontent.com/ORNL-CEES/DataTransferKit/master/docker/Dockerfile_stack) that is to be found in the DTK repository. It is a text document that contains all the command-line instructions that were used to assemble the image.
You may notice a call to the script [``docker/configure_trilinos.sh``](https://raw.githubusercontent.com/ORNL-CEES/DataTransferKit/master/docker/configure_trilinos.sh) to configure Trilinos, ideally with all the dependencies that DTK is relying on, in order to reduce the build time when running the unit tests.

We use [Travis CI](https://travis-ci.org/ORNL-CEES/DataTransferKit)