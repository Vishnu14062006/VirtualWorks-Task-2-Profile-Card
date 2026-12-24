# Profile Card Generator

A simple web application that allows users to create profile cards by entering their name, bio, and profile image URL. Built using Python Flask and JavaScript with input validation and safe text rendering.

## Screenshots

### Valid Profile Card
![Valid Profile](valid-profile.png)

### Invalid Input
![Validation Error](invalid-profile.png)

## Features

- Create profile cards using a name, bio, and image URL.
- Live bio character counter (280 characters).
- Backend validation using Flask.
- Supports HTTPS image URLs only.
- Displays validation error messages.
- Safely displays user input using JavaScript `textContent`.
- Supports special characters and different languages.

## Built With

- Python
- Flask
- HTML
- CSS
- JavaScript
- Fetch API

## Run It on Your Computer

Requirements: Python 3.10 or newer.

### Windows (PowerShell)

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r starter\requirements.txt
.venv\Scripts\python starter\app.py
```

Open http://127.0.0.1:5000 in your browser.

## API

| Method | Path | Description |
|---|---|---|
| POST | `/profile` | Validates profile details and returns profile JSON. |

### Validation Rules

- Name: Required, maximum 60 characters.
- Bio: Required, maximum 280 characters.
- Image URL: Required, maximum 500 characters, HTTPS only.
- Invalid inputs return HTTP 400 with error messages.
- Valid profiles return HTTP 200.

## How I Tested It

Executed the official checker:

```powershell
.venv\Scripts\python check_profile.py
```

**Test Results: 23 passed, 0 failed.**

Tested valid profiles, missing fields, character limits, invalid URLs, special characters, HTML input, and non-JSON requests.

## Project Structure

```text
TASK_2_PROFILE_CARD/
│
├── starter/
│   ├── app.py
│   ├── requirements.txt
│   └── static/
│       ├── index.html
│       ├── app.js
│       └── style.css
│
├── check_profile.py
├── api_contract.md
├── README.md
├── README_template.md
├── avatar_urls.txt
└── test_inputs.json
```

## What I Learned

- Building REST APIs using Flask.
- Validating user input on the backend.
- Connecting frontend and backend using Fetch API.
- Displaying dynamic content using JavaScript.
- Preventing unsafe HTML rendering using `textContent`.

## Credits

Task instructions and starter files provided by VirtualWorks for Full Stack Development Internship practice.