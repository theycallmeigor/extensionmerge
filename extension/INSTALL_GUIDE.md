# Installation Guide - CheckoutChamp Funnel Navigator v3.0.0

## Quick Install Instructions

### Step 1: Extract the Extension
If you received a ZIP file:
1. Extract the ZIP file to a permanent location on your computer
2. Remember this location - Chrome needs ongoing access to these files

### Step 2: Enable Developer Mode in Chrome
1. Open Google Chrome
2. Type `chrome://extensions/` in the address bar and press Enter
3. In the top right corner, toggle ON the **"Developer mode"** switch

### Step 3: Load the Extension
1. Click the **"Load unpacked"** button (top left)
2. Navigate to and select the `extension` folder you extracted
3. Click **"Select Folder"**

### Step 4: Verify Installation
1. You should see the extension card appear with:
   - Name: "CheckoutChamp Funnel Navigator"
   - Version: 3.0.0
   - Status: Enabled (toggle should be blue/on)
2. Look for the extension icon in your Chrome toolbar (top right)
   - If you don't see it, click the puzzle piece icon and pin it

## First Time Setup

### Test the Extension
1. Navigate to any CheckoutChamp funnel page
2. Click the extension icon
3. You should see the funnel data load automatically
4. Try clicking "Open Database" to verify database features work

### Configure Settings (Optional)
1. Right-click the extension icon
2. Select "Options"
3. Configure:
   - Auto-refresh settings
   - Persistent storage folder (optional)
   - Other preferences

### Enable Persistent Storage (Optional)
If you want to save funnel data to a local folder:
1. Open extension Options
2. Click "Configure Storage Folder"
3. Select a folder on your computer
4. Grant permission when prompted

## Troubleshooting

### Extension Icon Not Appearing
- Click the puzzle piece icon (Extensions menu) in Chrome toolbar
- Find "CheckoutChamp Funnel Navigator"
- Click the pin icon next to it

### Extension Not Loading
- Make sure Developer mode is enabled
- Try removing and re-loading the extension
- Check that all files are in the `extension` folder
- Verify the `manifest.json` file is present

### "Load unpacked" Button Greyed Out
- Make sure "Developer mode" is toggled ON
- Check you're using Chrome (not another Chromium browser)
- Try restarting Chrome

### Extension Not Detecting Funnels
- Make sure you're on an actual CheckoutChamp funnel page
- Refresh the page
- Check browser console (F12) for errors
- Verify sessionStorage contains `funnelData` (in Console tab, type: `sessionStorage.getItem('funnelData')`)

### Permission Errors
- Make sure you granted all permissions when loading the extension
- Try removing and re-loading the extension
- Check that host_permissions in manifest.json includes your domains

## Updating the Extension

When a new version is released:
1. Download the new version
2. Extract to the SAME location (or a new one)
3. Go to `chrome://extensions/`
4. Click the refresh icon on the extension card
5. Or remove the old version and load the new one

Note: Your data (favorites, history, notes) is stored in Chrome's storage and will persist across updates.

## Uninstalling

To remove the extension:
1. Go to `chrome://extensions/`
2. Find "CheckoutChamp Funnel Navigator"
3. Click "Remove"
4. Confirm removal

Note: This will delete all stored data (favorites, history, notes).

## Getting Help

If you encounter issues:
1. Check the README.md for feature documentation
2. Check browser console (F12) for error messages
3. Try the troubleshooting steps above
4. Contact the extension developer with:
   - Chrome version
   - Extension version
   - Description of the issue
   - Any error messages from console

## Tips

- **Pin the extension**: Click the puzzle piece → pin icon for quick access
- **Use keyboard shortcuts**: See README.md for productivity shortcuts
- **Export your data regularly**: Use the export feature to backup your funnel database
- **Mark your funnels**: Use "Mark as My Funnel" to enable quick edit actions
- **Explore the database**: The database page has powerful search and filtering
- **Try flow analysis**: Use "Analyze Funnel Flow" to map page navigation

Enjoy using CheckoutChamp Funnel Navigator! 🚀
