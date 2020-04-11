# Introduction
Welcome to the TUESPairs Developer Documentation, the succinctly written summary for setting up your developer environment.
# Platforms
1. **Flutter v1.12.13+hotfix.7** - Google framework for the development of Native mobile apps (the Mobile side of the project) using the Dart programming language
2. **Android toolchain** - otherwise known as the **Android SDK**, this needs to be up to v29.0.2
3. **ReactJS v16.13.0** - Facebook framework for the development of WEB applications with precedence for User Interface (the WEB side of the project) using JSX
# Tools
1. **OS (Operating System)** - any Linux distribution with support for the necessary tools is enough. Windows 10 is recommended for Windows users.
2. **IDE** - **only** choices present are VS Code (v1.42.1) and Android Studio+IntelliJ (Android Studio - v3.5, IntelliJ - v2019.3). More configuration might be necessary for the former and that's why the latter is recommended. Go to https://flutter.dev/docs/get-started/editor for resources in setting up the IDE
3. **npm (Node Packet Manager)** - utilised in setting up the ReactJS environment. The latest version will do.
# Version Control
* The project utilises Git as a VCS (Version Control System). In order to contribute to the project, the latest version of Git needs to be present in the developer environment and configured for the given contributor. Go to https://kbroman.org/github_tutorial/pages/init.html for resources in setting up the VCS.
* The project employs [**Git Flow**](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) as a branching strategy, wherein new branches created are dictated by whether the main contributors deem the current project facets as **features, hotfixes, or releases**. The **development** branch is used for general-purpose implementation and merging with **feature** branches. **The master branch only contains stable versions of the project and the latest releases**.
# Unit Test Paradigm
Our paradigm for unit testing is centred around parallel development of tests and features. This means that once a developer finishes their implementation of a given method which can be tested, it must fall inside one of the categories of tests in the given app's folder structure and have its own test developed inside the given module's test file. At least one positive and negative scenario must always be tested in important methods and in such capable of throwing exceptions/errors. This change has been enacted as of April, 2020.
# Codebase Location
The codebase for the project is located in a public GitHub repository at https://github.com/katapultman/TUESPairs.
# Database
* The project utilises a **Firebase** (Google-powered server) project as a database server. The project Firebase link is https://console.firebase.google.com/u/0/project/tuespairs/overview, but in order to access it, the developer **must provide a Google e-mail and accept the request to join as an editor to the project**.
* The project implements **Firestore** as a database. Go to https://firebase.google.com/docs/firestore/quickstart for resources on Firestore.
* The project also uses **Firebase Storage** for the cloud storage of static content in the project (i.e. images).
* Database mobile configuration - in order to have access and manipulate the database, the developer **must configure his Flutter project for the TUESPairs database**. The pubspec.yaml file must be configured correctly. Go to https://medium.com/enappd/adding-firebase-to-your-flutter-app-281b8f391b47 for resources on setting up Firebase with Flutter. **The steps about creating a separate Firebase project should be IGNORED and only the synchronization with the TUESPairs database should be looked at**.
* Database WEB configuration - in order to have access and manipulate the database, the develop **must configure his React project for the TUESPairs database**. The package.json file must be configured correctly. Go to https://blog.bitsrc.io/building-a-todo-app-in-react-with-firebase-and-redux-ba3ab53a671b?gi=4f235221a53f for more resources on setting up Firebase with React. **The steps about creating a separate Firebase project should be IGNORED and only the synchronization with the TUESPairs database should be looked at**.
* Firebase project ID - tuespairs
* Package name - com.example.tues_pairs
* **Google services configuration file** - **IMPORTANT**. The code below must be put in a JSON file named `google-services.json` and is **absolutely necessary** for setting up the developer environment. Said file must be put inside the **app-level directory** for the Flutter project. JSON can be found at https://pastebin.com/ZhetGPjM
# Running the App
Configurations for running the app on a developer machine.
## Mobile
The mobile version of the project can be run in Debug mode and/or built for an app. 
* After cloning the repo at a custom directory TUESPairs/Mobile/tues_pairs, the command `flutter run` can be used to build the app in either of these modes. This command can be run in both the Linux shell, the MacOS terminal, and the universal flutter console. The project can also be built in Debug mode by default in the Android Studio manual testing environment.
* Developers can choose either emulators or live devices for testing purposes. For deployment of the app in the Google Play Store or other fields, go to https://flutter.dev/docs/deployment/android.
## React
The WEB version of the project can be installed with the terminal at location TUESPairs/Web/tues_pairs:
### Linux
* `sudo apt-get update`
* `sudo apt-get install nodejs`
* `sudo apt-get install npm`
* `npm install`
* `npm start`
### Mac OS
* `brew install node`
* `npm install`
* `npm start`
### Windows
* Download and install Node JS at https://nodejs.org/en/download/
* `npm install`
* `npm start`
# Configuration files
Necessary files for project-side configuration.
## pubspec.yaml
This is the main configuration file for the Flutter project. The most important aspect are the dependencies (whether they be font or plugin) and should be adjusted in the file accordingly without major alteration. The latest file, in its entirety, can be found at https://github.com/katapultman/TUESPairs/blob/master/Mobile/tues_pairs/pubspec.yaml
## package.json
This is the main configuration file for the React project. It is used to store the metadata associated with the project as well as to store the list of dependency packages. The latest file, in its entirety, can be found at https://github.com/katapultman/TUESPairs/blob/master/Web/tues_pairs/package.json
# Applicable Documentation
The applicable documentation can be found at the GitHub repository's readme or at https://docs.google.com/document/d/17ipDlnhfJqiB2ryWsedkGZfGfbFX7cZgQfFVzhCtTiI/edit?usp=sharing
# Commit Styling
Our commits are styled with three distinct tags:
* [(Major)Update] - used for meaningful additions to the codebase.
* [Hotfix] - used for meaningful bugfixes to the codebase.
* [Misc] - rarely used for when you aren't sure whether your commit falls into the aforementioned categories.
# Useful Links
* Tutorial on Flutter: https://www.youtube.com/watch?v=1ukSR1GRtMU
* Tutorial on Flutter+Firebase: https://www.youtube.com/watch?v=sfA3NWDBPZ4
* Tutorial on React: https://www.youtube.com/watch?v=yZ0f1Apb5CU
(Credit to The Net Ninja YouTube channel for the tutorials)