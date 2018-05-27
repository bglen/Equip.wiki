The Backend Server stack looks as follows:

`{mariaDB Database Management} <-> {Go RESTful API Server} <-> (Authenticated Requests) <-> {Platform Specific Client}`

All the platforms, including the mobile app versions, will access the same scalable Go Server to send authenticated requests.

## RESTful API Server for MVP Rollout

The go server source code is located at: `backend_server/main.go`

**Here is a list of endpoint functionality for the API Server:**

* getProjects
* getProject
* createProject
* deleteProject
* getAccounts
* getAccount
* createAccount
* deleteAccount

### Research Articles:


