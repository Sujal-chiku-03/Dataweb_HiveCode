# 🧠 Smart Transaction Upload & Auto-Flagging

The system now accepts **any CSV transaction dataset** and automatically **flags suspicious transactions** with detailed explanations!

## 🚀 **How It Works**

### **1. Upload Any CSV**
- Supports any transaction CSV format
- Auto-detects field names (transaction_uuid, transaction_id, customer_uuid, customer_id, etc.)
- Flexible field mapping for compatibility

### **2. Auto-Flagging Engine**
Analyzes every transaction for **6 fraud patterns**:

#### **🔴 HIGH_VALUE_TRANSACTION**
- **Trigger**: Amount > ₹50,000
- **Risk Score**: +30
- **Why**: Unusually high transaction amount

#### **🟡 UNUSUAL_TIME**
- **Trigger**: Transaction between 11 PM - 5 AM
- **Risk Score**: +10
- **Why**: Late night/early morning activity

#### **🟡 ROUND_AMOUNT**
- **Trigger**: Round amount > ₹10,000 (e.g., ₹20,000, ₹50,000)
- **Risk Score**: +15
- **Why**: Potential transaction structuring

#### **🔴 HIGH_VELOCITY**
- **Trigger**: 3+ transactions within 1 hour for same customer
- **Risk Score**: +25
- **Why**: Potential velocity attack

#### **🟡 MULTIPLE_LOCATIONS**
- **Trigger**: Customer uses >2 different locations
- **Risk Score**: +20
- **Why**: Geographic impossibility

#### **🟡 MULTIPLE_DEVICES**
- **Trigger**: Customer uses >2 different devices
- **Risk Score**: +15
- **Why**: Potential account compromise

### **3. Risk Scoring**
- **LOW**: 0-29 points
- **MEDIUM**: 30-59 points
- **HIGH**: 60-100 points

## 📊 **Enhanced Transaction Table**

Now shows for each transaction:

| Column | What it Shows |
|---------|---------------|
| **Transaction ID** | Unique transaction identifier |
| **Customer ID** | Customer who made transaction |
| **Amount** | Transaction amount in ₹ |
| **Location** | Where transaction occurred |
| **Time** | When transaction occurred |
| **🏷️ Flags** | **Auto-detected fraud patterns** |
| **⚠️ Risk Level** | **Overall risk assessment** |
| **Action** | Analyze button for deep dive |

## 🎯 **Flag Display**

Each transaction shows:
- **🏷️ Flag Tags**: Yellow badges for each detected pattern
- **⚠️ Risk Level**: Color-coded risk indicator
  - 🔴 HIGH = Red badge
  - 🟡 MEDIUM = Orange badge  
  - 🟢 LOW = Green badge

## 📝 **Upload Feedback**

After uploading transactions, you get:
- ✅ **Success Message**: "Processed X transactions, flagged Y as suspicious"
- 📊 **Summary**: Total processed vs flagged count
- 🔄 **Auto-refresh**: Transaction table updates automatically

## 🔧 **Supported CSV Fields**

System auto-maps these field variations:
- **IDs**: transaction_uuid, transaction_id, txn_id
- **Customers**: customer_uuid, customer_id, cust_id
- **Amounts**: transaction_amount, amount, txn_amount
- **Locations**: transaction_location, location, city
- **Devices**: customer_device_id, device_id, device
- **Time**: transaction_timestamp, timestamp, date

## 🎨 **Example Upload**

1. **Click** "Transactions CSV" upload card
2. **Select** your transaction CSV file
3. **Wait** for processing
4. **See** auto-flagged transactions with explanations
5. **Click** "Analyze" for detailed investigation

## 🚀 **Benefits**

✅ **Universal**: Works with any transaction CSV
✅ **Instant**: Immediate flagging on upload
✅ **Explainable**: Clear reason for each flag
✅ **Visual**: Color-coded risk indicators
✅ **Comprehensive**: 6 different fraud patterns
✅ **Scalable**: Process thousands of transactions
✅ **Smart**: AI-enhanced analysis available

Upload any transaction dataset and get **instant fraud detection with clear explanations**! 🎉
