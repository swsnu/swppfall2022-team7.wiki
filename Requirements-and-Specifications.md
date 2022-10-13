# Team 7 : SPRINT
## Document Revision History
<code>
Rev. 1.0 2022-10-12 - initial version
</code>

## Backgrounds
<img src="https://user-images.githubusercontent.com/3954610/195656822-658f17f9-ea67-48d2-bc65-4d620c506724.png"  width="800" height="500"/>


Group projects have always been a part of educational system for the purpose of enhancing
students’ collaboration abilities and social communication skills. However, tasks of such form are
infamous for their unique pressure deriving from unpredictable situations that do not exist in
individual assignments.

Diving into a specific scope, the absence of leadership and structure triggers most of the
problems regarding group tasks in universities. Temporarily constructed project teams are often
ambiguous in terms of shape and purpose, leaving the students in a position with almost no
motivation to participate actively.

Such conditions easily allow free riders and induce passive attitudes of participants, which inhibit
the efficient progress of team projects. Core decisions such as dividing and combining sub-tasks,
fixing schedules for meetings are often made lazily in horizontal form or carried on by few
enthusiastic students. These students receive heavy burden compared to other teammates but are
rarely compensated for their sacrifice, again discouraging voluntary leadership in group tasks.

## Project Abstract
**SPRINT (Special Platform for Robust Integration in Novice Team)**

This proposal offers the usage of collaboration tools as a solution for the problems stated above.
Most university group tasks are done casually through private messengers, diluting the
significance of the project and its identity as an official ‘work.’

In this perspective, simply the presence of a collaboration tool can already help a team by
separating the task with external environment and setting up a formal field. Further on, if the
tool can provide clear specifications of the project along with a quantitative analysis of each
member’s contribution, the hurdle of free-riding can be drastically raised compared to the original
culture. The explicit setting of task structures, deadlines, and obligations along with peer review
functionalities will easily provide healthy pressure to the whole team.

The requirements are well-satisfied by various collaboration tools already presented in the market.
However, most tools come along with a steep learning curve and are suitable for large-scale
corporations and sophisticated long-term projects. 

sprint는 위에서 지적한 문제들을 해결하기 위해 고안된 협업 도구이다. 대학생들의 조별 과제를 위한 공적인 공간을 마련해줌으로써 학생들이 성공적으로 조별 과제를 마칠 수 있도록 도와준다.

대학생은 전문적인 회사와는 달리 협업 툴을 익히기 위해 많은 시간을 투자할 수 없다. 그래서 sprint는 Trello, Jira, Notion 등과 비슷하면서도 훨씬 사용하기 쉽게 설계되었다. 또한, 한 학기(3개월)이라는 짧은 시간만 함께 하는 조별 과제 특성 상 그 어떤 툴보다도 쉬운 팀 형성과 해체 기능을 지원한다.

Sprint에서 생성된 프로젝트 내부에서는 자신에게 할당된 태스크를 관리하고 편집할 수 있으며 태스크에 해당하는 문서를 서버에 업로드할 수 있다. 문서의 버전을 시간대별로 저장, 관리할 수 있으며 후에 문제가 발생했을 경우 이전 버전으로의 롤백도 자유롭다.

조별 과제의 가장 큰 문제는 무임승차자가 발생할 수 있다는 점이다. sprint는 이 문제를 해결하기 위해 무작위 역할 배정과 자동 기여도 측정 기능을 제공한다. 기여도 측정을 통해 조원들은 자신의 기여도를 실시간으로 확인할 수 있고 이를 통해 과제의 현재 상태를 진단할 수 있고 동기부여를 얻을 수 있다.
sprint가 조별과제의 늪에서 허덕이는 대학생들에게 한줄기 빛이 되기를 바란다.


## Customer
SPRINT targets university students facing various forms of group tasks. It supports effortless construction and dissolution of small-scale teams.

* Small-scale group task participants in demand of collaboration tools
* Students willing to distinguish private messenger with formal workspace
* Students in need of peer review system after group tasks
* Students craving for a collaboration tool of shallow learning curve

## Competitive Landscape
|Team<br>Formation|Task<br>Management|Communication|Schedule<br>Management|Document|Contribution<br>Check|Contribution<br>Analysis|Easy<br>Construction<br>&<br>Dissolution|Light Version for<br>Sprint Team|Cost<br>Free|Random Role<br>Assignment|
|---|---|---|---|---|---|---|---|---|---|---|
|Slack|O|X|O|X|X|X|X|X|X|X|X|
|Notion|O|O|X|O|O|X|X|X|X|X|X|
|Flow|O|O|O|O|O|X|X|X|X|X|X|
|Jira|O|O|O|O|O|X|X|X|X|X|X|
|**Sprint**|O|O|O|O|O|O|O|O|O|O|O|

**SPRINT has 5 UNIQUE features**
1. **Quantitative Contritution Analysis**<br>
Various stats and data are presented for the assessment of each student’s contribution to the project. E.g., each student's share in tasks, uploaded file, etc.

2. **Document Version Control**<br>
A version control system for general documents will help manage the flow and progress of tasks.

3. **Random Role Assignment**<br>
Random role assignment feature can accelerate the project by eradicating the tedious process of choosing leaders and sub-task owners.

4. **Simple Team Construction & Dissolution**<br>
Projects and teams should be easily opened and closed without complex steps, making the tool suitable for short-term temporary group tasks.

5. **Intuitive Interface**<br>
Students should be able to easily handle the system without intensive practice or elaborate tutorials.


## User Interface Requirements
![프레젠테이션2](https://user-images.githubusercontent.com/3954610/195657311-2356bf53-dcdc-464b-affe-a7a48e2eb56f.png)


## User Story
|#|Story|Done or not|
|---|---|---|
|1|Sign Up| |
|2|Create Project| |
|3|Profile| |
|4|Schedule Project Meeting| |
|5|Create Team Work| |
|6|Create Tasks| |
|7|Check Own Task Lists| |
|8|Complete Task| |
|9|Project Document| |
|10|Management<br>Version of Document| |
|11|Check Project Calendar| |
|12|Dissolve Project| |

### 1. Sign Up
**Feature**: User sign up.

**Actors**: A potential user willing to sign up.

**Precondition**: No preconditions required.

**Trigger**: The user clicks on the “Sign up” button.

**Scenario**:

1. The user is routed to the signup page.
2. The user fills in his or her name, email, and password information.
3. The user finishes the signup by clicking the “Sign up” button.

**Exceptions**: The user does not fill out all fields for valid sign up.

**Acceptance Test**: Given that the user fills out all the required fields and clicks the “Sign up” button, the user should see the message “Sign up complete, Please log in with your account.”.

### 2. Compose Project
**Feature**: Compose project.

**Actors**: User who wants to compose new project.

**Precondition**: User who has an account.

**Trigger**: User clicks "New Project" button in Main page.

**Scenario**:

1. User clicks “New Project” button.
2. User goes to Compose Project Page.
3. User puts the project name on the top of the page.
4. User puts the subject name.
5. User adds the team member's email. (the member's do not need to have an account.)
6. User clicks the "Compose" button.

**Exceptions**:

* The User does not put the project name or subject name.
* The User put none of a team member.

**Acceptance Test**:

* Given the user puts the proper project and subject name, also adds at least one team member.
* When the user clicks the "Compose" button.
* Then the user go back to main page and get an alert "The invitation mail has been successfully sent to the team members.".

### 3. Profile
**Feature**: Edit profile

**Actors**: User who wants to edit the profile

**Precondition**: User who has an account.

**Trigger**: User clicks "Profile Edit" button in My page.

**Scenario**:

1. User clicks “Profile Edit” button.
2. User goes to Profile Edit Page.
3. User puts the phone number.
4. User puts the time table.
5. User puts the profile image.
6. User clicks the "confirm" button.

**Exceptions**:

* The phone number does not match to the proper format.
* User puts too big size of image to save.

**Acceptance Test**:

* Given the user puts the proper phone number, timetable, profile image(these can be null).
* When the user clicks the "confirm" button.
* Then the user go back to profile page, get an alert message "Profile is edited successfully." and check the change that he or she made.

### 4. Schedule Project Meeting
**Feature:** Schedule project meeting.

**Actors:** Project members(including head).

**Precondition:** Every members in project should be registered users, certain project has to exist, member who wants to schedule meeting has to be logged in.

**Trigger:** Member clicks "Create Project Meeting" button in "Project Calendar Page".

**Scenario:** 

1. The "Create Project Meeting" page displays a new calendar that shows schedules already existing in project.
2. User can select certain day in calendar to make an meeting schedule.
3. When a day is selected, user can find time table of the day chosen on the left. The time table is based on member's time schedule which each member has given before, so the user can choose starting time and end time of the meeting only among times possible for all members.

**Exceptions:**

* The user does not select start, end time of meeting.
* There may be no time such that holds for all members in project.

**Acceptance Test:**

* Given the user has successfully select meeting's start time and end time.
* When the user clicks on the “Create Project Meeting” button.
* Then the user should go back to "Project Calendar" page which has new meeting schedule of user's team with the pop-up message “Your meeting schedule has been created”.

### 5. Create Team Work
**Feature:** Create team work.

**Actors:** Project members(including head).

**Precondition:** User should have an account and be a member of the team.

**Trigger:** Member clicks "New Work" button in main page of specific project.

**Scenario:** 

1. User clicks "New Work" button.
2. User puts the title of team work.
3. User puts the due-date of the work.
4. User puts the detail work content. They can add any type of guide document. (pdf, hwp, docx, ...)
5. User clicks "confirm" button.

**Exceptions:**

* The user selects the due-date before now.
* The user does not put the title, date or task detail.
* The user attaches the large size of files.

**Acceptance Test:**

* Given the user has proper title, detail and due-date.
* When the user clicks on the “Confirm” button.
* Then the user should go back to main page of the project which has new team work with the alert “New team work has been created”.

### 6. Create Tasks
**Feature**: Creating project task.

**Actors**: A teammate willing to add a project task.

**Precondition**: The user should be part of the project team.

**Trigger**: The user clicks on the “Add Task” button.

**Scenario**
1. The user is routed to the “New task” page.
2. The user fills in the task name, and clicks the “Create Task” button. (More fields?)
3. The user is routed to the task page.

**Exceptions**: The user fills in an invalid task name.

**Acceptance Test**:
* When the user clicks the “Add Task” button, the “New task” page should appear.
* Given that the user fills in a valid task name and clicks the “Create Task” button, the user should be routed to the new task page.

### 7. Check Own Task Lists
**Feature:** Check own task lists.

**Actors:** All users.

**Precondition:** A user should be in more than one project, so that he has more than one task. He should be registered users, and logged in to see own task list.

**Trigger:** User clicks "My task" button in 'project main' page.

**Scenario:**

1. The page displays the list of user's tasks in that project.
2. Each task in lists contains due date, task name and content, wether it is fulfilled or not, etc.
3. User can only check what tasks he has.

**Exceptions:**

* User has no task in that project.

**Acceptance Test:**

* Given user has more than one task in that project.
* When the user clicks on the “My task” button.
* Then the user can see his entire tasks with extra info.

### 8. Complete Task
**Feature:** Complete task.

**Actors:** Users who want to mark down a task as complete one.

**Precondition:** User in Task List Page and there are already some tasks.

**Trigger:** User goes to Task List Page and sees task list.

**Scenario 1-1 : Complete Task**

1. At first, user click the task which he/she wants to change its status.
2. Then, Task Edit Page is shown up.
3. If it is required, user can upload new version of documents(Scenario 1-2, 1-3, 1-4) and change detail of the task or its description.
4. User clicks “Complete Task” button.
5. User goes back to Task List Page and the task is changed to “completed” task.

**Scenario 1-2: Update Document**

1. User is in Task Edit Page.
2. On the right, user can find task document spaces that is already connected to the task.
3. User clicks one of the spaces and upload box is shown up. User can upload new version of document through it.
4. Then HEAD of the document space is now pointing out the file user just uploaded.

**Scenario 1-3: Create New Document Space**

1. User is in Task Edit Page.
2. On the right, user can find task document spaces and “New Document space” button.
3. User clicks the button and Document Space Create Page is shown up.

**Scenario 1-4: Connect Existing Document Space to the Task**

1. User is in Task Edit Page.
2. On the bottom of the page, user can find a list of project document spaces.
3. User drag the space he/she wants to connect and drop it on task document space that is on the right of the page.

**Exceptions:**

* While user1 is changing detail of a task to complete it, user2 can delete or edit the task.
* While user1 is connecting existing document space to the task, user2 can delete the space.

**Acceptance Test:**

* When user clicks “Complete Task” button in Task Edit Page, the task should be changed to “completed” task. 
* When user uploads new version of document, document version management system should update its version status.
* When user clicks “New Document space” button, new project document space should be created to the project.
* When user drag and drop existing document space to the project, the selected document space should be connected to the project.

### 9. Project Document
**Feature:** Project document.

**Actors:** Users who want to see all documents in the project in a page.

**Precondition:** User in Project Main Page. There is already some document in the project.

**Trigger:** User clicks “Team Document” button.

**Scenario**

1. User clicks “Team Document” button.
2. User goes to Document List Page.
3. If user wants to see the version of specific document, he/she can click the document and go to Document Detail Page.

**Exceptions:**

* There can be no documents in the project. We should handle it.
* While user1 click the document to see its detail, user2 can delete the document space.

**Acceptance Test:**

* When user clicks “Team Document” button, all of document spaces in the project should be displayed in Document List Page.
* When user clicks a document in Document List Page, all versions of document should be displayed.

### 10. Management Version of Document
**Feature:** Management Version of Document.

**Actors:** Users who want to change HEAD version of document.

**Precondition:** User in Project Main Page. There is already some document in the project.

**Trigger:** User clicks “Project Document” button.

**Scenario**

1. User clicks “Project Document” button.
2. User goes to Document List Page.
3. User can click the document he/she wants to change its HEAD and go to Document Detail Page that contains versions of the document.
4. User clicks the file that he/she wants to make as HEAD of the document, and then the file becomes the HEAD.

**Exceptions:**

* There can be a document space which has no file.

**Acceptance Test:**

* When user clicks the file that is not HEAD yet, the file and its version should be the HEAD of the document space.

### 11. Check Project Calendar
**Feature**: Check project schedule.

**Actors**: A project member willing to check team schedule.

**Precondition**: The user should be part of the project team.

**Trigger**: The user clicks on the “Project Calendar” button.

**Scenario**:
1. The user is routed to the project calendar page.
2. The user checks the deadlines of all team works and tasks.
3. The user can change the date scale for short-term, long-term views.
4. The user clicks on a certain task to view the task pop-up.
5. The user can move to the task page by clicking the button in the task pop-up.

**Exceptions**: No exceptions possible

**Acceptance Test**:
* When the user clicks on the day, week, month tab, the calendar scale should change to user’s selection.
* When the user clicks on a certain task on the calendar, the corresponding pop-up should appear.
* When the user clicks on the “View more” button in the pop-up, the user should be routed to the corresponding task page.

### 12. Dissolve Project
**Feature:** Dissolve project.

**Actors:** Head of each project, and maybe some members of project.

**Precondition:** A user should be registered user, logged in, in existing project which will be dissolved with authority to dissolve.

**Trigger:** User clicks "Dissolve this project" button in "Project management" page.

**Scenario:** 

1. The page has many buttons including "Dissolve this project" button.
2. Authorized user can dissolve project with clicking "Dissolve this project" button.

**Exceptions:**

* User who isn't authorized for project dissolving clicks this button.

**Acceptance Test:**

* Given user is authorized for dissolving this project.
* When the user clicks on the “Dissolve this project” button.
* Then the project will be deleted in each member's project list and entire data of that project is deleted. The project is dissolved.
