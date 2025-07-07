To get started, you'll need to ensure you have access to the [neuromorphic-utk workspace](https://bitbucket.org/neuromorphic-utk/workspace/repositories/) on BitBucket. Sign in using the same email you used to apply for access. If you see a non-empty list when signed in, then you have access.

# Compatibility

You'll need one of the following operating systems:

* Ubuntu 20.04 or newer (recommended)
* MacOS
* Windows with WSL (see section below)

Those using other Linux distros or older versions of MacOS should read [this file](https://bitbucket.org/neuromorphic-utk/framework/src/master/markdown/python.md).

## WSL Installation

If you're on Windows, you'll need to run things through Windows Subsystem for Linux, or WSL. Use [this guide](https://kenblu24.github.io/RobotSwarmSimulator/guide/install-wsl.html) to install WSL. Once you're done, ensure you can open Ubuntu in Windows Terminal like so:

<image src="https://github.com/user-attachments/assets/3cd15465-142a-4705-b234-aead3c5aec36" width='25%'>

MacOS and Ubuntu users can skip this step.

# Pyenv

Pyenv helps separate your system Python install from the one we use for this project. On Ubuntu especially, the system Python install may be an older version, with packages tied to the system repositories.

## Installing Pyenv

> [!important]
> ARM Mac users should run `arch -x86_64 $SHELL` before executing any of these commands in the terminal to ensure you get the x86 version of Python.

Ubuntu and Mac users should follow sections A-D in the pyenv installation guide:

A. [Getting Pyenv](https://github.com/pyenv/pyenv#a-getting-pyenv)  
B. [Set up your shell environment for Pyenv](https://github.com/pyenv/pyenv#b-set-up-your-shell-environment-for-pyenv)  
D. [Install Python build dependencies](https://github.com/pyenv/pyenv#d-install-python-build-dependencies)  

## Installing Python

If you can run `pyenv doctor` without errors, then you're ready to install python.

Install a modern version of Python with:

    pyenv install 3

> Note: If you want to specify an exact version, you can list the available variants and versions of Python with `pyenv install -l`, and then you can `pyenv install VERSION` where `VERSION` is the exact version you want.

## Switching Python versions.

Choose the version of `python` with `pyenv global VERSION` where `VERSION` is the version you want.  
`global` refers to the `python` version that will be used at the global level, but Pyenv can also do things like use a certain `python` version when you're in a specific folder. You don't need to use this feature, but if you're curious, see more about [Pyenv Usage](https://github.com/pyenv/pyenv#usage).
List the versions you have installed with `pyenv versions`.  
`system` is the system python install.

# SSH key setup

You should use SSH git URLs when installing the framework.
If you don’t have an SSH key on your system, you’ll need to generate one.

Check if you have an SSH key already:

    ls -A ~/.ssh
    id_rsa  id_rsa.pub  known_hosts

You should see `id_rsa.pub` or `id_ed25519.pub` in the output. If you don’t, you’ll need to generate a new SSH key.

> [!Caution]
> Be aware that existing SSH keys may be used by other applications. If you delete or overwrite an existing key, you may need to re-add it wherever it was used.


Generate a new SSH key with:

    ssh-keygen

Copy & paste the contents of your `id_rsa.pub` or `id_ed25519.pub` file into your [Bitbucket account’s SSH keys page](https://bitbucket.org/account/settings/ssh-keys/) (Settings Icon > Personal Bitbucket Settings > SSH keys). Make sure to give the key a descriptive title; you won’t be able to change it later. If you're using WSL, you may want to note this in the name to tell the WSL/Ubuntu key for your computer apart from the Windows key, if you have SSH keys for both.

See the [Bitbucket documentation](https://bitbucket.org/account/settings/ssh-keys/) for more information.

# Install the framework

### Set up a project folder

If you haven't already, make a project folder for your stuff:

    mkdir ~/neuromorphic
    cd ~/neuromorphic

### Download the framework

You'll need the `framework` and `caspian` repositories:

    git clone git@bitbucket.org:neuromorphic-utk/framework.git
    git clone git@bitbucket.org:neuromorphic-utk/caspian.git framework/processors/caspian

Note that the contents of caspian should get cloned to `~/neuromorphic/framework/processors/caspian/`.

### Setup `pyframework` virtual environment

> [!important]
> Don't forget to set the Python version with `pyenv global VERSION` BEFORE running any commands in this section!

    