# Privacy Policy - AI Video Detector

**Last Updated:** January 2026

## Overview
AI Video Detector is a browser extension that helps users identify AI-generated videos on social media platforms. We are committed to protecting your privacy.

## Data Collection

### What We Collect
- **Video URLs**: When you browse supported platforms, we process video URLs to check for AI-generated content
- **Analysis Results**: Cached locally in your browser for faster subsequent lookups

### What We DO NOT Collect
- Personal information
- Browsing history
- Account credentials
- Video content itself

## Data Processing

### How We Process Data
1. Video URLs are hashed (converted to anonymous identifiers)
2. Hashes are sent to our analysis API
3. Results are cached locally and on our servers (anonymously)

### Third-Party Services
We use AI detection APIs (such as Hive AI) to analyze video content. Only video URLs are shared with these services - no personal data.

## Data Storage

### Local Storage
- Analysis results are cached in Chrome storage
- Cache expires after 7 days
- You can clear this data anytime via browser settings

### Server Storage
- Only anonymous hash-to-result mappings are stored
- No IP addresses or user identifiers are logged
- Data is used solely for caching and improving detection accuracy

## Your Rights

### You Can:
- Clear all local data via browser extension settings
- Disable the extension at any time
- Request deletion of any server-side data

### GDPR Compliance
- We do not process personal data
- No consent required as we only process anonymous technical data
- Contact us for data deletion requests

## Permissions Explained

| Permission | Why We Need It |
|------------|----------------|
| activeTab | To detect videos on the current page |
| storage | To cache results locally |
| Host permissions | To run on supported social media sites |

## Security
- All API communications use HTTPS
- No sensitive data is transmitted
- API keys are stored securely on our servers

## Changes to This Policy
We may update this policy occasionally. Significant changes will be announced via extension updates.

## Contact
For privacy concerns or data deletion requests:
- GitHub: https://github.com/nehrisavas/AIDetectorVideo
- Email: [your-email@example.com]

---

*This extension does not sell, share, or monetize any user data.*
