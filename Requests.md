# Requests Cheat Sheet

## POST
verify: True by default, set to False to ignore SSL
```
data = requests.post(url=url, auth=(username, password), json=payload, verify=False)
result = data.json()
```