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

### Server code

This is [main.py](tirgul7_notes_app/tirgul7/server/main.py). The delete endpoint added for the exercise is at the end.

```python
# Notes server · Tutorial 7
# Start:    py run.py  (Windows)   ·   python3 run.py  (Mac / WSL)
# Swagger:  http://127.0.0.1:8000/docs

from fastapi import FastAPI, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel

# ---------- The server, and its Swagger page ----------
app = FastAPI(
    title="שרת הפתקים",
    description="שרת לתרגול 7. מחזיק פתקים בזיכרון. כאן אפשר לנסות כל נקודת קצה.",
    version="1.0.0",
    docs_url="/docs",
)

# ---------- Allow an app that runs in Chrome ----------
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"],
)


# ---------- What a note looks like ----------
class NewNote(BaseModel):
    text: str


class Note(BaseModel):
    id: int
    text: str


# ---------- The data (in memory) ----------
notes = [
    Note(id=1, text="לקנות חלב"),
    Note(id=2, text="ללמוד לבוחן"),
]
next_id = 3


# ---------- Endpoints ----------
@app.get("/", tags=["בדיקה"], summary="האם השרת עובד?")
def home():
    return {"message": "השרת עובד!"}


@app.get("/notes", tags=["פתקים"], summary="כל הפתקים")
def get_notes() -> list[Note]:
    return notes


@app.get("/notes/{note_id}", tags=["פתקים"], summary="פתק אחד לפי מספר")
def get_note(note_id: int) -> Note:
    for note in notes:
        if note.id == note_id:
            return note
    raise HTTPException(status_code=404, detail="אין פתק כזה")


@app.post("/notes", status_code=201, tags=["פתקים"], summary="הוספת פתק")
def add_note(new_note: NewNote) -> Note:
    global next_id
    text = new_note.text.strip()
    if text == "":
        raise HTTPException(status_code=400, detail="פתק ריק")
    note = Note(id=next_id, text=text)
    notes.append(note)
    next_id += 1
    return note


# ---------- YOUR TASK (R1): delete a note ----------
# Write a new endpoint here:  @app.delete("/notes/{note_id}")
@app.delete("/notes/{note_id}", status_code=204, tags=["פתקים"], summary="מחיקת פתק")
def delete_note(note_id: int) -> None:
    for note in notes:
        if note.id == note_id:
            notes.remove(note)
            return
    raise HTTPException(status_code=404, detail="אין פתק כזה")

```
