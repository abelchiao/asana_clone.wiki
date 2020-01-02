# Database Schema

## `users`
column name | data type | details
:--- | :---: | :---
`id` | integer | not null, primary key
`first_name` | string | not null
`last_name` |string | not null
`email` | string | not null, indexed, unique
`pronouns` | string
`role` | string
`department` | string
`description` | text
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
+ index on `[:user_id, :project_id], unique: true`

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
+ index on `[:project_id, :user_id], unique: true`

## `tasks`
column name | data type | details
:--- | :---: | :---
`id` | integer | not null, primary key
`assignee_id` | integer | not null, indexed, foreign key
`due_date` | date
`completion_status` | boolean | not null
`section_id` | integer | not null, indexed, foreign key
`description` | text
`created_at` | datetime | not null
`updated_at` | datetime | not null

+ `assignee_id` references `users`
+ `section_id` references `project_sections`

## `project_sections`
column name | data type | details
:--- | :---: | :---
`id` | integer | not null, primary key
`project_id` | integer | not null, indexed, foreign key
`title` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

+ `project_id` references `projects`

## `subtasks`
column name | data type | details
:--- | :---: | :---
`id` | integer | not null, primary key
`section_id` | integer | not null, indexed, foreign key
`description` | text
`completion_status` | boolean | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

+ `project_id` references `project_sections`

## `comments`
column name | data type | details
:--- | :---: | :---
`id` | integer | not null, primary key
`author_id` | integer | not null, indexed, foreign key
`description` | text | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

`author_id` references `users`

## `teams`
column name | data type | details
:--- | :---: | :---
`id` | integer | not null, primary key
`name` | string | not null, indexed, unique
`description` | text
`created_at` | datetime | not null
`updated_at` | datetime | not null

## `team_memberships`
column name | data type | details
:--- | :---: | :---
`id` | integer | not null, primary key
`team_id` | integer| not null, indexed, foreign key
`user_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

+ `team_id` references `teams`
+ `user_id` references `users`
+ index on `[:team_id, :user_id], unique: true`