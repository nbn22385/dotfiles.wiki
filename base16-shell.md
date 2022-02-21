1. Install `base16-shell`

```
git clone https://github.com/chriskempson/base16-shell.git ~/.config/base16-shell
```

2. Install [base16-builder-python](https://github.com/InspectorMustache/base16-builder-python)

```
pip3 install pybase16-builder
export PATH=$PATH:~/.local/bin
```

3. Update and build the latest `base16-shell` scripts

```
cd /tmp
pybase16 update
```

4. [OPTIONAL] Edit `sources.yaml` to add my custom themes source, update based on this list.

```
https://github.com/nbn22385/base16-schemes-source
```

```
pybase16 update -c
```

5. Build the new theme

```
pybase16 build -s catppuccin -t shell -t vim
```

6. Copy the new base16-shell script(s) into the `base16-shell` folder

```
cp output/shell/scripts/base16-catppuccin.sh ~/.config/base16-shell/scripts/
```

7. Copy the new vim colorscheme(s) to the plugin directory

```
cp output/vim/colors/base16-catppuccin.vim ~/.vim/pack/minpac/start/base16-vim/colors/
```