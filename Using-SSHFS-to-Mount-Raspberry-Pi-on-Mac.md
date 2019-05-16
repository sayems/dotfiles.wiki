## Table of contents
- [Using SSHFS to Mount Raspberry Pi on Mac](#using-sshfs-to-mount-raspberry-pi-on-mac)
  - [Mounting your remote directory](#mounting-your-remote-directory)
  - [Unmounting your remote directory](#unmounting-your-remote-directory)



[top](#table-of-contents)
&nbsp;



Using SSHFS to Mount Raspberry Pi on Mac
--

Go ahead and install ```osxfuse``` and ```sshfs``` via Homebrew:
```
brew cask install osxfuse
brew install sshfs
```

##### Mounting your remote directory
Let’s first create a local directory onto where the remote files/folders will mount to. I'll use ```~/Desktop``` for this example:
```
mkdir ~/Desktop/raspi1
```

Now comes the fun part! a TLDR of how ```sshfs``` works is this:
```
sshfs [user@]hostname:[directory] mountpoint
```

For example, If I want to mount the home directory of a username: ```sayem```, and the host is: ```192.168.1.6```. I will execute the following command in the terminal:
```
sshfs sayem@192.168.1.6:/home/sayem/ ~/Desktop/raspi1
```
Hurray! You’re done! You can now make edits to files/folders that look “local”, and still see the changes in your remote machine!

##### Unmounting your remote directory
Once you’re done, you probably want to ```unmount``` it. Execute the following command on your Mac to ```unmount```:
```
umount ~/Desktop/raspi1
```

**NOTE**: *If you get an error message that says the drive is busy and that you should use ```diskutil```, it’s probably because you have a file/folder opened somewhere, and it cannot be unmounted. Close the appropriate files/folders and try again.*



[top](#table-of-contents)
&nbsp;
