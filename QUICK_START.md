# 🚀 Quick Start Guide - AI-Powered ATS Resume Application

## Prerequisites
- Python 3.8+
- Node.js 14+
- OpenAI API Key ([Get one here](https://platform.openai.com/api-keys))

## Step-by-Step Setup

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd Applicant-Tracking-System-main
```

### 2. Backend Setup

```bash
# Navigate to server directory
cd server

# Create virtual environment (recommended)
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
cp .env.example .env
# Edit .env and add your OPENAI_API_KEY
```

### 3. Frontend Setup

```bash
# Navigate to frontend directory (from root)
cd proj-i1

# Install dependencies
npm install
```

### 4. Running the Application

**Terminal 1 - Backend:**
```bash
cd server
python app.py
# Server will run on http://localhost:5000
```

**Terminal 2 - Frontend:**
```bash
cd proj-i1
npm start
# Frontend will run on http://localhost:3000
```

### 5. Access the Application

Open your browser and navigate to:
```
http://localhost:3000
```

## 🎯 Quick Feature Tour

### 1. **Try Basic Resume Analysis**
- Click "Resume Checker" in navigation
- Upload a PDF resume
- Choose "Analyze Without Company" or select a company
- View your ATS score and suggestions

### 2. **Explore AI Features**
- Click "🤖 AI Assistant" in navigation
- Upload your resume
- Try each tab:
  - 💡 AI Suggestions
  - ✨ Improve Resume
  - 🎯 Skill Recommendations
  - 🎤 Interview Prep
  - 🚀 Career Advice
  - 📝 Live Corrections

### 3. **Build a New Resume**
- Click "Build" in navigation
- Choose a template
- Fill in your information
- Download as PDF

## ⚙️ Configuration

### Enable AI Features
1. Get OpenAI API key from: https://platform.openai.com/api-keys
2. Add to `server/.env`:
   ```
   OPENAI_API_KEY=sk-your-key-here
   ```
3. Restart backend server

### Disable AI Features
- AI features gracefully fallback to rule-based suggestions if API key is not configured
- The application will still work without AI

## 🧪 Testing AI Features

### Test AI Suggestions
```bash
# Make sure backend is running
curl -X POST http://localhost:5000/api/ai/status
# Should return: {"ai_enabled": true}
```

### Upload Test Resume
1. Use the sample resume in `test/` directory (if available)
2. Or create a simple test PDF with:
   - Personal info
   - Work experience
   - Skills section
   - Education

## 📱 Supported Browsers
- Chrome (recommended)
- Firefox
- Safari
- Edge

## 🐛 Common Issues

### "AI service not available"
- Check `OPENAI_API_KEY` in `.env`
- Verify API key is valid
- Restart backend server

### "Module not found" errors
- Run `pip install -r requirements.txt` again
- Run `npm install` again
- Check Python and Node versions

### CORS errors
- Ensure backend is running on port 5000
- Check `proxy` setting in `proj-i1/package.json`

### PDF upload fails
- Ensure file is actual PDF (not scanned image)
- Check file size < 2MB
- Try a different PDF

## 🎓 Usage Tips

### For Best Results:
1. Use clear, text-based PDFs
2. Include complete resume information
3. Add job role and company name for better suggestions
4. Review AI suggestions before applying
5. Use multiple AI features together

### Sample Workflow:
1. Upload resume → Get initial ATS score
2. Use AI Suggestions → Identify improvements
3. Apply Live Corrections → Fix specific sections
4. Use Improve Resume → Get enhanced version
5. Get Skill Recommendations → Add missing skills
6. Generate Interview Questions → Prepare for interviews
7. Re-analyze → Verify improvements

## 🆘 Need Help?

1. Check `AI_FEATURES_README.md` for detailed documentation
2. Review browser console for errors (F12)
3. Check backend terminal for server errors
4. Verify `.env` configuration

## 🎉 Next Steps

After setup:
1. ✅ Analyze your resume
2. ✅ Try AI improvements
3. ✅ Prepare for interviews
4. ✅ Build an optimized resume
5. ✅ Apply for jobs with confidence!

---

**Happy Resume Building! 🚀**
