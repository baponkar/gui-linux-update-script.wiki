#Graphical User Interface Update, Upgrade and Security checking bash shell script for linux

This bash shell script is for update,upgrade packages and also check the security warning by RootKit Hunter package.
You just need to clone this repository and change working directory into cloned directory and then run script by `./gui_update_1.sh`.
Now all information and messages are shown in graphical user interface.It is using two packages zenity and rkhunter. If your machine don't have those packages then you are also asked graphically for install those two packages.
But if you want to installed it manually then you need to run  

    ~$`sudo apt install zenity -y && sudo apt install rkhunter -y`.   


I have checked this script in my Ubuntu-20.04 machine it's works without creating any error.