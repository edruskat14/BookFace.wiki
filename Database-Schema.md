## Users
|Column Name|Type|Details|
|-----------|----|-------|
|id|integer|primary key|
|username|string|unique, required|
|password digest|string|required|
|session token|string|unique, required|
|timestamps|
|||
|index for username, session token|

## Friends
|Column Name|Type|Details|
|-----------|----|-------|
|id|integer|primary key|
|friend_a id|integer|required|
|friend_b id|integer|required|
|timestamps|

## Posts
|Column Name|Type|Details|
|-----------|----|-------|
|id|integer|primary key|
|wall_id|integer|default = own wall|
|body|text|required|
|poster_id|integer|required|
|timestamps|

## Comments
|Column Name|Type|Details|
|-----------|----|-------|
|id|integer|primary key|
|body|text|required|
|commenter id|integer|required|
|post_id|integer|required|
|response_to_id|integer|optional|
|response to would be the comment to which this comment responds(if there is one)|
|timestamps|
