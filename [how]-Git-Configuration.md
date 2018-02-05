## > git config

_Read config settings_

    git config --global --list
    git config --global user.name
    git config --global user.email 
_Write config settings_

    git config --global user.name "Your Name"
    git config --global user.email your.email@gmail.com

### Editor

    git config --global core.editor atom|subl|emacs

[Windows](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)    
    
    git config --global core.editor "'C:/Program Files/Notepad++/notepad++.exe' -multiInst -nosession"

### Mergetool and Diff Tool

* [Stack Overflow question](https://stackoverflow.com/questions/6412516/configuring-diff-tool-with-gitconfig)
* [git difftool](https://git-scm.com/docs/git-difftool)
* [git mergetool](https://git-scm.com/docs/git-mergetool)

***

## Git ignore

  [.gitignore](https://gist.github.com/subfuzion/db7f57fff2fb6998a16c)