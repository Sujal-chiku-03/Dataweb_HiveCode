# 🚀 Quick Start Guide - PS1 UPI Investigation Assistant

## ⏱️ Total Time: 10 Minutes

### Step 1: Get Groq API Key (2 minutes)
1. Go to https://console.groq.com/keys
2. Sign up/login (free)
3. Click "Create Key" 
4. Copy the API key

### Step 2: Configure API Key (1 minute)
1. Create file: `server/.env`
2. Add: `GROQ_API_KEY=your_actual_api_key_here`
3. Save the file

### Step 3: Install Dependencies (2 minutes)
```bash
npm run install-all
```

### Step 4: Run Application (1 minute)
```bash
npm run dev
```

### Step 5: Test the App (4 minutes)
- Frontend: http://localhost:3000
- Backend: http://localhost:5000

## 🎯 Demo Flow

1. **Upload Tab**: Sample data is pre-loaded
2. **Transactions Tab**: See 10 flagged transactions
3. **Click "Analyze"** on any transaction
4. **Results Tab**: View AI-powered fraud analysis

## 📊 Sample Fraud Cases Included

- **Location Jumps**: Mumbai → Bangalore → Delhi (TXN001, TXN003, TXN014)
- **High Value**: ₹75,000 gaming transaction (TXN013)
- **Device Swaps**: Multiple devices for same customer (TXN001, TXN003, TXN008)
- **Velocity Attacks**: Multiple high-value transactions
- **Merchant Risk**: High-risk fashion boutique (TXN005, TXN015)

## 🔧 Tech Stack

- **Backend**: Node.js + Express + Groq API
- **Frontend**: React + Vite + TailwindCSS + Chart.js
- **Data Processing**: Pandas-style joins in JavaScript
- **AI**: Groq Llama 3 model for fraud detection

## 🚨 Important Notes

- The app starts with sample data - no CSV upload required
- Groq API is free and fast for development
- All data is local-only, no external storage
- Analysis includes risk scoring, reasoning, and recommendations

## 🎨 UI Features

- Clean banking interface (blue/grey theme)
- Real-time transaction analysis
- Interactive timeline charts
- Structured JSON reports
- Risk level indicators

Ready to demo! 🎉
