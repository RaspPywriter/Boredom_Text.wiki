### Print_output

This method takes in the url that is created in an earlier method and then a request is made to the API

activity_response = requests.get(url)

### This saves the json output of the response to the json_output variable
json_output = activity_response.json()

### from the json response only want the activity value to be returned.
activity = json_output['activity']

