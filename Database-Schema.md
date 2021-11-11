# Database Schema

## `lists`

  column name   |   data type    |  details  |
------------- | -------------  | --------  |
listId  | integer  |  not null, primary key  |
listName  | string  | not null, name of list  |
userId  | integer  | not null, foreign key, references users.id  |

## `tasks`

  column name   |   data type    |  details  |
------------- | -------------  | --------  |
taskId  | integer  |  not null, primary key  |
taskName  | string  | not null, name of task  |
listId  | integer  | not null, foreign key, references lists.id  |

## `users`

  column name   |   data type    |  details  |
------------- | -------------  | --------  |
userId  | integer  |  not null, primary key  |
name  | string  | not null, name of list  |
hashedPassword  | string  | not null, hashedPassword  |
email  | string  | not null, unique, email  |
