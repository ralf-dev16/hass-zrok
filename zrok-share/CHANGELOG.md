# Changelog

All notable changes to this add-on will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.0.21] - 2026-12-25

### Changed
- **Breaking:** Update from zrok v1 to zrok v2 (2.0.12). The add-on creates a new zrok environment on first start,
  so **your public URL changes**. See "Upgrading to 0.0.21" in the documentation
- Pin the zrok version and verify its checksum instead of installing whatever release is the latest
- Update the base image from Debian 12 (bookworm) to Debian 13 (trixie)
- Update all GitHub Actions and pin third-party actions to fixed commits

### Removed
- **Breaking:** Support for armv7 (32-bit ARM), Home Assistant no longer publishes base images for it

### Fixed
- The image build now fails if zrok cannot be installed, instead of publishing a broken image
- Log shows only the plain public URL, and errors containing a link are no longer labelled as public URL
- `auto_restart: false` is now respected, before the add-on always restarted the share
- Error message for a rejected token (401) no longer claims that the token was already used

## [0.0.16] - 2026-01-28

### Fixed
- Export ZROK_ROOT environment variable to ensure zrok stores its environment in the persistent /data/.zrok directory
- This fixes the 401 Unauthorized error on container restart when zrok tried to re-enable with an already-used token

## [0.1.0] - 2026-01-18

### Added
- Initial release of zrok Share Add-on
- Public HTTPS share via zrok zero-trust networking
- Basic Authentication support (username/password)
- Auto-restart functionality for crash recovery
- Multi-architecture support (amd64, aarch64, armv7)
- External configuration storage to prevent lock-out scenarios
- Comprehensive logging with configurable log levels
- Automatic zrok environment setup and management
- Configuration validation and user-friendly error messages
- Complete documentation (README, DOCS, inline help)

### Features
- Zero-trust security via OpenZiti
- Automatic SSL certificates
- No port forwarding required
- No VPN configuration needed
- Works behind NAT and firewalls
- Persistent storage for zrok identity
- Support for Home Assistant OS, Supervised, and Container installations

### Configuration Options
- `zrok_token` - zrok invitation token (required)
- `backend_url` - Internal Home Assistant URL
- `basic_auth_username` - Optional Basic Auth username
- `basic_auth_password` - Optional Basic Auth password
- `share_mode` - Share type (public/private/reserved)
- `auto_restart` - Auto-restart on failure
- `log_level` - Logging verbosity (debug/info/warn/error)

### Documentation
- Quick start guide (README.md)
- Detailed documentation (DOCS.md)
- Configuration examples
- Troubleshooting guide
- Security best practices
- FAQ section

### Known Limitations
- Free tier: 10 GB/month transfer limit
- Dynamic URLs (custom domains require zrok Pro)
- Additional latency (~50-100ms) due to tunneling
- Not recommended for real-time video streaming

### Security
- End-to-end encryption via OpenZiti
- Support for HTTP Basic Authentication
- Secure token storage by Home Assistant
- No sensitive data in logs (passwords masked)
- Defense-in-depth architecture (3 security layers)

### Compatibility
- Home Assistant OS 2023.x and later
- Home Assistant Supervised 2023.x and later
- Home Assistant Container 2023.x and later
- zrok platform (latest)

---

## Future Releases

### Planned for [0.2.0]
- Status sensor for Home Assistant
- GitHub Actions CI/CD pipeline
- Automated multi-arch builds
- Community repository submission
- Add-on icon and branding
- Enhanced error recovery

### Planned for [0.3.0]
- Custom domain support (zrok Pro integration)
- Private share mode
- Advanced metrics and monitoring
- Integration with Home Assistant notifications
- Webhook support for share URL changes

### Under Consideration
- Multiple simultaneous shares
- Load balancing support
- Bandwidth usage statistics
- Share URL history
- Email notifications for URL changes
- Home Assistant entity for share URL
- OAuth integration

---

## Migration Guide

### From Manual zrok Installation

If you previously ran zrok manually:

1. Stop your manual zrok process
2. Install this add-on
3. Configure with your existing zrok token
4. The add-on will create a new zrok environment in `/data/.zrok2`
5. Your old zrok environment can be safely deleted

Note: You'll get a new public URL when using the add-on.

---

## Support

For bugs, feature requests, or questions:
- GitHub Issues: https://github.com/ralf-dev16/hass-zrok/issues
- GitHub Discussions: https://github.com/ralf-dev16/hass-zrok/discussions

---

**Legend:**
- `Added` - New features
- `Changed` - Changes to existing functionality
- `Deprecated` - Soon-to-be removed features
- `Removed` - Removed features
- `Fixed` - Bug fixes
- `Security` - Security improvements
