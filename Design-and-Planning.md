# Document Revision History
`Rev. 1.0 2022-10-22 - initial version`

# System Architecture
client - Nginx - Front server<br>
               - Gunicorn - Django<br>
               - MySQL server ⇗<br>
(figure 1)

(description blahblah)

# Design Details

## Frontend Details

### View
UI/UX

### Components
Components

### Reducer
Reducer ...

### Action
Action ...

## Backend Details

### ER Diagram
ERD figure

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
