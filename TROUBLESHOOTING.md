# 🔧 TROUBLESHOOTING GUIDE - AI Features

## ❌ Error: "Failed to implement, please try again"

This error means the frontend cannot connect to the backend. Here's how to fix it:

---

## ✅ Quick Fix (5 Steps)

### Step 1: Check Backend is Running

Open a terminal and run:
```bash
cd server
python app.py
```

**Expected output:**
```
 * Running on http://127.0.0.1:5000
 * Running on http://localhost:5000
```

**If you see errors:**
- Missing modules? Run: `pip install -r requirements.txt`
- Port in use? Kill process or change port in app.py

---

### Step 2: Verify Backend is Accessible

Open browser and visit:
```
http://localhost:5000/health
```

**Expected response:**
```json
{
  "status": "healthy",
  "message": "Server is running and NLTK resources are available."
}
```

**If page doesn't load:**
- ❌ Backend is not running
- ❌ Firewall is blocking port 5000
- ❌ Backend crashed (check terminal for errors)

---

### Step 3: Check Frontend is Running

Open another terminal:
```bash
cd proj-i1
npm start
```

**Expected:**
- Browser opens to http://localhost:3000
- App loads successfully

**If errors:**
- Missing modules? Run: `npm install`
- Port 3000 in use? Kill process or use different port

---

### Step 4: Test AI Endpoint Directly

Visit in browser:
```
http://localhost:5000/api/ai/status
```

**Expected response:**
```json
{
  "ai_enabled": false,
  "model": null,
  "message": "AI service requires OPENAI_API_KEY"
}
```

**This is NORMAL!** AI features work in rule-based mode without API key.

**If 404 error:**
- Backend API routes not loaded
- Check backend terminal for startup errors

---

### Step 5: Test AI Features

1. Go to http://localhost:3000
2. Click "🤖 AI Assistant"
3. Upload a PDF resume
4. Click any feature button
5. **Should work within 1 second!**

---

## 🔍 Common Errors & Solutions

### Error: "Network Error" or "ERR_CONNECTION_REFUSED"

**Problem:** Frontend can't reach backend

**Solutions:**
```bash
# 1. Start backend
cd server
python app.py

# 2. Verify it's running on port 5000
# Visit: http://localhost:5000/health

# 3. Check firewall isn't blocking port 5000
```

---

### Error: "Failed to load suggestions"

**Problem:** Backend endpoint not working

**Solutions:**
1. Check backend terminal for errors
2. Verify endpoint exists:
   ```
   http://localhost:5000/api/ai/suggestions
   ```
3. Make sure you uploaded a valid PDF
4. Check PDF is under 2MB

---

### Error: "Module not found" (Backend)

**Problem:** Missing Python dependencies

**Solution:**
```bash
cd server
pip install -r requirements.txt
```

**If still errors:**
```bash
# Install specifically:
pip install flask flask-cors PyPDF2 nltk textstat openai python-dotenv
```

---

### Error: "Module not found" (Frontend)

**Problem:** Missing Node dependencies

**Solution:**
```bash
cd proj-i1
npm install
```

**If still errors:**
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

---

### Error: "CORS policy" or "Access-Control-Allow-Origin"

**Problem:** CORS configuration issue

**Solution:**
Already configured in `server/app.py`:
```python
CORS(app, supports_credentials=True, 
     origins=["*"],  # Allows all origins
     allow_headers=["Content-Type", "Authorization"],
     methods=["GET", "POST", "OPTIONS"])
```

If still errors:
1. Clear browser cache
2. Restart backend
3. Hard refresh (Ctrl+Shift+R)

---

### Error: "No extractable text found in PDF"

**Problem:** PDF is scanned image or corrupted

**Solutions:**
1. Use a text-based PDF (not scanned)
2. Try a different PDF
3. Check PDF opens normally in PDF reader
4. Ensure PDF has actual text (not just images)

---

### Error: Port 5000 already in use

**Problem:** Another process using port 5000

**Solutions:**

**Windows:**
```powershell
# Find process on port 5000
netstat -ano | findstr :5000

# Kill process (replace PID with actual number)
taskkill /PID <PID> /F
```

**Mac/Linux:**
```bash
# Find and kill process
lsof -ti:5000 | xargs kill -9
```

**Or change port in `server/app.py`:**
```python
if __name__ == '__main__':
    port = int(os.environ.get("PORT", 5001))  # Changed to 5001
    app.run(host='0.0.0.0', port=port)
```

---

### Error: "AI service not available"

**This is NORMAL!** 

This message appears when OpenAI API key is not configured.

**What it means:**
- ✅ App is working in Rule-Based mode
- ✅ All features are functional
- ✅ Suggestions are instant and free
- ℹ️ Optional: Add API key for GPT features

**To enable GPT (optional):**
1. Get API key from https://platform.openai.com/api-keys
2. Create `server/.env` file
3. Add: `OPENAI_API_KEY=sk-your-key-here`
4. Restart backend

---

## 📋 Complete Checklist

Before reporting issues, verify:

- [ ] Backend is running (`python app.py`)
- [ ] Backend accessible at http://localhost:5000/health
- [ ] Frontend is running (`npm start`)
- [ ] Frontend accessible at http://localhost:3000
- [ ] AI status endpoint works: http://localhost:5000/api/ai/status
- [ ] PDF is valid and under 2MB
- [ ] Browser console shows no CORS errors (F12)
- [ ] All dependencies installed (pip + npm)

---

## 🔬 Advanced Debugging

### Check Backend Logs

Backend logs to console and `app.log` file.

**Look for:**
```
[ERROR] Failed to ...
[WARNING] ...
```

### Check Browser Console

Press F12 → Console tab

**Look for:**
- Red error messages
- Network errors (red in Network tab)
- Failed API calls

### Test API with cURL

```bash
# Test AI suggestions endpoint
curl -X POST http://localhost:5000/api/ai/suggestions \
  -F "resume=@/path/to/your/resume.pdf"

# Test AI status
curl http://localhost:5000/api/ai/status
```

---

## 💡 Still Not Working?

### Last Resort Steps:

1. **Complete restart:**
   ```bash
   # Kill all terminals
   # Clear browser cache
   # Restart backend
   cd server
   python app.py
   
   # Restart frontend (new terminal)
   cd proj-i1
   npm start
   ```

2. **Reinstall everything:**
   ```bash
   # Backend
   cd server
   pip uninstall -y -r requirements.txt
   pip install -r requirements.txt
   
   # Frontend
   cd proj-i1
   rm -rf node_modules
   npm install
   ```

3. **Check Python/Node versions:**
   ```bash
   python --version  # Should be 3.8+
   node --version    # Should be 14+
   npm --version
   ```

---

## ✅ Expected Behavior

### When Everything Works:

**Backend Terminal:**
```
* Running on http://127.0.0.1:5000
* Running on http://localhost:5000
INFO - OpenAI client initialized successfully  # or "AI service requires API key"
```

**Frontend:**
- Opens at http://localhost:3000
- AI Assistant page loads
- Upload PDF → Get suggestions instantly
- No console errors

**AI Features:**
- ✅ Work instantly (< 1 second)
- ✅ Return 7+ suggestions
- ✅ No errors in console
- ✅ All tabs functional

---

## 📞 Getting More Help

**Information to provide when asking for help:**

1. **Backend terminal output** (copy paste)
2. **Browser console errors** (F12 → Console)
3. **Network tab errors** (F12 → Network, filter failed requests)
4. **Steps you tried** from this guide
5. **Operating system** (Windows/Mac/Linux)
6. **Python version** (`python --version`)
7. **Node version** (`node --version`)

---

## 🎯 Quick Reference

| Issue | Solution |
|-------|----------|
| "Failed to implement" | Backend not running → Start with `python app.py` |
| Network Error | Backend not accessible → Check port 5000 |
| Module not found | Dependencies missing → Run `pip install -r requirements.txt` |
| CORS error | Already configured → Restart backend |
| Port in use | Kill process or change port |
| PDF error | Use text-based PDF, not scanned |
| No suggestions | Check backend logs for errors |

---

**Made with ❤️ - Your AI features WILL work!** 🚀
