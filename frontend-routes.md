## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + `Header`
    + (main component goes here)

The following routes, defined in `App`, will render components to the right of the `NavBar` and beneath the `Header`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/home`
  + `UpcomingTaskIndex`
    + `UpcomingTaskIndexItem`
  + `FavoriteProjectIndex`
    + `FavoriteProjectIndexItem`
  + `RecentProjectIndex`
    + `RecentProjectIndexItem`
+ `/my_tasks`
  + `MyTaskIndex`
    + `MyTaskIndexItem`
+ `/projects/:projectId/list`
  + `ProjectSectionIndex`
    + `ProjectSectionIndexItem`
      +  `SectionTaskItem`
+ `/tasks/:task_id/edit`
  + `TaskDetailForm`