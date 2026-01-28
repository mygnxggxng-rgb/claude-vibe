# 🎯 Bankr AI - Complete Setup Tutorial

## Quick Start (5 Minutes)

### Step 1: Create Project Folder

```bash
mkdir bankr-ai-vercel
cd bankr-ai-vercel
```

### Step 2: Create Files

#### File 1: `package.json`
```bash
nano package.json
```

Paste:
```json
{
  "name": "bankr-ai-platform",
  "version": "1.0.0",
  "dependencies": {}
}
```

#### File 2: `vercel.json`
```bash
nano vercel.json
```

Paste:
```json
{
  "version": 2,
  "routes": [
    {
      "src": "/(.*)",
      "dest": "/index.html"
    }
  ]
}
```

#### File 3: `index.html`

```bash
nano index.html
```

Copy ENTIRE HTML code dari artifact "Bankr AI Platform - Vercel Deployment with Clawdbot Skill"

### Step 3: Deploy to Vercel

```bash
# Install Vercel CLI
npm install -g vercel

# Login
vercel login

# Deploy
vercel --prod
```

✅ **Done!** Your site is live at `https://your-project.vercel.app`

---

## 🦞 Advanced: Adding Clawdbot Skill

### Prerequisites

- Mac, Linux, or Windows with WSL2
- Node.js 18+
- npm atau pnpm

### Step 1: Install Clawdbot

```bash
# Install globally
npm install -g clawdbot@latest

# Verify installation
clawdbot --version
```

### Step 2: Run Onboarding Wizard

```bash
clawdbot onboard --install-daemon
```

Wizard will ask:

1. **Gateway mode**: Choose `local`
2. **Model provider**: Choose `Anthropic (Claude)`
3. **API Key**: Paste your Claude API key from console.anthropic.com
4. **Channels**: Skip for now (press Enter)
5. **Skills**: Yes (we'll add Bankr later)
6. **Background service**: Yes

### Step 3: Install Bankr Skill

#### Option A: From ClawdHub (Recommended)

```bash
# Check if ClawdHub is available
clawdhub --version

# Search for Bankr skill
clawdhub search bankr

# Install
clawdhub install bankr
```

#### Option B: Manual Installation

```bash
# Navigate to skills directory
cd ~/.clawdbot/skills

# Clone Bankr skill
git clone https://github.com/BankrBot/clawdbot-skill.git bankr

# Go back
cd -
```

### Step 4: Configure Bankr Skill

```bash
# Open config
nano ~/.clawdbot/clawdbot.json
```

Add Bankr skill configuration:

```json
{
  "skills": {
    "entries": {
      "bankr": {
        "enabled": true,
        "env": {
          "BANKR_WALLET_ADDRESS": "0xYourWalletAddress"
        }
      }
    }
  }
}
```

Save and exit (Ctrl+X, then Y, then Enter)

### Step 5: Restart Gateway

```bash
# Restart to load new skill
clawdbot gateway restart

# Check if Bankr skill is loaded
clawdbot skills list
```

You should see:
```
✅ bankr - Bankr AI trading skill (enabled)
```

### Step 6: Test Bankr Skill

```bash
# Send a message to test
clawdbot message send --to test --message "Check my Bankr balance"

# Or via WebChat
clawdbot gateway --port 18789
```

Open browser: `http://localhost:18789`

---

## 🔗 Connecting Web Platform to Clawdbot

### Option 1: Tunnel with Ngrok (Easiest for Testing)

```bash
# Install ngrok
npm install -g ngrok

# Start clawdbot gateway
clawdbot gateway --port 18789

# In another terminal, create tunnel
ngrok http 18789
```

Copy the HTTPS URL (e.g., `https://abc123.ngrok.io`)

Update your web platform's `index.html`:

```javascript
// Replace Claude API endpoint with clawdbot
const CLAWDBOT_URL = 'https://abc123.ngrok.io/api/chat';

async function sendMessage() {
    const response = await fetch(CLAWDBOT_URL, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ message: userMessage })
    });
    // ... rest of code
}
```

Redeploy:
```bash
vercel --prod
```

### Option 2: Deploy Clawdbot on Cloud (Production)

#### Using Railway

```bash
# Install Railway CLI
npm install -g @railway/cli

# Login
railway login

# Initialize project
railway init

# Deploy
railway up

# Get URL
railway domain
```

#### Using Render

1. Create `Dockerfile`:

```dockerfile
FROM node:18-alpine

RUN npm install -g clawdbot@latest

WORKDIR /app

COPY . .

EXPOSE 18789

CMD ["clawdbot", "gateway", "--port", "18789", "--verbose"]
```

2. Create `render.yaml`:

```yaml
services:
  - type: web
    name: clawdbot-bankr
    env: docker
    dockerfilePath: ./Dockerfile
    envVars:
      - key: ANTHROPIC_API_KEY
        sync: false
```

3. Connect to Render and deploy

### Option 3: VPS Deployment (Full Control)

```bash
# SSH to your VPS
ssh user@your-vps-ip

# Update system
sudo apt update && sudo apt upgrade -y

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install clawdbot
sudo npm install -g clawdbot@latest

# Run onboarding
clawdbot onboard --install-daemon

# Install Bankr skill
cd ~/.clawdbot/skills
git clone https://github.com/BankrBot/clawdbot-skill.git bankr

# Configure and restart
nano ~/.clawdbot/clawdbot.json
# Add Bankr config as shown above

clawdbot gateway restart

# Setup reverse proxy with Nginx
sudo apt install nginx -y
sudo nano /etc/nginx/sites-available/clawdbot
```

Nginx config:
```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:18789;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

```bash
# Enable site
sudo ln -s /etc/nginx/sites-available/clawdbot /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx

# Setup SSL with Let's Encrypt
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d your-domain.com
```

---

## 🎨 Customization

### Change Branding

Edit `index.html`:

```html
<!-- Line 25 - Change logo and name -->
<h1 class="text-2xl font-bold">🚀 Your Brand</h1>
<span class="ml-3 text-sm opacity-90">Powered by Your Tech</span>
```

### Add Custom Styling

```html
<style>
    .gradient-bg {
        background: linear-gradient(135deg, #your-color-1 0%, #your-color-2 100%);
    }
</style>
```

### Add Analytics

```html
<!-- Before </head> -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

---

## 📊 Monitoring & Logs

### Vercel Logs

```bash
# View deployment logs
vercel logs

# Stream real-time logs
vercel logs --follow
```

### Clawdbot Logs

```bash
# View gateway logs
clawdbot logs

# Stream logs
clawdbot logs --follow

# Filter for Bankr skill
clawdbot logs --follow | grep bankr
```

### Error Tracking

Add Sentry:

```html
<script src="https://browser.sentry-cdn.com/7.91.0/bundle.min.js"></script>
<script>
  Sentry.init({ dsn: 'YOUR_SENTRY_DSN' });
</script>
```

---

## 🧪 Testing

### Test Bankr Skill Locally

```javascript
// In browser console (on your deployed site)
console.log('Testing Bankr skill integration...');

// Simulate trade
const testTrade = async () => {
    const response = await fetch('https://api.anthropic.com/v1/messages', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'x-api-key': 'your-api-key'
        },
        body: JSON.stringify({
            model: 'claude-sonnet-4-20250514',
            max_tokens: 1024,
            messages: [{
                role: 'user',
                content: 'Buy 0.01 ETH on Base using Bankr'
            }]
        })
    });
    
    const data = await response.json();
    console.log(data);
};

testTrade();
```

### Test Clawdbot Connection

```bash
# Test from command line
curl -X POST http://localhost:18789/api/message \
  -H "Content-Type: application/json" \
  -d '{"message":"Hello Bankr skill"}'
```

---

## 🚨 Common Issues & Solutions

### Issue 1: "Skill not found"

**Solution:**
```bash
# List installed skills
clawdbot skills list

# Reinstall Bankr
cd ~/.clawdbot/skills
rm -rf bankr
git clone https://github.com/BankrBot/clawdbot-skill.git bankr

# Restart
clawdbot gateway restart
```

### Issue 2: "Gateway not responding"

**Solution:**
```bash
# Check if gateway is running
ps aux | grep clawdbot

# Kill and restart
pkill -f clawdbot
clawdbot gateway --port 18789 --verbose
```

### Issue 3: "Vercel deployment failed"

**Solution:**
```bash
# Clear .vercel cache
rm -rf .vercel

# Redeploy
vercel --prod --force
```

### Issue 4: "CORS error"

**Solution:**
Add to `vercel.json`:
```json
{
  "headers": [
    {
      "source": "/api/(.*)",
      "headers": [
        { "key": "Access-Control-Allow-Origin", "value": "*" },
        { "key": "Access-Control-Allow-Methods", "value": "GET, POST, OPTIONS" },
        { "key": "Access-Control-Allow-Headers", "value": "Content-Type" }
      ]
    }
  ]
}
```

---

## 📈 Performance Optimization

### 1. Enable Caching

```json
// vercel.json
{
  "headers": [
    {
      "source": "/assets/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, max-age=31536000, immutable"
        }
      ]
    }
  ]
}
```

### 2. Optimize Images

Use Vercel Image Optimization:

```html
<img src="/_next/image?url=/logo.png&w=128&q=75" />
```

### 3. Minimize JavaScript

Use terser:

```bash
npm install -g terser
terser index.html -c -m -o index.min.html
```

---

## 🎓 Learning Resources

### Vercel
- [Vercel Documentation](https://vercel.com/docs)
- [Deployment Guide](https://vercel.com/docs/deployments/overview)

### Clawdbot
- [Official Docs](https://docs.molt.bot)
- [Skills Guide](https://docs.molt.bot/tools/skills)
- [ClawdHub](https://clawdhub.com)

### Bankr
- [Bankr Bot](https://bankr.bot)
- [Bankr Documentation](https://docs.bankr.bot)

### Claude AI
- [Claude API Docs](https://docs.anthropic.com)
- [Prompt Engineering](https://docs.anthropic.com/claude/docs/prompt-engineering)

---

## 💡 Pro Tips

1. **Use Environment Variables**
   - Never commit API keys
   - Use `.env.local` for development
   - Set in Vercel dashboard for production

2. **Monitor Usage**
   - Track Claude API tokens
   - Monitor Vercel bandwidth
   - Set up alerts for high usage

3. **Regular Updates**
   ```bash
   # Update clawdbot
   npm update -g clawdbot
   
   # Update skills
   clawdbot skills update --all
   ```

4. **Backup Configuration**
   ```bash
   # Backup clawdbot config
   cp ~/.clawdbot/clawdbot.json ~/clawdbot-backup.json
   
   # Backup skills
   tar -czf skills-backup.tar.gz ~/.clawdbot/skills/
   ```

---

## 🎉 Success!

You now have:
✅ Web platform deployed on Vercel
✅ Clawdbot running with Bankr skill
✅ Claude AI integration
✅ Real crypto trading capabilities

**Next Steps:**
1. Share your deployment URL
2. Test with small amounts first
3. Monitor trades and performance
4. Customize for your needs

**Need Help?**
- GitHub Issues: https://github.com/BankrBot/clawdbot-skill/issues
- Discord: Join Clawdbot community
- Twitter: @bankrbot

---

**⚠️ Final Reminder**: Always DYOR (Do Your Own Research). Start with small amounts. Crypto trading is risky. This platform is for educational purposes.
