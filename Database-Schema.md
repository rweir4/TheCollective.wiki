## Users Table
id, integer<br />
username, string,<br />
password_digest, string<br />
followed_by_id, integer<br />
timestamps<br />
<br />
has_many followings, collections<br />
has_many items through collections<br />
<br />
## Collections Table<br />
id, integer<br />
title, integer<br />
author_id, integer<br />
timestamps<br />
<br />
has_many items<br />
<br />
## Items Table<br />
id, integer<br />
image_url, string,<br />
title, string,<br />
description, string<br />
collection_id, integer<br />
timestamps<br />

## Join Tables<br />
<br />
### users to boards<br />
author_id, integer<br />
collection_id, integer<br />
<br />
### collections to items<br />
collection_id, integer<br />
item_id, integer <br />