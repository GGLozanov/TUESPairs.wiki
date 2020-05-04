# **Introduction**
Documentation on manual testing for the web module of the TUESPairs project. Includes extensive and updated records on both test cases and developed test plans.
# **Test Cases**
Documented manual test cases. Test cases are written in a special format. The format is as follows:
### **TestCaseID**
1. Test Prerequisites
2. Test Scenario
3. Test Steps
4. Test Data
5. Expected Results

Below are described the currently available test cases for Web.

## **TC00**
1. Developer environment.
2. Install node dependencies with `npm install`.
3. Start the web application with `npm start`.
4. Navigate to http://localhost:3000/
5. User should have received the Landing Page, blank page that later will contain Logo and button for Sign In.

## **TC01**
1. Set up developer environment & install dependencies. Stable Internet connection. Logged out from the app if already authenticated.
2. Register test user (student) to the app.
3. 
   * Execute **[TC00](#TC00)** if not executed prior.
   * Load the app by going to http://localhost:3000/.
   * Navigate to http://localhost:3000/sign (Click the TUESPairs logo in the navbar).
   * Navigate to the Register Page.
   * Input the test data in the following forms:
       * e-mail
       * password
       * password confirm
   * Once all forms have been filled, press the `Sign Up` button.
4. email: `webexample123456@gmail.com`; password: `webexample`.
5. User should have been successfully authenticated and taken to the User information page.
6. * Input the test data in the following forms:
       * Username
       * Teacher/Student option
       * Tags(Technologies)
   * Once all forms have been filled, press `Submit` button.
7. username: 'webexample123'; Student; GPA: '5.50''
8. User should have been redirected to the Image upload page.
   * Upload an image
   * Click the `upload icon`
   * Click `continue`
9. User should have been successfully registered and taken to the Match Page.

## **TC02**
1. Set up developer environment & install dependencies. Stable Internet connection. Logged out from the app if already authenticated.
2. Login test user (student) to the app.
3.
   * Execute **[TC01](#TC01)** if not executed prior.
   * Load the app by going to http://localhost:3000/.
   * Navigate to http://localhost:3000/sign (Click the TUESPairs logo in the navbar).
   * Input the test data in the following forms:
       * e-mail
       * password
   * Once all forms have been filled, press the `Log in` button.
4. email: `webexample123456@gmail.com`; password: `webexample`.
5. User should be successfully authenticated and taken to the Match page

## **TC03**
1. Set up developer environment & install dependencies. Stable Internet connection. Logged in from the app if not already authenticated. Relatively populated user database.
2. Display users, match with the first one, and clear from match history.
3.
    * Execute **[TC02](#TC02)** if not already done prior.
    * Navigate to Match page and attain the user list.
    * Press the `Match` button on the first user appeared.
    * Navigate to the Profile menu.
    * Click on the `Edit personal info` button.
    * User should be redirected to the Settings Page.
    * Press the `Clear Matched` button.
    * Navigate back to the Match page and attain the user list.
4. email: `example123456@gmail.com`; password: `example`.
5. Previously matched user should have reappeared in the user list.

## **TC04**
1. Set up developer environment & install dependencies. Stable Internet connection. Logged in from the app if not already authenticated. Relatively populated user database.
2. Display users, skip the first one, and clear from skip history.
3.
    * Execute **[TC02](#TC02)** if not already done prior.
    * Navigate to Match page and attain the user list.
    * Press the `Skip` button on the first user appeared.
    * Navigate to the Profile menu.
    * Click on the `Edit personal info` button.
    * User should be redirected to the Settings Page.
    * Press the `Clear Skipped` button.
    * Navigate back to the Match page and attain the user list.
4. email: `example123456@gmail.com`; password: `example`.
5. Previously skipped user should have reappeared in the user list.

## **TC05**
1. Set up developer environment & install dependencies. Stable Internet connection. Logged in from the app if not already authenticated. Relatively populated user database.
2. Deletes the test account from authentication and Firestore.
3.
    * Execute **[TC02](#TC02)** if not already done prior.
    * Navigate to Match page and attain the user list.
    * Navigate to the Profile menu.
    * Click on the `Edit personal info` button.
    * User should be redirected to the Settings Page.
    * Press the `Delete profile` button.
    * User should receive an Alert containing information about the deletion of the profile.
    * Click the `I'm Sure` button.
    * User should be redirected to the Login page.
    * Re-enter test user credentials
4. email: `example123456@gmail.com`; password: `example`.
5. User should have been redirected to the Landing page (Login route) and successfully received the message `There is no user record corresponding to this identifier. The user may have been deleted.` upon attempted re-authentication.

## **!-- More cases to be added --**

# **Test Plans**
Tests plans are logic-bound networks of test cases. This page serves to describe all the different combinations for test cases and their purpose in the app's field of manual testing. Test plans also follow a specific format, which is as stated:

### **TestPlanID**
1. Test Plan Name
2. Test Plan Description
3. Linked Test Cases
4. Expected results

## **TP01**
1. General-purpose app test plan.
2. Tests the most important and basic features of the app, including:
    * Authentication
        * Registration
        * Log in
    * Database user collection operations
        * Create
        * Read
        * Update
        * Delete
    * Match functionality
        * Match
        * Skip
    * User deletion
        * Authentication
        * Database
3. Linked test cases:
    * **[TC00](#TC00)**
    * **[TC01](#TC01)**
    * **[TC02](#TC02)**
    * **[TC03](#TC03)**
    * **[TC04](#TC04)**
    * **[TC05](#TC05)**
4. All test cases should have passed and the app should have been reset back to its state prior to any testing.