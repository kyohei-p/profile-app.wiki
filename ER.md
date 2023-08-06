erDiagram

users ||--o{ skills: ""
categories ||--o{ skills:"

users {
  integer user_id PK
  string name
  string email
  string password
  string self_introduction
  blob avatar_image
  datetime created_at
  datetime updated_at
}

categories {
  integer category_id PK
  string name
  datetime created_at
  datetime updated_at
}

skills {
  integer skill_id PK
  string name
  integer skill_level
  datetime created_at
  datetime updated_at
  integer user_id FK
  integer category_id FK
}