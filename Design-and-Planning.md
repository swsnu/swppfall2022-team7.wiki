# Document Revision History
`Rev. 1.0 2022-10-22 - initial version`

# System Architecture
<img width="1058" alt="스크린샷 2022-10-24 오후 2 26 31" src="https://user-images.githubusercontent.com/3954610/197454243-277f7132-20a7-401b-99e7-4895e0e610af.png">

Description

# Design Details

## Frontend Details

### View
![프레젠테이션2](https://user-images.githubusercontent.com/3954610/195657311-2356bf53-dcdc-464b-affe-a7a48e2eb56f.png)

### Components
Components

### Reducer
Reducer ...

### Action
Action ...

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
