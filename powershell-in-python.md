#### for commands
```python
import os
os.system('powershell.exe [command]')
```

#### for scripts
```python
import subprocess
subprocess.Popen(['powershell.exe', 'C:\\Users\\danie\\OneDrive\\Pentest\\test.ps1'])
```