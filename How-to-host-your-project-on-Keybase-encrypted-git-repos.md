[...]

```
### [all commands as root]

non_root_user=openspace
team_name=openspace42
repo_name=aenigma

sudo -Hu $non_root_user bash -c 'run_keybase'
sudo -Hu $non_root_user bash -c 'sudo -- sh -c "cd /root; git clone keybase://team/'${team_name}'/'${repo_name}'"'
```
