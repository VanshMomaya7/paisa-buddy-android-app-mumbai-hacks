# Debug 500 Error - SMTP is Working!

## ✅ Good News: SMTP Configuration is Correct!

The SMTP test passed, so your email configuration is working. The 500 error is coming from something else.

## Next Steps to Find the Real Error

### Step 1: Restart Backend Server (IMPORTANT)

After any code changes, you MUST restart the backend:

```bash
cd backend
# Stop current server (Ctrl+C)
npm start
```

**Look for this on startup:**
```
[SMTP] ✅ Configuration found: van***@gmail.com
```

### Step 2: Check Backend Console When Submitting

When you submit the form, **watch the backend console window**. The new error logging will show exactly what's failing:

**You should see:**
```
[Submit Application] Processing application for user...
[Submit Application] Form data received with X fields
[Submit Application] Policy: Policy Name
[Submit Application] Generating PDF...
```

**If there's an error, you'll see:**
```
==================================================
[Submit Application] CRITICAL ERROR: ...
[Submit Application] Error name: ...
[Submit Application] Error message: ...
[Submit Application] Error stack: ...
==================================================
```

**Copy the entire error section** - this will tell us exactly what's wrong.

### Step 3: Common Causes of 500 Error (SMTP is OK)

Since SMTP is working, the error is likely:

#### 1. PDF Generation Error
**Symptoms:** Error after "Generating PDF..." log
**Possible causes:**
- Missing form data fields
- Invalid data format
- PDFKit error

**Check:** Look for error message mentioning "PDF" or "pdfkit"

#### 2. Missing Required Data
**Symptoms:** Error early in the process
**Possible causes:**
- `formData` is null or empty
- `policyData` is missing required fields
- `signatureData` is invalid

**Check:** Look for validation errors in logs

#### 3. Firebase Admin Error
**Symptoms:** Error when fetching user email
**Note:** This shouldn't cause 500 - code has fallback to form email

#### 4. Backend Server Not Restarted
**Symptoms:** Old code running, new error handling not active
**Fix:** Restart backend server

### Step 4: Test Submission and Share Error

1. **Restart backend server** (if not already done)
2. **Submit the form** from the app
3. **Watch backend console** for the error
4. **Copy the entire error section** (everything between the `=====` lines)
5. **Share the error message**

### Step 5: Quick Test - Check if Backend is Running Latest Code

The backend should show detailed logging. If you don't see:
- `[Submit Application] Form data received with X fields`
- `[Submit Application] CRITICAL ERROR:` section

Then the backend is running old code. Restart it.

## What to Share

Please share:

1. **Backend console output** when you submit (the entire error section)
2. **At what step it fails:**
   - Before "Generating PDF..."?
   - During PDF generation?
   - During email sending? (unlikely since SMTP test passed)
3. **Any other error messages** in the backend console

## Quick Checklist

- [ ] Backend server restarted after adding SMTP?
- [ ] Backend shows `[SMTP] ✅ Configuration found` on startup?
- [ ] Watching backend console when submitting?
- [ ] Copied the `CRITICAL ERROR` section from logs?
- [ ] Checked which step fails (PDF generation, email, etc.)?

## Important

Since SMTP is working, the 500 error is **NOT from email**. It's from:
- PDF generation (most likely)
- Data validation
- Some other part of the submission flow

The backend logs will show exactly which one.

