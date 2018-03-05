## Users Table
id, integer
username, string,
password_digest, string
followed_by_id, integer
timestamps

has_many followings, collections
has_many items through collections

##Collections Table
id, integer
title, integer
author_id, integer
timestamps

has_many items

## Items Table
id, integer
image_url, string,
title, string,
description, string
collection_id, integer
timestamps

##Join Tables

### users to boards
author_id, integer
collection_id, integer

### collections to items
collection_id, integer
item_id, integer 
