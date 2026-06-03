# Fingerprint Browser

🎭 A powerful browser fingerprint management tool with multi-profile support for privacy protection and multi-account operations.

## Features

- 🎭 **Complete Fingerprint Spoofing**: Canvas, WebGL, Audio, Fonts, and more
- 👥 **Multi-Profile Management**: Create and manage unlimited browser profiles
- 🌐 **Proxy Support**: HTTP/HTTPS/SOCKS5 with automatic testing
- 🔒 **Data Isolation**: Complete cookie, localStorage, and cache isolation
- 🖥️ **Modern GUI**: Built with Electron, React, and Ant Design
- 🤖 **API Support**: RESTful API and WebSocket for automation
- 📊 **Fingerprint Detection**: Integrated testing tools

## Architecture

Built on a modern tech stack:

- **Frontend**: Electron + React + TypeScript + Ant Design
- **Browser Engine**: Puppeteer + Chrome/Chromium
- **Backend**: Node.js + Express
- **Database**: SQLite + File System

## Project Structure

```
fingerprint-browser/
├── src/
│   ├── main/           # Electron main process
│   ├── renderer/       # React UI
│   └── shared/         # Shared types and constants
├── data/               # Runtime data
├── docs/               # Documentation
└── resources/          # Assets and templates
```

## Core Modules

### 1. Fingerprint Engine
Generates and injects browser fingerprints including:
- User-Agent, Platform, Languages
- Screen resolution and hardware specs
- Canvas/WebGL/Audio fingerprints
- Font and WebRTC fingerprints

### 2. Profile Manager
- Create/edit/delete profiles
- Import/export configurations
- Profile grouping and tagging
- Batch operations

### 3. Browser Controller
- Launch and control browser instances
- Session management
- Real-time status monitoring

### 4. Proxy Manager
- Add and test proxies
- Automatic health checks
- Latency and location detection

## Getting Started

### Prerequisites

- Node.js >= 18.x
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/trys-tack/fingerprint-browser.git
cd fingerprint-browser

# Install dependencies
npm install

# Run in development mode
npm run dev

# Build for production
npm run build
```

## API

RESTful API endpoints:

```
POST   /api/profiles              # Create profile
GET    /api/profiles              # List profiles
GET    /api/profiles/:id          # Get profile
PUT    /api/profiles/:id          # Update profile
DELETE /api/profiles/:id          # Delete profile

POST   /api/browser/:id/launch    # Launch browser
POST   /api/browser/:id/close     # Close browser
GET    /api/browser/running        # Running browsers

POST   /api/proxies               # Add proxy
GET    /api/proxies               # List proxies
POST   /api/proxies/:id/test      # Test proxy
```

WebSocket for real-time updates on `ws://localhost:3000/ws`

## Documentation

- [Architecture Design](./ARCHITECTURE.md)
- [API Documentation](./docs/API.md)
- [Fingerprint Guide](./docs/FINGERPRINT_GUIDE.md)
- [Development Guide](./docs/DEVELOPMENT.md)

## Security & Compliance

⚠️ **Important Notice**:
- This tool is for **legal purposes only**: privacy protection, automated testing, and multi-account management
- **Prohibited uses**: fraud, abuse, illegal scraping, or any unlawful activities
- Users must comply with target websites' terms of service
- Proxy usage must comply with local laws and regulations

## Comparison

| Feature | Fingerprint Browser | AdsPower | Multilogin | GoLogin |
|---------|---------------------|----------|------------|---------|
| Open Source | ✅ | ❌ | ❌ | ❌ |
| Self-hosted | ✅ | ❌ | ❌ | ❌ |
| API Support | ✅ | ✅ | ✅ | ✅ |
| Price | Free | $9-699/mo | $99-399/mo | $24-149/mo |

## Development Roadmap

### Phase 1: Core Features (2-3 weeks)
- [x] Project setup
- [x] Type definitions
- [ ] Fingerprint engine
- [ ] Profile manager
- [ ] Browser controller
- [ ] Basic GUI

### Phase 2: Advanced Features (2 weeks)
- [ ] Proxy management
- [ ] Fingerprint detection
- [ ] Import/export
- [ ] Profile templates

### Phase 3: Polish & Extend (1-2 weeks)
- [ ] API development
- [ ] Performance optimization
- [ ] Documentation
- [ ] Testing

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT License - see [LICENSE](./LICENSE) for details

## Author

Created by Claude Code

---

**⚠️ Disclaimer**: This software is provided for educational and legitimate use only. The developers are not responsible for any misuse or illegal activities conducted with this tool.
