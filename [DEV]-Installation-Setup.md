This page documents how installation works in detail. The doc is for developers and contributors.

## Overview

From installation script developers' perspective, as of v1.5 NNI supports 5 installation methods:
 + Pip install (`deployment/pypi/`)
 + Docker image (`deployment/docker/Dockerfile`)
 + On Linux and macOS, install from source code (`Makefile` and `install.sh`)
 + On Windows, install from source code (`install.ps1` and `uninstall.ps1`)
 + For developers, install source code as soft link on Linux (`dev-*` routines of `Makefile`)

Each method needs to install 5 modules and their dependencies:
 + Python SDK (main SDK and `pycli`)
 + NNI Manager
 + Web UI
 + NAS UI
 + Tools (nnictl, GPU metrics collector, trial keeper, and HPO annotation preprocessors)

When appropriate, installation scripts should also add NNI commands to PATH, and set up auto-completion.

## Pip Install

TBD

## Docker Image

TBD

## Make Install

TBD

## Dev Make Install

TBD

## Windows Install

TBD