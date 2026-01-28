## Secure Code Fixer Feature Documentation

### Overview
When vulnerable code is detected during scanning, the SecureCodeLens system automatically sends it to the Gemini API to generate a fixed, secure version of the code.

### How It Works

#### 1. **Vulnerability Detection Phase**
- User uploads code for scanning
- The system analyzes the code for vulnerabilities using either:
  - AI-powered analysis (via Gemini API)
  - Rule-based fallback scanner

#### 2. **Secure Code Generation Phase** (NEW)
**This phase is ONLY triggered when vulnerabilities are found:**
- If vulnerabilities detected → calls `fix_vulnerable_code()` function
- Sends to Gemini API with the vulnerable code and vulnerability details
- Gemini responds with a fixed, secure version of the code
- Fixed code is extracted from Gemini's response

#### 3. **Storage & Display Phase**
- Fixed code is saved to the database (`CodeScan.secure_code` field)
- Displayed on the results page with green highlight
- Included in downloadable PDF reports

### Architecture

#### New File: `gemini_service.py`
- **Purpose**: Dedicated service for all Gemini API interactions (analysis and fixes)
- **Main Functions**: 
  - `analyze_code(code, language)`: AI-powered scanning
  - `generate_fix(code, language, vulnerabilities)`: Generate secure code
- **Returns**: Dictionary or string depending on the method
- **Features**:
  - Validates Gemini API key (fixes standard key format bug)
  - Tries multiple models (fallback mechanism)
  - Extracts code from markdown blocks
  - Centralized error handling and logging

#### Updated File: `ai_engine.py`
- **Changes**:
  - Imports `fix_vulnerable_code` from `secure_code_fixer`
  - When vulnerabilities found, calls the fixer instead of old method
  - Works with both AI analysis and fallback scanner
  - Enhanced logging for debugging

### Gemini API Prompt

When vulnerabilities are found, the prompt sent to Gemini is:

```
You are a security expert and code refactoring specialist. 

I found the following vulnerabilities in this [language] code:

[LIST OF VULNERABILITIES]

Original vulnerable code:
```[language]
[CODE]
```

TASK: Provide a FIXED, SECURE version of this code that:
1. Fixes ALL the vulnerabilities mentioned above
2. Maintains the original functionality
3. Uses security best practices for [language]
4. Includes brief comments explaining the security fixes

IMPORTANT: 
- Return ONLY the fixed code wrapped in triple backticks
- Include the language identifier
- Do NOT include any explanation outside the code block
- Make sure the code is complete and runnable
```

### Data Flow

```
User uploads code
    ↓
AI/Fallback analysis detects vulnerabilities
    ↓
Vulnerabilities found? → YES → Send to fix_vulnerable_code()
    ↓                              ↓
    NO                         Gemini API call
    ↓                              ↓
Return to user              Extract fixed code
(no secure code)                   ↓
    ↓                        Store in database
Result page displays        ↓
(no fixed code section)     Result page displays
                            (with fixed code section)
```

### Frontend Display

In `result.html`, the fixed code is displayed when available:

```html
{% if scan.secure_code %}
  <h2 class="section-title">Secure Code (Refactored)</h2>
  <p>Here is the AI-generated secure version...</p>
  <div class="summary-box" style="background: rgba(16, 185, 129, 0.05); border: 1px solid #10b981;">
    {{ scan.secure_code }}
  </div>
  <p>ℹ️ This is an AI-generated suggestion. Please review it carefully before using in production.</p>
{% elif vulnerabilities %}
  <div style="background: rgba(249, 115, 22, 0.1);">
    <p>⚠️ Secure code generation is unavailable. Please review the recommendations above.</p>
  </div>
{% endif %}
```

### Key Features

✅ **Automatic Triggering**: Only sends to Gemini when vulnerabilities are found
✅ **Multi-Model Support**: Tries multiple Gemini models for reliability
✅ **Error Handling**: Gracefully handles API failures
✅ **Code Extraction**: Properly extracts code from markdown responses
✅ **Logging**: Detailed logs for debugging and monitoring
✅ **Fallback Integration**: Works with both AI analysis and rule-based scanner
✅ **PDF Export**: Fixed code included in PDF reports
✅ **User Feedback**: Clear UI indicators when code is generated or unavailable

### Configuration

Requires in `settings.py`:
- `GEMINI_API_KEY`: Valid Gemini API key (not placeholder)

Available models (tried in order):
- `gemini-1.5-flash` (recommended - faster)
- `gemini-1.5-pro`
- `gemini-pro`
- `gemini-2.0-flash`

### Testing the Feature

1. Scan code with vulnerabilities
2. Check console for logs:
   ```
   [GeminiService] Attempting with model: gemini-1.5-flash
   [GeminiService] ✓ Successfully got response from gemini-1.5-flash
   [GeminiService] ✓ Fixed code generated successfully (XXX chars)
   ```
3. View the "Secure Code (Refactored)" section on results page
4. Download PDF to see the fixed code in the report

### Example: Before & After

**Before (Vulnerable Code):**
```python
user_id = request.GET['id']
query = "SELECT * FROM users WHERE id = '" + user_id + "'"
cursor.execute(query)
```

**Vulnerabilities Found:**
- SQL Injection (Critical)

**After (Fixed Code from Gemini):**
```python
user_id = request.GET.get('id', '')
if not user_id or not user_id.isdigit():
    return HttpResponse("Invalid user ID", status=400)

# Use parameterized query to prevent SQL injection
query = "SELECT * FROM users WHERE id = %s"
cursor.execute(query, (int(user_id),))
```

### Troubleshooting

**Problem**: "Secure code generation is unavailable"
- **Cause**: Gemini API key not configured or invalid
- **Solution**: Check `settings.py` for valid `GEMINI_API_KEY`

**Problem**: Empty fixed code in response
- **Cause**: Gemini response format unexpected
- **Solution**: Check console logs for parsing errors

**Problem**: API rate limit errors
- **Cause**: Too many requests to Gemini API
- **Solution**: Implement rate limiting or wait before retrying

---

**Created**: January 27, 2026
**Status**: Production Ready ✓
