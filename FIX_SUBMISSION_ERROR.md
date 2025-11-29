# Fix Policy Application Submission Error

## Quick Fix Steps

### Step 1: Restart Backend Server ⚠️ CRITICAL

After adding SMTP credentials, you **MUST** restart the backend server:

```bash
cd backend
# Press Ctrl+C to stop current server
npm start
```

Look for this message on startup:
```
[SMTP] ✅ Configuration found: you***@gmail.com
```

If you see:
```
[SMTP] ⚠️  SMTP credentials not configured
```
Then the `.env` file wasn't loaded. Check the file format below.

### Step 2: Test SMTP Configuration

Open in your browser:
```
http://localhost:3000/api/test-smtp
```

You should see:
```json
{
  "configured": true,
  "smtpHost": "smtp.gmail.com",
  "smtpPort": "587",
  "smtpUser": "you***@gmail.com",
  "message": "SMTP credentials are configured"
}
```

### Step 3: Check .env File Format

Your `backend/.env` file should look like this:

```env
GEMINI_API_KEY=AIzaSyBxGdu4KE2_AHIiy4pCY-VDlWMBynvAdPk
PORT=3000
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=abcdefghijklmnop
```

**Important Rules:**
- ❌ No quotes: `SMTP_USER="email@gmail.com"` (WRONG)
- ✅ No quotes: `SMTP_USER=email@gmail.com` (CORRECT)
- ❌ No spaces: `SMTP_USER = email@gmail.com` (WRONG)
- ✅ No spaces: `SMTP_USER=email@gmail.com` (CORRECT)
- ✅ Use app password for Gmail (not regular password)

### Step 4: Check Backend Logs When Submitting

When you submit the form, watch the backend console. You should see:

```
[Submit Application] Processing application for user...
[Submit Application] Form data received with 20 fields
[Submit Application] Policy: Health Insurance
[Submit Application] Generating PDF...
[Submit Application] PDF generated. Size: 45678 bytes
[Submit Application] Sending email to user@example.com...
```

**If you see an error, it will show exactly what failed.**

### Step 5: Common Errors and Fixes

#### Error: "SMTP credentials not configured"
- **Fix:** Restart backend server after adding credentials
- **Check:** Run `/api/test-smtp` endpoint to verify

#### Error: "Invalid login" or "Authentication failed"
- **Fix for Gmail:**
  1. Go to: https://myaccount.google.com/apppasswords
  2. Generate app password for "Mail"
  3. Use the 16-character password (not your regular password)

#### Error: Still getting 500 error
- **Check backend console logs** - they now show detailed error info
- **Look for:** `[Submit Application] CRITICAL ERROR:` followed by error details
- **Share the error message** for further help

### Step 6: Verify Email is Optional

Even if email fails, the form submission should still succeed. The response will show:
- `success: true`
- `emailSent: false` (if email failed)
- `emailError: "error message"` (if email failed)

## Still Not Working?

1. **Check backend console** for the exact error message
2. **Test SMTP:** Visit `http://localhost:3000/api/test-smtp`
3. **Share:**
   - Backend console error logs
   - Response from `/api/test-smtp`
   - Error message from the app

## Quick Checklist

- [ ] Added SMTP_USER and SMTP_PASS to `backend/.env`
- [ ] No quotes around values in `.env`
- [ ] No spaces before/after `=` in `.env`
- [ ] Restarted backend server after adding credentials
- [ ] Backend startup shows: `[SMTP] ✅ Configuration found`
- [ ] `/api/test-smtp` shows `configured: true`
- [ ] Checked backend logs when submitting form

