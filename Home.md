.gitconfig
==========
```
[alias]
  s  = status
  sm = status -uno
  ss = show --stat --oneline --color=always
  sh = show --format=format:%H -s # shows the full hash ID
  c  = checkout
  ll = log --graph --oneline --color=always
  la = log --stat --oneline --color=always
  ld = log --graph --oneline --decorate --color=always
  ldd = log --pretty=format:'%C(yellow)%h %Cred%ad %C(cyan)%an% Cgreen%d %Creset%s' --date=short --graph # author: pwalsh
  ldda = log --pretty=format:'%C(yellow)%h %Cred%ad %C(cyan)%an% Cgreen%d %Creset%s' --date=short --graph --all
  lda = log --graph --oneline --decorate --all --color=always
  dh = diff HEAD --color=always
  dm = diff master --stat --color=always
  dom = diff origin/master --stat --color=always
  cp = cherry-pick
  cm = cherry -v HEAD master
  rh = reset HEAD
  pr = pull --rebase
  mnf = merge --no-ff
  amend = commit --amend --no-edit
  fap = fetch --all --prune
  au = add -u
  cont = rebase --continue
  ignore = update-index --assume-unchanged
```