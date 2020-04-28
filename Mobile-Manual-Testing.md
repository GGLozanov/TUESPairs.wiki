# **Introduction**
Documentation on manual testing for the mobile module of the TUESPairs project. Includes extensive and updated records on both test cases and developed test plans.
# **Test Cases**
Documented manual test cases. Test cases are written in a special format. The format is as follows:
### **TestCaseID**
1. Test Prerequisites
2. Test Scenario
3. Test Steps
4. Test Data
5. Expected Results

Below are described the currently available test cases for Mobile.

## **TC00**
1. Phone and/or emulator with which to test the app.
2. Check app boot.
3. Load the app by running a release apk, a Gradle task, or through `flutter run`.
4. None.
5. User should have received the Landing Page (Login route) and be prompted to log in to the app.

## **TC01**
1. Phone and/or emulator with which to test the app. Stable Internet connection. Logged out from the app if already authenticated.
2. Register test user (student) to the app.
3. 
   * Execute **[TC00](#TC00)** if not executed prior.
   * Load the app by running a release apk, a Gradle task, or through `flutter run`.
   * Navigate to the Landing Page (Login route).
   * Navigate to the Register Page.
   * Input the test data in the following forms:
       * username
       * e-mail
       * password
       * password confirm
       * GPA
   * Once all forms have been filled, press the `Create account` button.
4. email: `example123456@gmail.com`; password: `example`; GPA: `5.43`.
5. User should have been successfully registered and taken to the Match page

## **TC02**
1. Phone and/or emulator with which to test the app. Stable Internet connection. Logged out from the app if already authenticated.
2. Login test user (student) to the app.
3.
   * Execute **[TC01](#TC01)** if not executed prior.
   * Load the app by running a release apk, a Gradle task, or through `flutter run`.
   * Navigate to the Landing Page (Login route)
   * Input the test data in the following forms:
       * username
       * e-mail
   * Once all forms have been filled, press the `Log in` button.
4. email: `example123456@gmail.com`; password: `example`.
5. User should be successfully authenticated and taken to the Match page

## **TC03**
1. Phone and/or emulator with which to test the app. Stable Internet connection. Logged out from the app if already authenticated.
2. Login default user (student) to the app.
3. 
   * Execute **[TC02](#TC02)** if not executed prior.
   * Load the app by running a release apk, a Gradle task, or through `flutter run`.
   * Navigate to the Landing Page (Login route).
   * Input the test data in the following forms:
       * username
       * e-mail
   * Once all forms have been filled, press the `Log in` button.
4. email: `example123456@gmail.com`; password: `example`.
5. User should be successfully authenticated and taken to the Match page

## **TC04**
1. Phone and/or emulator with which to test the app. Stable Internet connection. Relatively populated user database. Logged in from the app with the test user if not already authenticated.
2. Display users, match with the first one, and clear from match history.
3.
    * Execute **[TC03](#TC03)** if not already done prior.
    * Navigate to Match page and attain the user list.
    * Press the `Match` button on the first user appeared.
    * Navigate to the Settings menu.
    * Press the `Clear Matched` button.
    * Navigate back to the Match page and attain the user list
4. email: `example123456@gmail.com`; password: `example`.
5. Previously matched user should have reappeared in the user list.

## **TC05**
1. Phone and/or emulator with which to test the app. Stable Internet connection. Relatively populated user database. Logged in from the app with the test user if not already authenticated.
2. Display users, skip the first one, and clear from skip history.
3.
    * Execute **[TC03](#TC03)** if not already done prior.
    * Navigate to Match page and attain the user list.
    * Press the `Skip` button on the first user appeared.
    * Navigate to the Settings menu.
    * Press the `Clear Skipped` button.
    * Navigate back to the Match page and attain the user list
4. email: `example123456@gmail.com`; password: `example`.
5. Previously skipped user should have reappeared in the user list.

## **TC06**
1. Phone and/or emulator with which to test the app. Stable Internet connection. Relatively populated user database. Logged in from the app with the test user if not already authenticated.
2. Deletes the test account from authentication and Firestore.
3.
    * Execute **[TC03](#TC03)** if not already done prior.
    * Navigate to Match page and attain the user list.
    * Navigate to the Settings menu.
    * Press the `Delete` button.
    * Navigate back to Login page.
    * Re-enter test user credentials
4. email: `example123456@gmail.com`; password: `example`.
5. User should have been redirected to the Landing page (Login route) and successfully received the message `Invalid login credentials` upon attempted reauthentication.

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
        * Deletion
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
    * **[TC06](#TC06)**
4. All test cases should have passed and the app should have been reset back to its state prior to any testing.