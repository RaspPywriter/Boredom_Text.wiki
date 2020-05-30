### HTTP library for Python
import requests

Here is an example of how to use requests in Python.
r = requests.get('https://api.github.com/user', auth=('user', 'pass'))

### Status Code
r.status_code

### Built-in JSON decoder
r.json()

### Randint will be used for the random activity generator
from random import randint
