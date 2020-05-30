For both the random activity generator and the choosing the type of activity, I used a dictionary for the value to come in from the user (or from the random integer generator). The dictionary is set up to have 9 entries, since there are nine types of activities available in the API, the keys are 1 - 9 and the values are each of the activity types.


        answer = types_dic[check]

        # this is taking the value from the dictionary and searching it in the api
        find_activity_types(answer)
    else:
        exit()
