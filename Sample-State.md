```javascript

{
  entities: {
    users: {
      1: {
        id: 1,
        name: "Jon Snow",
        username: "john_snow",
        img_url: "https://cdn.pixabay.com/photo/2016/10/21/14/46/norway-1758183_1280.jpg"
      }
      2: {
        id: 2,
        name: "Jaime Lannister",
        username: "jaime_lannister",
        img_url: "https://cdn.pixabay.com/photo/2016/03/29/21/04/peace-1289363_1280.png"
      },
      3: {
        id: 3,
        name: "Daenerys Targaryen",
        username: "daenerys_targaryen",
        img_url: "https://cdn.pixabay.com/photo/2017/01/13/07/57/dragon-1976596_1280.jpg"
      }
    },
    posts: {
      14: {
        id: 14,
        author_id: 1,
        media_id: 15,
        media_type: 'Text',
        likes: 92,
        // current_user_likes allows us to know whether to post or delete a user's like!
        current_user_likes: false,
        content: {
          title: 'Game of Thrones Season 6 Review',
          body: 'This season was ... '
        }
      },
      21: {
        id: 21,
        author_id: 1,
        media_id: 18,
        media_type: 'Photo',
        likes: 26,
        current_user_likes: true,
        content: {
          url: 'https://media1.popsugar-assets.com/files/thumbor/P4MftQ-gruBhRGAYm2Q0B79SU8w/fit-in/1024x1024/filters:format_auto-!!-:strip_icc-!!-/2017/08/14/822/n/41306527/f085df2d5991ef68557df8.53240938_edit_img_cover_file_17928608_1502735838/i/Dragon-Names-Game-Thrones.jpg',
          caption: 'Drogon is scary!',
        }
      },
      33: {
        id: 33,
        author_id: 2,
        media_id: 58,
        media_type: 'Quote',
        likes: 7,
        current_user_likes: false,
        content: {
          body: "That's what I do. I drink and I know things",
          source: 'Tyrion Lannister'
        }
      },
      64: {
        id: 64,
        author_id: 3,
        media_id: 19,
        media_type: 'Link',
        likes: 84,
        current_user_likes: true,
        content: {
          url: 'https://play.hbogo.com/series/urn:hbo:series:GVU2cggagzYNJjhsJATwo',
          description: 'Watch here!'
        }
      },
      71: {
        id: 71,
        author_id: 3,
        media_id: 29,
        media_type: 'Chat',
        likes: 84,
        current_user_likes: true,
        content: {
          title: 'The Wars to Come',
          body: "TYRION: What is it that you want, exactly? VARYS: Peace. Prosperity. A land where the powerful do not prey on the powerless.TYRION: Where the castles are made of gingerbread and the moats are filled with blackberry wine. The powerful have always preyed on the powerless; that’s how they became powerful in the first place. VARYS: Perhaps. And perhaps we’ve grown so used to horror we assume there’s no other way.",
        }
      }
    },
  ui: {
    loading: true/false
  },
  errors: {
    session: "Incorrect username/password combination", "Password must be at least 6 characters", "Please enter a valid email", "Email is already taken", "Username is already taken"
    post: "Post can't be blank",
  },
  session: {
    currentUser: {
      id: 1,
      name: "Jon Snow",
      username: "jon_snow",
      img_url: "https://cdn.pixabay.com/photo/2016/10/21/14/46/norway-1758183_1280.jpg"
    }
  }
}



```