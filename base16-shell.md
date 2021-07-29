1. Install `base16-shell`

```
git clone https://github.com/chriskempson/base16-shell.git ~/.config/base16-shell
```

2. Install [base16-builder-python](https://github.com/InspectorMustache/base16-builder-python)

```
pip3 install pybase16-builder
```

3. Update and build the latest `base16-shell` scripts

```
cd /tmp
pybase16 update
pybase16 build -t shell
```

4. Copy the newly generated scripts into the `base16-shell` folder

```
rm -rf ~/.config/base16-shell/scripts
cp -r /tmp/output/shell/scripts ~/.config/base16-shell
```