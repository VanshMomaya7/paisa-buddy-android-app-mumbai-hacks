# Debug Policy Application Submission Error

## Quick Steps to Fix

### 1. **Restart Backend Server** (CRITICAL)

The backend server MUST be restarted after adding SMTP credentials:

```bash
cd backend
# Stop current server (Ctrl+C)
npm start
```

### 2. **Check SMTP Configuration**

Test if SMTP is configured correctly:

Open in browser: `http://localhost:3000/api/test-smtp`

Or use curl:
```bash
curl http://localhost:3000/api/test-smtp
```

You should see:
```json
{
  "configured": true,
  "smtpHost": "smtp.gmail.com",
  "smtpPort": "587",
  "smtpUser": "you***",
  "smtpPass": "***",
  "message": "SMTP credentials are configured"
}
```

### 3. **Check Backend Console Logs**

When you submit the form, watch the backend console. You should see:

```
[Submit Application] Processing application for user...
[Submit Application] Form data received with X fields
[Submit Application] Policy: Policy Name
[Submit Application] Generating PDF...
[Submit Application] PDF generated. Size: X bytes
[Submit Application] Sending email to...
```

Look for error messages after any of these lines.

### 4. **Verify .env File Format**

Your `backend/.env` file should look like this:

```env
GEMINI_API_KEY=AIzaSyBxGdu4KE2_AHIiy4pCY-VDlWMBynvAdPk
PORT=3000
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
```

**Important:**
- No quotes around values
- No spaces before/after `=`
- One variable per line
- Use actual app password (not regular password for Gmail)

### 5. **Common Issues**

#### Issue: "SMTP credentials not configured"
- **Cause:** Backend didn't load `.env` file
- **Fix:** Restart backend server after adding credentials

#### Issue: "Invalid login" or "Authentication failed"
- **Cause:** Wrong password or app password not generated
- **Fix:** 
  - For Gmail: Generate app password at https://myaccount.google.com/apppasswords
  - Use app password, not regular password

#### Issue: Email fails but form submission succeeds
- **This is expected!** Email failure won't block submission
- Check response: `emailSent: false` means email failed but PDF was generated

#### Issue: PDF generation fails
- **Cause:** Missing or invalid form data
- **Fix:** Check backend logs for specific PDF error

### 6. **Check Frontend Error**

Look at the exact error message in the app. It will tell you:
- If it's a 500 error → Check backend logs
- If it's a network error → Check if backend is running
- If it's a validation error → Check form fields

### 7. **Test Without Email (Temporary)**

If email keeps failing, the form should still submit successfully (email is optional). The response will show:
```json
{
  "success": true,
  "message": "PDF was generated but email delivery failed...",
  "emailSent": false
}
```

## What to Share for Help

If error persists, share:

1. **Backend console logs** when submitting (the entire error output)
2. **Response from** `http://localhost:3000/api/test-smtp`
3. **Error message from the app** (the exact text)
4. **Backend startup logs** (shows if SMTP is detected)

## Quick Test

1. Open: `http://localhost:3000/api/test-smtp`
2. Submit the form
3. Check backend console for detailed logs
4. Share the error message

