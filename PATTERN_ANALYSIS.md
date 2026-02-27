# 🎯 Pattern-Based Transaction Analysis

The UPI Investigation Assistant now uses **pattern-based analysis** to explain exactly why each transaction was flagged. No AI training required - just clear, understandable rule-based detection.

## 🔍 **Detection Patterns**

### 1. **HIGH_VALUE_TRANSACTION** (Severity: HIGH)
- **Trigger**: Transaction > ₹50,000
- **Example**: TXN013 - ₹75,000 gaming transaction
- **Why flagged**: Unusually high amount compared to customer's average

### 2. **LOCATION_JUMP** (Severity: MEDIUM)
- **Trigger**: Different location from previous transaction
- **Example**: TXN014 - Mumbai customer transacting from Delhi
- **Why flagged**: Geographic impossibility or rapid travel

### 3. **DEVICE_SWITCH** (Severity: MEDIUM)
- **Trigger**: New device ID not used before
- **Example**: TXN003 - Customer using DEV003 instead of usual DEV001
- **Why flagged**: Potential account takeover or device sharing

### 4. **HIGH_VELOCITY** (Severity: HIGH)
- **Trigger**: 3+ transactions within 1 hour
- **Example**: Multiple rapid transactions
- **Why flagged**: Velocity attack or automated fraud

### 5. **HIGH_RISK_MERCHANT** (Severity: MEDIUM)
- **Trigger**: Transaction with "High" risk merchant
- **Example**: TXN005 - Fashion boutique with high risk rating
- **Why flagged**: Merchant category known for fraud

### 6. **UNUSUAL_TIME** (Severity: LOW)
- **Trigger**: Transaction between 11 PM - 5 AM
- **Why flagged**: Unusual activity hours

### 7. **BALANCE_DEPLETION** (Severity: MEDIUM)
- **Trigger**: Transaction leaves < ₹5,000 balance
- **Why flagged**: Financial distress or account drain

### 8. **REPEATED_FLAGS** (Severity: HIGH)
- **Trigger**: 2+ previously flagged transactions
- **Why flagged**: Pattern of suspicious behavior

## 📊 **Risk Scoring**

Each pattern adds points to the risk score:
- HIGH severity: +30 points
- MEDIUM severity: +15-20 points  
- LOW severity: +10 points

**Risk Levels:**
- **HIGH**: 60+ points
- **MEDIUM**: 30-59 points
- **LOW**: <30 points

## 🎨 **UI Features**

- **Color-coded patterns**: Red (HIGH), Yellow (MEDIUM), Blue (LOW)
- **Detailed explanations**: Why each pattern was triggered
- **Risk summary**: Overall assessment and score
- **Pattern breakdown**: Individual pattern analysis
- **Raw data**: Complete analysis export

## 🚀 **Benefits**

✅ **No AI required** - Pure rule-based logic
✅ **Explainable** - Clear reasons for each flag
✅ **Transparent** - Shows exactly which patterns triggered
✅ **Fast** - Instant analysis without API calls
✅ **Customizable** - Easy to add new patterns
✅ **Reliable** - Consistent results every time

## 🔧 **How It Works**

1. **Data Join**: Combines transaction, customer, and merchant data
2. **Pattern Matching**: Runs all 8 detection patterns
3. **Risk Calculation**: Sums pattern scores for overall risk
4. **Report Generation**: Creates detailed analysis report
5. **UI Display**: Shows results with color-coded patterns

The system now provides **clear, actionable explanations** for why each transaction was flagged, making fraud investigation transparent and efficient!
