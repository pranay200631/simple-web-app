# Simple Web Application for Render

A minimal, production-ready Node.js/Express web application that deploys to Render in minutes.

## 🚀 Quick Start

### Local Development (5 minutes)

```bash
# Install dependencies
npm install

# Start the development server
npm start

# Visit http://localhost:3000
```

### Deploy to Render (3 minutes)

1. **Push to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git push origin main
   ```

2. **Connect to Render**
   - Go to https://render.com
   - Sign up (free)
   - Create new Web Service
   - Connect your GitHub repository
   - Set Build: `npm install`
   - Set Start: `npm start`
   - Click Deploy

3. **Done!** 🎉
   - Render assigns you a public URL
   - Your app is live in 2-5 minutes

## 📁 Project Structure

```
.
├── server.js                 # Express server (main app)
├── package.json              # Node dependencies
├── .gitignore               # Git ignore rules
├── README.md                # This file
└── public/
    └── index.html           # Frontend UI
```

## 🌐 API Endpoints

### GET /
Returns the HTML homepage with interactive UI.

### GET /api/status
Returns server health status.
```json
{
  "status": "success",
  "message": "Server is running",
  "environment": "production",
  "timestamp": "2024-03-28T10:30:00.000Z"
}
```

### GET /api/hello/:name
Greets a user by name.
```
GET /api/hello/Alice
{
  "message": "Hello, Alice!",
  "timestamp": "2024-03-28T10:30:00.000Z"
}
```

## 🛠️ Customization

### Change Port
Edit `server.js`:
```javascript
const PORT = process.env.PORT || 8000;  // Change 8000 to your port
```

### Add Dependencies
```bash
npm install <package-name>
npm install --save-dev <dev-package>
```

Update `package.json` scripts as needed.

### Add Routes
Edit `server.js` to add new endpoints:
```javascript
app.get('/api/users', (req, res) => {
  res.json([{ id: 1, name: 'John' }]);
});
```

### Update Frontend
Edit `public/index.html` to change the UI.

## 📊 Monitoring

### View Live Logs
In Render Dashboard → Your Service → Logs

### Check Deployment Status
In Render Dashboard → Events

### Track Performance
- Monitor response times in browser DevTools
- Check Render metrics for CPU/memory usage

## 🔧 Environment Variables

Add secrets safely in Render Dashboard:

1. Go to **Environment**
2. Add key-value pairs (e.g., `API_KEY`, `DATABASE_URL`)
3. Access in code: `process.env.API_KEY`

Example:
```javascript
const apiKey = process.env.API_KEY;
const dbUrl = process.env.DATABASE_URL;
```

## 📦 Deployment Details

**Framework**: Express.js (Node.js)  
**Runtime**: Node 18.x  
**Port**: Automatically set by Render  
**Build Command**: `npm install`  
**Start Command**: `npm start`

## 🆓 Free Tier

Render's free tier gives you:
- Public web hosting
- Automatic GitHub deployments
- 750 hours/month runtime
- Services spin down after 15 min inactivity

⚠️ Note: First request after idle may take ~30 seconds (cold start).

Upgrade to **Starter** ($7/month) for always-on service.

## 📚 Learn More

- [Express.js Documentation](https://expressjs.com)
- [Render Documentation](https://render.com/docs)
- [Node.js Best Practices](https://nodejs.org/en/docs)

## 🤝 Next Steps

1. Customize the app for your needs
2. Add a database (PostgreSQL, MongoDB, etc.)
3. Set up custom domain
4. Add environment variables
5. Implement error tracking (Sentry, etc.)

## 🐛 Troubleshooting

**App won't start?**
- Check logs in Render Dashboard
- Verify `npm start` works locally
- Ensure port is set correctly

**Deployment fails?**
- Check package.json syntax
- Verify dependencies are listed
- Look at build logs for errors

**Slow performance?**
- Upgrade from free tier
- Optimize database queries
- Add caching

## 📝 License

MIT - Feel free to use this for any project!

---

**Happy coding! 🎉**
