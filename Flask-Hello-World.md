Hello World Program

### Start by importing flask
from flask import Flask

###creates the flask instance
app = Flask(__name__)

### Creates a simple route 
@app.route('/')
def hello():
    return 'Hello, World!'

