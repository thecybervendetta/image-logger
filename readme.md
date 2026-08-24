# 📸 Image Logger - Advanced Visitor Tracking

A powerful FastAPI-based image logger that tracks visitors with geolocation, browser fingerprinting, email alerts, and an interactive world map.

![Image Logger Demo](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

---

## ✨ Features

- 🎯 **Visitor Tracking** - Logs IP, geolocation, browser, and OS
- 🌍 **Interactive Map** - Real-time visitor locations on a world map
- 📧 **Email Alerts** - Get notifications for every new visitor
- 🔔 **Discord Webhook** - Detailed logs sent to your Discord channel
- 🛡️ **Smart Filtering** - Block specific IPs, countries, or ISPs
- 🖥️ **Browser Fingerprinting** - Screen resolution, timezone, language detection
- 🚀 **Serverless Ready** - Deploy on Vercel with persistent storage via Vercel KV

---

## 🛠️ Tech Stack

- **Backend**: FastAPI (Python)
- **Database**: Vercel KV (Redis)
- **Deployment**: Vercel
- **Map**: Leaflet.js with OpenStreetMap
- **APIs**: ip-api.com for geolocation

---

## 📦 Project Structure

image-logger/
├── api/
│ ├── main.py # Main application
│ └── templates/
│ └── map.html # Visitor map interface
├── requirements.txt # Python dependencies
├── vercel.json # Vercel deployment config
└── README.md


---

## 🚀 Quick Start

### Prerequisites

- Python 3.8+
- Vercel account (for deployment)
- Vercel KV database (or Redis)

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/image-logger.git
cd image-logger

2. Install Dependencies

pip install -r requirements.txt

3. Configure Environment Variables

Create a .env file:

# Discord Webhook
DISCORD_WEBHOOK=https://discord.com/api/webhooks/your-webhook-id

# Email Configuration
EMAIL_ENABLED=true
EMAIL_SENDER=your-email@gmail.com
EMAIL_PASSWORD=your-app-password
EMAIL_RECEIVER=admin@yourdomain.com

# Vercel KV (Redis)
KV_REST_API_URL=https://your-kv-url.vercel-storage.com
KV_REST_API_TOKEN=your-kv-token

4. Run Locally

uvicorn api.main:app --reload

Visit:
* http://localhost:8000 - Image logger endpoint
* http://localhost:8000/map - Interactive visitor map

☁️ Deploy to Vercel
1. Set Up Vercel KV

# Install Vercel CLI
npm i -g vercel

# Create KV database
vercel kv create image-logger-kv

# Get connection details
vercel kv list

2. Configure vercel.json

{
  "rewrites": [
    {
      "source": "/map",
      "destination": "/api/main"
    },
    {
      "source": "/(.*)",
      "destination": "/api/main"
    }
  ]
}

3. Add Environment Variables
In Vercel dashboard:
* Go to your project → Settings → Environment Variables
* Add all variables from .env

4. Deploy
# Push to GitHub
git add .
git commit -m "Deploy to Vercel"
git push origin main

# Or deploy directly
vercel --prod

🔧 Configuration Guide
Discord Webhook Setup
Open Discord → Server Settings → Integrations

Create a Webhook
Copy the webhook URL
Add to CONFIG["webhook"] in main.py

Email Alerts (Gmail)
Enable 2FA on your Gmail

Generate an App Password
Update EMAIL_CONFIG with your credentials

Filter Settings:
FILTERS = {
    "blocked_ips": ["192.168.1.1", "10.0.0.1"],
    "blocked_countries": ["North Korea", "Iran"],
    "blocked_isp": ["AWS", "Google Cloud"]
}

📊 Features in Detail
🔍 Visitor Data Collected
IP Address
Geolocation (Country, City, Region)
Coordinates (Latitude, Longitude)
ISP & ASN
VPN/Proxy Detection
Bot Detection
Browser & OS
Device Fingerprint
Screen Resolution
Timezone & Language

🗺️ Interactive Map
Real-time visitor locations
Click markers for visitor details
Auto-focus on visitor clusters
Recent visitor list sidebar

📧 Notifications
Discord: Rich embed with all visitor details
Email: Simple text alerts
Telegram (optional): Can be added

🛡️ Security & Privacy
Block specific IPs and countries
Filter out datacenter IPs (bots)
VPN/Proxy detection
No personal data stored permanently
GDPR compliant by design

🐛 Troubleshooting
Vercel KV Not Saving

# Ensure KV is imported correctly
from vercel_kv import kv
# Check if KV is connected
print(kv.ping())

Local Testing Without Vercel KV
# Use file-based logging for local dev
def save_visitor_log(ip, info, ua):
    with open("visitors.log", "a") as f:
        # Write to file

Map Not Loading :
Check if visitors data exists in main.py
Ensure templates/map.html is in correct directory
Visit /map endpoint directly

🔄 API Endpoints
Endpoint	Method	Description
/	GET	Image logger (main tracker)
/api/main	GET	Alternative tracker endpoint
/map	GET	Visitor map interface
/*	GET	Redirects to logger
🚦 Roadmap
□ Telegram notifications
□ Real-time dashboard
□ CSV/JSON export
□ Analytics dashboard
□ Custom webhook support
□ Multi-language support

🤝 Contributing
1. Fork the repository
2. Create your feature branch (git checkout -b feature/AmazingFeature)
3. Commit your changes (git commit -m 'Add some AmazingFeature')
4. Push to the branch (git push origin feature/AmazingFeature)
5. Open a Pull Request

📝 License
This project is for educational and research purposes only.

⚠️ Important:

Do not use for illegal activities
Always inform visitors about tracking
Comply with local privacy laws
Use responsibly and ethically

🙏 Credits
FastAPI - Web framework
Leaflet.js - Interactive maps
ip-api.com - Geolocation API
Vercel - Deployment platform

🎯 Quick Commands

# Install dependencies
pip install -r requirements.txt
# Run locally
uvicorn api.main:app --reload
# Deploy to Vercel
vercel --prod
# View logs
vercel logs your-app-name.vercel.app

Built with ❤️ for educational purposes. Use responsibly!