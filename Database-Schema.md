## Users
|Column Name|Type|Details|
|-----------|----|-------|
|id|integer|primary key|
|username|string|unique, required|
|password digest|string|required|
|session token|string|unique, required|
|creation timestamp|datetime| |
|||
|index for username, session token|

## Friends
|Column Name|Type|Details|
|-----------|----|-------|
|id|integer|primary key|
|friend_a id|integer|required|
|friend_b id|integer|required|
|timestamps|datetime||

## Comments
|Column Name|Type|Details|
|-----------|----|-------|
|id|integer|primary key|
|body|text|required|
|commenter id|integer|required|
|receiver id|integer||
|response to id???|integer||
|response to would be the comment to which this commend responds(if there is one)|
|post date(timestamps)|datetime||
