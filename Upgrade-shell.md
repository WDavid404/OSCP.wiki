```
[On target]
 python3 -c 'import pty;pty.spawn("/bin/bash")'; export TERM=xterm-256color
 OR
[python2] python -c 'import pty;pty.spawn("/bin/bash")'; export TERM=xterm-256color

then,
Ctrl + Z  返回到kali界面
[kali] stty raw -echo; fg （这个必须是一行命令）
(此处点两次回车)

[On target]
export SHELL=bash
export TERM=xterm-256color
```