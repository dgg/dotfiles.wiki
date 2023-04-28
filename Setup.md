# In the target (the one being setup) machine

## Pre-requirements
1. Install **brew**
1. Install **git** with _brew_
1. Install **zsh** with _brew_
1. Use _brew's zsh_ as the default user shell

## Setting up
1. Setup initial shell alias (in .zshrc):<br/>
`alias dotfiles='git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME'`
1. Ignore target dir to avoid recursion problems:<br/>
`echo ".dotfiles" >> .gitignore`
1. Clone remote repo as a bare one:<br/>
`git clone --bare git@github.com:dgg/dotfiles.git $HOME/.dotfiles`
1. Get the files from the remote repo (backup existing files if they matter -probably they do not-):<br/>
`dotfiles checkout`
1. Configure settings of repo:
`dotfiles config --local status.showUntrackedFiles no`
 