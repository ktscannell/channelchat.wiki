# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `channels`
| column name  | data type | details                   |
|:-------------|:---------:|:--------------------------|
| `id`         | integer   | not null, primary key     |
| `title`      | string    | not null, indexed, unique |
| `created_at` | datetime  | not null                  |
| `updated_at` | datetime  | not null                  |

## `direct_chats`
| column name  | data type | details               |
|:-------------|:---------:|:--------------------- |
| `id`         | integer   | not null, primary key |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

## `messages`
| column name      | data type | details                        |
|:-----------------|:---------:|:-------------------------------|
| `id`             | integer   | not null, primary key          |
| `body`           | text      | not null                       |        
| `author_id`      | integer   | not null, indexed, foreign key |
| `channel_id`     | integer   | indexed, foreign key           |
| `direct_chat_id` | integer   | indexed, foreign key           |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

+ `author_id` references `users`
+ `channel_id` references `channels`
+ `direct_chat_id` references `direct_chats`
+ index on `author_id`
+ index on `channel_id`
+ index on `direct_chat_id`

We want a constraint that either `channel_id` or `direct_chat_id` is not null but not both

## `channel_memberships`
| column name  | data type | details                        |
|:-------------|:---------:|:-------------------------------|
| `id`         | integer   | not null, primary key          |
| `member_id`  | integer   | not null, indexed, foreign key |
| `channel_id` | integer   | not null, indexed, foreign key |             
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ `member_id` references `users`
+ `channel_id` references `channels`
+ index on `[:channel_id, :member_id]`, unique: true

We don't need a separate index for `member_id` or `channel_id` because the first index adds it for us

## `direct_chat_memberships`
| column name      | data type | details                        |
|:-----------------|:---------:|:-------------------------------|
| `id`             | integer   | not null, primary key          |
| `member_id`      | integer   | not null, indexed, foreign key |
| `direct_chat_id` | integer   | not null, indexed, foreign key |             
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

+ `member_id` references `users`
+ `direct_chat_id` references `direct_chats`
+ index on `[:direct_chat_id, :member_id]`, unique: true

We don't need a separate index for `member_id` or `direct_chat_id` because the first index adds it for us