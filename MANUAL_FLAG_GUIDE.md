# 📋 Manual Flag Mode - Explain Why Transactions Were Flagged

Perfect! The system now works with **pre-flagged transactions** and explains WHY they were flagged.

## 🎯 **How It Works**

### **1. Prepare Your CSV**
Add a flag column to your transaction CSV:

```csv
transaction_uuid,customer_uuid,merchant_uuid,transaction_amount,transaction_timestamp,transaction_location,customer_device_id,flagged
TXN001,CUST001,MER007,9879,2026-02-26 17:41:58,Hyderabad,DEV9358,true
TXN002,CUST001,MER009,2710,2026-02-26 11:09:58,Delhi,DEV6781,false
TXN003,CUST005,MER010,89276,2026-02-27 05:24:58,Bangalore,DEV6781,true
```

### **2. Supported Flag Columns**
System recognizes these column names for flags:
- `flagged` 
- `is_flagged`
- `suspicious`
- `is_suspicious`

Set any of these to **'true'** to mark transaction as flagged.

### **3. Upload & Analyze**
1. Upload your CSV with flag column
2. System finds all flagged transactions
3. For each flagged transaction, system analyzes **WHY** it might have been flagged
4. Shows detailed explanations with evidence

## 🔍 **Flag Analysis Engine**

For each **flagged** transaction, system analyzes:

### **💰 High Value Detection**
- **Trigger**: Amount > ₹50,000
- **Explanation**: "Transaction amount ₹89,276 exceeds high-value threshold (₹50,000)"
- **Evidence**: "Amount is extremely high for typical UPI transactions"

### **⏰ Unusual Time Detection**
- **Trigger**: Transaction between 11 PM - 5 AM
- **Explanation**: "Transaction at unusual hour: 2:00"
- **Evidence**: "Most legitimate transactions occur during business hours (6 AM - 10 PM)"

### **🔢 Round Amount Detection**
- **Trigger**: Round amount > ₹10,000 (e.g., ₹20,000, ₹50,000)
- **Explanation**: "Round amount ₹75,000 suggests possible structuring"
- **Evidence**: "Legitimate transactions typically have varying amounts, structured transactions use round numbers"

### **🗺️ Multiple Locations Detection**
- **Trigger**: Same customer in different locations
- **Explanation**: "Customer activity detected in multiple locations: Mumbai, Bangalore, Delhi"
- **Evidence**: "Same customer transacting from different geographic locations within short timeframe"

### **📱 Multiple Devices Detection**
- **Trigger**: Same customer using different devices
- **Explanation**: "Customer used multiple devices: DEV6781, DEV9358, DEV001"
- **Evidence**: "Account compromise or shared account usage detected"

### **⚡ High Velocity Detection**
- **Trigger**: Multiple transactions in short time period
- **Explanation**: "3 transactions within 0.5 hours"
- **Evidence**: "High transaction frequency suggests automated activity or account takeover"

## 📊 **What You'll See**

### **Transaction Table**
| Column | Shows |
|---------|--------|
| **Flag Reason** | Detailed explanation of why transaction was flagged |
| **Risk Level** | Overall risk assessment (LOW/MEDIUM/HIGH) |
| **Action** | Analyze button for deep dive |

### **Analysis Results**
When you click "Analyze" on a flagged transaction:
- **Pattern Analysis**: Detailed breakdown of each detected pattern
- **AI Analysis**: Expert insights and recommendations
- **Evidence**: Specific reasons why each pattern is suspicious

## 🎯 **Example CSV Format**

```csv
transaction_uuid,customer_uuid,merchant_uuid,transaction_amount,transaction_timestamp,transaction_location,customer_device_id,flagged
TXN001,CUST001,MER007,75000,2026-02-26 14:30:00,Mumbai,DEV001,true
TXN002,CUST002,MER008,1200,2026-02-26 15:45:00,Chennai,DEV002,false
TXN003,CUST001,MER009,50000,2026-02-27 02:30:00,Bangalore,DEV003,true
```

## 🚀 **Benefits**

✅ **You Control**: You decide which transactions to flag
✅ **Explainable**: System explains WHY each was flagged  
✅ **Evidence-Based**: Each explanation includes supporting evidence
✅ **Flexible**: Supports multiple flag column names
✅ **Comprehensive**: 6 different analysis patterns
✅ **AI Enhanced**: Deep analysis available on demand

## 📝 **Quick Start**

1. **Add flag column** to your CSV (flagged/is_flagged/suspicious = 'true')
2. **Upload** via Transactions CSV upload
3. **See** why flagged transactions are suspicious
4. **Analyze** for detailed investigation

Now you have **full control** over which transactions to flag and get **clear explanations** for each! 🎉
