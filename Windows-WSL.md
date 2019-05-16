
### Install the WSL (Windows Subsystem for Linux)
- You can install the WSL by going to turn windows features on/off
```
Windows Subsystem for Linux
```

- Next, go to the windows store, and install Ubuntu 18.04

- Now launch ubuntu, and install zsh
```
sudo apt-get install zsh
```
- Making ZSH the Default Shell:
```
chsh -s $(which zsh)
```
- Close Ubuntu terminal and re-open it.

If you open up a Terminal after your computer boots, you should see the following window:

```
This is the Z Shell configuration function for new users,
zsh-newuser-install.
You are seeing this message because you have no zsh startup files
(the files .zshenv, .zprofile, .zshrc, .zlogin in the directory
~).  This function can help you with a few settings that should
make your use of the shell easier.

You can:

(q)  Quit and do nothing.  The function will be run again next time.

(0)  Exit, creating the file ~/.zshrc containing just a comment.
     That will prevent this function being run again.

(1)  Continue to the main menu.

(2)  Populate your ~/.zshrc with the configuration recommended
     by the system administrator and exit (you will need to edit
     the file by hand, if so desired).

--- Type one of the keys in parentheses --- 
```

Press the number key ```2``` and ZSH should create a new ~/.zshrc configuration file with the recommended settings. Then you’re ready to use ZSH as you can see from the screenshot below.

&nbsp;

### Installing Powerline and Powerline Fonts for ZSH:
```
sudo apt-get install powerline fonts-powerline
```

&nbsp;

### Installing ZSH Powerlevel9k Theme:
```
sudo apt-get install zsh-theme-powerlevel9k
```

Now run the following command to enable Powerlevel9k ZSH theme on Ubuntu 18.04 LTS:
```
echo "source /usr/share/powerlevel9k/powerlevel9k.zsh-theme" >> ~/.zshrc
```

&nbsp;

### Enable Syntax Highlighting on ZSH Shell:
```
sudo apt-get install zsh-syntax-highlighting
```
Now run the following command to enable ZSH Syntax Highlighting plugin:
```
echo "source /usr/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh" >> ~/.zshrc
```

&nbsp;
### Install Powerline fonts in Windows

- Clone Powerline fonts
```
git clone https://github.com/powerline/fonts.git
```
- Go into the fonts folder. Rather than opening each folder and trying to install each font file ending with ```.ttf``` or ```.otf``` with the Windows Font Viewer, we will use a PowerShell batch script ( ```.ps1```) called ```install.ps1```. But a few things need to be done to make it work.
7. You need to open PowerShell as an **Administrator** ( ```Window Key + X``` then select “```Windows PowerShell (Admin)```”. Click “```Yes```” when the User Access Control (UAC) prompt shows up. Because PowerShell started with the Administrator user rather than the regular user (you), PowerShell starts up in C:\WINDOWS\system32 instead of C:\Users\${env:UserName}, you will need to navigate to the fonts folder in the Downloads folder. You can do this by typing ```cd ${HOME}\Downloads\fonts```.
8. Next we need to tell the Execution Policy to stand down. If you don’t do this, the script won’t be allowed to run. This isn’t the same as what Linux does where the script is given execution privileges. Rather it is the inverse. The Execution Policy is a blanket approach to preventing scripts from executing. We will need to set to Execution Policy to Bypass, so that we may run this script. If you entered something else, you can reset the execution policy to Restricted later. So type ```Set-ExecutionPolicy Bypass```. You will likely be warned you are changing the Execution Policy, type ```y``` for Yes then enter.
9. Now we can run the **install.ps1** file! Type ```.\install.ps1```. If you are Installing a newer version, you will likely be prompted for every font that is replaced. (I should look into that.) Otherwise new fonts will be installed.
10. Just to be sure, reset the Execution Policy back to the Default setting. ```Set-ExecutionPolicy Default``` then type ```y``` for Yes like before.

&nbsp;



### Install Oh-My-ZSH on Ubuntu 18.04 LTS


&nbsp;


### Zsh-autosuggestions

&nbsp;



