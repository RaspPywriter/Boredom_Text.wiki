# method to find activities, call this when user wants to search for a type of activity
def find_activity_types(activity):
    url = "https://www.boredapi.com/api/activity?type="
    # formatting to set up the url so you can add the link and variable
    new_url = "{}{}".format(url, activity)
    # making a get request to the url send url to print_output
    values = print_output(new_url)
    # values is a tuple
    # print(type(values))
