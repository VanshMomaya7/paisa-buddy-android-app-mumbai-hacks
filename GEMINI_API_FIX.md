# Gemini API Timeout Fix

## Issue
Document analysis was failing with "socket hang up" (ECONNRESET) errors when calling the Gemini API. This was happening because:

1. **Network timeout** - Large images taking too long to process
2. **Connection reset** - API connection being dropped mid-request
3. **No retry logic** - Single failed attempt = complete failure

## Solution Implemented

### 1. Retry Logic with Exponential Backoff
- Added automatic retry (up to 3 attempts) for network errors
- Exponential backoff: 1 second, 2 seconds, 4 seconds between retries
- Only retries on retryable errors (timeouts, connection resets)

### 2. Timeout Protection
- 60-second timeout for API requests
- Prevents hanging requests indefinitely

### 3. Better Error Handling
- More detailed error logging
- User-friendly error messages
- Specific handling for network vs API errors

## What Changed

### `backend/documentAnalysisClient.js`
- Added `makeApiCall()` helper function with retry logic
- Catches `ECONNRESET`, `ETIMEDOUT`, and timeout errors
- Automatically retries with exponential backoff

### `backend/server.js`
- Better error messages for timeout scenarios
- Warns about large images (>2MB base64)
- Returns appropriate HTTP status codes (503 for timeouts)

## Testing

Try uploading a document again. The system will now:
1. **First attempt** - Try the API call
2. **If timeout/reset** - Wait 1 second and retry
3. **If still fails** - Wait 2 seconds and retry again
4. **If still fails** - Wait 4 seconds and final retry
5. **If all fail** - Show user-friendly error message

## Tips to Avoid Timeouts

1. **Use smaller images** - Compress images to < 2MB before uploading
2. **Clear images** - Ensure documents are clearly visible
3. **Stable connection** - Use a stable internet connection
4. **Wait between requests** - Don't upload multiple documents rapidly

## Still Getting Errors?

If you still see timeout errors after multiple retries:

1. **Check your internet connection** - Slow/unstable connections can cause timeouts
2. **Reduce image size** - Use image compression apps before uploading
3. **Check Gemini API status** - The API might be experiencing issues
4. **Wait a few minutes** - Rate limits might be in effect

## Logs to Watch

**Backend logs should now show:**
```
[Gemini Client] Attempting API call (attempt 1/4)...
[Gemini Client] API call failed (attempt 1): socket hang up
[Gemini Client] Retrying in 1000ms...
[Gemini Client] Attempting API call (attempt 2/4)...
[Gemini Client] Parsed JSON successfully
```

If you see all attempts failing, check network connectivity or API status.


