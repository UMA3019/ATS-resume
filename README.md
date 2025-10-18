# ATS - Resume Zenith 🤖✨

## AI-Powered Applicant Tracking System Resume Analyzer & Builder

[![AI Powered](https://img.shields.io/badge/AI-Powered-purple?style=for-the-badge&logo=openai)]()
[![React](https://img.shields.io/badge/React-18.3-blue?style=for-the-badge&logo=react)]()
[![Python](https://img.shields.io/badge/Python-3.8+-green?style=for-the-badge&logo=python)]()
[![Flask](https://img.shields.io/badge/Flask-Latest-black?style=for-the-badge&logo=flask)]()

---

## 🌟 What's New - AI-Powered Features!

This application now includes **comprehensive AI capabilities** that work in two modes:

### 🚀 Mode 1: Smart Rule-Based (Active Now - No Setup Required!)
**All features work immediately without any configuration:**
- ✅ 7 detailed, prioritized resume suggestions
- ✅ Automatic resume improvements (verb optimization)
- ✅ Live grammar and style corrections
- ✅ Role-based skill recommendations
- ✅ 10 comprehensive interview questions
- ✅ Career guidance and tips
- ⚡ **Lightning fast** - instant results
- 🆓 **Completely free** - no API costs
- 🔒 **Privacy-friendly** - no external API calls

### 🤖 Mode 2: GPT-Powered (Optional - Requires OpenAI API Key)
**Enhanced AI features with OpenAI GPT models:**
- ✨ GPT-generated context-aware suggestions
- ✨ Complete resume rewriting with AI
- ✨ Advanced content and style analysis
- ✨ Personalized skill gap analysis
- ✨ Resume-specific interview questions
- ✨ Detailed career roadmap
- ⏱️ Takes 20-30 seconds per request
- 💰 Requires OpenAI API key (free trial available)

**🎯 You can use the app RIGHT NOW in Mode 1! Upgrade to Mode 2 anytime.**

### 🤖 AI Features

| Feature | Description | Icon |
|---------|-------------|------|
| **AI Suggestions** | Intelligent, prioritized recommendations for resume improvement | 💡 |
| **Auto-Improvement** | AI rewrites your resume with stronger language and better formatting | ✨ |
| **Live Corrections** | Real-time grammar, style, and impact suggestions | 📝 |
| **Skill Gap Analysis** | Identify missing skills and get personalized recommendations | 🎯 |
| **Interview Prep** | Generate potential interview questions based on your resume | 🎤 |
| **Career Guidance** | Personalized career path advice and action plans | 🚀 |

---

## 🎯 Core Features

### Resume Analysis
- **ATS Score Calculation** - Get comprehensive scores across multiple dimensions
- **Company-Specific Analysis** - Optimize for specific companies (12 pre-configured)
- **Detailed Scoring Breakdown**:
  - Keyword Matching (40%)
  - Structure & Formatting (20%)
  - Experience & Skills (25%)
  - Grammar & Readability (10%)
  - Contact & Length (5%)

### Resume Builder
- **9 Professional Templates** - Choose from multiple modern designs
- **Real-time Preview** - See changes as you type
- **PDF Export** - Download your resume instantly
- **Drag & Drop Editing** - Intuitive interface

### AI Assistant 🆕
- **Comprehensive Dashboard** - All AI features in one place
- **6 Interactive Tabs** - Easy navigation between AI tools
- **Smart Recommendations** - Context-aware suggestions
- **Download & Copy** - Quick actions for generated content

---

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- Node.js 14+
- OpenAI API Key (for AI features)

### Installation

**1. Backend Setup:**
```bash
cd server
pip install -r requirements.txt
cp .env.example .env
# Add your OPENAI_API_KEY to .env
python app.py
```

**2. Frontend Setup:**
```bash
cd proj-i1
npm install
npm start
```

**3. Access Application:**
```
http://localhost:3000
```

📖 **Detailed Setup**: See [QUICK_START.md](./QUICK_START.md)

---

## 📚 Documentation

- **[Quick Start Guide](./QUICK_START.md)** - Step-by-step setup instructions
- **[AI Features Documentation](./AI_FEATURES_README.md)** - Comprehensive AI feature guide
- **[API Documentation](#)** - Backend API reference (coming soon)

---

## 🛠️ Technology Stack

### Frontend
- **React 18.3** - Modern UI framework
- **React Router** - Navigation
- **Axios** - HTTP client
- **Tailwind CSS** - Styling
- **Material-UI** - Component library

### Backend
- **Python 3.8+** - Server language
- **Flask** - Web framework
- **OpenAI API** - AI capabilities
- **PyPDF2** - PDF processing
- **NLTK** - Natural language processing
- **TextStat** - Readability analysis

### AI/ML
- **OpenAI GPT-3.5-turbo** - Primary AI model
- **LangChain** - AI workflow orchestration
- **Transformers** - NLP models

---

## 📊 Application Architecture

```
Applicant-Tracking-System/
├── server/                    # Backend (Python/Flask)
│   ├── app.py                # Main Flask application
│   ├── ai_service.py         # AI service module 🆕
│   ├── requirements.txt      # Python dependencies
│   └── .env.example          # Environment variables template
│
├── proj-i1/                   # Frontend (React)
│   ├── src/
│   │   ├── components/
│   │   │   ├── AIAssistant.jsx      # AI dashboard 🆕
│   │   │   ├── ResumeChecker.js     # Resume analysis
│   │   │   ├── ResultsPage.jsx      # Results display
│   │   │   ├── ResumePreview*.jsx   # 9 templates
│   │   │   └── ...
│   │   ├── pages/
│   │   │   └── Build.js      # Resume builder
│   │   ├── App.js            # Main app component
│   │   └── index.js          # Entry point
│   └── package.json          # Node dependencies
│
├── AI_FEATURES_README.md      # AI features documentation 🆕
├── QUICK_START.md             # Quick start guide 🆕
└── README.md                  # This file
```

---

## 🎨 Screenshots

### Homepage
Modern landing page with quick access to all features

### Resume Checker
Upload and analyze your resume with detailed ATS scoring

### AI Assistant 🆕
Comprehensive AI-powered dashboard with 6 feature tabs

### Resume Builder
Choose from 9 professional templates and build your resume

---

## 🔗 API Endpoints

### Resume Analysis
- `POST /api/resume/check` - Analyze resume without company
- `POST /api/resume/check-with-company` - Company-specific analysis

### AI Features 🆕
- `POST /api/ai/suggestions` - Get AI suggestions
- `POST /api/ai/improve-resume` - Improve resume with AI
- `POST /api/ai/live-corrections` - Real-time corrections
- `POST /api/ai/skill-recommendations` - Skill gap analysis
- `POST /api/ai/interview-questions` - Generate interview questions
- `POST /api/ai/career-advice` - Career guidance
- `GET /api/ai/status` - Check AI service status

### Health Checks
- `GET /` - Server status
- `GET /health` - Health check

---

## 🏢 Supported Companies

Pre-configured analysis for 12 major companies:
1. CISCO
2. Tech Mahindra
3. ServiceNow
4. SpringRole
5. Capgemini
6. TCL
7. Microsoft
8. Wingify
9. Accenture
10. Cognizant
11. Oracle
12. Wipro

Each with specific:
- Eligibility criteria
- Required skill sets
- Personal skills
- Role packages

---

## 🎯 Usage Guide

### Basic Resume Analysis
1. Navigate to **Resume Checker**
2. Upload your PDF resume
3. Choose analysis type:
   - Without company (general ATS score)
   - With company (company-specific compatibility)
4. View detailed results and suggestions

### AI-Powered Features 🆕
1. Click **🤖 AI Assistant** in navigation
2. Upload your resume
3. Explore features:
   - **AI Suggestions**: Get improvement recommendations
   - **Improve Resume**: Auto-enhance your resume
   - **Skill Recommendations**: Find skill gaps
   - **Interview Prep**: Practice interview questions
   - **Career Advice**: Get career guidance
   - **Live Corrections**: Real-time text improvements

### Build New Resume
1. Go to **Build** section
2. Select a template (1-9)
3. Fill in your information
4. Download as PDF

---

## 🔒 Environment Variables

Create `server/.env` file:
```bash
# Required for AI features
OPENAI_API_KEY=your_openai_api_key_here

# Optional configurations
# OPENAI_MODEL=gpt-4
# PORT=5000
# ALLOWED_ORIGINS=https://your-domain.com
```

---

## 🧪 Testing

### Test AI Service
```bash
curl http://localhost:5000/api/ai/status
```

### Test Resume Analysis
```bash
curl -X POST http://localhost:5000/api/resume/check \
  -F "resume=@your-resume.pdf"
```

---

## 🤝 Contributing

Contributions are welcome! Areas for improvement:
- Additional AI features
- New resume templates
- Enhanced scoring algorithms
- UI/UX improvements
- Documentation
- Bug fixes

---

## 📝 License

MIT License - feel free to use this project for personal or commercial purposes.

---

## 🙏 Acknowledgments

- **OpenAI** - GPT models for AI features
- **React Team** - Amazing frontend framework
- **Flask Community** - Simple yet powerful backend
- **Contributors** - Everyone who helped improve this project

---

## 📞 Support

For issues or questions:
1. Check documentation files
2. Review console logs
3. Verify environment setup
4. Check API configurations

---

## 🗺️ Roadmap

### Completed ✅
- [x] Basic ATS scoring
- [x] Company-specific analysis
- [x] 9 resume templates
- [x] AI suggestions
- [x] AI resume improvement
- [x] Skill recommendations
- [x] Interview question generator
- [x] Career advice
- [x] Live corrections

### Planned 🔜
- [ ] Multi-language support
- [ ] Cover letter AI generator
- [ ] LinkedIn profile optimization
- [ ] Job description matching
- [ ] Salary negotiation tips
- [ ] Portfolio website generator
- [ ] Real-time collaborative editing
- [ ] Mobile app

---

<div align="center">

### Made with ❤️ and 🤖 AI

**Transform your resume from good to great!**

[Get Started](./QUICK_START.md) • [AI Features](./AI_FEATURES_README.md) • [Report Bug](#) • [Request Feature](#)

</div>
