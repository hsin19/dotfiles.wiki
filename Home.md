## 安裝方式

### 新電腦安裝

```bash
git clone --bare https://github.com/hsin19/dotfiles.git $HOME/.dotfiles
alias dotfiles='/usr/bin/git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME'
dotfiles config --local status.showUntrackedFiles no

dotfiles checkout
```

### 已有配置檔案的電腦

電腦已經有同名的配置檔案，多做一步備份動作

```bash
git clone --bare https://github.com/hsin19/dotfiles.git $HOME/.dotfiles
alias dotfiles='/usr/bin/git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME'
dotfiles config --local status.showUntrackedFiles no

mkdir -p ~/config-backup
dotfiles checkout 2>&1 | egrep "\s+\." | awk {'print $1'} | xargs -I{} mv ~/{} ~/config-backup/{}

dotfiles checkout
```