# Installation Instructions

## Quick Install

1. **Download this extension**
   - Click the download button to get the ZIP file
   - Extract the ZIP to a folder on your computer

2. **Load into Chrome**
   - Open Chrome and go to `chrome://extensions/`
   - Enable "Developer mode" (toggle in top-right)
   - Click "Load unpacked"
   - Select the `checkoutchamp-extension` folder

3. **Done!**
   - The extension icon will appear in your toolbar
   - Click it to start using the extension

## What This Version Contains

### From Version A (Stable):
- Working popup UI with all buttons functional
- Stable database view with correct date formatting
- Clean content script communication
- All core features working perfectly

### From Version B (Advanced Features):
- Page Context Bridge for enhanced data extraction
- Funnel Flow Analyzer for flow visualization
- Utils library for recent pages, notes, tags
- Storage Helper for persistent data
- Options page for settings
- All CSS and UI improvements

### Manifest v3 Configuration:
- Proper permissions setup
- Page context bridge in MAIN world
- Content script in ISOLATED world
- Options page integration

## Testing Checklist

1. Click extension icon - popup should open correctly
2. Test "Capture Current Page" button
3. Open database view - dates should display correctly
4. Try all quick action buttons
5. Test export/import functionality
6. Check options page (right-click icon → Options)

## Troubleshooting

If you see "Manifest file is missing or unreadable":
- Make sure you selected the `checkoutchamp-extension` folder, not the parent folder
- Verify all files extracted properly
- Check that `manifest.json` exists in the folder

For other issues:
- Open Chrome DevTools (F12) to check for console errors
- Try reloading the extension from `chrome://extensions/`
