# Secure Code Fixer - Quick Start Guide

## What's New?

When vulnerable code is found during scanning, SecureCodeLens now **automatically sends it to Gemini API** to generate a fixed, secure version.

## Files Changed/Created

### New Files:
- ✨ **`analyzer/secure_code_fixer.py`** - Dedicated service for code fixing

### Updated Files:
- 📝 **`analyzer/ai_engine.py`** - Integrated fixer service
- 📝 **`analyzer/pdf_generator.py`** - Displays fixed code in PDF
- 📝 **Templates/result.html`** - Shows fixed code on results page

## How to Test

### 1. Start the Server
```powershell
python manage.py runserver
```

### 2. Scan Vulnerable Code
Go to **Scan Code** and paste code with vulnerabilities:

**Example (Python SQL Injection):**
```python
import sqlite3
username = input("Enter username: ")
query = "SELECT * FROM users WHERE username = '" + username + "'"
cursor.execute(query)
```

### 3. Check Results
The results page will show:
- 🔴 **Vulnerabilities Found** section (red)
- 🟢 **Secure Code (Refactored)** section (green) ← **NEW!**
- **Analysis Summary** section

### 4. Download PDF
The PDF report now includes the fixed code!

## What Happens Under the Hood

```
Scan Code
  ↓
Find Vulnerabilities? 
  ↓ YES
Send Vulnerable Code + Vulnerabilities to Gemini API
  ↓
Gemini Returns Fixed Code
  ↓
Save & Display Fixed Code
  ↓
User sees Secure Code section + Download PDF
```

## Logging

Check console/terminal for detailed logs:

```
[AI Engine] Found 2 vulnerabilities
[AI Engine] Sending vulnerable code to Gemini for fixing...
[SecureCodeFixer] Trying model: gemini-1.5-flash
[SecureCodeFixer] ✓ Successfully got response from gemini-1.5-flash
[SecureCodeFixer] ✓ Fixed code generated successfully (XXX chars)
[AI Engine] ✓ Secure code generated (XXX chars)
```

## Features

| Feature | Status | Notes |
|---------|--------|-------|
| Auto-detect vulnerabilities | ✅ | AI + Fallback scanner |
| Send to Gemini when vulnerable | ✅ | Only when needed |
| Get fixed code from Gemini | ✅ | Multiple models supported |
| Display on results page | ✅ | Green highlighted section |
| Include in PDF report | ✅ | Professional formatting |
| Error handling | ✅ | Graceful degradation |
| Multi-model fallback | ✅ | 4 models available |

## Edge Cases Handled

✅ No API key → Shows warning  
✅ Gemini API fails → Fallback to scanner  
✅ Invalid response format → Error logged  
✅ Empty vulnerabilities → Skips fixing  
✅ Response parsing fails → Shows "Unavailable"  

## Configuration

Make sure `settings.py` has:
```python
GEMINI_API_KEY = "your-valid-api-key-here"
```

## Example Usage

**User Flow:**
1. User goes to Scan Code page
2. Pastes vulnerable code (SQL injection)
3. Clicks "Run Security Scan"
4. System analyzes code → finds vulnerabilities
5. System sends to Gemini → gets fixed code
6. Results show:
   - Vulnerability details (red section)
   - Fixed secure code (green section)
   - Analysis summary
7. User downloads PDF with both

## File Structure

```
analyzer/
├── secure_code_fixer.py      ← NEW: Handles Gemini API calls
├── ai_engine.py              ← Updated: Calls secure_code_fixer
├── fallback_scanner.py        ← Works with fixer
├── views.py
├── models.py
└── ...

Templates/
├── result.html               ← Updated: Shows secure code
├── scan.html
└── ...
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Secure code not showing | Check GEMINI_API_KEY in settings |
| "Unavailable" message | Check console logs for API errors |
| API rate limit | Wait or upgrade API plan |
| Incorrect fixed code | Verify vulnerability detection first |

---

**Quick Test Code:**

Copy and paste this into the scanner:

**Python (SQL Injection):**
```python
username = request.GET['user']
query = "SELECT * FROM users WHERE username = '" + username + "'"
db.execute(query)
```

**PHP (Hardcoded Secret):**
```php
$api_key = "sk_live_1234567890abcdefghijk";
$password = "admin123456";
echo $username;
```

Expected Result: Secure code section appears with fixed versions! ✨

---

**Last Updated**: January 27, 2026
