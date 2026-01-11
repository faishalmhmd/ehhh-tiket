### BE (1)
A simple **User & Posts** system.
- 1 User Bisa Banyak Post

### User
- id
- name
- email
- status (`active` / `inactive`)

### Post
- id
- user_id
- title
- content
- status (`draft` / `published`)

Relationship:
- User 1 To Post N

### API Endpoints

### User
- GET `/users`
- POST `/users`
- DELETE `/users/{id}`

### Post
- GET `/users/{id}/posts`
- POST `/users/{id}/posts`
- PUT `/posts/{id}`
- DELETE `/posts/{id}`

### Business Rules

Rules BE

1. User inActive tidak bisa post
2. Post Hanya bisa 5 / orang
4. Only the post owner can update the post
5. Status Published tidak bisa deleted

### FE (2)
Modular For FE:
src/
- components/
- composables/
- services/
- business/
- logic/
- interfaces/
- config/


### Deploy (3)
Buat Dummy CI/CD pake github actions


### Commit
pake commit message
https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716