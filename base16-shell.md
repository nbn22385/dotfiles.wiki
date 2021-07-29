1. Install `base16-shell`

```
git clone https://github.com/chriskempson/base16-shell.git ~/.config/base16-shell
```

2. Install [base16-builder-python](https://github.com/InspectorMustache/base16-builder-python)

```
pip3 install pybase16-builder
```

3. Build the latest `base16-shell` scripts

```
pybase16 build -t shell -o /tmp/output
```

4. Copy the newly generated scripts into the `base16-shell` folder

```
cp -r /tmp/output/shell/scripts ~/.config/base16-shell/scripts
```