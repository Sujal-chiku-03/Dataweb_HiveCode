# 🔄 UPI Dataset Integration Complete

The system has been successfully updated to use your real UPI datasets instead of sample data!

## 📊 **Dataset Mapping**

### **UPI Customers Dataset** (`upi_customers.csv`)
- **Fields**: customer_uuid, full_name, age, upi_id, bank_name, account_number, ifsc_code, home_branch, registered_phone_number, registered_device_id, registered_ip_address, account_balance, last_transaction_amount, total_transactions_count, total_transactions_amount, account_open_date
- **Records**: 20+ customers
- **Integration**: Mapped to customer profile analysis

### **UPI Transactions Dataset** (`upi_transactions.csv`)
- **Fields**: transaction_uuid, customer_uuid, merchant_uuid, transaction_amount, transaction_timestamp, transaction_location, customer_device_id, customer_ip_address
- **Records**: 27 transactions
- **Integration**: Auto-flagged for amounts > ₹50,000
- **Key Features**: Location jumps, device switches, velocity analysis

### **UPI Merchants Dataset** (`upi_merchants.csv`)
- **Fields**: merchant_uuid, merchant_name, merchant_upi_id, merchant_bank_name, merchant_account_number, merchant_ifsc_code, merchant_bank_branch, merchant_bank_address, merchant_account_open_date
- **Records**: 16 merchants
- **Integration**: Risk level based on account number (>₹50M = High)

## 🎯 **Flagged Transactions in UPI Dataset**

Based on the new data, these transactions are automatically flagged:

### **High-Value Transactions (>₹50,000)**
- **TXN004**: ₹89,276 (CUST001 → MER009, Bangalore)
- **TXN009**: ₹81,746 (CUST001 → MER009, Chennai) 
- **TXN012**: ₹77,346 (CUST010 → MER010, Hyderabad)
- **TXN017**: ₹63,308 (CUST017 → MER013, Mumbai)

### **Pattern Analysis Available**
- **Location Jumps**: Hyderabad → Delhi → Bangalore → Chennai
- **Device Switches**: Multiple device IDs per customer
- **Transaction Velocity**: Same-day multiple transactions
- **Unusual Hours**: Early morning (5:24 AM) and late night transactions

## 🔧 **Backend Updates**

### **Data Loading**
```javascript
// Updated to load UPI datasets
const customers = await fs.readFile('upi_customers.csv');
const transactions = await fs.readFile('upi_transactions.csv'); 
const merchants = await fs.readFile('upi_merchants.csv');
```

### **Field Mapping**
```javascript
// Transaction field mapping
transactionsData = transactionsData.map(txn => ({
  ...txn,
  flagged: parseFloat(txn.transaction_amount) > 50000 ? 'true' : 'false',
  transaction_id: txn.transaction_uuid,
  customer_id: txn.customer_uuid,
  merchant_id: txn.merchant_uuid,
  amount: txn.transaction_amount,
  timestamp: txn.transaction_timestamp,
  location: txn.transaction_location,
  device_id: txn.customer_device_id,
  ip_address: txn.customer_ip_address
}));
```

### **Pattern Detection Updates**
- Uses `transaction_amount` instead of `amount`
- Uses `transaction_location` instead of `location`
- Uses `customer_device_id` instead of `device_id`
- Uses `transaction_timestamp` instead of `timestamp`

## 🎨 **Frontend Updates**

### **Transaction Table**
- Shows `transaction_uuid` as ID
- Shows `customer_uuid` as Customer ID
- Shows `transaction_amount` as Amount
- Shows `transaction_location` as Location
- Shows `transaction_timestamp` as Time

### **Analysis Results**
- Customer: `full_name`, `account_balance`, `total_transactions_count`
- Transaction: `transaction_uuid`, `transaction_amount`, `transaction_location`, `customer_device_id`

## 🚀 **Ready to Analyze**

The system now provides **real UPI transaction analysis** with:

✅ **Real Customer Data**: 20+ actual customer profiles
✅ **Real Transaction Data**: 27 actual UPI transactions  
✅ **Real Merchant Data**: 16 actual merchant records
✅ **Pattern Detection**: Location jumps, device switches, velocity
✅ **AI Analysis**: Groq-powered fraud insights
✅ **Risk Scoring**: Based on actual transaction patterns

## 🎯 **Test Scenarios**

1. **High-Value Analysis**: Analyze TXN004 (₹89,276)
2. **Location Jump**: CUST001 transactions across multiple cities
3. **Device Analysis**: Multiple device IDs for same customer
4. **Velocity Check**: Same-day transactions from same customer

Your UPI datasets are now fully integrated and ready for comprehensive fraud pattern analysis!
