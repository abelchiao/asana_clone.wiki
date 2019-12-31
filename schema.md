# Database Schema

## `users`
column name | data type | details
:--- | :---: | :---
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`first_name` | string | not null
`last_name` |string | not null
`email` | string | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

## `projects`
column name | data type | details
:--- | :---: | :---
`id` | integer | not null, primary key
`name` | string | not null
`owner_id` | integer | not null, indexed, foreign key
`team_id` | integer | not null, indexed, foreign key
`due_date` | date
`description` | text
`created_at` | datetime | not null
`updated_at` | datetime | not null

+ `owner_id` references `users`
+ `team_id` references `teams`

## `project_memberships`
column name | data type | details
:--- | :---: | :---
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`project_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

+ `user_id` references `users`
+ `project_id` references `projects`

## `project_favorites`
column name | data type | details
:--- | :---: | :---
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`project_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

+ `user_id` references `users`
+ `project_id` references `projects`

## `tasks`
column name | data type | details
:--- | :---: | :---
`id` | integer | not null, primary key
`created_at` | datetime | not null
`updated_at` | datetime | not null

## `teams`
column name | data type | details
:--- | :---: | :---
`id` | integer | not null, primary key
`created_at` | datetime | not null
`updated_at` | datetime | not null