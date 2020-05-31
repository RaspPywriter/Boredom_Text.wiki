### Building the request API link
In order to call the API, which does not require an API key, you need to build the link based on how you want to search. There are two options: search by number of participants and by activities. 
### Number of Participants
url= "https://www.boredapi.com/api/activity?participants=" + str(part))

The number of participants url just needs the part variable (which was brought in as an int then converted to a string

### Type of Activites
url = "https://www.boredapi.com/api/activity?type="

### String formating
formatting to set up the url so you can add the link and variable 

new_url = "{}{}".format(url, activity)




