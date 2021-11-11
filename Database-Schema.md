# Database Schema

## `lists`

  column name   |   data type    |  details  |
------------- | -------------  | --------  |
listId  | integer  |  primary key  |
listName  | string  | name of list  |
userId  | integer  | references users.id  |

## `tasks`

  column name   |   data type    |  details  |
------------- | -------------  | --------  |
taskId  | integer  |  primary key  |
taskName  | string  | name of task  |
listId  | integer  | references lists.id  |

## `users`

  column name   |   data type    |  details  |
------------- | -------------  | --------  |
userId  | integer  |  primary key  |
name  | string  | name of list  |
hashedPassword  | string  | hashedPassword  |
email  | string  | email  |
