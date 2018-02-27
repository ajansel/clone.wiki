# API Endpoints
# Users and their features / components
## users
| **method** | **path**         | **action** | **details**                                               |
| ---------- | ----------       | ---------- | --------------------------------------------------------- |
| `GET`      | /api/users       | index      | returns the user info, can be used for searching          |
| `GET`      | /api/users/:id   | show       | returns the user info for a single user                   |
| `POST`     | /api/users       | create     | sign up                                                   |

## posts
| **method** | **path**                   | **action**      | **details**                                               |
| ---------- | -------------------------- | --------------- | --------------------------------------------------------- |
| `GET`      | /api/users/:user_id/posts/ | index           | returns a user's posts (for blog page)                    |
| `GET`      | /api/posts/                | index           | returns posts from a user's followers (for dashboard)     |
| `GET`      | /api/posts/:id             | show            | returns post                                              |
| `POST`     | /api/posts                 | create          | creates a post                                            |
| `PATCH`    | /api/posts/:id             | update          | edit a post                                               |
| `DELETE`   | /api/posts/:id             | destroy         | remove a post                                             |

## likes
| **method** | **path**         | **action** | **details**                                               |
| ---------- | ----------       | ---------- | --------------------------------------------------------- |
| `POST`     | /api/likes       | create     | like a post                                               |
| `DELETE`   | /api/likes/:id   | destroy    | unlike a post                                             |

**Note:** likes does not include a `GET` route beacuse we will have these routes render the `api/posts/show.json.jbuilder` view

## followers
| **method** | **path**           | **action** | **details**                                               |
| ---------- | ------------------ | ---------- | --------------------------------------------------------- |
| `POST`     | /api/followers     | create     | follow a user                                             |
| `DELETE`   | /api/followers/:id | destroy    | unfollow a user                                           |

**Note:** likes does not include a `GET` route beacuse we will have these routes render the `api/posts/show.json.jbuilder` view

# Frontend Routes
+ / - splash page
+ /login
+ /signup
+ /dashboard - includes feed, basically homepage
+ /blog/:username - user profile
