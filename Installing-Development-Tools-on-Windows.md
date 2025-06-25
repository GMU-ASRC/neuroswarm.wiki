You need several pieces of software to run any experiments on Windows:

# Summary
## Required
* Python 3.11 or newer
* git

## Recommended
* Windows Terminal
* VSCode
  * Ruff
  * Python, Pylance, Python Debugger
  * jupyter
  * YAML
  * transpose
  * GitHub Pull Requests or GitLens
* openssh

## Optional
* `gsudo`
* `nushell` + `zoxide` + `fzf`

# Required

## Python

### Windows

On Windows, you can install multiple versions of Python. You need a version of Python greater or equal to 3.11.
t
There are several different ways to install Python on Windows. One of them is a Microsoft Store install of Python, which we highly discourage using. 

> [!WARNING]
> Microsoft Store installs of Python may cause issues. To check if you have any installs of Microsoft Store versions of Python, click Start and type "Installed Apps" (or "Apps & features" on Windows 10). TODO: Find out how to differentiate Microsoft Store versions of Python in this menu. Then, click on "App execution aliases" and turn off any entries that have "python" in them.

Instead, download the Python installer from the website: https://www.python.org/downloads/ by clicking on the yellow button.

Run the installer that you downloaded.

![image](https://github.com/user-attachments/assets/e7d22410-c6d0-4369-a2bc-6454e348f51a)

> [!NOTE]
> When you open the installer, be sure to check the
> - [x] Add python.exe to PATH
>
> checkbox!

Then, click the <kbd> Install Now </kbd> button and continue with the Python installation.

### Ubuntu / Linux / MacOS

For Unix-based systems, we recommend installing `pyenv`, _especially_ if you're on Ubuntu or a Linux distribution that comes with a system install of Python.

Go to https://github.com/pyenv/pyenv and read the install instructions.

Once you're able to run `pyenv doctor` without errors, run `pyenv install 3` which will install the latest version of Python 3.

Finally, to verify your installation, run `pyenv global 3` and `python -c "import _ctypes"`. 
 
If both of these run without error, and `python --version` gives a version number higher than `Python 3.12`, then you're done installing Python!

## Git

Go here https://git-scm.com/downloads and follow the instructions to install Git.