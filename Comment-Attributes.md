# Praw
## Attributes of the Comment object

| Attribute | Description |
| --------- | ----------- |
| author | Provides an instance of the "Redditor" class |
| body | The body of the comment, as Markdown. |
| body_html | The body of the comment, as HTML. |
| created_utc | Time the comment was created, represented in Unix Time. |
| distinguished | Whether or not the comment is distinguished. |
| edited | Whether or not the comment has been edited. |
| id | The (unique hash) ID of the comment. |
| is_submitter | Whether or not the comment author is also the author of the submission. |
| link_id | The submission ID that the comment belongs to. |
| parent_id | The ID of the parent comment (prefixed with t1_). If it is a top-level comment, this returns the submission ID instead (prefixed with t3_). |
| permalink | A permalink for the comment. Comment objects from the inbox have a context attribute instead. |
| replies | Provides an instance of the "CommentForest" class. |
| saved | Whether or not the comment is saved. |
| score | The number of upvotes for the comment. |
| stickied | Whether or not the comment is stickied. |
| submission | Provides an instance of Submission. The submission that the comment belongs to. |
| subreddit | Provides an instance of Subreddit. The subreddit that the comment belongs to. |
| subreddit_id | The subreddit ID that the comment belongs to. |

## Redditor Attribute 

 |  Attribute                      |       Description |
 |  ----------------------------------- | --------------------------------------------- |
 |  ``comment_karma``            |        The comment karma for the Redditor. |
 |  ``comments``     |                    Provide an instance of :class:`.SubListing` for comment access. |
 |  ``created_utc``              |        Time the account was created, represented in `Unix Time`_.| 
 |  ``has_verified_email``         |      Whether or not the Redditor has verified their email.|
 |  ``icon_img``                     |    The url of the Redditors' avatar.|
 |  ``id``                            |   The ID of the Redditor.|
 |  ``is_employee``                    |  Whether or not the Redditor is a Reddit employee.|
 |  ``is_friend``   |                     Whether or not the Redditor is friends with the authenticated user.|
 |  ``is_mod``                    |       Whether or not the Redditor mods any subreddits.|
 |  ``is_gold``                  |        Whether or not the Redditor has active Reddit Premium status. |
 |  ``is_suspended``            |         Whether or not the Redditor is currently suspended. |
 |  ``link_karma``               |        The link karma for the Redditor. |
 |  ``name``              |                The Redditor's username. |
 |  ``subreddit``           |             If the Redditor has created a user-subreddit, provides a dictionary of additional attributes. (See below.) |
 |  ``subreddit["banner_img"]``  |        The URL of the user-subreddit banner.|
 |  ``subreddit["name"]``            |    The fullname of the user-subreddit.|
 |  ``subreddit["over_18"]``          |   Whether or not the user-subreddit is NSFW.|
 |  ``subreddit["public_description"]`` |  The public description of the user-subreddit.|
 |  ``subreddit["subscribers"]``       |  The number of users subscribed to the user-subreddit. |
 |  ``subreddit["title"]``      |         The title of the user-subreddit.|