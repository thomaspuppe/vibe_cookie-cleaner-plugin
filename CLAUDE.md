# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Firefox browser extension (Manifest V3) that automatically deletes cookies at regular intervals, except for cookies on a user-defined allowlist. Users manage the allowlist through an options page.

## File Structure

```
cookie-cleaner/
├── manifest.json       - Extension configuration (Manifest V3)
├── background.js       - Service worker for cookie cleaning logic
├── options.html        - UI for managing allowlist
├── options.js          - Logic for options page
├── options.css         - Styling for options page
└── icons/              - Extension icons (48x48, 96x96, 128x128)
```

## WebExtensions API Usage

**Required permissions**: `cookies`, `storage`, `alarms`, `<all_urls>` (host_permissions)

**Key APIs**:
- `browser.cookies.getAll()` / `browser.cookies.remove()` - Cookie manipulation
- `browser.storage.local` - Persistent storage for allowlist and settings
- `browser.alarms` - Scheduled cleaning tasks

**Important**: Use `browser` namespace (not `chrome`) for Firefox compatibility. All API calls use Promises/async-await.

## Core Architecture

### Storage Structure
```javascript
{
  "allowlist": {
    "example.com": ["session_id", "user_prefs"],
    "github.com": ["user_session"]
  },
  "cleaningInterval": 30  // minutes
}
```

### Cookie Matching Logic (background.js)

The allowlist matching must handle domain variations:
1. Exact domain match
2. Domain with leading dot (`.example.com` vs `example.com`)
3. Domain without leading dot

Only delete cookies that are NOT in the allowlist for their respective domain.

### Alarm System

- Create recurring alarm based on `cleaningInterval` setting
- When interval changes, clear old alarm and create new one
- On alarm trigger: fetch all cookies, compare against allowlist, delete non-matches

## Development & Testing

**Load extension for testing**:
```
about:debugging → This Firefox → Load Temporary Add-on → select manifest.json
```

**Testing workflow**:
1. Verify allowlist management (add/remove entries)
2. Test storage persistence across browser restarts
3. Create test cookies on various websites
4. Verify manual and automatic cleaning cycles
5. Test edge cases: empty allowlist, domain variations, special characters

**Critical test scenarios**:
- Cookies with domains like `.google.com` vs `google.com`
- Empty allowlist (deletes all cookies)
- Invalid user inputs in options page
- Changing cleaning interval while extension is running

## Implementation Notes

**background.js**:
- Load allowlist from storage on service worker startup
- Implement robust cookie domain matching (handle leading dots)
- Handle cookies that cannot be deleted (catch errors)

**options.js**:
- Validate domain format and cookie names before saving
- Prevent duplicate domain/cookie combinations
- Dynamically update UI when allowlist changes
- Show confirmation when settings saved

**Error handling**:
- Storage access failures
- Cookie API errors (permissions, secure cookies)
- Corrupted allowlist data
- Missing or invalid settings

## Code Organization Principles

- Separate storage logic, UI logic, and cookie cleaning logic
- Use meaningful function names (e.g., `cleanCookies()`, `isInAllowlist()`, `saveToBrowserStorage()`)
- Keep functions small and focused
- Comment complex domain matching logic
