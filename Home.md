# Clean install on Ubuntu

```bash
sudo apt install curl wget git zsh fd-find tmux

sudo apt install -o Dpkg::Options::="--force-overwrite" bat ripgrep
chsh -s $(which zsh)

curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -
sudo apt-get install -y nodejs yarnpkg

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

gcc_version=10
sudo apt install g++-{gcc_version} 
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-${version} 100 \
  --slave /usr/bin/g++ g++ /usr/bin/g++-${version}

```