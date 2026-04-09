# Calculator Project Requirements

## Project Overview
A web-based calculator application built with Python (Flask) that runs locally in the browser with a modern, clean UI.

## Tech Stack
| Component   | Technology         |
|-------------|--------------------|
| Backend     | Python 3, Flask    |
| Frontend    | HTML5, CSS3, JavaScript |
| Hosting     | Localhost (127.0.0.1:5000) |

## Features
- **Basic Arithmetic**: Addition, Subtraction, Multiplication, Division
- **Additional Operations**: Percentage, Sign toggle (+/-)
- **Decimal Support**: Floating-point calculations
- **Clear / All Clear**: Reset current input or full expression
- **Keyboard Support**: Use keyboard for input
- **Responsive UI**: Works on different screen sizes
- **Error Handling**: Division by zero, invalid input

## UI Design
- Dark-themed modern calculator layout
- Grid-based button layout
- Display showing current input and expression history
- Hover and click animations on buttons
- Color-coded buttons (numbers, operators, special keys)

## Project Structure
```
calculator/
├── PROJECT_REQUIREMENTS.md
├── requirements.txt
├── app.py
└── templates/
    └── index.html
```

## How to Run
```bash
pip install -r requirements.txt
python app.py
```
Then open **http://127.0.0.1:5000** in your browser.

## Status
- [x] Project requirements defined
- [ ] Backend (Flask app)
- [ ] Frontend (HTML/CSS/JS)
- [ ] Testing
