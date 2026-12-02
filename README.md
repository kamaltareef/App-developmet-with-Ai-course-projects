# App Development with AI: Course Projects

This repository holds all my projects for the course. Each project is in its own folder.

**To the lecturer:** please open the folder of the project you want to check.

## Projects

| Folder | Project | Built with |
|---|---|---|
| [Lab_04](Lab_04/) | Grades app: student list with pass/fail status, average grade, filtering, and grade editing | Flutter |
| [tirgul7_notes_app](tirgul7_notes_app/) | Tutorial 7, notes app: view, add and delete notes stored on a server | Flutter, Python (FastAPI) |

## How to run

You need the [Flutter SDK](https://docs.flutter.dev/get-started/install). The notes app also needs Python.

### Lab_04

```bash
cd Lab_04
flutter pub get
flutter run -d chrome
```

### tirgul7_notes_app

1. Start the server and leave it running:

   ```bash
   cd tirgul7_notes_app/tirgul7/server
   py run.py          # Windows
   python3 run.py     # Mac / WSL
   ```

   The API documentation is at http://127.0.0.1:8000/docs

2. In a second terminal, from the repository root, start the app:

   ```bash
   cd tirgul7_notes_app/notes_app
   flutter pub get
   flutter run -d chrome
   ```
