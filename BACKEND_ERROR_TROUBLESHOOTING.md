# Backend 500 Error Troubleshooting Guide

## Issue: Policy Application Submission Returns 500 Error

If you're getting a 500 error when submitting the policy application, check the following:

## Step 1: Check Backend Console Logs

The backend server logs detailed error information. Look for:
- `[Submit Application]` logs showing where it fails
- Error stack traces
- Specific error messages

## Common Causes

### 1. Email Service Not Configured (Most Common)

**Error:** `SMTP credentials not configured`

**Solution:**
1. Add SMTP credentials to `backend/.env`:
   ```
   SMTP_HOST=smtp.gmail.com
   SMTP_PORT=587
   SMTP_USER=your-email@gmail.com
   SMTP_PASS=your-app-password
   ```
2. For Gmail:
   - Enable 2-Factor Authentication
   - Generate an App Password at: https://myaccount.google.com/apppasswords
   - Use the App Password (not your regular password)

**Note:** The application will still succeed even if email fails - it will just warn you.

### 2. PDF Generation Error

**Error:** `PDF generation failed`

**Possible causes:**
- Missing `pdfkit` package (but we already installed it)
- Invalid form data causing PDF generation to crash
- Missing required fields

**Solution:**
- Check backend logs for specific PDF error
- Ensure all required form fields are present
- Verify `pdfkit` is installed: `cd backend && npm list pdfkit`

### 3. Firebase Admin SDK Error

**Error:** `Firebase Admin` related errors

**Solution:**
- Firebase Admin is optional - the system will use email from form data if Firebase fails
- To enable Firebase Admin:
  1. Download service account key from Firebase Console
  2. Save as `backend/config/firebase-service-account.json`
  3. Add to `.gitignore`

### 4. Missing Dependencies

**Error:** `Cannot find module` or similar

**Solution:**
```bash
cd backend
npm install
```

Verify all packages are installed:
- `pdfkit`
- `nodemailer`
- `firebase-admin` (optional)

## Debugging Steps

### 1. Check Backend Logs

When you submit the form, watch the backend console for:
```
[Submit Application] Processing application for user...
[Submit Application] Generating PDF...
[Submit Application] PDF generated. Size: X bytes
[Submit Application] Sending email to...
```

If any step fails, the error will be logged.

### 2. Test PDF Generation Separately

You can test PDF generation by checking if the endpoint receives data correctly.

### 3. Test Email Service Separately

Check if email service is configured:
```bash
cd backend
node -e "require('dotenv').config(); console.log('SMTP_USER:', process.env.SMTP_USER ? 'Set' : 'Not set');"
```

### 4. Check Request Data

The endpoint logs the keys of formData and policy data. Verify:
- Form data has all required fields
- Policy data has name, provider, premium

## Quick Fixes

### Make Email Optional (Temporary)

If you want to test without email configuration, the system already handles email failures gracefully. It will:
1. Generate the PDF successfully
2. Attempt to send email
3. If email fails, still return success with a warning

### Test Without Email

1. Submit the form
2. Check backend logs for PDF generation success
3. Email failure won't cause 500 error anymore

## Next Steps

1. **Check backend console logs** when submitting
2. **Look for specific error messages** in the logs
3. **Configure email service** if you want email delivery
4. **Share error logs** if you need further help

## Error Response Format

The endpoint now returns detailed error information:

```json
{
  "success": true,
  "message": "Application submitted successfully...",
  "emailSent": false,
  "emailError": "SMTP credentials not configured..."
}
```

Or on failure:

```json
{
  "error": "Internal server error",
  "message": "Specific error message",
  "details": "Stack trace (development only)"
}
```

