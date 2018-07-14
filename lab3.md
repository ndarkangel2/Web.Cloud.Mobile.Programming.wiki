CS5542Big Data Apps and Analytics
LAB ASSIGNMENT #3
Lab Submission Before July/16/2018
Part 1: Hadoop MapReduce Algorithm
Part A: Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Spark.
This is our Mapper and Reducer Code:

def mapper(theString):
    theString = theString.split(" ")
    user = theString[0]
    friends = theString[1]
    keyvalues = []

    for char in friends:
        keyvalues.append((''.join(sorted(user+char)), friends.replace(char, "")))

    return keyvalues


def reducer(a, b):
    newString = ''
    for char in a:
        if char in b:
            newString += char
    return newString

After creating the mapper and reducer, we had to run the dataset: dataset that given in the lab assignment 3 was really hard to understand because of this we had to create our input to show how well this mapper and reducer works 
