# 📊 ZUPIRIA TRAVEL ERP - 26 Sheet Workbook Structure

## Complete Sheet Documentation

---

## SECTION 1: HOME & NAVIGATION (2 Sheets)

### 00_START - Home Dashboard
```
ZUPIRIA TRAVEL ERP v1.0
Manpower Consultancy Management System

Navigation Buttons:
- Dashboard
- New Candidate
- Passport Register
- Visa Register
- Medical Register
- Ticket Register
- Payment Register
- Reports
- Backup
- Settings
```

### 01_DASHBOARD - KPI Overview
```
Metrics Displayed:
- Total Candidates (Auto count)
- Passport Pending (Auto count)
- Visa Applied (Auto count)
- Medical Pending (Auto count)
- Ticket Pending (Auto count)
- Total Collection (Auto sum)
- Outstanding Balance (Auto calc)
- Today's Departure (Auto count)
- Last Updated (Auto time)

Charts:
- Candidate Pipeline
- Revenue Trend
- Country Distribution
- Agent Performance
```

---

## SECTION 2: MASTER DATA (7 Sheets)

### 02_COMPANY_MASTER
Columns: Company ID | Name | Country | Contact | Email | Phone | Address | Status

### 03_EMPLOYER_MASTER
Columns: Employer ID | Name | Company | Country | Contact | Demands | Status

### 04_AGENT_MASTER
Columns: Agent ID | Name | Mobile | Email | Commission % | Bank Details | Status

### 05_TRADE_MASTER
Columns: Trade ID | Name | Skill Level | Salary Range | Countries | Status

### 06_COUNTRY_MASTER
Columns: Country ID | Name | Currency | Exchange Rate | Visa Days | Status

### 07_VISA_TYPE_MASTER
Columns: Visa ID | Type | Country | Validity | Fee | Documents | Status

### 08_AIRLINE_MASTER
Columns: Airline ID | Name | IATA Code | Phone | Email | Routes | Status

---

## SECTION 3: OPERATIONS (9 Sheets)

### 09_CANDIDATE_MASTER (Main Entry)
```
Key Fields:
- Candidate ID (Auto)
- Name, Father Name, DOB
- Mobile, Email, Address
- Aadhaar, Passport Number
- Trade, Country, Company, Agent
- Status, Registration Fee
- Amount Paid, Balance
```

### 10_PASSPORT_REGISTER
```
Status Tracking:
- Received
- Submitted to Embassy
- Returned
- Current Location
```

### 11_VISA_REGISTER
```
Visa Status:
- Applied
- Approved
- Rejected
- Stamped
- Expiry Tracking
```

### 12_MEDICAL_REGISTER
```
Medical Tracking:
- Appointment Date
- Medical Centre
- Result (Fit/Unfit)
- GAMCA Number
- Medical Validity
```

### 13_BIOMETRIC_REGISTER
- Appointment
- Completion Status
- Reference Number

### 14_EMBASSY_REGISTER
- Submission Date
- Embassy Name
- Status
- Collection Date

### 15_TICKET_REGISTER
- Airline
- PNR Number
- Flight Date
- Departure/Arrival Time
- Seat Number
- Ticket Status

### 16_PAYMENT_REGISTER
```
Fee Breakdown:
- Registration Fee
- Medical Fee
- Visa Fee
- Ticket Fee
- Service Charge
- Total Amount
- Amount Paid
- Balance Due
- Payment Mode
```

### 17_DOCUMENT_REGISTER
- Document Type
- Upload Date
- File Status
- Document Validity
- Expiry Alert

---

## SECTION 4: FOLLOW-UP & TRACKING (3 Sheets)

### 18_FOLLOW_UP_CRM
- Candidate ID
- Follow-up Type
- Last Contact Date
- Next Follow-up Date
- Status
- Remarks
- Follow-up History

### 19_DEPARTURE_SCHEDULE
- Candidate Name
- Flight Date
- Airline
- Destination
- Pre-departure Checklist
- Departure Status

### 20_REMINDERS
- Auto Passport Expiry Alerts
- Auto Visa Expiry Alerts
- Medical Pending Reminders
- Payment Overdue Alerts
- Ticket Booking Reminders

---

## SECTION 5: REPORTS & EXPORT (3 Sheets)

### 21_AUTO_REPORTS
```
Available Reports:
- Daily Report
- Weekly Report
- Monthly Report
- Country-wise Report
- Company-wise Report
- Agent-wise Report
- Trade-wise Report
- Passport Pending
- Visa Pending
- Medical Pending
- Ticket Pending
- Payment Due
- Departure Report
```

### 22_PRINT_FORMS
```
Print Templates:
- Candidate Registration Form
- Passport Receiving Slip
- Passport Return Slip
- Payment Receipt
- Visa Application Form
- Medical Form
- Joining Report
- Candidate Profile
```

### 23_PDF_EXPORT
- Export Reports to PDF
- Export Forms to PDF
- Batch PDF Export
- Email PDF

---

## SECTION 6: SETTINGS & SUPPORT (2 Sheets)

### 24_SETTINGS
```
Configuration:
- Company Information
- Office Address & Contact
- System Settings (Currency, Date Format)
- User Management
- Email Settings
- Notification Settings
- Backup Settings
- Report Settings
```

### 25_BACKUP
```
Data Management:
- Create Backup
- View Backup History
- Restore Backup
- Backup Verification
- Download Backup
```

### 26_DATA_REFERENCE
```
Reference Data:
- Master Lists (Companies, Agents, Trades)
- Lookup Tables
- Status Reference
- Document Types
- Visa Types by Country
- Calculation Rules
- System Defaults
- Validation Rules
```

---

## 📋 SHEET SUMMARY

```
Total Sheets: 26
Navigation: 2
Masters: 7
Operations: 9
Tracking: 3
Reports: 3
Support: 2

Total Reports: 30+
Total Forms: 10+
Auto Calculations: 100+
Data Validation: Complete
```

---

For detailed field information, see INSTALLATION_GUIDE.md and README.md