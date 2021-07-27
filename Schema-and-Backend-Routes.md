# Data Base Schema 

## Table Users 
 | Column name | data type | details | 
 | --- | --- | --- |
 | id | integer | not null, primary key |
 | first-name | varchar(50) | not null |
 | last-name | varchar(50) | not null |
 | user-name | varchar(60) | not null |
 | areasOfInterest | text | nullable |
 | biography | text | not null |
 | email | varchar | not null |
 | hashedPassword | varchar | not null |
 | createdAt | timestamp | not null |
 | updatedAt | timestamp | not null |


## Table Comments 
 | Column name | data type | details | 
 | --- | --- | --- |
 | id | integer | not null, primary key |
 | userId | integer | not null |
 | material_documentationId | integer | not null |
 | comment | text | not null |
 | createdAt | timestamp | not null |
 | updatedAt | timestamp | not null |
  

## Table Subjects 
 | Column name | data type | details | 
 | --- | --- | --- |
 | id | integer | not null, primary key |
 | title | varchar(200) | not null |
 | createdAt | timestamp | not null | 
 | updatedAt | timestamp | not null |


## Table Material_Documentation 
  | Column name | data type | details | 
  | --- | --- | --- |
  | id | integer | not null, primary key |
  | userId | integer | not null |
  | subjectId | integer | not null |
  | title | varchar(250) | not null |
  | synopsis | text | not null |
  | content | text | not null |
  | createdAt | timestamp | not null |
  | updatedAt | timestamp | not null |


## Creating references
### > many-to-one; < one-to-many; - one-to-one

 * Ref: `Comments.userId` > `users.id` 

 * Ref: `Material_Documentation.userId` > `users.id` 

 * Ref: `Material_Documentation.subjectId` > `Subjects.id` 

 * Ref: `Comments.material_documentationId` > `Material_Documentation.id` 


# Backend Routes


## Auth 
* GET /api/users/:id/session
* POST /api/sessions
* DELETE /api/users/:id/session


## Users
* GET /api/users
* GET /api/users/:id
* POST /api/users/ 


## Material
* GET /api/users/material
* GET /api/material
* POST /api/users/material/
* PATCH /api/users/material/:id
* Delete /api/users/material/:id

## Comments
* GET /api/users/material/comments
* GET /api/users/material/comments/:id
* POST /api/material/comments
* DELETE /api/users/material/comments/:id
* PATCH /api/users/material/comments/:id





