# Technical Details

## wWw NGPortal (Un-Sandboxed) Documentation

### Features

- Vapor web framework integration
- HTTP server with routing
- WebSocket support
- Static file serving
- Module system
- Real-time monitoring
- User-configurable ports and paths
- Un-sandboxed for full system access and DDNS functionality

### Architecture

- Feature-based organization
- Files under 100 lines each
- Clean MVVM pattern
- SwiftUI for interface
- Vapor for server logic

### Usage

1. Launch application
2. Configure server settings
3. Start web server
4. Monitor status in split-panel UI
5. Manage modules as needed

### Technical Details

- Swift 6.0 with full concurrency
- Vapor 4.x for HTTP
- SwiftUI for native macOS UI
- XPC for inter-process communication
- Drop folder for module integration

---

[Home](Home.md) • [NightGard System](../../NightGard.wiki/Home.md)
