```javascript
entities: {
 organizations: {
  id: 1,
  name: The World Bank,
 }
 teams: {
  id: 1,
  name: Communications
  description: "Central Communications Division. Look here for general content 
               and press release approvals. If you need help with the initial 
               draft of a contract please reach out to the Legal team.",
  organizationId: 1,
 }
 users: {
  1: {
      id: 1,
      email: dany@dany.com,
      username: dany23,
      firstName: Daniel,
      lastName: Ramirez,
  }
  2: {
      id: 1,
      email: clare@dany.com,
      username: clare34,
      firstName: Clare,
      lastName: Donohue-Meyer,
  }
 }
  tasks: {
  1: {
      id: 1,
      description: "Develop updated on-boarding resources for new hires",
      assigneeId: 1,
      authorId: 2,
      priority: medium,
      status: started,
      dueDate: 8:00am 10/11/2020,
      parentTaskId: null,
      projectId: 1,
  }
  2: {
      id: 2,
      description: "Draft HR Information packet",
      assigneeId: 1,
      authorId: 2,
      priority: medium,
      status: started,
      dueDate: 8:00am 10/1/2020,
      parentTaskId: 1,
      projectId: 1,
  }
 projects: {
  1: {
   id: 1,
   name: "Publish new versions of all company handbooks",
  }
 }
 
}
```
