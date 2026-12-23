[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/MurzNN/ddev-agent-package-manager/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/MurzNN/ddev-agent-package-manager/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/MurzNN/ddev-agent-package-manager)](https://github.com/MurzNN/ddev-agent-package-manager/commits)
[![release](https://img.shields.io/github/v/release/MurzNN/ddev-agent-package-manager)](https://github.com/MurzNN/ddev-agent-package-manager/releases/latest)

# DDEV Agent Package Manager

## Overview

This add-on integrates Agent Package Manager into your [DDEV](https://ddev.com/) project.

## Installation

```bash
ddev add-on get MurzNN/ddev-agent-package-manager
ddev restart
```

After installation, make sure to commit the `.ddev` directory to version control.

## Usage

| Command | Description |
| ------- | ----------- |
| `ddev describe` | View service status and used ports for Agent Package Manager |
| `ddev logs -s agent-package-manager` | Check Agent Package Manager logs |
| `ddev ssh -s agent-package-manager` | Open a shell in the Agent Package Manager container |

## Advanced Customization

To change the Docker image:

```bash
ddev dotenv set .ddev/.env.agent-package-manager --agent-package-manager-docker-image="ddev/ddev-utilities:latest"
ddev add-on get MurzNN/ddev-agent-package-manager
ddev restart
```

Make sure to commit the `.ddev/.env.agent-package-manager` file to version control.

All customization options (use with caution):

| Variable | Flag | Default |
| -------- | ---- | ------- |
| `AGENT_PACKAGE_MANAGER_DOCKER_IMAGE` | `--agent-package-manager-docker-image` | `ddev/ddev-utilities:latest` |

## Credits

**Contributed and maintained by [@MurzNN](https://github.com/MurzNN)**
