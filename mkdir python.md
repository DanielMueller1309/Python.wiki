add following command if you want to add a path if not exist
```python
newpath = '<path>'
if not os.path.exists(newpath):
  os.makedirs(newpath)
```
