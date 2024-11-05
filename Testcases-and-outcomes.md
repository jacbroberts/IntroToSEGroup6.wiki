# Login Feature
## Test Cases
### Test Case 1: Correct username and password
1. create a user with username of testuser and password of testpassword
2. send a post response that contains username of testuser and password of testpassword
3. check for 302 response
4. test login function with username of testuser and password of testpassword
5. check that function returns true

### Test Case 2: correct username, incorrect password
1. create a user with username of testuser and password of testpassword
2. send a post response that contains username of testuser and password of wrongpassword
3. check for 200 response
4. test login function with username of testuser and password of testpassword
5. check that function returns false

### Test Case 3: Correct username, no password
1. create a user with username of testuser and password of testpassword
2. send a post response that contains username of testuser
3. check for 200 response
4. test login function with username of testuser and empty string password
5. check that function returns false

### Test Case 4: no username, with password
1. create a user with username of testuser and password of testpassword
2. send a post response that contains password of testpassword
3. check for 200 response
4. test login function with empty string username and password of testpassword
5. check that function returns false

### Test Case 5: empty post
1. create a user with username of testuser and password of testpassword
2. send a post response with no data
3. check for 200 response
4. test login function with empty string username and empty string password
5. check that function returns false

## Test Outcomes
![image](https://github.com/user-attachments/assets/83293ccd-7465-4061-904f-f6cae171a61d)

# Registration Feature
## Test Cases
### Test Case 1: correct username, passwords

### Test Case 2: username already taken

### Test Case 3: password too short

### Test Case 4: make customer profile

### Test Case 5: make seller profile
## Test Outcomes
![image](https://github.com/user-attachments/assets/8b57114c-df37-40c1-babf-d3904e0c6991)

# Search Feature


