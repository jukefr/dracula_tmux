# dracula_tmux

Personal fork of [dracula/tmux](https://github.com/dracula/tmux) with custom status bar tweaks.

![tmux](https://img.shields.io/badge/tmux-1BB91F?style=flat-square&logo=tmux&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](https://github.com/jukefr/dracula_tmux/blob/main/LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/cmoswipe)

![dracula_tmux screenshot](./screenshot.png)

## Installation (TPM)

Add the plugin and options to your `~/.tmux.conf` (see [INSTALL.md](./INSTALL.md) for manual installation):

```tmux
set -g @plugin 'jukefr/dracula_tmux'
set -g @dracula-plugins "cpu-usage ram-usage"
set -g @dracula-show-powerline false
set -g @dracula-show-left-sep 
set -g @dracula-show-right-sep 
set -g @dracula-show-flags true
set -g @dracula-show-left-icon session
set -g @dracula-cpu-usage-label "󰊚 "
set -g @dracula-ram-usage-label " "
```

Reload tmux and press `prefix + I` to install via TPM.

## License

MIT (upstream [dracula/tmux](https://github.com/dracula/tmux)). See [LICENSE](./LICENSE).
