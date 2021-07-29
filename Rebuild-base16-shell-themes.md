1. Install [base16-builder-python](https://github.com/InspectorMustache/base16-builder-python)

```
pip install pybase16-builder
```

2. Build the latest base16 shell scripts

```
pybase16 build -t shell -o /tmp/output
```

3. Copy the newly generated scripts into the base16-shell folder

```
cp -r /tmp/output/shell/scripts ~/.config/base16-shell/scripts
```