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
#### Please not that we only ran one module test for illustration and documentation purposes

# Failing Test

| Method  | Test   |
|---|---|
|![Screenshot (23)](https://user-images.githubusercontent.com/100704268/172935995-9fb63824-e97d-4de3-9ced-1be3685f8799.png)|![Screenshot (23)](https://user-images.githubusercontent.com/100704268/172935882-1124675a-06e7-48d3-a9a6-88398d200463.png)|

# Failing Test Result
![Screenshot (5)](https://user-images.githubusercontent.com/100704268/172937493-a0212a1b-a7f3-4cbf-b634-0ec6852a1e7f.png)

<hr>

| Other Modules that were tested |
|---|
| findAll() : should return an array of user enitities [email] |
| activityStat() : should return an error from activityStat |
| fetchUserStat () : should return user statistics |
| updateProfile() : should return error message from updateProfile |
| activityLog() : should return from activity log |
| activitySchedule() : should return from users activity schedule |

<hr>

# Repository Layer
#### > Path to test specification

![Screenshot (25)](https://user-images.githubusercontent.com/100704268/172942445-fe774182-f756-4dd1-9b6d-8fc8aee1c618.png)

   