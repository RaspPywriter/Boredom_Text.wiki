Hello World Program 
This is all in one file, call it app.py. 

### Start by importing flask
from flask import Flask

###creates the flask instance
app = Flask(__name__)

### Creates a simple route
##### route method will let you go to another page
@app.route('/')
def hello():
    return 'Hello, World!'

