### Building the request API link
In order to call the API, which does not require an API key, you need to build the link based on how you want to search. There are two options: search by number of participants and by activities. 
### Type of Activites
url = "https://www.boredapi.com/api/activity?type="
    # formatting to set up the url so you can add the link and variable
    new_url = "{}{}".format(url, activity)
