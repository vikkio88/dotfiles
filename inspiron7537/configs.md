for `.zshrc`
```sh
alias dc="docker-compose $1"
alias open="nemo"
alias c="cd ~/code"
alias cdd="cd ~/Downloads"

alias nr="npm run"

alias mk="ruetta"
## Because otherwise zed uses intel integrated chip and dies
alias zed='MESA_VK_DEVICE_SELECT=8086:0a16! zed'
alias z=zed

# >>> ntrallazzu (ntrz) shell integration >>>
ntrz() {
  if [ "$1" = "cd" ]; then
    local target
    target=$(command ntrz "$@" --raw)
    if [ -n "$target" ]; then
      cd "$target"
    fi
  else
    command ntrz "$@"
  fi
}
# <<< ntrallazzu (ntrz) shell integration <<<
```
