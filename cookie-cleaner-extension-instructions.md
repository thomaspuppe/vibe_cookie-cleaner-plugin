# Firefox Cookie Cleaner Extension - Development Instructions

## Project Overview
Create a Firefox browser extension that automatically deletes cookies at regular intervals, except for cookies that are on a user-defined allowlist. The allowlist should be manageable through an options page.

## Technical Requirements

### Technology Stack
- WebExtensions API (Manifest V3)
- HTML, CSS, JavaScript
- Firefox Browser APIs: cookies, storage, alarms

### Required Permissions
- `cookies` - to read and delete cookies
- `storage` - to save the allowlist configuration
- `alarms` - for scheduled cookie cleaning
- `<all_urls>` in host_permissions - to access cookies from all domains

## File Structure

The extension should consist of the following files:

```
cookie-cleaner/
├── manifest.json
├── background.js
├── options.html
├── options.js
├── options.css
└── icons/
    ├── icon-48.png
    ├── icon-96.png
    └── icon-128.png
```

## File Specifications

### 1. manifest.json
**Purpose**: Main configuration file for the extension

**Required content**:
- `manifest_version`: 3
- `name`: "Cookie Cleaner"
- `version`: "1.0"
- `description`: Meaningful description of the extension's purpose
- `permissions`: ["cookies", "storage", "alarms"]
- `host_permissions`: ["<all_urls>"]
- `background`: Reference to background.js with service worker
- `options_ui`: Reference to options.html
- `icons`: References to icon files in different sizes

### 2. background.js
**Purpose**: Background service worker that performs the cookie cleaning

**Required functionality**:
- Load the allowlist from storage on startup
- Set up an alarm that triggers every X minutes (configurable, default: 30 minutes)
- When alarm triggers:
  - Fetch all cookies using `browser.cookies.getAll({})`
  - Load current allowlist from storage
  - Compare each cookie against the allowlist
  - Delete cookies that are NOT on the allowlist using `browser.cookies.remove()`
- Provide a function to manually trigger cleaning
- Handle edge cases:
  - Empty allowlist (delete all cookies)
  - Cookie domain matching (handle `.domain.com` and `domain.com` formats)
  - Secure vs non-secure cookies

**Data structure for allowlist**:
```javascript
{
  "example.com": ["session_id", "user_prefs"],
  "github.com": ["user_session"],
  ".google.com": ["SID", "HSID"]
}
```
Key = domain, Value = array of cookie names to keep

### 3. options.html
**Purpose**: User interface for managing the allowlist

**Required UI elements**:
- Header with extension name
- Instructions explaining how the allowlist works
- Section to add new entries:
  - Input field for domain name
  - Input field for cookie name
  - "Add" button
- Section displaying current allowlist:
  - List or table showing domain and associated cookie names
  - Delete button for each entry
  - Ability to add multiple cookies per domain
- Section for settings:
  - Input field for cleaning interval (in minutes)
  - "Save Settings" button
- Visual feedback when settings are saved
- Link the options.js script
- Link the options.css stylesheet

### 4. options.js
**Purpose**: JavaScript logic for the options page

**Required functionality**:
- Load existing allowlist from storage on page load and display it
- Load current cleaning interval setting
- Add new domain/cookie combinations to allowlist
- Remove entries from allowlist
- Save allowlist to `browser.storage.local`
- Save cleaning interval setting
- Validate user inputs:
  - Domain names should be valid format
  - Cookie names should not be empty
  - Cleaning interval should be a positive number
- Update the UI dynamically when entries are added/removed
- Show confirmation message when settings are saved
- Handle duplicates (don't add same domain/cookie twice)

### 5. options.css
**Purpose**: Styling for the options page

**Design requirements**:
- Clean, modern interface
- Responsive layout
- Clear visual hierarchy
- Proper spacing and alignment
- Styled buttons (primary action should stand out)
- Styled form inputs
- Table or list view for allowlist entries that's easy to scan
- Visual feedback for actions (hover states, success messages)
- Consider Firefox's design language (optional but recommended)

### 6. icons/
**Purpose**: Extension icons

**Requirements**:
- Create placeholder icons or simple icons in three sizes: 48x48, 96x96, 128x128 pixels
- Icons should represent the concept of cookie management/cleaning
- PNG format with transparency

## Core Logic Details

### Cookie Matching Algorithm
When comparing cookies against the allowlist:
1. Get the cookie's domain and name
2. Check if the domain exists in allowlist (exact match first)
3. If not found, check if domain with leading dot exists (e.g., `.example.com` for `example.com`)
4. If not found, check if domain without leading dot exists (e.g., `example.com` for `.example.com`)
5. If domain is in allowlist, check if cookie name is in the array of allowed cookies
6. Keep cookie only if both domain and name match

### Storage Structure
Use `browser.storage.local` to store:
```javascript
{
  "allowlist": {
    "example.com": ["cookie1", "cookie2"],
    "another.com": ["session"]
  },
  "cleaningInterval": 30  // in minutes
}
```

### Alarm Setup
- Use `browser.alarms.create()` to set up recurring alarm
- Alarm should fire based on the cleaning interval setting
- When interval changes, clear old alarm and create new one

## Error Handling

The extension should handle:
- Storage access errors
- Cookie API errors (some cookies might not be deletable)
- Invalid user inputs
- Missing permissions
- Empty or corrupted allowlist data

## Testing Checklist

Before considering the extension complete, test:
1. Install extension in Firefox using `about:debugging`
2. Add domains and cookies to allowlist via options page
3. Verify allowlist is saved and persists after browser restart
4. Create test cookies on various websites
5. Manually trigger cleaning and verify correct cookies are deleted
6. Wait for automatic cleaning cycle and verify it works
7. Test edge cases:
   - Empty allowlist
   - Domain with/without leading dot
   - Very long cookie names
   - Special characters in domain names
8. Verify cleaning interval can be changed
9. Test removing entries from allowlist

## Optional Enhancements (Not Required)

If time permits, consider adding:
- Import/export allowlist functionality
- Statistics (how many cookies cleaned)
- Whitelist by domain pattern (wildcard support)
- Option to clean on browser startup/shutdown
- Visual indicator in toolbar showing last cleaning time
- Notification when cleaning occurs

## Development Workflow

1. Start with manifest.json and basic structure
2. Implement options.html and options.js for allowlist management
3. Test that allowlist can be saved and loaded
4. Implement background.js with cookie deletion logic
5. Test manually triggering cookie deletion
6. Add alarm functionality for automatic cleaning
7. Polish UI with CSS
8. Thorough testing with real-world scenarios
9. Handle edge cases and errors

## Expected Behavior

**User Flow**:
1. User installs extension
2. User opens options page (right-click extension icon → Options)
3. User adds domains and specific cookies they want to keep
4. User sets cleaning interval (or keeps default)
5. Extension automatically deletes all other cookies every X minutes
6. User can add/remove allowlist entries at any time
7. User's login sessions on allowlisted sites are preserved

**What NOT to delete**:
Only cookies explicitly listed in the allowlist for their respective domains

**What to delete**:
All other cookies from all domains

## Notes for Implementation

- Use `browser` namespace (not `chrome`) for better Firefox compatibility
- All API calls should use Promises or async/await
- Console.log debugging statements during development
- Comment complex logic
- Use meaningful variable and function names
- Keep functions small and focused
- Separate concerns (storage logic, UI logic, cookie logic)

## Completion Criteria

The extension is complete when:
- All files are created and properly structured
- Allowlist can be managed through options page
- Cookies are automatically cleaned at specified intervals
- Only allowlisted cookies are preserved
- Extension can be loaded in Firefox without errors
- Basic testing scenarios pass successfully
