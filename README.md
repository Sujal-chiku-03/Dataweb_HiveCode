# PS1 UPI Investigation Assistant

A web application for analyzing UPI transaction fraud using Groq API for AI-powered investigation.

## Quick Start (10 minutes)

### 1. Get Groq API Key (2 minutes)
1. Go to https://console.groq.com/keys
2. Sign up and create a new API key
3. Copy the API key

### 2. Setup Environment (1 minute)
```bash
# Create .env file in server/ directory
echo "GROQ_API_KEY=your_api_key_here" > server/.env
```

### 3. Install Dependencies (2 minutes)
```bash
npm run install-all
```

### 4. Run Application (1 minute)
```bash
npm run dev
```

The app will be available at:
- Frontend: http://localhost:3000
- Backend: http://localhost:5000

## Features

- **CSV Upload**: Upload customers.csv, transactions.csv, merchants.csv
- **Transaction Analysis**: Select and analyze flagged transactions
- **AI-Powered Detection**: Uses Groq API for fraud pattern recognition
- **Visual Reports**: Timeline charts and structured JSON output
- **Banking UI**: Clean, professional interface with blue/grey theme

## Sample Data

The app includes 10 pre-configured fraud cases:
- Location jumps (unusual geographic patterns)
- Device swaps (multiple devices in short time)
- Velocity attacks (high frequency transactions)
- Merchant clustering (suspicious merchant patterns)

## API Endpoints

- `POST /upload/:type` - Upload CSV files
- `GET /transactions` - Get all transactions
- `POST /analyze/:txn_id` - Analyze specific transaction
- `GET /data/:type` - Get uploaded data

## Technology Stack

- **Backend**: Node.js, Express, Multer, Papa Parse
- **Frontend**: React, Vite, TailwindCSS, Chart.js
- **AI**: Groq API (Llama models)
- **Data Processing**: Pandas-style joins in JavaScript
