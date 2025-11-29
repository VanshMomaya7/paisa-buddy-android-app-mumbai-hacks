# Troubleshoot 500 Error on Policy Application Submission

## Step-by-Step Debugging

### Step 1: Test SMTP Configuration First

Before testing the full submission, verify SMTP is working:

```bash
cd backend
node test-smtp-config.js
```

This will tell you:
- ✅ If SMTP credentials are loaded correctly
- ✅ If connection to SMTP server works
- ✅ If authentication is successful
- ❌ Exact error if something is wrong

**Expected output if working:**
```
✅ Connection verified successfully!
✅ SMTP configuration is working correctly
```

**If you see errors:**
- `EAUTH` = Authentication failed (wrong password or need App Password)
- `ETIMEDOUT` = Connection timeout (firewall or network issue)
- `ECONNREFUSED` = Can't connect to SMTP server

### Step 2: Check Backend Server is Running

Make sure your backend server is running:

```bash
cd backend
npm start
```

**Look for this on startup:**
```
[SMTP] ✅ Configuration found: you***@gmail.com
```

If you see:
```
[SMTP] ⚠️  SMTP credentials not configured
```

Then `.env` file is not being loaded. Check:
- File is named exactly `.env` (not `.env.txt`)
- File is in `backend/` folder
- No syntax errors in `.env` file

### Step 3: Check Backend Console Logs

When you submit the form, **watch the backend console**. You should see:

```
[Submit Application] Processing application for user...
[Submit Application] Form data received with X fields
[Submit Application] Policy: Policy Name
[Submit Application] Generating PDF...
[Submit Application] PDF generated. Size: X bytes
[Submit Application] Sending email to...
```

**If you see an error, it will show:**
```
==================================================
[Submit Application] CRITICAL ERROR: ...
[Submit Application] Error name: ...
[Submit Application] Error message: ...
==================================================
```

**Copy the entire error message** - it will tell us exactly what's wrong.

### Step 4: Common Issues and Fixes

#### Issue 1: "SMTP credentials not configured"
**Symptoms:** Error on startup or in logs
**Fix:**
1. Check `backend/.env` file exists
2. Verify format (no quotes, no spaces):
   ```
   SMTP_USER=email@gmail.com
   SMTP_PASS=password
   ```
3. Restart backend server

#### Issue 2: "Invalid login" or "EAUTH"
**Symptoms:** SMTP test fails with authentication error
**Fix for Gmail:**
1. Go to: https://myaccount.google.com/apppasswords
2. Generate new App Password for "Mail"
3. Use the 16-character password (not your regular password)
4. Update `SMTP_PASS` in `.env`
5. Restart backend

#### Issue 3: PDF Generation Fails
**Symptoms:** Error before email sending
**Fix:**
- Check backend logs for specific PDF error
- Ensure all required form fields are filled
- Check if `pdfkit` is installed: `npm list pdfkit`

#### Issue 4: Still Getting 500 After SMTP Works
**Symptoms:** SMTP test passes but submission fails
**Fix:**
- Check backend console for the exact error
- Look for errors in PDF generation or other steps
- Share the backend console error message

### Step 5: Verify .env File Format

Your `backend/.env` should look like:

```env
GEMINI_API_KEY=AIzaSyBxGdu4KE2_AHIiy4pCY-VDlWMBynvAdPk
PORT=3000
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=abcdefghijklmnop
```

**Rules:**
- ❌ No quotes: `SMTP_USER="email@gmail.com"` (WRONG)
- ✅ No quotes: `SMTP_USER=email@gmail.com` (CORRECT)
- ❌ No spaces: `SMTP_USER = email@gmail.com` (WRONG)
- ✅ No spaces: `SMTP_USER=email@gmail.com` (CORRECT)
- ✅ One variable per line
- ✅ No empty lines with just spaces

### Step 6: Test Endpoint Directly

Test the SMTP configuration endpoint:

Open in browser: `http://localhost:3000/api/test-smtp`

Should return:
```json
{
  "configured": true,
  "smtpHost": "smtp.gmail.com",
  "smtpPort": "587",
  "message": "SMTP credentials are configured"
}
```

## Quick Checklist

Run through these in order:

- [ ] Run `node test-smtp-config.js` - Does it pass?
- [ ] Backend server shows `[SMTP] ✅ Configuration found` on startup?
- [ ] `/api/test-smtp` endpoint shows `configured: true`?
- [ ] Backend console shows detailed error when submitting?
- [ ] `.env` file has correct format (no quotes, no spaces)?

## What to Share for Help

If still not working, share:

1. **Output of:** `node backend/test-smtp-config.js`
2. **Backend startup message** (the SMTP status line)
3. **Backend console error** when submitting (the entire `CRITICAL ERROR` section)
4. **Response from:** `http://localhost:3000/api/test-smtp`

## Important Notes

- **Email failure won't cause 500 error** - The code handles email failures gracefully
- **500 error means something else is failing** - Likely PDF generation or data validation
- **Backend logs will show the exact error** - Always check the console output

