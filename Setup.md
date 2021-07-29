# Install dependencies

Install `apt` packages

```bash
sudo apt install curl wget git zsh fd-find tmux vim && sudo apt install -o Dpkg::Options::="--force-overwrite" bat ripgrep
```

Set shell to `zsh`

```
chsh -s $(which zsh)
```

Install latest stable `nodejs` for `coc.nvim` plugin

```
curl -sL install-node.now.sh | sh
```

Install `clang`

```
clang_version=12
sudo apt install \
  clang-${clang_version} \
  clangd-${clang_version} \
  clang-format-${clang_version} \
  clang-tidy-${clang_version} \
  lldb-${clang_version}

sudo update-alternatives \
  --install /usr/bin/clang                 clang                 /usr/bin/clang-${clang_version} 100 \
  --slave   /usr/bin/clang++               clang++               /usr/bin/clang++-${clang_version}  \
  --slave   /usr/bin/clang-format          clang-format          /usr/bin/clang-format-${clang_version} \
  --slave   /usr/bin/clangd                clangd                /usr/bin/clangd-${clang_version} \
  --slave   /usr/bin/clang-tidy            clang-tidy            /usr/bin/clang-tidy-${clang_version} \
  --slave   /usr/bin/lldb                  lldb                  /usr/bin/lldb-${clang_version}
```

Install `gcc`

```
gcc_version=10
sudo apt install g++-{gcc_version} 
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-${gcc_version} 100 \
  --slave /usr/bin/g++ g++ /usr/bin/g++-${gcc_version}
```

# Install dotfiles

```
git clone https://github.com/nbn22385/dotfiles ~/dotfiles && cd ~/dotfiles
./install.sh
```