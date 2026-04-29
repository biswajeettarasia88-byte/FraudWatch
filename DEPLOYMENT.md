# FraudWatch Deployment Guide

## Quick Start

### Local Development
1. Extract the zip file
2. Run `npm install`
3. Run `npm run dev`
4. Open http://localhost:5173

## Production Deployment

### Option 1: Vercel (Recommended)
1. Push code to GitHub
2. Go to https://vercel.com
3. Import your repository
4. Deploy automatically!

### Option 2: Netlify
1. Push code to GitHub
2. Go to https://netlify.com
3. Import your repository
4. Build command: `npm run build`
5. Publish directory: `dist`

### Option 3: Traditional VPS/Server
```bash
# Build the project
npm run build

# The 'dist' folder contains your static files
# Upload to your web server (Apache/Nginx)

# Nginx configuration example:
server {
    listen 80;
    server_name your-domain.com;
    
    root /var/www/fraudwatch/dist;
    index index.html;
    
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

### Option 4: Docker
```dockerfile
FROM node:18-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

## Environment Variables
This is a static frontend app, no environment variables needed!

## Features
- ✅ Zero backend required
- ✅ Pure static deployment
- ✅ Works on any web server
- ✅ CDN-friendly
- ✅ Lightning fast

## Support
For issues, please create a GitHub issue or contact support.
