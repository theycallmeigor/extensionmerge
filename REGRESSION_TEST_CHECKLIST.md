# Regression Test Checklist
## CheckoutChamp Funnel Navigator v2.1.0 (Merged)

---

## 🔧 Pre-Installation Tests

### Extension Package Validation
- [ ] ZIP file extracts without errors
- [ ] All 21 files are present
- [ ] manifest.json opens and is valid JSON
- [ ] Icons (16px, 48px, 128px) are present

---

## 🚀 Installation & Loading

### Chrome Extension Load
- [ ] Navigate to `chrome://extensions/`
- [ ] Enable "Developer mode"
- [ ] Click "Load unpacked"
- [ ] Select the `final-merged-extension` folder
- [ ] Extension loads without errors
- [ ] Extension icon appears in toolbar
- [ ] No console errors in extension background page

**Expected Result:** Extension loads successfully with version 2.1.0 shown.

---

## 📋 Core Functionality Tests (From Version A - Must Work!)

### 1. Popup Interface
#### Opening Popup
- [ ] Click extension icon
- [ ] Popup opens within 2 seconds
- [ ] No JavaScript errors in console (F12)
- [ ] Loading indicator shows briefly
- [ ] Either funnel data appears OR "No CheckoutChamp funnel data found" message

**Test on:** https://[any-checkoutchamp-page].com

#### Popup UI Elements
- [ ] "Select All" checkbox is visible
- [ ] "Open Selected" button is visible and clickable
- [ ] "Open All" button is visible and clickable
- [ ] "Export to Excel" button is visible and clickable
- [ ] "Show Hidden Content" button is visible
- [ ] **NEW:** "Analyze Funnel Flow" button is visible
- [ ] "Open Database" button is visible
- [ ] **NEW:** "Settings" button is visible

### 2. Funnel Data Display
**Navigate to a CheckoutChamp funnel page first**

- [ ] Funnel name displays correctly
- [ ] Funnel ID shows
- [ ] Store name/domain shows
- [ ] Page count is accurate
- [ ] All pages are listed with correct titles
- [ ] Page types (Landing, Upsell, etc.) display correctly
- [ ] Preview URLs are shown for each page
- [ ] Live URLs are shown for each page

### 3. Page Actions (Per-Page Buttons)
For each page listed in popup:

- [ ] "Open" button works (opens page in new tab)
- [ ] "★" favorite button works (toggles favorite state)
- [ ] "✏️ Edit Page" button works (opens editor)
- [ ] "📋" copy edit URL button works (copies to clipboard)
- [ ] "📋" copy preview URL button works
- [ ] "📋" copy live URL button works

### 4. Selection & Bulk Actions
- [ ] Click "Select All" - all checkboxes check
- [ ] Click "Select All" again - all checkboxes uncheck
- [ ] Select 2-3 pages manually
- [ ] Click "Open Selected" - only selected pages open in new tabs
- [ ] Click "Open All" - ALL pages open (be careful, might open many tabs!)

### 5. Filters (Popup)
- [ ] "All Page Types" dropdown works
- [ ] Select "Landing Page" - only landing pages show
- [ ] Select "Upsell" - only upsell pages show
- [ ] "Favorites Only" checkbox - shows only favorited pages
- [ ] "A/B Tests Only" checkbox - shows only pages with A/B tests
- [ ] "New Pages Only" checkbox - shows only new pages (if any)
- [ ] Combine filters - results are correctly filtered

### 6. Funnel Ownership & Quick Actions
- [ ] Toggle "This is my funnel" checkbox ON
- [ ] Quick Actions section appears
- [ ] "Edit Funnel" button is clickable
- [ ] "Copy" button copies funnel editor URL to clipboard
- [ ] Toggle checkbox OFF - Quick Actions section disappears

### 7. Export to Excel
- [ ] Click "Export to Excel" button
- [ ] Excel file downloads
- [ ] File is named correctly (includes funnel name and date)
- [ ] Open Excel file - all pages are listed
- [ ] All columns are present (Name, Type, Preview URL, Live URL, etc.)

---

## 🗄️ Database Functionality Tests (From Version A - Must Work!)

### Opening Database
- [ ] Click "Open Database" button from popup
- [ ] New tab opens with database.html
- [ ] Historical funnel data loads
- [ ] No JavaScript errors

### Database UI Elements
- [ ] Search box is visible
- [ ] "Store" filter dropdown works
- [ ] "Page Type" filter dropdown works
- [ ] "Sort Order" dropdown works (Newest, Oldest, etc.)
- [ ] "Favorites Only" checkbox works
- [ ] "A/B Tests Only" checkbox works
- [ ] "Refresh Data" button works
- [ ] "Export All" button works
- [ ] "Clear Filters" button works

### Database Display
- [ ] All historically visited funnels are shown
- [ ] Each funnel card shows:
  - [ ] Funnel name
  - [ ] Store name
  - [ ] Date last visited
  - [ ] Number of pages
  - [ ] Favorite button (★)
- [ ] Click funnel card - pages list expands
- [ ] Each page in funnel shows correct info
- [ ] Page action buttons work (Open, Edit, Copy URLs)

### Database Search
- [ ] Type funnel name in search - results filter in real-time
- [ ] Type store name - results filter correctly
- [ ] Type page name - results filter correctly
- [ ] Clear search - all funnels show again

### Database Filters
- [ ] Select specific store - only that store's funnels show
- [ ] Select page type - only funnels with that page type show
- [ ] Change sort order - funnels reorder correctly
- [ ] Enable "Favorites Only" - only favorited funnels show

### Database Export
- [ ] Click "Export All" button
- [ ] JSON file downloads
- [ ] File contains all funnel history data
- [ ] JSON is valid (can open in text editor)

---

## 🆕 New Features Tests (From Version B - Test Carefully!)

### 1. Analyze Funnel Flow (NEW)
**Navigate to a CheckoutChamp funnel page**

- [ ] Open popup
- [ ] Click "Analyze Funnel Flow" button
- [ ] New tab opens with funnel-flow.html
- [ ] Flow visualization loads
- [ ] No JavaScript errors
- [ ] Funnel pages are shown in flow diagram
- [ ] Arrows/connections between pages are visible
- [ ] Can click on flow diagram elements
- [ ] Flow data makes sense

**Edge Cases:**
- [ ] Test on non-CheckoutChamp page - should show error message
- [ ] Test on simple funnel (2-3 pages) - should work
- [ ] Test on complex funnel (10+ pages) - should work

### 2. Settings Page (OPTIONS - NEW)
- [ ] Click "Settings" button from popup
- [ ] Options page opens
- [ ] Settings UI loads without errors
- [ ] All settings sections are visible
- [ ] Can change settings
- [ ] Click "Save" - settings persist
- [ ] Close and reopen options - settings are saved

**Settings to Test:**
- [ ] Change any toggle settings
- [ ] Change any dropdown settings
- [ ] Change any text input settings
- [ ] Click "Reset to Defaults" (if present)
- [ ] Export settings (if present)
- [ ] Import settings (if present)

### 3. Page Context Bridge (Advanced - Background)
**This runs automatically, test by checking:**

- [ ] No errors in console related to page-context-bridge.js
- [ ] Extension still extracts funnel data correctly
- [ ] No conflicts with page JavaScript

---

## 🔍 Advanced Feature Integration Tests

### Storage Helper Functionality
**These run in the background but affect data handling:**

- [ ] Add a funnel to favorites - it persists after browser restart
- [ ] Remove a favorite - change persists
- [ ] Visit multiple funnels - all are tracked in history
- [ ] Clear browser data (chrome://settings/clearBrowserData) - extension data option works
- [ ] Export history, clear history, import history - all work correctly

### Reveal Hidden Content
- [ ] Navigate to CheckoutChamp page
- [ ] Open popup
- [ ] Click "Show Hidden Content" button
- [ ] Alert shows number of revealed sections
- [ ] Page updates to show previously hidden content
- [ ] No errors in console

---

## 🧪 History Management Tests

### View History
- [ ] Open popup on any page
- [ ] Scroll to "Historical Data Management" section
- [ ] Stats show (Total funnels, Total pages, etc.)
- [ ] Click "View History" button
- [ ] Modal opens with history details
- [ ] Can scroll through history
- [ ] Click X to close modal

### Export History
- [ ] Click "Export History" button
- [ ] JSON file downloads with timestamp in name
- [ ] Open JSON file - data is valid
- [ ] File contains all visited funnels

### Import History
- [ ] Click "Import History" button
- [ ] File picker opens
- [ ] Select a valid JSON history file
- [ ] Data imports successfully
- [ ] Alert confirms import
- [ ] New data appears in database

### Clear History
- [ ] Click "Clear History" button
- [ ] Confirmation dialog appears
- [ ] Confirm clear
- [ ] All history is removed
- [ ] Database shows "No data found"
- [ ] Favorites are NOT cleared (should persist separately)

---

## ⚠️ Regression Tests (Ensure Nothing Broke)

### Event Listeners (No Duplicates)
- [ ] Click "Open All" ONCE - pages open ONCE (not twice)
- [ ] Toggle favorite ONCE - state changes ONCE
- [ ] Click "Show Hidden Content" ONCE - script runs ONCE
- [ ] Rapid clicking buttons doesn't cause multiple actions

### Memory Leaks
- [ ] Open popup 10 times rapidly - no errors
- [ ] Open database 5 times - no slowdown
- [ ] Click around extension for 5 minutes - no browser slowdown

### Error Handling
- [ ] Test on non-CheckoutChamp page - proper error message shown
- [ ] Test with no internet - extension doesn't crash
- [ ] Test with corrupted storage data - extension recovers gracefully

---

## 🎯 Critical Path Tests (Must Pass!)

### Scenario 1: First Time User
1. [ ] Install extension
2. [ ] Navigate to CheckoutChamp page
3. [ ] Open popup
4. [ ] See funnel data
5. [ ] Click "Open All"
6. [ ] All pages open successfully

### Scenario 2: Power User
1. [ ] Visit 10 different funnels
2. [ ] Favorite 3 of them
3. [ ] Export history
4. [ ] Open database
5. [ ] Search for specific funnel
6. [ ] Filter by favorites
7. [ ] Export all to Excel

### Scenario 3: Advanced Features
1. [ ] Open CheckoutChamp funnel
2. [ ] Click "Analyze Funnel Flow"
3. [ ] View flow visualization
4. [ ] Click "Settings"
5. [ ] Change a setting
6. [ ] Save settings
7. [ ] Verify setting persists

---

## 🐛 Known Issues to Watch For

### From Version B (Should NOT Appear in Merged Version)
- [ ] ❌ Popup UI doesn't load elements
- [ ] ❌ Collapsible sections don't work (should not exist)
- [ ] ❌ Notes system doesn't work (should not exist)
- [ ] ❌ Tags system doesn't work (should not exist)
- [ ] ❌ Multiple event listeners firing
- [ ] ❌ Database grid/list view broken (should not exist)

### Potential New Issues
- [ ] Funnel flow analyzer doesn't load
- [ ] Settings page blank
- [ ] Page context bridge causes errors

---

## 📊 Performance Tests

### Load Times
- [ ] Popup opens in < 2 seconds
- [ ] Database loads in < 3 seconds
- [ ] Funnel flow analyzer loads in < 5 seconds
- [ ] Settings page loads in < 2 seconds

### Large Data Sets
- [ ] Test with 50+ funnels in history - database still responsive
- [ ] Test with funnel containing 20+ pages - popup still works
- [ ] Test with 100+ favorite items - favorites system works

---

## ✅ Final Verification

### Code Quality
- [ ] No console errors during normal use
- [ ] No console warnings (except Chrome API deprecation notices)
- [ ] Extension doesn't slow down browser
- [ ] Extension doesn't conflict with other extensions

### User Experience
- [ ] All buttons have clear labels
- [ ] All actions provide feedback (loading states, success messages)
- [ ] Error messages are helpful
- [ ] UI is responsive and intuitive

### Data Integrity
- [ ] Favorites persist across sessions
- [ ] History data is accurate
- [ ] Export/import doesn't lose data
- [ ] Clearing data works as expected

---

## 🎉 Sign-Off

### All Critical Tests Pass?
- [ ] YES - Extension is ready for production
- [ ] NO - Document failing tests below

### Failing Tests (if any):
```
List any failing tests here with details:
1. Test name: [details]
2. Test name: [details]
```

### Tested By: ________________
### Date: ________________
### Browser Version: Chrome ________________
### Extension Version: 2.1.0

---

## 📝 Notes

- If any test fails, check the browser console (F12) for errors
- Compare behavior with Version A when possible
- Report any unexpected behavior even if not listed here
- Test on multiple CheckoutChamp pages if possible
- Consider testing on different operating systems (Windows, Mac, Linux)

**Recommended Test Pages:**
- Various CheckoutChamp funnels (landing pages, checkout pages, upsell pages)
- Non-CheckoutChamp pages (to test error handling)
- Pages with and without A/B tests
- Simple funnels (2-3 pages) and complex funnels (10+ pages)
