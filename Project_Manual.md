# Flutter Local Storage Project Manual

## 1. Project Overview
This project is a Flutter-based "Notes" application that demonstrates local data storage using the **SQLite** database via the `sqflite` package. The app allows users to perform CRUD (Create, Read, Update, Delete) operations on their notes, and the data persists locally on the device even after the app is closed.

## 2. Dependencies Used
- **`sqflite`**: A Flutter plugin for SQLite, providing full database support.
- **`path_provider`**: Used for locating the correct local directory on the device where the SQLite database file (`notes.db`) should be stored.

## 3. Project Workflow & Architecture

### **A. Database Helper (`lib/database_helper.dart`)**
This component acts as the bridge between the Flutter app and the SQLite database. It is implemented as a Singleton to ensure only one database instance is active at a time.
- **Initialization**: Automatically creates `notes.db` and the `notes` table if they do not exist.
- **Store (Create)**: The `insertNote()` method accepts a `Note` object, serializes it to a Map using `toMap()`, and inserts it into the database.
- **Retrieve (Read)**: The `getNotes()` method queries the `notes` table, orders the results in descending order by ID, and maps the data back into a list of `Note` objects using `Note.fromMap()`.
- **Update**: The `updateNote()` method accepts an edited `Note` object and uses a `where` clause (`id = ?`) to update the specific row.
- **Delete**: The `deleteNote()` method accepts a note ID and deletes the corresponding row.

### **B. Data Model (`lib/note_model.dart`)**
The `Note` class represents a single record. 
- It contains properties: `id` (integer), `title` (string), and `content` (string).
- It includes utility methods `toMap()` and `Note.fromMap()` to effortlessly handle SQLite's requirement for Map-based data structures.

### **C. User Interface (UI)**
The application UI consists of two primary screens:
1. **Home Screen (`lib/screens/home_screen.dart`)**:
   - Fetches notes via `DatabaseHelper.instance.getNotes()` on initialization.
   - Displays notes in a `ListView.builder`.
   - Each note card has a tap action (to edit) and a trailing delete icon.
   - A Floating Action Button (FAB) navigates to the 'Add Note' screen.
2. **Note Detail Screen (`lib/screens/note_detail_screen.dart`)**:
   - Provides a form with `TextFormField` widgets for the title and content.
   - Saves the input by determining context: if `note` is null, it performs an insert (`insertNote`); if it exists, it performs an update (`updateNote`).

## 4. How to Convert this Manual to PDF
Since the assignment requires a PDF submission:
1. Open this `Project_Manual.md` file in an editor like VS Code.
2. Install the **Markdown PDF** extension or use the "Print to PDF" option in your browser by rendering this markdown file.
3. Save the resulting PDF file for submission.

## 5. GitHub Submission Instructions
Your code is ready and locally committed! To upload this to GitHub:
1. Create a new, empty repository on your GitHub account.
2. Copy the URL of your new repository.
3. In your terminal, navigate to this project folder.
4. Run the following commands:
   ```bash
   git remote add origin <YOUR_GITHUB_REPO_URL>
   git branch -M main
   git push -u origin main
   ```
5. Submit your GitHub Repository link and your PDF file generated in Step 4.
