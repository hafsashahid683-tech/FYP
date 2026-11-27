# CiteSmart Study Companion

## 1. Project Title and Description

**CiteSmart Study Companion** is a web-based learning platform built to help students study more effectively. It brings document-based question answering, quiz generation, learning analytics, and personalized study planning into one application.

The system supports three roles: administrator, teacher, and student. Administrators manage institutional departments and approve teacher accounts. Teachers can upload learning materials, create and publish quizzes, and review quiz results. Students can study from uploaded materials, attempt quizzes, review their performance, identify weak topics, and generate a seven-day study plan.

### Main Features

- User registration and role-based access for administrators, teachers, and students
- Teacher approval workflow
- Upload and process study materials
- Document-based question answering with source-grounded responses
- Automatic multiple-choice question (MCQ) generation from uploaded files
- Manual quiz creation, editing, draft saving, and publishing for teachers
- Quiz attempts, results, and performance summaries
- Course and topic management
- Weak-topic analysis and adaptive seven-day study planning
- Private documents and practice quizzes, with department-based sharing where supported

## 2. Tools, Technologies, and Software

| Tool / Technology | Purpose |
|---|---|
| Python 3.12 | Main programming language |
| Flask | Web application framework |
| SQLite | Local relational database |
| Werkzeug | Flask utilities and password hashing support |
| PyMuPDF | Extracting text from PDF files |
| python-docx | Extracting text from DOCX files |
| python-pptx | Extracting text from PPTX files |
| scikit-learn | Offline text retrieval using `HashingVectorizer` |
| NumPy | Numerical and array operations used by dependencies/features |
| HTML5 and CSS3 | Page structure and responsive interface |
| JavaScript | Client-side interface interactions |
| Visual Studio Code or another code editor | Editing and maintaining the project |
| Google Chrome, Microsoft Edge, Firefox, or another modern browser | Opening the web application |

The exact Python dependencies are listed in `requirements.txt`.

## 3. System Requirements and Prerequisites

### Recommended requirements

- Windows, Linux, or macOS
- **Python 3.12** installed
- pip, which is included with standard Python installations
- A terminal or command prompt
- A modern web browser
- At least 4 GB RAM; 8 GB is recommended
- Free disk space for the source code, Python packages, database, and uploaded documents

An internet connection is needed to install packages the first time. The default document-retrieval backend works offline after installation. The optional semantic-embedding backend may download a model when first used.

SQLite is included with Python, so a separate database server is not normally required.

## 4. Installation and Configuration

First, extract the submitted ZIP file. Open the extracted `smartstudy_professional` folder. This folder contains `app.py`, `requirements.txt`, and the startup scripts.

### Option A — Windows (recommended)

1. Install Python 3.12 if it is not already installed. During installation, enable the option to add Python to PATH if offered.
2. Open the extracted `smartstudy_professional` folder.
3. Double-click `start_windows.bat`, or open Command Prompt in this folder and run:

   ```bat
   start_windows.bat
   ```

4. On the first run, the script creates a virtual environment named `venv` and installs the dependencies from `requirements.txt`.
5. Once setup is complete, Flask starts the application. Keep the terminal window open while using the application.

The Windows script uses the Python launcher command `py -3.12`. If that command is unavailable, verify that Python 3.12 and the Python launcher are installed.

### Option B — Linux or macOS

1. Install Python 3.12 and ensure the `python3.12` command is available.
2. Open a terminal in the extracted `smartstudy_professional` folder.
3. Run:

   ```bash
   chmod +x start_linux_mac.sh
   ./start_linux_mac.sh
   ```

4. On the first run, the script creates a virtual environment and installs the required packages.
5. Keep the terminal open while using the application.

### Manual installation (if needed)

From the `smartstudy_professional` project folder, run the commands for your operating system.

**Windows Command Prompt:**

```bat
py -3.12 -m venv venv
venv\Scripts\activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python app.py
```

**Linux or macOS:**

```bash
python3.12 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python app.py
```

The startup scripts install dependencies only on their first successful setup, using a marker file inside `venv`. If `requirements.txt` changes later, activate the environment and run `python -m pip install -r requirements.txt` manually.

## 5. Dependencies

The project dependencies are recorded in `requirements.txt`:

- Flask
- Werkzeug
- PyMuPDF
- python-docx
- python-pptx
- scikit-learn
- NumPy

To install or reinstall them manually inside the activated virtual environment, run:

```bash
python -m pip install -r requirements.txt
```

To check the installed packages, run:

```bash
python -m pip list
```

### Supported upload formats

The application accepts these document formats:

- PDF (`.pdf`)
- Word document (`.docx`)
- PowerPoint presentation (`.pptx`)
- Plain text (`.txt`)
- Markdown (`.md`)

The default maximum upload size is **35 MB**. The supported extension list and upload-size setting are configured in `config.py`.

### Optional semantic retrieval backend

The default retrieval backend is designed to work offline and start quickly. For optional semantic embeddings, install the additional package:

```bash
python -m pip install sentence-transformers
```

Then set the environment variable before starting the application:

**Windows Command Prompt:**
```bat
set EMBEDDING_BACKEND=sentence-transformers
python app.py
```

**Linux or macOS:**
```bash
export EMBEDDING_BACKEND=sentence-transformers
python app.py
```

This option is not required for the default application setup.

## 6. Database Setup and Configuration

The application uses **SQLite**, a file-based database. A separate database server, username, or password is not required.

### Database location

The configured database path is:

```text
instance/smartstudy.db
```

The path is defined in `config.py`. The database layer and schema are managed by `services/database.py`.

### Automatic initialization

When `app.py` is run directly, it calls `init_db()` before starting the Flask server. The initialization code creates or upgrades the database schema and inserts the demonstration accounts and sample records when required.

The submitted package includes an `instance/smartstudy.db` database file with demonstration data. Keep this file if you want to retain the supplied records.

### Backing up the database

1. Stop the application with `Ctrl + C` in the terminal.
2. Copy `instance/smartstudy.db` to a safe backup location.
3. Restart the application when ready.

Do not delete or replace the database if you need to preserve existing user accounts, quiz attempts, or other saved records.

### Resetting the demo database

To recreate the initial database and demonstration records, stop the application and back up the existing database first. Then delete `instance/smartstudy.db` and start the application again. The initialization routine will recreate the database.

Only do this when you are comfortable losing data saved in the current database.

## 7. Running the Project

1. Open the `smartstudy_professional` folder.
2. Start the app using `start_windows.bat` on Windows or `./start_linux_mac.sh` on Linux/macOS. Alternatively, activate the virtual environment and run `python app.py`.
3. Wait for the terminal to show that the Flask development server has started.
4. Open a browser and visit:

   **http://127.0.0.1:5000**

5. Log in with a demonstration account below, or register a new account.
6. When finished, return to the terminal and press `Ctrl + C` to stop the server.

### Demonstration accounts

| Role | Email | Password | Account status |
|---|---|---|---|
| Administrator | `admin@smartstudy.local` | `admin123` | Approved |
| Teacher | `teacher@smartstudy.local` | `teacher123` | Approved |
| Teacher | `pending.teacher@smartstudy.local` | `teacher123` | Pending administrator approval |
| Student | `student@smartstudy.local` | `student123` | Approved |

These are demonstration credentials for the included local database. **Change or remove demo credentials and use a strong secret key before any real deployment.** Do not expose the development server publicly with these credentials.

### Basic user workflow

- **Administrator:** manage departments and approve, reject, or suspend user accounts.
- **Teacher:** upload materials, create and publish quizzes, and review student results.
- **Student:** upload private study material, generate practice quizzes, use document Q&A, attempt available quizzes, and view study plans and performance.

Features shown depend on the account role and approval status.

## 8. Project Structure

```text
smartstudy_professional/
├── app.py
├── config.py
├── requirements.txt
├── start_windows.bat
├── start_linux_mac.sh
├── FIXES.md
├── instance/
│   └── smartstudy.db
├── sample_docs/
│   └── computer_networks_notes.txt
├── services/
│   ├── database.py
│   ├── pdf_processor.py
│   ├── planner.py
│   ├── quiz_generator.py
│   └── rag_engine.py
├── static/
│   ├── css/
│   └── js/
├── templates/
├── tests/
│   └── test_workflow.py
├── uploads/
│   └── .gitkeep
└── README.md
```

### Important files

- `app.py` — Flask routes, authentication, permissions, and application workflows
- `config.py` — database path, upload settings, and retrieval configuration
- `requirements.txt` — required Python packages
- `services/database.py` — database schema, initialization, and database operations
- `services/pdf_processor.py` — document text extraction and chunking
- `services/rag_engine.py` — document retrieval and cited question answering
- `services/quiz_generator.py` — automatic MCQ generation
- `services/planner.py` — topic analysis and study-plan generation
- `templates/` — HTML pages
- `static/` — CSS and JavaScript assets
- `instance/smartstudy.db` — SQLite database supplied with the package
- `uploads/` — location for uploaded files at runtime
- `tests/test_workflow.py` — automated workflow tests

## 9. Testing

To run the automated tests, activate the virtual environment and execute:

```bash
python -m unittest discover -s tests -v
```

Run this command from the `smartstudy_professional` project folder.

## 10. Troubleshooting

### Python 3.12 cannot be found

Install Python 3.12 and confirm that the appropriate command works:

- Windows: `py -3.12 --version`
- Linux/macOS: `python3.12 --version`

### A Python package is missing

Activate the project's virtual environment and run:

```bash
python -m pip install -r requirements.txt
```

If the startup script skips installation because the environment's marker file already exists, run the installation command manually.

### The application does not start

- Check the error displayed in the terminal.
- Confirm that you are running commands from the `smartstudy_professional` folder.
- Confirm that the virtual environment is activated and dependencies are installed.
- Check whether another application is already using port `5000`.

### Uploaded documents cannot be processed

Check that the file is in a supported format, does not exceed the configured upload limit, and is accessible to the application.

### Database or saved data issues

Check that the `instance` directory is writable. Back up `instance/smartstudy.db` before attempting any reset.

## 11. Security and Deployment Notes

This package is configured for local development and demonstration. Before deploying it for real users:

- Set a strong, private `SECRET_KEY` through an environment variable.
- Replace the demonstration account passwords.
- Use a production-ready WSGI server and HTTPS.
- Review CSRF protection, rate limiting, email verification, password reset, and upload malware scanning.
- Establish a secure database backup and recovery process.
- Do not commit real credentials, private documents, or sensitive student data to a public repository.

## 12. Conclusion

CiteSmart Study Companion combines study-material processing, document-based question answering, quiz creation and evaluation, performance analysis, and adaptive study planning in one web application. This README explains the project's technologies, prerequisites, installation, dependencies, database configuration, startup procedure, testing, and troubleshooting steps.
