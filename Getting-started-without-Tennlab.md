First, install some basic tools as shown in [[Installing Development Tools on Windows]].

If you're using a Unix system such as macOS or Ubuntu, I trust you have the relevant knowledge to install those tools yourself. Many will likely be already installed.


### Setup your project
Now, choose a location for your project. I recommend making a folder like `%USERPROFILE%\Documents\neuromorphic\` or `~/neuromorphic`.

> [!warning]
> Avoid creating virtual environments in a OneDrive or cloud-synced directory. The large number of files will take up space and may cause slow syncing.

We need to open a terminal at that location. You used to have to open the command prompt from Start and manually `cd` to that location, but these days it's much easier:

Right-click on that folder. You should see these options:

![image](https://github.com/user-attachments/assets/0357471a-f634-45b7-bd4e-e4505af61b82)

![image](https://github.com/user-attachments/assets/c4093950-c41b-4d03-b162-a667692eb9f9)

Note: Windows users may need to <kbd> <kbd>Shift</kbd> + <kbd>Click</kbd></kbd> on the folder to see those options.

Note: Non-windows users may not see the VSCode option in the right-click menu. An alternative is to open a terminal at that location, and type `code .`

If you're using VSCode, open the integrated terminal with <kbd> <kbd>Ctrl</kbd> + <kbd>\`</kbd></kbd> (the `~` Tilde key).

### Installing RobotSwarmSimulator

Now, follow the [instructions here](https://kenblu24.github.io/RobotSwarmSimulator/guide/install.html) to create a virtual environment and install RobotSwarmSimulator into it. 

Note: You should have already made a folder to store the project files such as `neuromorphic`, so you don't need to make an additional `swarm` folder as the guide suggests.

### ## ### ## If you encounter an error that contains: (e.g.)
 > File C:\Users\Amrik Majumdar\Documents\neuroswarm-main\neuromorphic\.venv\Scripts\activate.ps1 cannot be loaded. The file C:\Users\Amrik Majumdar\Documents\neuroswarm-main\neuromorphic\.venv\Scripts\activate.ps1 is not digitally signed. You cannot run this script on the current system. For more information about running scripts and setting execution policy, see about_Execution_Policies at https:/go.microsoft.com/fwlink/?LinkID=135170.

Then you should open PowerShell as an administrator and paste the following command:
> Set-ExecutionPolicy Bypass -Scope CurrentUser 

Afterwards it will display a confirmation message; make sure to click "A".

### Forking and cloning the `neuroswarm` repository

Now, `cd` back to the `neuromorphic/` folder.

Hints:
* Go up a level: `cd ..`
* Go back to the previous folder: `cd -`
* Print out where you are (print working directory): `pwd`

I highly recommend you fork the repository, especially if you want to make changes to the code and save them online.

To create your fork this `neuroswarm` repository, login to Github, then [click here to create a fork](https://github.com/GMU-ASRC/neuroswarm/fork).

Once you have your own fork, or if you never plan to make code changes, click on the Green `<> Code` button and copy the link.

Use the SSH link if you:
* Have [generated](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) and [added](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) your SSH key to Github
* Have forked the repository
* Plan to make frequent commits or code changes
Use the HTTPS link if you:
* Have not forked the repository
* Do not plan to change the code or upload your changes
* Prefer to use [PATs](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) for authentication


* Prefer to use [PATs](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) for authentication

Then, type <kbd>git clone <samp> URL_YOU_COPIED </samp> turtwig </kbd>.

A new folder will be created called `turtwig`, with the contents of this repository.

If you're using VSCode, right-click on the new `turtwig/` folder and <kbd> Open in Integrated Terminal </kbd>.

![image](https://github.com/user-attachments/assets/157e346e-dacb-4f66-aa23-4101f7cc5b3a)

If you're using the command-line, `cd turtwig`.

First, you'll need to install some extra dependencies:

    uv pip install -r requirements.txt

You should now be able to run this command:

    python experiment_tenn2.py run config/241104-121312-connorsim_snn_eons-v01

A window should briefly appear with six agents milling, then disappear once the circle has formed.

Congrats, you should now be able to run any network you want!