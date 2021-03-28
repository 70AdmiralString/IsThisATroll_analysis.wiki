# Redditor Attributes

In Praw, reddit user info is stored as an object of the ``redditor`` class. Below is a list of the attributes that reddit.com thinks are important. 

## "Important" Attributes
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

The full list of attributes is below, taken from the example ``reddit.redditor("spez")``

## All Attributes
{'_fetched': True,     
 '_listing_use_sort': True,       
 '_reddit': <praw.reddit.Reddit object at 0x00000270C8C6FA20>,     
 'accept_chats': False,     
 'accept_pms': True,     
 'awardee_karma': 117421,     
 'awarder_karma': 2058,     
 'comment_karma': 747883,     
 'comments': <praw.models.listing.mixins.redditor.SubListing object at 0x00000270D26828D0>,     
 'created': 1118059200.0,     
 'created_utc': 1118030400.0,     
 'has_subscribed': True,     
 'has_verified_email': True,     
 'hide_from_robots': False,     
 'icon_img': 'https://styles.redditmedia.com/t5_3k30p/styles/profileIcon_snoo0c3d2060-652a-47e0-a743-c11f09caabea-headshot.png?width=256&height=256&crop=256:256,smart&s=408c80a51da9180ebb486d4522c29d75d8037183',     
 'id': '1w72',     
 'is_employee': True,     
 'is_friend': False,     
 'is_gold': True,     
 'is_mod': True,     
 'link_karma': 153937,     
 'name': 'spez',     
 'pref_show_snoovatar': False,     
 'snoovatar_img': 'https://i.redd.it/snoovatar/snoovatars/0c3d2060-652a-47e0-a743-c11f09caabea.png',     
 'snoovatar_size': [380, 600],     
 'subreddit': {'banner_img': 'https://b.thumbs.redditmedia.com/KWeEpVxXOGLoloMbM0IxGt9EiKPXizpwFgcSeWqtpZM.png',     
               'banner_size': [1280, 384],     
               'community_icon': None,     
               'default_set': True,     
               'description': '',     
               'disable_contributor_requests': False,     
               'display_name': 'u_spez',     
               'display_name_prefixed': 'u/spez',     
               'free_form_reports': True,     
               'header_img': None,     
               'header_size': None,     
               'icon_color': '',     
               'icon_img': 'https://styles.redditmedia.com/t5_3k30p/styles/profileIcon_snoo0c3d2060-652a-47e0-a743-c11f09caabea-headshot.png?width=256&height=256&crop=256:256,smart&s=408c80a51da9180ebb486d4522c29d75d8037183',     
               'icon_size': [256, 256],     
               'is_default_banner': False,     
               'is_default_icon': False,     
               'key_color': '',     
               'link_flair_enabled': False,     
               'link_flair_position': '',     
               'name': 't5_3k30p',     
               'over_18': False,     
               'previous_names': [],     
               'primary_color': '',     
               'public_description': 'Reddit CEO',     
               'quarantine': False,     
               'restrict_commenting': False,     
               'restrict_posting': True,     
               'show_media': True,     
               'submit_link_label': '',     
               'submit_text_label': '',     
               'subreddit_type': 'user',     
               'subscribers': 0,     
               'title': 'spez',     
               'url': '/user/spez/',     
               'user_is_banned': False,     
               'user_is_contributor': False,     
               'user_is_moderator': False,     
               'user_is_muted': False,     
               'user_is_subscriber': False},     
 'total_karma': 1021299,     
 'verified': True}     
