# Unit Testing & Integration Testing 
#### This page provides a comprehensive outline of how the Training-Buddy system tests were carried out. 
#### The system was and is still being tested through automated tests such as Continuous Integration and Continuous Deployment tests as well as tests that stress the functionality of the system.

#### The overall code coverage of the system was set up and implemented using Codecov which can be seen on the Training-Buddy system repository.
<hr>

# API Layer
#### > Path to test specification
![Screenshot (19)](https://user-images.githubusercontent.com/100704268/172906922-cddc3828-e36c-40b2-86a9-03e1365ef3e7.png)


# Passing Test 

| Method  | Test   |
|---|---|
| ![Screenshot (21)](https://user-images.githubusercontent.com/100704268/172917480-43f7a0a6-a68a-4e8c-a816-dc7cada7b802.png)|![Screenshot (22)](https://user-images.githubusercontent.com/100704268/172918913-c1b6f3f7-879b-4876-ae11-ebf76a437c97.png)|

### [Testing the signup functionality by passing in the appropriate parameters using jest]

# Passing Test Result 

![Screenshot (24)](https://user-images.githubusercontent.com/100704268/172932139-dd9c7331-510e-48d5-9ac4-a750d9d86b9a.png)

#### [The function above is a unit test of the signup function without its mock implementation. It tests to see if the function is able to create and return a user entity]
#### Please note that we only ran one module test for illustration and documentation purposes

# Failing Test

| Method  | Test   |
|---|---|
|![Screenshot (23)](https://user-images.githubusercontent.com/100704268/172935995-9fb63824-e97d-4de3-9ced-1be3685f8799.png)|![Screenshot (23)](https://user-images.githubusercontent.com/100704268/172935882-1124675a-06e7-48d3-a9a6-88398d200463.png)|

# Failing Test Result
![Screenshot (5)](https://user-images.githubusercontent.com/100704268/172937493-a0212a1b-a7f3-4cbf-b634-0ec6852a1e7f.png)

<hr>

| Modules Unit Tested | Modules Yet To Be Unit Tested 
|---| --- |
| findAll() : should return an array of user enitities [email] | sendRequest() : should allow user to send a request |
| activityStat() : should return an error from activityStat | reject() : should allow user to reject buddy request |
| fetchUserStat () : should return user statistics | accept() : should allow user to accept a buddy request |
| updateProfile() : should return error message from updateProfile | getIncoming() : should return array of incomming buddy requests |
| activityLog() : should return from activity log | getOutGoing() : getOutgoing() : should return array of outgoing buddy requests |
| activitySchedule() : should return from users activity schedule | getScheduleWorkout() : should get users scheduled workouts |
|| getLogs() : should get users activity logs |

<hr>

# Repository Layer
#### > Path to test specification

![Screenshot (25)](https://user-images.githubusercontent.com/100704268/172942445-fe774182-f756-4dd1-9b6d-8fc8aee1c618.png)

# Passing Test 
| Method  | Test   |
|---|---|
|![function](https://user-images.githubusercontent.com/100704268/172950475-ab76e06e-fd89-4359-a7ca-77bcf84fd3bc.png)| ![test](https://user-images.githubusercontent.com/100704268/172950206-ab7c80b3-92fc-41f9-99f5-68426236ba55.png)|

#### [The method finds all users by location, which means it will need to use the userEntity module]

## Importing userEntity for Integration testing

![testMock](https://user-images.githubusercontent.com/100704268/172951817-f1f00fcf-334e-42e2-9534-bc9402acb4a5.png)

# Passing Integration Test

![integrationtest](https://user-images.githubusercontent.com/100704268/172955752-d3c496a8-e4b5-4f10-9763-f5d4a1932eaa.png)

#### [The function above is an integration test of the find all module which uses the userEntity module to get all users by location]
#### Please note that we only ran one module test for illustration and documentation purposes

# Failing Integration Test

![fail](https://user-images.githubusercontent.com/100704268/172959173-15286de8-ea14-478d-b3bd-f80fee4854e6.png)

<hr>

| Modules Integration Tested | Modules Yet To Be Integration Tested 
|---| --- |
| createUser() : should allow user to create profile |  createActivityStatistic() : should allow user to create activity statistic |
| login() : should allow user to login |  getAllActivityStatistics() : should get users all activity statistic |
| userConfig() : should configure a users profile | accept() : should allow user to accept a buddy request |
| updateCellNumber() : should allow user to update cellNumber | getIncoming() : should return array of incomming buddy requests |
| updateDistance() : should allow user to update distance | getOutGoing() : getOutgoing() : should return array of outgoing buddy requests |
| updateEmail() : should allow user to update email | getScheduleWorkout() : should get users scheduled workouts |
| updateLocation() : should allow the user to update location | sendRequest() : should allow user to send a request |
| updateUserName() : should allow user to update location ||
| updateUserSurname() : should allow user to update surname ||
| logActivity() : should allow users to create activity logs ||
| getLogs() : should return user logs ||
| makeConnectionRequest() : should allow user to make connection request ||
| getConnection() : should get users connections ||
| deleteConnection() : should delete users connections ||
| cheduleWorkout() : should allow user scheduleWorkout ||
| getScheduledWorkouts() : should allow user to get schedule workouts ||
| createActivityStatistic() : should return false ||

# Running The Tests
## Unit Test

[Link To Unit Test Video](https://user-images.githubusercontent.com/100704268/172965912-ff7afe81-4460-4b30-b62c-e369cd2cef58.mp4)


![2022-06-10 02-07-58](https://user-images.githubusercontent.com/100704268/172966218-d8069d1a-8343-4e97-a9a1-caaf5aeeb1c8.gif)


## Integration Test

[Link To Integration Test Video](https://user-images.githubusercontent.com/100704268/172966849-566c4b51-216c-4abd-af91-7a9b746e548e.mp4)


![2022-06-10 02-25-23](https://user-images.githubusercontent.com/100704268/172966901-7d94c5c8-0bad-4897-9c44-8edb502ec978.gif)

# Automated Tests 
### Automated tests were set up in the repository using GitHub actions workflows. 
### The tests 
#### - CI/CD : Which is continuous integration and continuous delivery (CI/CD) setup that allows the Training-Buddy repository to automate its build, test - both unit and integration as well as linting to the pipeline.

#### - Code Coverage : Codecov is used to measure the test coverage of the Training-Buddy repository. Codecov provides highly integrated tools to group, merge, archive and compare coverage reports

#### - Deployment : Netlify is used to automate deployment to the pipeline, it is a platform for building and deploying/hosting websites

# CI/CD
#### The CI/CD automated tests were configured to perform integration, unit and lint tests, furthermore, the tests also performed auto building to ensure that quality code gets merged into develop without affecting the pipeline. Meta tests to the PR are also performed to ensure that the Derived team abide to the correct and consistent PR standards. 


![cicd](https://user-images.githubusercontent.com/100704268/172971033-2690b2d4-9d8e-47b0-86c4-785227a055a1.png)

# Test Coverage - Codecov
[Training-Buddy Code Coverage Link](https://app.codecov.io/gh/COS301-SE-2022/Training-Buddy)
#### Codecov manages and monitors all the files in the Training-Buddy repository and measures the test coverage of all the files that are both in the backend and frontend of the system.

![coverage](https://user-images.githubusercontent.com/100704268/172972127-490a36d9-a4b9-41bc-a77d-be570e881bda.png)

# Deployment - Netflify
#### Netlify provides hosting for the Training-Buddy system as the source files are stored in the version control system Git

![Netlify](https://user-images.githubusercontent.com/100704268/172972441-321ff917-d3e6-4b7c-a700-5643c32e21f6.png)

# Testing Documentation
### Below are test documentation and management.

#### - Example of Testing Management was PR [186](https://github.com/COS301-SE-2022/Training-Buddy/pull/186)
#### - Similar Test documentation and management can be found by clicking on the link below
[Test Documentation and Management Link](https://drive.google.com/drive/folders/1CjvJLCue6vM3AKp8N0lwD5_t1aOfeQ6h?usp=sharing)
