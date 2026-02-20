# Quick Start Guide

## Prerequisites
- Node.js installed (v14+)
- MongoDB running (local or Atlas)

## Step 1: Setup Backend

```bash
cd backend
npm install
```

Create `backend/.env`:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/villageconnect
JWT_SECRET=your_secret_key_here
NODE_ENV=development
```

Start backend:
```bash
npm run dev
```

## Step 2: Setup Frontend

Open a new terminal:

```bash
cd frontend
npm install
```

(Optional) Create `frontend/.env`:
```env
REACT_APP_API_URL=http://localhost:5000/api
```

Start frontend:
```bash
npm start
```

## Step 3: Access the Application

- Frontend: http://localhost:3000
- Backend API: http://localhost:5000/api

## Step 4: Create Your First Account

1. Go to http://localhost:3000
2. Click "Sign Up"
3. Fill in your details
4. Start using the platform!

## Making an Admin Account

After registering, update the user role in MongoDB:

```javascript
// In MongoDB shell or Compass
db.users.updateOne(
  { email: "your-email@example.com" },
  { $set: { role: "admin" } }
)
```

Then logout and login again to access the Admin Dashboard.

## Troubleshooting

### MongoDB Connection Error
- Make sure MongoDB is running
- Check the MONGODB_URI in backend/.env
- For MongoDB Atlas, use the connection string from your cluster

### Port Already in Use
- Change PORT in backend/.env
- Update REACT_APP_API_URL in frontend/.env accordingly

### CORS Errors
- Make sure backend is running before starting frontend
- Check that API_URL in frontend matches backend port

