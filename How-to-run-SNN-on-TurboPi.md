Open the terminal in your pc and go to your chosen directory, then do the following:
git clone git@github.com:GMU-ASRC/turbopi.git
git status
git submodule init
git submodule update --recursive

cd pi
git switch main
git pull
git switch snn
git pull
git checkout -b shan/snn-milling  (or your own branch that you made)
Grab the best.json file and rename it to the network folder name (i.e. 250423-031032-connorsim_snn_eons-v01.json)
copy this file and paste it inside "turbopi/pi/networks/" folder
edit snn_milling_controller.py file inside turbopi/pi folder to have the same network file name (i.e. 250423-031032-connorsim_snn_eons-v01.json) that will be tested.
git add . (Be sure to be at your branch)
git commit
git push --set-upstream origin shan/snn-milling
Uploadinng process:
===================Go to the lab computer (Or any computer connected to the lab router):
pass:***REMOVED***
open the terminal and run the following:terminator -l default 
make n (number of turbopis) terminals in the same groupsome shortcuts that will come in handy: (ctrl+shift+b is broadcast off and ctrl+shift+alt+g broadcast group)
Now type the following:ssh pi@turbopi-     turn in the numbers for each turbopi individually after turning group broadcasting off and then turn on broadcast group and hit ENTER password: raspberry
git switch main
git pull    (to get up to date)
git switch shan/snn-milling
git log -1   (to check the last commit in all terminal is the same)
batt -s or batt or batt --q  (optional - to check battery level)
ncdu (press i to ignore) (optional - to check the total number of logs folder is not too big and total disk usage is less than 8 gigs)
sudo python snn_milling_controller.py
sudo rm -rm ~/logs/* (optional - to delete all the logs file after you are done)