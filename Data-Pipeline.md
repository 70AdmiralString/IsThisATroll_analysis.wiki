# Data Pipeline

Insert Diagram Here

Data Source ---> Raw Data ---> Cleaned Data ---> Super Features ---> Simple Features ---> Prepped Data ---> ML

## Data Source
We get our data from Reddit.com using Praw and Pushshift.io using Pushshift. Both of these are API wrappers.

## Raw Data
This refers to the object(s) you get when you make a pull request using either Praw or Pushshift. For example the [Redditor Object](https://github.com/70AdmiralString/IsThisATroll_analysis/wiki/Redditor-Attributes) that you get from Praw has a laundry list of attributes, most of which are useless to us.

## Cleaned Data
After we successfully pull the data, we need to put it in a form which we can use. This means:
* Changing the data type from the API's custom object (for example, a "redditor" object) to something useful (dictionary, list, DataFrame, custom object, etc...)
* Removing any attributes which are useless to us (ie, redditor._fetched)
* Modifying some attributes to make them useful (ie, take the url string from the attribute redditor.icon_img and make a new Boolean attribute called "icon_exists")

## Simple Features
This takes Cleaned Data or Super Features (see below) and returns easy to calculate attributes from them. Typically, simple features will be Numerical (1 dimensional), Boolean, or Categorical. Here are some examples:
* Karma from political subreddits
* (Number of slurs used)/(number of comments made)
* List of subreddits posted in
* Average time between posts/comments
* Number of closed triangles in an "ego graph" (see below)
* etc...
 
## Super Features
This step can be skipped for the first Mile Stone. These features are more complicated objects than Numerical, Boolean, or Categorical. Feature analysis needs to be done on these to extract simple features which are Numerical, Boolean, or Categorical. Examples include:
* Distribution of comments/posts per subreddit (vector in R<sup>N</sup>)
* [Ego Graph](https://networkx.org/documentation/stable/auto_examples/drawing/plot_ego_graph.html) where nodes are Redditors and edges are comment replies
* Post/Comment distribution over each day/week

## Prepped Data
This is the final step before data is
 given to the Machine Learning Algorithm/Model. 
* Normalizing the data
* Embeddings into higher dimensional spaces (X -> (X, X<sup>2</sup>, X<sup>3</sup>))
* Projecting the data onto lower dimensional spaces (if already done Principle Component Analysis, or something similar)
* Convert Categorical data ("ABorC") into Booleans ("isA", "isB", "isC")
* Convert Boolean data ("isA" = True/False) into Integer ("isA" = 1/0)
* Prevent any "divide by 0" or "unbounded integer" errors in the ML model                                  