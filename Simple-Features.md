Here is an (incomplete) list of proposed simple features. These features come directly from the Cleaned Data, are easily calculable, and have the Numerical, Boolean, or Categorical data type.


## Proposed Simple Features
 |  Name                      |       Description | Type |
 |  ----------------------------------- | --------------------------------------------- |  ------------ | 
 |  ``comment_karma``            |        The comment karma for the Redditor. | Numerical |
 |  ``created_utc``              |        Time the account was created, represented in `Unix Time`_.|  Numerical |
 |  ``has_verified_email``         |      Whether or not the Redditor has verified their email.| Boolean |
 |  ?``has_icon_img``                     | Whether or not the Redditor has an avatar image | Boolean |
 |  ``is_employee``                    |  Whether or not the Redditor is a Reddit employee.| Boolean |
 |  ``is_mod``                    |       Whether or not the Redditor mods any subreddits.| Boolean |
 |  ``is_gold``                  |        Whether or not the Redditor has active Reddit Premium status. | Boolean |
 |  ``is_suspended``            |         Whether or not the Redditor is currently suspended. | Boolean |
 |  ``link_karma``               |        The link karma for the Redditor. | Numerical |
 |  ?``created_personal_subreddit`` | Whether or not the Redditor has created a user-subreddit | Boolean |
 |  ?``subreddit_has_banner``  | Whether or not the Personal Subreddit (if it exists) has a banner | Boolean |
 |  ``subreddit_NSFW``    |   Whether or not the user-subreddit (if it exists) is NSFW.| Boolean |
 |  ?``subreddit_has_descriptoin`` | Whether or not the Personal Subreddit has a public description | Boolean |
 |  ``subreddit_subscribers``       |  The number of users subscribed to the user-subreddit. | Numerical |
| ``name_contains_AutoBot`` | Whether or not the username contains the words "Auto" or "Bot" | Boolean|
| ``wait_time_before_first_post`` | The amount of time waited before first post | Numerical|
| ``wait_time_before_first_comment`` | The amount of time waited before first comment | Numerical|
| ``posts_per_day`` | Average number of posts per day | Numerical |
| ``comments_per_day`` | Average number of comments per day | Numerical |
| ``num_slurs_used`` | Number of racial/sexists/bigoted slurs used in all posts/comments (with exceptions in specific subreddits) | Numerical |
| ``frequency_low_karma_posts`` | How many times per week does the user submit posts with which earn less than 20 total Karma? | Numerical |
| ``member_of_[subreddit]`` | Posted/commented at least twice to specific subreddit | Boolean |
| ``favorite_subreddits`` | Which subreddit does this user post/comment in the most? | Categorical |
| ``regional_subreddit`` | What is the smallest regional subreddit (City<State<Country<Continent) this user posts/comments in? | Categorical |

