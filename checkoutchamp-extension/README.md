# CheckoutChamp Funnel Navigator v3.0.0

A Chrome extension for extracting and navigating CheckoutChamp funnel pages with database, search, favorites, and A/B test viewing.

## Features

### Core Features (Stable from Version A)
- Extract funnel and page data from CheckoutChamp sites
- Historical tracking database
- Favorites system
- A/B test detection
- Export to CSV
- Import/Export historical data
- Quick action buttons for editors, contacts, files

### Advanced Features (from Version B)
- Page Context Bridge for enhanced data extraction
- Funnel Flow Analyzer for visualizing page flows
- Recent pages tracking
- Notes and tags system
- Storage helper for persistent data
- Options page for settings
- Enhanced UI with better organization

## Installation

See [INSTALL.md](INSTALL.md) for detailed installation instructions.

## Usage

1. Navigate to a CheckoutChamp funnel page
2. Click the extension icon
3. Click "Capture Current Page" to extract data
4. View all captured data in the database
5. Use filters, search, and favorites to organize

## Version History

- v3.0.0 - Merged stable Version A with advanced features from Version B
- v2.0.0 - Version B with advanced features (had some bugs)
- v1.0.0 - Version A stable release

## File Structure

\`\`\`
checkoutchamp-extension/
├── manifest.json          # Extension configuration
├── popup.html/js         # Main popup interface (stable from V-A)
├── database.html/js      # Database view (stable from V-A)
├── content.js            # Content script (stable from V-A)
├── page-context-bridge.js # Enhanced data extraction (from V-B)
├── funnel-flow.html/js   # Flow analyzer (from V-B)
├── options.html/js       # Settings page (from V-B)
├── utils.js              # Utility functions (from V-B)
├── storage-helper.js     # Persistent storage (from V-B)
└── *.css                 # Styles
