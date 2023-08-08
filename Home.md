# 引入
```
from selenium.webdriver.chrome.service import Service
```
# 最新版本找不到，只能写死
```
def get_Chrome_version():
    # key = OpenKey(HKEY_CURRENT_USER, r'Software\Google\Chrome\BLBeacon')
    # version, types = QueryValueEx(key, 'version')
    # return version
    return '114.0.5735.90'
```
#executable_path找不到，需要包一层Service
``` 
    service = Service(executable_path=get_path()+'\chromedriver.exe')
    driver = webdriver.Chrome(service=service, options=chrome_options)
```