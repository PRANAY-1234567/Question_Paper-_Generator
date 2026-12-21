# AI-Based Question Paper Generator

## Project Overview

The **AI-Based Question Paper Generator** is a web application developed using Python and Flask. It automatically generates question papers based on the selected academic field and the number of questions required.

The application uses **TF-IDF Vectorization and K-Means Clustering** to group questions based on their textual similarity and select questions from different clusters.

Users can register, log in, select their academic field, generate question papers, and download them in PDF format.

## Features

- **User Registration:** Allows new users to create an account.
- **User Login:** Provides secure password verification using password hashing.
- **Field Selection:** Supports multiple academic fields and subjects.
- **Automatic Question Generation:** Generates question papers based on the selected subject.
- **TF-IDF Vectorization:** Converts text-based questions into numerical features.
- **K-Means Clustering:** Groups similar questions into different clusters.
- **Random Question Selection:** Selects questions from different clusters to create a question paper.
- **PDF Download:** Generates and downloads question papers in PDF format.
- **Session Management:** Maintains user login sessions and generated questions.
- **PDF Cleanup:** Removes PDF files older than one hour to manage storage.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| Flask-SQLAlchemy | Database management |
| SQLite | Stores user account details |
| Scikit-learn | Machine learning |
| TF-IDF | Text feature extraction |
| K-Means Clustering | Groups similar questions |
| HTML | Web page structure |
| CSS | Web page styling |
| JavaScript | Frontend interactions |
| Werkzeug | Password hashing and verification |

## Machine Learning Approach

The application uses two main machine learning techniques.

### 1. TF-IDF Vectorization

TF-IDF (Term Frequency-Inverse Document Frequency) converts text-based questions into numerical representations.

It helps identify important words in questions and represents their textual features.

### 2. K-Means Clustering

K-Means is an unsupervised machine learning algorithm used to group similar questions.

The application follows this process:

1. Loads questions from `questions.txt`.
2. Filters questions based on the selected academic field.
3. Converts questions into numerical vectors using TF-IDF.
4. Groups similar questions using K-Means clustering.
5. Randomly selects questions from different clusters.
6. Selects additional questions until the requested count is reached.
7. Generates the final question paper.

## Supported Academic Fields

The application supports the following categories:

| Category | Subjects |
|---|---|
| Engineering & Technology | Computer Science, Information Technology, Electronics and Telecommunication, Electrical, Mechanical, Civil Engineering |
| Core CS & IT Subjects | Data Structures, Operating Systems, DBMS, Computer Networks, OOP, Web Development, Machine Learning, AI, Software Engineering, Cyber Security |
| Science Department | Mathematics, Physics, Chemistry, Statistics, Biotechnology |
| Commerce & Management | Accounting, Finance, Marketing, Business Management, Economics |
| Arts & Humanities | English Literature, History, Political Science, Psychology, Philosophy |

## Project Structure

```text
AI-Question-Paper-Generator/
│
├── app.py
├── questions.txt
│
├── utils/
│   └── pdf_generator.py
│
├── templates/
│   ├── home.html
│   ├── index.html
│   ├── paper.html
│   ├── login.html
│   ├── register.html
│   ├── about.html
│   ├── contact.html
│   └── faq.html
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── instance/
│   └── database.db
│
└── README.md
```

*Note: The structure above is an example based on the application code. Adjust folder names according to your actual project.*

## Installation and Setup

### Step 1: Clone the Repository

```bash
git clone <your-github-repository-url>
```

### Step 2: Navigate to the Project Directory

```bash
cd AI-Question-Paper-Generator
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install flask flask-sqlalchemy scikit-learn werkzeug
```

Install any additional libraries required by your `utils/pdf_generator.py` file.

### Step 5: Run the Application

```bash
python app.py
```

The application will run at:

```text
http://127.0.0.1:5000/
```

## Application Routes

| HTTP Method | Route | Description |
|---|---|---|
| GET | `/` | Displays the home page |
| GET, POST | `/dashboard` | Displays the dashboard and generates question papers |
| GET | `/paper` | Displays the generated question paper |
| GET | `/download` | Downloads the question paper as a PDF |
| GET, POST | `/login` | Handles user login |
| GET, POST | `/register` | Handles user registration |
| GET | `/logout` | Logs out the current user |
| GET | `/about` | Displays the about page |
| GET | `/contact` | Displays the contact page |
| GET | `/faq` | Displays frequently asked questions |

## Database

The application uses SQLite through Flask-SQLAlchemy.

### User Table

| Column | Data Type | Description |
|---|---|---|
| id | Integer | Primary key |
| username | String | Unique username |
| password | String | Hashed password |

User passwords are hashed using Werkzeug's `generate_password_hash()` function and verified using `check_password_hash()`.

## Question Bank Format

Questions are stored in a text file named `questions.txt`.

Each line contains a subject name and its corresponding question, separated by a pipe (`|`).

**Example:**

```text
Python|What are Python data types?
Python|Explain the difference between a list and a tuple.
Database Management System|What is a primary key?
Database Management System|Explain database normalization.
```

The application reads this file and groups questions according to their subject.

## Learning Outcomes

Through this project, I gained practical experience in:

- Developing web applications using Flask.
- Creating user registration and login functionality.
- Working with SQLite and Flask-SQLAlchemy.
- Implementing password hashing and session management.
- Understanding text preprocessing and TF-IDF.
- Applying K-Means clustering for text-based question grouping.
- Generating PDF documents using Python.
- Connecting machine learning functionality with a web application.
- Building backend routes and handling HTTP requests.

## Future Improvements

- Add support for more academic subjects.
- Store questions in a database instead of a text file.
- Allow administrators to add, edit, and delete questions.
- Improve question selection based on difficulty levels.
- Add more advanced question classification techniques.
- Add user-specific question paper history.
- Improve authentication and application security.

---

**Developed by:** Pranay Jadhao


![Screenshot 2025-07-08 124131](https://github.com/user-attachments/assets/c29d8d3f-d584-4021-9ee9-d14425bb3fe4)
![Screenshot 2025-07-08 124055](https://github.com/user-attachments/assets/830f5bf4-8847-44c3-aee4-4f0948d9b652)
![Screenshot 2025-07-08 124021](https://github.com/user-attachments/assets/98d6491a-1926-4250-8717-b58a67eacb96)
