```python
# erstelle datei wenn nicht vorhanden
file = open(newpath + r'\datei.txt', 'a+')
file.write("Zeit: " + now + "\n")
file.close()
```
The parameter `a+` says that the file is createt and if the present then the text in _file.write("\<text>")_ will be attached.
Nice to know is that if we forget the _file.close()_ at the end and export the python file to an exe the Windows Defender tell us that he has find a virus.


Other parameter are will be find [here](https://www.delftstack.com/de/howto/python/python-create-file-if-not-exists/)
