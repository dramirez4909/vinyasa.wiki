# Session

`POST api/session`
* Log-in for existing user

`DELETE api/session`
* Log-out for logged-in user

# Projects

`GET api/projects/:projectId`
* Returns project name, description, status, as well as all associated tasks, teams, and tags.

`POST api/projects/create`
* Create a new project

`PATCH api/projects/:projectId/add/:objectType/:objectId`
* Updates existing project with a new association to the record provided in the :objectType and :objectId wildcards. :objectType can be 'tag', 'task', 'team', or 'user'

`PATCH api/projects/:projectId/remove/:objectType/:objectId`
* Updates existing project by removing association to the record provided in the :objectType and :objectId wildcards. :objectType can be 'tag', 'task', 'team', or 'user'. 

# Tags

`GET api/tags/:tagId`
* Returns all projects, tasks, users and resources associated with a specific tag

`POST api/tags/create/:tagType/
* Creates a new tag in the database with the indicated :tagType. tagType can be set to 'team', 'project', or 'task'. 

`POST api/tags/:tagId/add/:objectType/:objectId`
* Creates new tag association in database for the object described in :objectType and :objectId wildcards.

# Teams

`GET api/teams/:teamId`
* Returns all team tasks, projects and team member users.

`POST api/teams/create`
* Creates new team row on teams database table and a new team tag row for adding tags associated with the newly created team.

`PATCH api/teams/:teamId/add/:objectType/:objectId`
* Updates existing team with a new association to the record provided in the :objectType and :objectId wildcards. :objectType can be 'tag', 'task', 'project', or 'user'.

`PATCH api/teams/:teamId/remove/:objectType/:objectId`
* Updates existing project by removing association to the record provided in the :objectType and :objectId wildcards. :objectType can be 'tag', 'task', 'project', or 'user'.


# Tasks

`GET api/tasks/user/:userId`
* Returns all tasks assigned to a specific user

`GET api/tasks/:taskId`
* Returns description, assignee, tags, comments, due-date, priority, subtasks for a specific task

`POST api/tasks/create/comment/:taskId`
* Creates new comment for task provided in the :taskId wildcard

`POST api/tasks/create`
* Creates a new task

`POST api/tasks/:taskId`
* Creates a new subtask associated with a task provided on wildcard :taskId

`POST api/tasks/:taskId/create/:postType/`
* Creates new post associate with task provided in :taskId wildcard. postType can be set to 'question','comment', or 'update'.






