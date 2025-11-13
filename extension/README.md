# CheckoutChamp Funnel Navigator - Merged Version 3.0.0

This is the fully merged and stable version of the CheckoutChamp Funnel Navigator Chrome extension, combining all working features from both previous versions.

## Features

### Core Features
- **Funnel Data Extraction**: Automatically extracts funnel and page data from CheckoutChamp sites
- **Page Database**: Persistent storage and tracking of all visited funnels and pages
- **Favorites System**: Mark funnels and pages as favorites for quick access
- **Historical Tracking**: Tracks when funnels and pages were first/last seen
- **A/B Test Detection**: Identifies and highlights pages with A/B testing enabled
- **Quick Actions**: Direct links to edit funnels and pages in CheckoutChamp web builder

### Advanced Features (from Version 2)
- **Funnel Flow Analyzer**: Deep analysis of page structure and navigation flow
- **Page Context Bridge**: Access to CheckoutChamp's native page data and functions
- **Recent Pages**: Track and quickly access recently visited pages
- **Notes & Tags**: Add notes and tags to funnels for organization
- **Pinned Funnels**: Pin important funnels to the top of your database
- **Keyboard Shortcuts**: Productivity shortcuts for common actions
- **Auto-Refresh**: Optional auto-refresh of funnel data
- **Persistent Storage**: Save funnel data to local folder for backup/sync
- **Grid/List Views**: Toggle between different database view modes
- **Options Page**: Configurable settings for the extension

### Popup Features
- Filter pages by type, favorites, A/B tests, and new pages
- Bulk open selected pages or all pages
- Export funnel data to CSV
- Import/export historical data
- View detailed page information
- Copy preview/live/editor URLs
- Collapsible sections for better organization
- Recent activity timeline

### Database Features
- Search across all funnels and pages
- Filter by store/domain, page type, favorites, A/B tests
- Sort by name, date, page count
- View comprehensive funnel stats
- Open all pages in a funnel
- Recent activity timeline
- Grid and list view modes

## Installation

### From Source
1. Download or clone this repository
2. Open Chrome and navigate to `chrome://extensions/`
3. Enable "Developer mode" in the top right
4. Click "Load unpacked"
5. Select the `extension` folder

### From ZIP
1. Download the extension ZIP file
2. Extract to a folder on your computer
3. Follow steps 2-5 above

## Usage

### Basic Usage
1. Navigate to any CheckoutChamp funnel page
2. Click the extension icon to open the popup
3. View all pages in the current funnel
4. Click "Open Page" to visit individual pages
5. Use filters to find specific pages
6. Mark pages/funnels as favorites

### Database
1. Click "Open Database" in the popup
2. Browse all tracked funnels and pages
3. Use search and filters to find what you need
4. Click any page to view details or open it

### Funnel Flow Analysis
1. On any CheckoutChamp page, open the popup
2. Click "Analyze Funnel Flow"
3. View the extracted navigation flow
4. See all buttons and their destinations

### Quick Actions (for owned funnels)
1. Mark a funnel as "My Funnel" in the popup
2. Access edit buttons for the funnel and all pages
3. Quickly jump to the CheckoutChamp editor

### Keyboard Shortcuts
- `Ctrl+O`: Open all pages
- `Ctrl+Shift+O`: Open selected pages
- `Ctrl+A`: Select all pages
- `Ctrl+E`: Export to Excel
- `Ctrl+D`: Open database

## File Structure

\`\`\`
extension/
├── manifest.json              # Extension configuration
├── icon16.png, icon48.png, icon128.png  # Extension icons
├── content.js                 # Content script for data extraction
├── page-context-bridge.js     # Bridge to page context
├── popup.html/js              # Main popup interface
├── styles.css                 # Popup styles
├── database.html/js/css       # Database page
├── funnel-flow.html/js/css    # Flow visualization page
├── funnel-flow-analyzer.js    # Flow analysis script
├── options.html/js            # Settings page
├── utils.js                   # Utility functions
├── storage-helper.js          # Persistent storage helpers
├── reveal-hidden-content.js   # Hidden content revealer
└── README.md                  # This file
\`\`\`

## Key Improvements in v3.0.0

- ✅ Merged all working features from both versions
- ✅ Unified manifest with all necessary permissions
- ✅ Complete page context bridge for better data access
- ✅ Advanced flow analysis capabilities
- ✅ Full utilities library (recent pages, pins, notes, tags)
- ✅ Enhanced database with grid/list views
- ✅ Keyboard shortcuts for productivity
- ✅ Options page for configuration
- ✅ Persistent folder storage support
- ✅ No feature loss from either version

## Troubleshooting

### Extension not detecting funnel data
- Make sure you're on a CheckoutChamp funnel page
- Check that sessionStorage contains `funnelData`
- Try refreshing the page and reopening the extension

### Quick Actions not appearing
- Make sure you've checked "Mark as My Funnel"
- Only works for funnels you own/have access to

### Funnel Flow Analysis not working
- Ensure the page has loaded completely
- Check browser console for any errors
- Make sure the page has CheckoutChamp navigation elements

## Support

For issues, feature requests, or questions, please contact the extension developer or submit an issue to the repository.

## Version History

- **v3.0.0** (Current): Merged stable version with all features from both v1 and v2
- **v2.0.0**: Advanced features version with flow analysis
- **v1.0.0**: Basic funnel navigator version
