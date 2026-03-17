# esp-base

Base devcontainer project configuration for ESP-IDF projects + VSCode.

Uses esp-idf **release 5.4** (current as of Mar 2026).  Changing the esp-idf base image version may require adjustments be made to devcontainer.json and/or Dockerfile.


## Usage

Requires VSCode and Docker to be installed locally.

Review `.devcontainer/devcontainer.json` and adjust as noted therein for your project.

If using **DevContainers** (only) then you must have the Dev Containers extension (`ms-vscode-remote.remote-containers`) installed in VSCode.  Start the container by opening the project in VSCode and selecting `Reopen in Container`.

If using **DevPod**, then instead of the Dev Containers extension, DevPod will need to be installed amd configured with at least one provider.  Start the container by entering the project directory and executing `devpod up .`.
