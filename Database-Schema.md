![DB Diagram](https://github.com/PorkyJames/TheHobbyist/assets/120065147/5cf9aa48-b3e6-4f79-91b7-9061f91481d4)

Tables in dbdiagram.io:

Table users {
  id integer [pk]
  username varchar
  password varchar
  email varchar
  firstName varchar
  lastName varchar
}


Table profiles {
  id integer [pk]
  user_id integer [ref: > users.id]
  name varchar
  mbti varchar
  bio text
}


Table hobbies {
  id integer [pk]
  name varchar
  description text
  location varchar
  created_at timestamp
  updated_at timestamp
}


Table bookmarks {
  id integer [pk]
  user_id integer [ref: > users.id]
  hobby_id integer [ref: > hobbies.id]
  created_at timestamp
}


Table reviews {
  id integer [pk]
  user_id integer [ref: > users.id]
  hobby_id integer [ref: > hobbies.id]
  reviewText text
  starRating integer
  created_at timestamp
  updated_at timestamp
}