Training-details-Module

Overview

The Training-details-Module repository is designed to manage and store training-related data for the SmartFootball Pro application. It integrates with Firebase Firestore and Firebase Authentication to provide CRUD operations and track user progress.

 Features

Training Management: Add, update, delete, and retrieve training sessions.

Injury Management: Add, update, delete, and retrieve injury details.

Progress Tracking: Save and stream user training completion progress.

Authentication: Ensures progress is linked to the logged-in user.

🛠️ Technologies Used

Flutter (UI framework)

Firebase Firestore (Database)

Firebase Authentication (User management)

Dart (Programming language)

 Project Structure

models/ → Contains data models like TrainingModel and InjuryModel.

services/ → Includes FirestoreService for database operations.

screens/ → UI screens such as AuthGate.

firebase_options.dart → Firebase configuration.

 Setup Instructions

Clone the repository:

git clone https://github.com/akib-creator/Training-details-Module.git

Navigate into the project folder:

cd Training-details-Module

Install dependencies:

flutter pub get

Configure Firebase:

Add your google-services.json (Android) and GoogleService-Info.plist (iOS).

Update firebase_options.dart with your Firebase project settings.

Run the app:

flutter run

 Contributors

Member 1: Project setup, Firebase integration.

Member 2: Implemented TrainingModel, FirestoreService, and progress tracking.

 License

This project is licensed under the MIT License. See the LICENSE file for details.

 Future Improvements

Add unit tests for FirestoreService.

Implement UI for training progress visualization.

Enhance error handling and validation.
