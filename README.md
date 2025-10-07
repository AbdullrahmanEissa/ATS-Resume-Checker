# 🎯 ATS Resume Checker

> A smart web application that analyzes your resume and checks its compatibility with Applicant Tracking Systems (ATS)

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0.0-green.svg)](https://flask.palletsprojects.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 📖 About The Project

**ATS Resume Checker** is a web-based tool designed to help job seekers optimize their resumes for Applicant Tracking Systems. The application analyzes uploaded resumes (PDF or DOCX format) and provides a detailed compatibility score along with actionable recommendations for improvement.

Many companies use ATS software to filter resumes before they reach human recruiters. This tool helps you understand how well your resume performs against these automated systems, increasing your chances of landing interviews.

---

## ✨ Key Features

- **Multi-Format Support**: Upload resumes in PDF or DOCX format
- **Instant Analysis**: Get real-time feedback on your resume structure
- **Smart Section Detection**: Automatically identifies key sections (Contact, Experience, Education, Skills)
- **Compatibility Score**: Receive a percentage-based ATS compatibility rating
- **Actionable Insights**: Get specific recommendations to improve your resume
- **Modern UI**: Clean, responsive interface with smooth animations
- **Privacy-Focused**: Files are processed and immediately deleted from the server
- **Drag & Drop**: Easy file upload with drag-and-drop functionality

---

## 🛠️ Tech Stack

### Frontend
- **HTML5**: Semantic markup structure
- **CSS3**: Modern styling with Flexbox/Grid and animations
- **JavaScript (ES6+)**: Dynamic client-side functionality

### Backend
- **Python 3.11+**: Core programming language
- **Flask 3.0.0**: Lightweight web framework
- **Flask-CORS**: Cross-Origin Resource Sharing support

### Libraries & Tools
- **PyPDF2**: PDF text extraction
- **python-docx**: DOCX document processing
- **Gunicorn**: WSGI HTTP Server for production
- **Werkzeug**: File handling and security utilities

---

## 📁 Project Structure

```
ats-resume-checker/
│
├── app.py                      # Flask backend application
├── requirements.txt            # Python dependencies
├── Procfile                    # Render deployment config
├── runtime.txt                 # Python version specification
│
├── templates/
│   └── index.html             # Main HTML template
│
├── static/
│   ├── style.css              # Stylesheet
│   └── script.js              # Client-side JavaScript
│
├── uploads/                   # Temporary file storage (auto-created)
│
└── README.md                  # Project documentation
```

---

## 🚀 Local Setup & Installation

### Prerequisites

- Python 3.11 or higher
- pip (Python package manager)
- Git

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/ats-resume-checker.git
   cd ats-resume-checker
   ```

2. **Create a virtual environment (optional but recommended)**
   ```bash
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**
   ```bash
   python app.py
   ```

5. **Open your browser**
   
   Navigate to: `http://127.0.0.1:5000/`

---

## 🌐 Deployment

### Backend Deployment (Render)

1. **Push your code to GitHub**
   ```bash
   git add .
   git commit -m "Initial commit"
   git push origin main
   ```

2. **Create a new Web Service on [Render](https://render.com)**
   - Connect your GitHub repository
   - Set the following configurations:
     - **Build Command**: `pip install -r requirements.txt`
     - **Start Command**: `gunicorn app:app`
     - **Environment**: Python 3

3. **Deploy and get your live URL**
   
   Example: `https://your-app-name.onrender.com`

### Frontend Deployment Options

#### Option 1: GitHub Pages
1. Create a `docs` folder and move `templates/index.html`, `static/style.css`, and `static/script.js` into it
2. Update file paths in HTML to be relative
3. Enable GitHub Pages in repository settings
4. Update `API_URL` in `script.js` to point to your Render backend

#### Option 2: Netlify
1. Push your code to GitHub
2. Connect repository to [Netlify](https://netlify.com)
3. Configure build settings (publish directory: root or docs)
4. Update `API_URL` in `script.js` with your backend URL

---

## 📸 Screenshots

### Main Interface
<img width="1867" height="909" alt="Capture1 1" src="https://github.com/user-attachments/assets/f5f614e6-71aa-4bbb-a124-4d3750847a74" />


### Analysis Results
<img width="1696" height="909" alt="Capture1 2" src="https://github.com/user-attachments/assets/454e7da0-1cb8-44f9-98f4-16e465192729" />


*Screenshots showcase the clean, modern UI with real-time analysis feedback*

---

## 🔍 How It Works

1. **Upload**: Users upload their resume in PDF or DOCX format
2. **Extraction**: The backend extracts text content from the document
3. **Analysis**: The system checks for:
   - Essential sections (Contact, Experience, Education, Skills)
   - Email and phone number presence
   - Word count and document length
   - Keyword density
4. **Scoring**: A compatibility score (0-100%) is calculated based on ATS best practices
5. **Recommendations**: Specific, actionable advice is provided to improve the resume
6. **Display**: Results are presented with visual indicators and detailed breakdowns

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 Future Enhancements

- [ ] Support for additional file formats (TXT, RTF)
- [ ] Keyword optimization suggestions based on job descriptions
- [ ] Resume template recommendations
- [ ] Export analysis reports as PDF
- [ ] Multi-language support
- [ ] AI-powered content improvement suggestions
- [ ] Resume comparison feature

---

## 🐛 Known Issues

- Free tier on Render may experience cold starts (30-60 seconds initial load)
- Very large files (>16MB) are not supported
- Complex PDF layouts may have text extraction issues

---

## 👨‍💻 Author

**Your Name**
- GitHub: https://github.com/AbdullrahmanEissa/
- LinkedIn: https://www.linkedin.com/in/abdullrahman-eissa/

---

## 📄 License

This project is licensed under the GPL License - see below for details:

```
MIT License

Copyright (c) 2025 AbdullrahmanEissa

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## ⭐ Show Your Support

If this project helped you, please give it a star! It helps others discover the tool.

---

## 📞 Contact

For questions, suggestions, or issues, please open an issue on GitHub or contact me directly.

**Live Demo**: [https://resume-ats-checker-82vc.onrender.com](https://resume-ats-checker-82vc.onrender.com)

---

**Built with ❤️ to help job seekers succeed**
