Tools/Services
-------------------------

Below mentioned are the tools and services used to develop Food Bank Management System web Application:

* Flutter
* Dart
* Firebase
* HTML
* Bootstrap
* Java

Directions to set up a development environment
--------
Below mentioned are the steps to setup a development environment:


1. Install Flutter SDK: we Begin by downloading the Flutter SDK from the official website. Extract the downloaded file and place the flutter folder in a location where we want to store the SDK.
1. Set Up Flutter Environment Variables: Add the Flutter bin directory to our system's PATH variable. This ensures that we can run Flutter commands from  terminal window.
1. Install Dart SDK: Flutter comes bundled with the Dart SDK.
1. Install IDE: we have chosen an Integrated Development Environment (IDE) for coding as Android Studio.
1. Flutter : Open a terminal and run the command flutter.  
1. Create a New Flutter Project: Use the command "flutter create", to create a new a project called food bank management system.
1. Run Your App: Connect the device and start the emulator/simulator. Run the command flutter run in the project directory. 
1. Start Coding: Open Android studio and start coding with Flutter app using Dart programming language.
1. Explore Documentation and Resources for queries or help.

Directions to run the code for testing
---

1.  Setup Environment: Dart SDK is installed on our system.
1.  Install Dependencies: install Dependencies for Dart.
1.  Clone or Download the Code: the code for the Food Bank Management System written in Dart. we can clone the repository from a version control system like GitHub, or download the code as a ZIP file and extract it to our local machine
1.  Configure Database:

    Initialize Firebase in Dart application. Typically, this involves calling Firebase.initializeApp() in  main Dart file.
    
    **code:**
      
       import 'package:firebase_core/firebase_core.dart';

        void main() async {
        WidgetsFlutterBinding.ensureInitialized();

        await Firebase.initializeApp();

        runApp(MyApp());


6. Environment Variables: Check the required code for any environment variables to be set, such as database connection strings, API keys, or other configurations. Set these variables either in our system environment or in a configuration file provided with the code.

7.  Run the Application


    dart <main_file.dart>

8. Test the Functionality

 * Test various functionalities of the Food Bank Management System, such as adding, updating, or deleting food items, managing inventory, user authentication, etc.
 * Verify that data is being properly stored and retrieved from Firebase Firestore.

8. Debugging and Troubleshooting:
  
* If we encounter any issues, use Firebase Console to monitor database operations and debug any errors that arise.
* Refer to Dart and Firebase documentation, as well as community forums, for troubleshooting assistance.



