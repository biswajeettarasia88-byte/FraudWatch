# FraudWatch - OSINT Threat Intelligence Platform

## Overview
FraudWatch is an OSINT-based Automated Cyber Fraud Threat Intelligence platform for detecting and analyzing phishing URLs.

## Features
- Real-time URL analysis and risk scoring
- Interactive SOC dashboard with metrics
- Threat intelligence mapping by country
- Risk distribution visualization
- CSV export functionality
- Live monitoring capabilities

## Installation

1. Install dependencies:
```bash
npm install
```

2. Start development server:
```bash
npm run dev
```

3. Build for production:
```bash
npm run build
```

## Tech Stack
- React 18.3.1
- TypeScript
- Tailwind CSS v4
- Recharts (for data visualization)
- Radix UI components
- Vite

## Risk Scoring Algorithm

### Factors (0-100 points):
- Domain Age < 3 months: +25 points
- VirusTotal Malicious: +40 points
- URL Length > 60: +10 points
- High Special Characters: +10 points
- Suspicious Keywords: +10 points
- No HTTPS: +5 points

### Classification:
- LOW: 0-30 points
- MEDIUM: 31-60 points
- HIGH: 61-100 points

## Deployment

### Deploy to Vercel/Netlify:
Simply connect your GitHub repository and deploy!

### Deploy to your own server:
```bash
npm run build
# Upload the 'dist' folder to your web server
```

## License
MIT License - Free to use for educational and commercial purposes.

## Author
FraudWatch Team © 2026
