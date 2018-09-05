## Users
|Column Name|Type|Details|
|-----------|----|-------|
|id|integer|primary key|
|username|string|unique, required|
|password digest|string|required|
|session token|string|unique, required|
|creation timestamp|date| |
|||
|index for username, session token|

## Friends
|Column Name|Type|Details|
|-----------|----|-------|
|id|integer|primary key|
|friend_a id|integer|required|
|friend_b id|integer|required|