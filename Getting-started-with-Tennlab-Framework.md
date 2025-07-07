To get started, you'll need to ensure you have access to the [neuromorphic-utk workspace](https://bitbucket.org/neuromorphic-utk/workspace/repositories/) on BitBucket. Sign in using the same email you used to apply for access. If you see a non-empty list when signed in, then you have access.


# WSL Installation

If you're on Windows, you'll need to run things through Windows Subsystem for Linux, or WSL. Use [this guide](https://kenblu24.github.io/RobotSwarmSimulator/guide/install-wsl.html) to install WSL. Once you're done, ensure you can open Ubuntu in Windows Terminal like so:

<image src="https://github.com/user-attachments/assets/3cd15465-142a-4705-b234-aead3c5aec36" width='25%'>

# Pyenv

Pyenv helps separate your system Python install from the one we use for this project. On Ubuntu especially, the system Python install may be an older version, with packages tied to the system repositories.

Ubuntu and Mac users should follow sections A-D in the pyenv installation guide:

A. [Getting Pyenv](https://github.com/pyenv/pyenv#a-getting-pyenv)
B. [Set up your shell environment for Pyenv](https://github.com/pyenv/pyenv#b-set-up-your-shell-environment-for-pyenv)
D. [Install Python build dependencies](https://github.com/pyenv/pyenv#d-install-python-build-dependencies)