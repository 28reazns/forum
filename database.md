// Use DBML to define your database structure
// Docs: https://dbml.dbdiagram.io/docs

Table users {
  id integer [increment, primary key]
  username varchar(50) [unique]
  role roles
  email varchar(125) [unique]
  ip varchar(20)
  created_at timestamp
}

Table posts {
  id integer [increment, primary key]
  user_id integer 
  thread_id integer
  title varchar(50)
  body text [note: 'Content of the post']
  created_at timestamp
}

Table threads {
  id integer [increment, primary key]
  name varchar(50)
  category integer
  description varchar(255)
  locked boolean
  created_at timestamp
}

Table categories {
  id integer [increment, primary key]
  name varchar(50)
  created_at timestamp
}

Table polls {
  id integer [increment, primary key] 
  post_id integer
  title varchar(50)
  options text [note: 'Poll options separated by commas']
  created_at timestamp
}

Table pollVotes {
  id integer [increment, primary key]
  poll_id integer
  idOption integer
  user_id integer [unique]
  date timestamp
  ip varchar(20) [unique]
}

enum roles{
  user [note: 'Normal user']
  mod
  admin
}

Ref: users.id < posts.user_id
Ref: threads.id < posts.thread_id
Ref: categories.id < threads.category
Ref: posts.id < polls.post_id
Ref: polls.id < pollVotes.poll_id
Ref: users.id < pollVotes.user_id
Ref: users.ip < pollVotes.ip
