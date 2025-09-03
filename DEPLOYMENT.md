# Deployment Guide

## 🚀 DigitalOcean App Platform Deployment

This website is configured for automatic deployment to DigitalOcean App Platform.

### Prerequisites
- DigitalOcean account
- GitHub repository connected to DigitalOcean
- Domain name (optional)

### Automatic Deployment
1. **Push to GitHub**: Any push to the `main` branch triggers deployment
2. **DigitalOcean Builds**: App Platform automatically detects changes
3. **Instant Updates**: No build process - HTML files served directly

### Configuration Files
- `config/do-app.yaml` - Main deployment configuration
- `config/.do/` - DigitalOcean deployment files

### Manual Deployment (if needed)
1. Go to [DigitalOcean App Platform](https://cloud.digitalocean.com/apps)
2. Select your app: `new-horizon-precision`
3. Click "Deploy" to trigger manual deployment

### Troubleshooting
- **Build Errors**: Check that all HTML files are valid
- **Missing Files**: Ensure all assets use correct paths (`/assets/...`)
- **Deployment Issues**: Check DigitalOcean app logs

### No Build Required
This is a pure HTML site - no npm, no build tools, no waiting!
