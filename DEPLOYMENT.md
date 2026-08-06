# CuraBot Deployment Guide

## 🚀 Deployment Setup

### Frontend - Vercel Deployment

1. **Push your code to GitHub**
2. **Go to [Vercel](https://vercel.com)**
3. **Import your repository**
4. **Configure build settings:**
   - Framework Preset: `Vite`
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Install Command: `npm install`

5. **Set Environment Variables:**
   ```
   VITE_GEMINI_API_KEY=AIzaSyDwfNLwUdSZ-0qg52n663sNQmtBn9RwhL0
   VITE_API_BASE_URL=https://curabot-backend.onrender.com/api
   ```

### Backend - Render Deployment

1. **Push your code to GitHub**
2. **Go to [Render](https://render.com)**
3. **Create a new Web Service**
4. **Connect your repository**
5. **Configure settings:**
   - Name: `curabot-backend`
   - Environment: `Node`
   - Build Command: `npm install && npm run build`
   - Start Command: `npm start`
   - Plan: `Free`

6. **Set Environment Variables:**
   ```
   NODE_ENV=production
   PORT=5000
   MONGODB_URI=your_mongodb_atlas_connection_string
   JWT_SECRET=your_jwt_secret_key
   GEMINI_API_KEY=AIzaSyDwfNLwUdSZ-0qg52n663sNQmtBn9RwhL0
   ```

### Database - MongoDB Atlas

1. **Create MongoDB Atlas account**
2. **Create a new cluster**
3. **Create database user**
4. **Whitelist IP addresses (0.0.0.0/0 for all)**
5. **Get connection string**
6. **Add to Render environment variables**

## 🔧 Environment Variables

### Frontend (.env.production)
```
VITE_GEMINI_API_KEY=AIzaSyDwfNLwUdSZ-0qg52n663sNQmtBn9RwhL0
VITE_API_BASE_URL=https://curabot-backend.onrender.com/api
```

### Backend (Render Environment Variables)
```
NODE_ENV=production
PORT=5000
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/curabot
JWT_SECRET=your_super_secret_jwt_key_here
GEMINI_API_KEY=AIzaSyDwfNLwUdSZ-0qg52n663sNQmtBn9RwhL0
```

## 📋 Deployment Checklist

- [ ] Code pushed to GitHub
- [ ] MongoDB Atlas cluster created
- [ ] Backend deployed to Render
- [ ] Environment variables set on Render
- [ ] Frontend deployed to Vercel
- [ ] Environment variables set on Vercel
- [ ] Health check working: `https://curabot-backend.onrender.com/api/health`
- [ ] Frontend connecting to backend successfully
- [ ] Admin login working: admin@curabot.com / curabot@admin1

## 🌐 URLs

- **Frontend**: https://your-app.vercel.app
- **Backend**: https://curabot-backend.onrender.com
- **Health Check**: https://curabot-backend.onrender.com/api/health

## 🔍 Troubleshooting

### Common Issues:

1. **CORS Errors**: Make sure your frontend URL is added to CORS origins in backend
2. **Database Connection**: Verify MongoDB Atlas connection string and IP whitelist
3. **Environment Variables**: Double-check all environment variables are set correctly
4. **Build Errors**: Check build logs in Vercel/Render dashboards

### Health Checks:

- Backend health: `GET /api/health`
- Database connection: Check Render logs for MongoDB connection success
- Frontend build: Check Vercel deployment logs
