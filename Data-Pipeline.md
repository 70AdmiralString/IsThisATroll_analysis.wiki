# Data Pipeline

Insert Diagram Here

Data Source ---> Raw Data ---> Cleaned Data ---> Super Features ---> Simple Features ---> Prepped Data ---> ML

## Data Source
We get our data from Reddit.com using Praw and Pushshift.io using Pushshift. Both of these are API wrappers.

## Raw Data
This refers to the object(s) you get when you make a pull request using either Praw or Pushshift. For example
                                  