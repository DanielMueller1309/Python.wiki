```python
# PYTHON Example
from selenium import webdriver
from selenium.webdriver.chrome.options import Options
import time
chrome_options = Options()
chrome_options.add_experimental_option("debuggerAddress", "127.0.0.1:9222")
#Change chrome driver path accordingly
chrome_driver ="<driverpath>"
driver = webdriver.Chrome(chrome_driver, options=chrome_options)
#driver.switch_to.window(driver.current_window_handle)
driver.switch_to.window(driver.window_handles[0])
title=driver.title
time.sleep(1)
print(driver.title)
```python
