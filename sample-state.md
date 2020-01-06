```js
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Abel",
        lastName: "Chiao",
        email: "abelchiao@gmail.com",
        favoriteProjects: [1, 2]
      }
    },
    teams: {
      1: {
        id: 1,
        name: "Engineering",
        memberIds: [1, 2, 3],        
      },
      2: {
        id: 2,
        name: "Marketing",
        memberIds: [1, 4, 5],        
      }
    },
    projects: {
      1: {
        id: 1,
        name: "Design docs",
        sections: [1, 2, 3],
        taskIds: [1, 2, 3, 4]
      },
      2: {
        id: 2,
        name: "Rails setup"
      }
    },
    sections: {
      1: {
        id: 1,
        title: "Upcoming",
        taskIds: [3, 4]
      },
      2: {
        id: 2,
        title: "In progress"
        taskIds: [2]
      },
      3: {
        id: 3,
        title: "Complete",
        taskIds: [1]
      }
    },
    tasks: {
      1:  {
        id: 1,
        assigneeId: 1,
        description: "Finish schema wiki page",
        deadline: ,
        completionStatus: true
      }, 
      2: {
        id: 2,
        assigneeId: 1,
        description: "Create sample state wiki page",
        deadline: ,
        completionStatus: false
      },
      3: {
        id: 3,
        assigneeId: 1,
        description: "Create MVP list wiki page",
        deadline: ,
        completionStatus: false
      },
      4: {
        id: 4,
        assigneeId: 1,
        description: "Create frontend/backend routes wiki pages",
        deadline: ,
        completionStatus: false
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    projectCreation: ["Project title cannot be blank"]
  },
  session: {
    currentUserId: 1
  }
}