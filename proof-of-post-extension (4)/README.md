# Proof of Post - Chrome Extension

A Chrome extension that creates blockchain-verified timestamps for your social media posts using [OpenTimestamps](https://opentimestamps.org/) and the Bitcoin blockchain.

## Features

- **🔒 Privacy-First**: Your content never leaves your browser - only the SHA-256 hash is sent to timestamp servers
- **⛓️ Bitcoin-Anchored**: Timestamps are permanently recorded in the Bitcoin blockchain
- **🐦 Twitter/X Integration**: One-click timestamping directly on tweets
- **📜 Proof History**: Track all your timestamped content with status updates
- **✅ Verification**: Verify any content against its `.ots` proof file
- **📥 Exportable Proofs**: Download `.ots` files compatible with [opentimestamps.org](https://opentimestamps.org/)

## How It Works

1. **Capture**: Click the "Stamp" button on any tweet or paste content in the extension popup
2. **Hash**: A SHA-256 hash is generated locally (the actual content never leaves your browser)
3. **Submit**: The hash is sent to public OpenTimestamps calendar servers
4. **Pending**: The extension saves a "Pending" proof immediately
5. **Confirmation**: After ~2-3 hours (once a Bitcoin block is mined), the proof is upgraded with the full Merkle path
6. **Verify**: Download the `.ots` file and verify it at [opentimestamps.org](https://opentimestamps.org/)

## Installation

### From Source (Development)

1. Clone or download this repository:
   ```bash
   git clone <repository-url>
   cd proof-of-post-extension
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Build the extension:
   ```bash
   npm run build
   ```

4. Load in Chrome:
   - Open `chrome://extensions/`
   - Enable "Developer mode" (toggle in top-right)
   - Click "Load unpacked"
   - Select the `proof-of-post-extension` folder

### Files Required for Chrome

The extension needs these files in the root directory:
- `manifest.json`
- `popup.html`
- `dist/` folder (background.js, content.js, content.css, popup.js)
- `icons/` folder (icon16.png, icon32.png, icon48.png, icon128.png)

## Usage

### Timestamping a Tweet

1. Go to Twitter/X
2. Find any tweet you want to timestamp
3. Click the purple "Stamp" button in the tweet's action bar
4. Wait for confirmation - the button will turn green when complete

### Timestamping Custom Content

1. Click the extension icon in your browser toolbar
2. Go to the "✍️ Stamp" tab
3. Paste any text content you want to timestamp
4. Click "Create Timestamp Proof"

### Viewing Your Stamps

1. Click the extension icon
2. Go to the "📜 History" tab
3. View all your timestamps with their status (Pending/Confirmed)
4. Download `.ots` files or copy hashes

### Verifying a Proof

1. Click the extension icon
2. Go to the "🔍 Verify" tab
3. Paste the original content
4. Upload the `.ots` proof file
5. Click "Verify Proof"

Or use the official verifier at [opentimestamps.org](https://opentimestamps.org/)

## Technical Details

### OpenTimestamps Calendar Servers

The extension submits to multiple calendar servers for redundancy:
- `https://alice.btc.calendar.opentimestamps.org`
- `https://bob.btc.calendar.opentimestamps.org`
- `https://finney.calendar.eternitywall.com`

### Data Storage

All data is stored locally in `chrome.storage.local`:
- Original content (for reference)
- SHA-256 hash
- Platform and metadata
- Base64-encoded `.ots` proof file
- Timestamp status

### .ots File Format

The extension generates proper OpenTimestamps files compatible with:
- The official [ots-cli](https://github.com/opentimestamps/opentimestamps-client) tool
- The [opentimestamps.org](https://opentimestamps.org/) verification page
- Any OpenTimestamps-compatible verifier

## Development

### Project Structure

```
proof-of-post-extension/
├── manifest.json          # Chrome extension manifest (v3)
├── popup.html             # Extension popup UI
├── package.json           # NPM dependencies
├── webpack.config.js      # Build configuration
├── src/
│   ├── background.js      # Service worker (OTS logic)
│   ├── content.js         # Twitter/X injection script
│   ├── content.css        # Injected styles
│   └── popup.js           # Popup UI logic
├── dist/                  # Built files
└── icons/                 # Extension icons
```

### Building

```bash
# Development build with watch mode
npm run dev

# Production build
npm run build

# Clean dist folder
npm run clean
```

### Key Technologies

- **Chrome Extensions Manifest V3**: Modern extension architecture
- **Web Crypto API**: Native SHA-256 hashing
- **OpenTimestamps Protocol**: Bitcoin timestamping
- **Webpack**: Module bundling

## Privacy & Security

- **No Data Collection**: Your content is hashed locally and never sent to any server
- **Only Hashes Transmitted**: Calendar servers only receive SHA-256 hashes (irreversible)
- **Local Storage**: All proof data is stored locally in your browser
- **Open Source**: Full transparency of the codebase

## Limitations

- **Confirmation Time**: Bitcoin block confirmation takes ~2-3 hours
- **Content Changes**: Any modification to content will produce a different hash
- **Image Support**: Currently supports text only; images require the exact binary data

## Troubleshooting

### "Failed to submit to any calendar server"
- Check your internet connection
- Calendar servers may be temporarily unavailable - try again later

### Stamp stays "Pending" for more than 3 hours
- Click "Check for Upgrades" in the History tab
- The Bitcoin network may be congested

### .ots file doesn't verify on opentimestamps.org
- Ensure you're using the exact original content (no extra spaces/newlines)
- Pending stamps won't fully verify until Bitcoin confirmation

## License

MIT License - see LICENSE file for details.

## Credits

- [OpenTimestamps](https://opentimestamps.org/) - The timestamping protocol
- [javascript-opentimestamps](https://github.com/opentimestamps/javascript-opentimestamps) - Reference implementation
