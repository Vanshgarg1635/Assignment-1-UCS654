# TOPSIS Implementation - Complete Assignment

This repository contains the complete implementation of the TOPSIS (Technique for Order of Preference by Similarity to Ideal Solution) assignment, including a Python package, command-line tool, and web service.

## 📚 Assignment Overview

TOPSIS is a multi-criteria decision analysis method that helps in identifying the best alternative from a set of alternatives based on multiple criteria. This project implements TOPSIS in three parts:

1. **Python Package** - A command-line tool available on PyPI
2. **Web Frontend** - User-friendly interface for TOPSIS calculations
3. **Web Backend** - API service with email delivery of results

---

## 🔗 Project Links

### Part I & II: Python Package (PyPI)
**Repository:** [https://github.com/Vanshgarg1635/Topsis_python_package]

**PyPI Package:** [https://pypi.org/project/topsis-vansh-102353012/]

A command-line implementation of TOPSIS with comprehensive error handling and input validation.

### Part III: Web Service

**Frontend Repository:** [https://github.com/Vanshgarg1635/Topsis_webService_frontend]

**Backend Repository:** [https://github.com/Vanshgarg1635/Topsis_webService_backend]

**Live Demo:** [https://topsis-web-service-frontend.vercel.app/]

---

## 📦 Installation & Usage

### Command Line Tool (PyPI Package)

#### Installation
```bash
pip install topsis-vansh-102353012
```

#### Usage
```bash
python topsis.py data.csv "1,1,1,2" "+,+,-,+" output-result.csv
```

#### Parameters
- `InputDataFile`: CSV file containing the decision matrix
- `Weights`: Comma-separated weights for each criterion (e.g., "1,1,1,2")
- `Impacts`: Comma-separated impacts (+/-) for each criterion (e.g., "+,+,-,+")
- `OutputResultFileName`: Name of the output CSV file

---

### Web Service

#### Running Locally

**Frontend:**
```bash
cd frontend
npm install
npm start
```

**Backend:**
```bash
cd backend
pip install -r requirements.txt
python app.py
```

#### Features
- Upload CSV files through web interface
- Enter weights and impacts via form
- Receive results via email
- Input validation and error handling
- Responsive design

---

## 📸 Screenshots

### Command Line Interface
<img width="1241" height="414" alt="image" src="https://github.com/user-attachments/assets/223f785f-79eb-4eac-9c29-a88f3ed29b6d" />

*Screenshot showing successful TOPSIS execution via command line*

### Web Interface - Upload Page
<img width="721" height="876" alt="image" src="https://github.com/user-attachments/assets/d4a69b05-195b-4ca1-b441-4392e23e6bf4" />

*User interface for uploading CSV and entering parameters*

### Email Delivery
![WhatsApp Image 2026-01-20 at 15 14 36](https://github.com/user-attachments/assets/2f6ee139-943b-4021-8b70-89efb5ad1e54)

*Result file delivered to user's email*

---

## ✅ Features Implemented

### Part I & II - Python Package
- ✅ Command-line program implementation
- ✅ Input validation (file existence, parameter count, data types)
- ✅ Error handling (file not found, non-numeric values)
- ✅ Minimum 3 columns validation
- ✅ Weights and impacts count matching
- ✅ Impact validation (+/- only)
- ✅ Comma-separated input parsing
- ✅ Published to PyPI
- ✅ Comprehensive documentation

### Part III - Web Service
- ✅ File upload functionality
- ✅ Weights and impacts input fields
- ✅ Email ID input with validation
- ✅ Result delivery via email
- ✅ Input validation on both frontend and backend
- ✅ Error handling and user feedback
- ✅ Responsive web design

---

## 📊 Input/Output Format

### Input CSV Format
![WhatsApp Image 2026-01-20 at 15 19 06](https://github.com/user-attachments/assets/e1902def-e1a3-448e-8a45-2f36408a0cd8)


### Output CSV Format
![WhatsApp Image 2026-01-20 at 15 21 26](https://github.com/user-attachments/assets/8db8cb0f-f055-4da4-923c-67dff3930d6d)


---

## 🛠️ Technologies Used

### Python Package
- Python 3.x
- Pandas
- NumPy
- Setup tools (for PyPI packaging)

### Web Frontend
- HTML/CSS/JavaScript
- React/Vue/Angular (specify which one you used)
- Bootstrap/Tailwind CSS (if applicable)

### Web Backend
- Python Flask/Django/FastAPI (specify which one)
- SMTP for email delivery
- Pandas for data processing

---

## 📝 Error Handling

The implementation includes comprehensive error handling for:
- Incorrect number of parameters
- File not found exceptions
- Non-numeric values in data columns
- Mismatched weights, impacts, and column counts
- Invalid impact values (not + or -)
- Invalid email format (web service)
- Empty or malformed CSV files

---

## 👨‍💻 Author

**Vansh Garg**
- Roll Number: 102353012
- Email: vanshgarg1635@gmail.com
- GitHub: [https://github.com/Vanshgarg1635]

---

## 📄 License

This project is created as part of an academic assignment.

---


## 📞 Support

For any queries or issues, please open an issue in the respective repository or contact via email.

---
