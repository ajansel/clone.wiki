# Users and their features / components

## users
| **column name**   | **data type** | **details**                    |
| ---------------   |:-------------:| :-------                       |
| `id`              | integer       | not null, primary key          |
| `name`            | string        | not null, indexed              |
| `username`        | string        | not null, indexed, unique      |
| `email`           | string        | not null, indexed, unique      |
| `img_url`         | string        | not null                       |
| `password_digest` | string        | not null                       |
| `session_token`   | string        | not null, indexed, unique      |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

## posts
| **column name**   | **data type** | **details**                    |
| ---------------   |:-------------:| :-------                       |
| `id`              | integer       | not null, primary key          |
| `author_id`       | integer       | not null, indexed, foreign key |
| `media_id`        | integer       | not null, indexed, foreign key |
| `media_type`      | string        | not null, indexed              |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

* `author_id` references `users`
* `media_id` references one of the media types

## texts
| **column name**   | **data type** | **details**                    |
| ---------------   |:-------------:| :-------                       |
| `id`              | integer       | not null, primary key          |
| `title`           | string        | not null                       |
| `body`            | text          | not null                       |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

## photos
| **column name**   | **data type** | **details**                    |
| ---------------   |:-------------:| :-------                       |
| `id`              | integer       | not null, primary key          |
| `url`         | text          | not null                       |
| `caption`         | text          | not null                       |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

## quotes
| **column name**   | **data type** | **details**                    |
| ---------------   |:-------------:| :-------                       |
| `id`              | integer       | not null, primary key          |
| `body`            | text          | not null                       |
| `source`          | string        | not null                       |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

## links
| **column name**   | **data type** | **details**                    |
| ---------------   |:-------------:| :-------                       |
| `id`              | integer       | not null, primary key          |
| `url`             | text          | not null                       |
| `description`     | text          | not null                       |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

## chats
| **column name**   | **data type** | **details**                    |
| ---------------   |:-------------:| :-------                       |
| `id`              | integer       | not null, primary key          |
| `title`           | string        | not null                       |
| `body`            | text          | not null                       |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

## followers
| **column name**   | **data type** | **details**                    |
| ---------------   |:-------------:| :-------                       |
| `id`              | integer       | not null, primary key          |
| `followee_id`     | integer       | not null, indexed, foreign key |
| `follower_id`     | integer       | not null, indexed, foreign key |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

* `follower_id` references `users`
* `followee_id` references `users`
* index on `[:follower_id, :followee_id], unique: true`

## likes
| **column name**   | **data type** | **details**                    |
| ---------------   |:-------------:| :-------                       |
| `id`              | integer       | not null, primary key          |
| `user_id`         | integer       | not null, indexed, foreign key |
| `post_id`         | integer       | not null, indexed, foreign key |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

* `user_id` references `users`
* `post_id` references `posts`
* index on `[:post_id, :user_id], unique: true`
