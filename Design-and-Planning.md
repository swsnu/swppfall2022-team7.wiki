# Document Revision History
`Rev. 1.0 2022-10-22 - initial version`

# System Architecture
<img width="1058" alt="스크린샷 2022-10-24 오후 2 38 03" src="https://user-images.githubusercontent.com/3954610/197455322-7cb6e795-4183-4e9f-b29d-94ff77119133.png">

We use AWS EC2 as a server and AWS S3 for storing documents that is uploaded through our service. Nginx http server is used because it is light and fast web server and can be utilized for reverse proxy. To establish our system safe and easy to scale up, building docker images of frontend & backend would be a good option. We use Guincorn to handle simultaneous backend request instead of uWSGI.

# Design Details

## Frontend Details

### View
![프레젠테이션2](https://user-images.githubusercontent.com/3954610/195657311-2356bf53-dcdc-464b-affe-a7a48e2eb56f.png)

### Components
Components

### States
- UserState
  - email, password, phoneNumber, projects: ProjectState[]
- ProjectState
  - name, subject, users: UserState[]
- MeetingState
  - project: ProjectState, meetAt, content
- TaskState
  - name, project: ProjectState, content, assignee: UserState, createdAt, updatedAt, untilAt
- CommentState
  - user: UserState, task: TaskState, content
- ReactionState
  - user: UserState, comment: CommentState, emoji
- DocumentState
  - name, document, createdAt, head: boolean
- DocumentSpaceState
  - name, project: ProjectState, documents: DocumentState[]
- TimeTableState
  - user: UserState, schedule
- NotificationState
  - user: UserState, content, checked: boolean

### Actions
|Slice|Action|Function|
|--|--|--|
|User|signUp(email, name, password)|sign up a new user|
||login(email, password)|login user|
||logout()|logout user|
||editUser(userId)|edit user information|
||deleteUser(userId)|delete user|
|Project|getProject(userId)|get user-involved projects|
||createProject(project: ProjectState)|create new project|
||editProject(projectId)|edit project|
||deleteProject(projectId)|delete project|
|Meeting|getMeeting(projectId)|get meetings under a project|
||createMeeting(meeting: MeetingState)|create new meeting|
||editMeeting(meetingId)|edit meeting|
||deleteMeeting(meetingId)|delete meeting|
|Task|getTask(projectId)|get tasks under a project|
||createTask(task: taskState)|create new task|
||editTask(taskId)|edit task|
||deleteTask(taskId)|delete task|
|Comment|getComment(taskId)|get comments under a task|
||createComment(comment: CommentState)|create new comment|
||editComment(commentId)|edit comment|
||deleteComment(commentId)|delete comment|
|Reaction|getReaction(commentId)|get reactions under a comment|
||createReaction(reaction: ReactionState)|create new reaction|
||editReaction(reactionId)|edit reaction|
||deleteReaction(reactionId)|delete reaction|
|Document|getDocument(documentSpaceId)|get documents under a document space|
||createDocument(document)|create new document|
|DocumentSpace|getDocumentSpace(projectId)|get document spaces under a project|
||createDocumentSpace(documentSpace)|create new document space|
||editDocumentSpace(documentSpaceId)|edit document space|
||deleteDocumentSpace(documentSpaceId)|delete document space|

## Backend Details

### ER Diagram
<img width="791" alt="스크린샷 2022-10-24 오후 1 32 01" src="https://user-images.githubusercontent.com/3954610/197448968-f66f01ea-9f54-4d5d-919c-c3170e2c06a1.png">

ManyToManyField in Django is converted into a NEW entity and two OneToMany relation automatically. Therefore we drew additional entities and relations to get clarity. For scalability, User entity has simple attributes but entities about user profile are connected to User. Although we didn't mark created time on every entity, it will be included because it can be useful to manage database.

### API Spec
|Model|API|GET|POST|PUT|DELETE|
|----|-----|--------|----|------|--------|
|User|     |        |    |      |        |
|Task|     |        |    |      |        |
|Document|     |        |    |      |        |
|Project|     |        |    |      |        |
|Calendar|     |        |    |      |        |

# Implementation Plan

|Page|Tasks|Priority|Time|Sprint|Assignee|Finished|
|----|-----|--------|----|------|--------|--------|
|Log In|     |        |    |      |        |        |
|Log Out|     |        |    |      |        |        |
|Sign Up|     |        |    |      |        |        |
|Profile|     |        |    |      |        |        |
|Main Page|     |        |    |      |        |        |
|Calendar|     |        |    |      |        |        |
|Tasks|     |        |    |      |        |        |
|Documents|     |        |    |      |        |        |

# Testing Plan

## Unit testing

* Frontend : Jest & Enzyme
* Backend  : Default Python Unit Test
* We aim for code coverage to be >80%.
* Every components should be tested.
* Every components will be tested just after it is created.

## Functional Testing

* Frontend : Jest & Enzyme
* Backend  : Default Python Unit Test
* We aim for code coverage to be >80%.
* If needed, we will mock data to emulate database(MySQL) behavior.

## Acceptance & Integration Testing

* We will use Travis CI for integration testing.
