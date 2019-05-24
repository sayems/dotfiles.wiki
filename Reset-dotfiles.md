Delete `.dotfiles` directory
```
sudo rm -r ~/.dotfiles
```
Initialize a bare git repository
```
git init --bare $HOME/.dotfiles
```
Copy and paste to `~/.dotfiles/config`
```
[core]
	repositoryformatversion = 0
	filemode = true
	bare = true
[status]
	showUntrackedFiles = no
[remote "origin"]
	url = git@github.com:sayems/dotfiles.git
	fetch = +refs/heads/*:refs/remotes/origin/*
[branch "master"]
	remote = origin
	merge = refs/heads/master
```

Add the following `dotfiles` to git
```
dot add LICENSE
dot add README.md
dot add .gitignore
dot add .Xresources
dot add .zshrc
dot add .vimrc
dot add ~/.config/rofi
dot add ~/.config/i3
dot add ~/.config/polybar
dot add ~/.config/nitrogen
dot add ~/.config/compton
dot add ~/.vim/coc-settings.json
dot add ~/.urxvt/ext
dot add ~/.config/termite
dot add ~/.config/conky
```
Commit them and push it to Github
```
dot commit -am "Initial commit"
dot push origin master
```

