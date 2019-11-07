# Requests Cheat Sheet

## POST
verify: True by default, set to False to ignore SSL
```
data = requests.post(url=url, auth=(username, password), json=json, verify=False)
result = data.json()
```