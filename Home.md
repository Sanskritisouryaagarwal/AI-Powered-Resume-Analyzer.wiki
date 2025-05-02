# 📚 Welcome to the AI-Powered Resume Analyzer Wiki!

This wiki provides a comprehensive guide to the **AI-Powered Resume Analyzer**, an innovative tool built using **Google Generative AI (Gemini)** to simulate the expertise of an HR professional. The application helps users evaluate their resumes, identify skill gaps, match their qualifications with specific job descriptions, and receive personalized recommendations for career advancement.

Whether you're a developer seeking hands-on experience in integrating AI models into full-stack apps or a job seeker aiming to refine your resume, this wiki outlines everything you need to know about the project.
![Untitled design (3)](https://github.com/user-attachments/assets/57970221-e6b0-4d96-9b11-49e81bb79db3)


---

## 🚀 Project Roadmap
| Phase  | Description                                                                                      |
|--------|--------------------------------------------------------------------------------------------------|
| ✅ v1.0 | Core functionality: resume parsing, general resume analysis, job description matching           |
| 🚧 v1.1 | Enhanced output visualization, downloadable reports, cloud deployment, UI improvements          |
| 🔮 v2.0 | Advanced analytics dashboard, recruiter tools, interview Q&A generator, real-time chat assistant|

Each roadmap milestone is designed to gradually enhance user experience and extend the capabilities of the platform to cater to wider audiences, including hiring professionals.

---

## 📈 Current Status
As of now, version 1.0 is fully functional for local use. Users can upload resumes in PDF format, analyze them using AI, and compare them with job descriptions to receive:
- Skill highlights
- Strengths & weaknesses
- Improvement recommendations
- Compatibility match score

The project is actively maintained, and the development of v1.1 is underway.

---

## 🧩 Key Components & Architecture
The platform is structured into modular components that allow clean scalability and testing:

### 🧠 Resume Analysis Engine
- Uses **pdfplumber** to extract structured data from PDF resumes.
- Falls back on **pytesseract** for OCR if direct extraction fails.
- Cleans, tokenizes, and formats resume content.

### 🤖 AI Feedback Module
- Sends parsed data to **Google Gemini AI**.
- Processes and summarizes content.
- Returns feedback including skill gaps, recommended learning paths, and a one-line resume summary.

### 📊 Resume Matching System
- Compares extracted resume data with a provided job description.
- Identifies missing keywords and technical proficiencies.
- Calculates a compatibility score as a percentage.
![Untitled design (4)](https://github.com/user-attachments/assets/7a477329-c9ce-4cea-8bfd-bdfbc6b793b4)


### 💻 Streamlit Frontend
- Provides an intuitive UI for uploading resumes and inputting job descriptions.
- Displays parsed content and AI-generated feedback in an organized format.

### 🔒 Environment Configuration
- Uses a `.env` file to securely store API keys and sensitive variables.

---

## 📂 Repository Highlights
Here's a breakdown of the most important directories and files:

```
📦 AI-Resume-Analyzer
├── 📁 app/                   # Streamlit-based UI components
├── 📁 lib/                   # Business logic and AI integration
│   ├── parse_resume.py      # Handles PDF extraction logic
│   └── generate_feedback.py # Handles Gemini prompts and output
├── 📁 config/                # Environment and config management
├── 📁 assets/                # Logo, visual assets, sample resumes
├── 📄 .env.template          # Example environment variable file
├── 📄 README.md              # Project overview
├── 📄 requirements.txt       # Required dependencies
└── 📄 main.py                # Entry point for launching Streamlit app
```

---

## 🧪 Sample Use Cases
- **For Job Seekers**: Upload your resume and match it against your target job. Instantly receive a detailed breakdown of your readiness.
- **For Career Coaches**: Use the tool to analyze client resumes and recommend learning paths.
- **For Developers**: Learn to integrate AI APIs and deploy user-friendly, real-world AI applications.

---

## 👥 Contribute & Collaborate
We encourage contributions to make this project even better:
- ⭐ Star the repository to support the project
- 🐞 Report bugs or feature requests via GitHub Issues
- 🔧 Submit PRs with new features or UI/UX improvements
- 💬 Join discussions on improving the AI prompting or scaling the backend

### Development Tips
- Ensure your `.env` is correctly configured with your Google Gemini API key.
- Test both PDF and image-based resumes.
- Add new prompt templates in `generate_feedback.py` for expanded feedback types.

---

## 🙋‍♀️ Author
Developed by **Sanskriti Sourya**  
🔗 [LinkedIn](https://www.linkedin.com/in/sanskriti-sourya)  
🐙 [GitHub](https://github.com/sanskriti-sourya)

If you found this project useful or learned something new, feel free to connect and collaborate!

---

## 📚 Additional Resources
- [Google Gemini API Docs](https://ai.google.dev/gemini-api)
- [Streamlit Documentation](https://docs.streamlit.io/)
- [pdfplumber](https://github.com/jsvine/pdfplumber)
- [pytesseract](https://github.com/madmaze/pytesseract)

---

📌 For a complete overview of features, setup instructions, and architecture diagrams, visit the main [README.md](../blob/main/README.md) file in the repository.

Let’s build smarter resumes with AI! 🚀
