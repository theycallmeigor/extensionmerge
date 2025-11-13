# CheckoutChamp Funnel Navigator v3.0.0

**The ultimate tool for navigating, tracking, and analyzing CheckoutChamp funnels**

## Features

### Core Features (Stable)
- **Funnel Data Extraction** - Automatically detects and displays all pages in a CheckoutChamp funnel
- **Historical Tracking** - Tracks all funnels and pages you've visited over time
- **Favorites System** - Mark your favorite funnels and pages for quick access
- **A/B Test Detection** - Identifies pages with split testing enabled
- **Export to CSV** - Export funnel data to Excel-compatible format
- **Import/Export History** - Back up and restore your historical data
- **Quick Actions** - Fast access to edit URLs and page builders (for owned funnels)

### Advanced Features
- **Funnel Flow Analyzer** - Visualize page flow and navigation structure
- **Recent Pages Tracking** - See your most recently visited pages
- **Notes & Tags** - Add notes and tags to funnels for organization
- **Pinned Funnels** - Pin important funnels to the top
- **Hidden Content Revealer** - Show hidden sections on CheckoutChamp pages
- **Options/Settings Page** - Configure extension behavior
- **Page Context Bridge** - Enhanced access to CheckoutChamp's native functions

### Database Features
- **Grid/List View Toggle** - Choose your preferred view mode
- **Recent Activity Timeline** - See your browsing history at a glance
- **Advanced Filtering** - Filter by store, page type, favorites, A/B tests
- **Search Functionality** - Search across all funnels and pages
- **Sort Options** - Sort by date, name, or page count

## Installation

### From ZIP File
1. Download and extract the ZIP file
2. Open Chrome and go to `chrome://extensions/`
3. Enable "Developer mode" in the top right
4. Click "Load unpacked"
5. Select the extracted folder
6. The extension is now installed!

### For Developers
\`\`\`bash
git clone <repository-url>
cd checkoutchamp-funnel-navigator
# Load the extension folder in Chrome as described above
\`\`\`

## Usage

### Basic Usage
1. Navigate to any CheckoutChamp funnel page
2. Click the extension icon in your toolbar
3. View all pages in the funnel with their details
4. Click "Open Page" to visit individual pages
5. Use checkboxes to select multiple pages and open them at once

### Marking Owned Funnels
1. Open a funnel you own
2. Check "This is my funnel (I can edit it)"
3. Quick Actions will appear with edit buttons
4. Each page will show edit and copy URL options

### Using the Database
1. Click "Open Database" in the popup
2. Browse all tracked funnels
3. Use filters and search to find specific funnels/pages
4. Toggle between grid and list views
5. Check recent activity for quick access

### Funnel Flow Analyzer
1. Open any CheckoutChamp funnel page
2. Click "Analyze Funnel Flow" in the popup
3. View the visual flow diagram of the funnel
4. See page connections and navigation paths

## Keyboard Shortcuts

(Configure these in Chrome's extension shortcuts settings)

- `Ctrl+Shift+O` - Open all pages
- `Ctrl+Shift+S` - Select all pages
- `Ctrl+Shift+E` - Export to Excel
- `Ctrl+Shift+D` - Open database

## Data Storage

All data is stored locally in Chrome's storage:
- **Historical Data** - Tracks funnels and pages you've visited
- **Favorites** - Your favorited funnels and pages
- **Owned Funnels** - Funnels you've marked as owned
- **Recent Pages** - Your browsing history
- **Notes & Tags** - Your organizational data
- **Settings** - Your preferences

## Troubleshooting

### Extension not detecting funnel data
- Make sure you're on a CheckoutChamp page
- Wait for the page to fully load
- Try refreshing the page
- Check if the page has the CheckoutChamp data structure

### Data not persisting
- Check Chrome's storage quota
- Make sure the extension has proper permissions
- Try exporting and re-importing your data

### Buttons not working
- Reload the extension from `chrome://extensions/`
- Check the browser console for errors
- Make sure you have the latest version

## Version History

### v3.0.0 (Current)
- Merged stable core with advanced features
- Fixed async logic issues
- Fixed event listener bugs
- Stable popup and database functionality
- All advanced features working correctly

### v2.0.0
- Added advanced features (funnel flow, notes, tags, recent pages)
- Some async logic issues present

### v1.0.0
- Initial release with core functionality
- Stable but limited features

## Support

For issues or feature requests, please contact support.

## License

Proprietary - All rights reserved
