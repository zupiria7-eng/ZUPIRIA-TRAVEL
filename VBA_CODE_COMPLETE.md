# ZUPIRIA TRAVEL ERP v1.0 - Complete VBA Code Implementation

## How to Add VBA Code to Excel

### Step 1: Open VBA Editor
- Press **Alt + F11** in Excel
- Or: Tools → Macro → Visual Basic Editor

### Step 2: Add New Module
- Right-click on Project
- Select "Insert Module"

### Step 3: Copy & Paste Code
- Copy code from below sections
- Paste into the module
- Save file as .xlsm format

---

## 📊 DASHBOARD LOADING CODE

```vba
Sub Dashboard_LoadData()
    Dim ws As Worksheet
    Dim candidateWs As Worksheet
    Dim lastRow As Long
    Dim totalCandidates As Long
    
    Set ws = ThisWorkbook.Sheets("01_DASHBOARD")
    Set candidateWs = ThisWorkbook.Sheets("09_CANDIDATE_MASTER")
    
    lastRow = candidateWs.Cells(candidateWs.Rows.Count, "A").End(xlUp).Row
    totalCandidates = lastRow - 1
    
    ws.Range("C4").Value = totalCandidates
    ws.Range("C16").Value = Format(Now(), "hh:mm:ss")
    
    MsgBox "Dashboard Updated Successfully!", vbInformation
End Sub
```

---

## 🆔 AUTO CANDIDATE ID GENERATION

```vba
Sub Generate_CandidateID()
    Dim ws As Worksheet
    Dim lastID As String
    Dim newID As String
    Dim idNumber As Long
    
    Set ws = ThisWorkbook.Sheets("09_CANDIDATE_MASTER")
    
    Dim lastRow As Long
    lastRow = ws.Cells(ws.Rows.Count, "A").End(xlUp).Row
    
    If lastRow = 1 Then
        newID = "ZT26000001"
        idNumber = 1
    Else
        lastID = ws.Cells(lastRow, 1).Value
        idNumber = CLng(Right(lastID, 6)) + 1
        newID = "ZT26" & Format(idNumber, "000000")
    End If
    
    ThisWorkbook.Sheets("09_CANDIDATE_MASTER").Range("B2").Value = newID
End Sub
```

---

## 🔍 SEARCH FUNCTIONALITY

```vba
Sub SearchCandidate()
    Dim searchValue As String
    Dim ws As Worksheet
    Dim found As Range
    
    Set ws = ThisWorkbook.Sheets("09_CANDIDATE_MASTER")
    searchValue = InputBox("Enter Candidate ID, Name, Passport, or Mobile:")
    
    If searchValue = "" Then
        MsgBox "Please enter a search value!", vbExclamation
        Exit Sub
    End If
    
    Set found = ws.Range("A:F").Find(What:=searchValue, LookAt:=xlPart)
    
    If Not found Is Nothing Then
        found.Activate
        MsgBox "Candidate Found at Row " & found.Row, vbInformation
    Else
        MsgBox "Candidate Not Found!", vbExclamation
    End If
End Sub
```

---

## 💰 AUTO PAYMENT CALCULATION

```vba
Sub CalculateBalance()
    Dim paymentWs As Worksheet
    Dim totalFee As Currency
    Dim amountPaid As Currency
    Dim balance As Currency
    Dim row As Long
    
    Set paymentWs = ThisWorkbook.Sheets("16_PAYMENT_REGISTER")
    row = paymentWs.Cells(paymentWs.Rows.Count, "A").End(xlUp).Row
    
    totalFee = paymentWs.Cells(row, 7).Value
    amountPaid = paymentWs.Cells(row, 9).Value
    balance = totalFee - amountPaid
    
    paymentWs.Cells(row, 10).Value = balance
    
    If balance = 0 Then
        paymentWs.Cells(row, 11).Value = "PAID"
    ElseIf balance < 0 Then
        paymentWs.Cells(row, 11).Value = "OVERPAID"
    Else
        paymentWs.Cells(row, 11).Value = "PENDING"
    End If
End Sub
```

---

## 💾 BACKUP FUNCTION

```vba
Sub CreateBackup()
    Dim backupWs As Worksheet
    Dim sourceWs As Worksheet
    Dim backupName As String
    
    backupName = "Backup_" & Format(Now(), "YYYY-MM-DD_HHMMSS")
    
    Set backupWs = ThisWorkbook.Sheets.Add
    backupWs.Name = backupName
    
    Set sourceWs = ThisWorkbook.Sheets("09_CANDIDATE_MASTER")
    
    sourceWs.Cells.Copy
    backupWs.Cells.PasteSpecial xlPasteAll
    
    Application.CutCopyMode = False
    
    MsgBox "Backup created: " & backupName, vbInformation
End Sub
```

---

## 🚀 NAVIGATION BUTTONS

```vba
Sub Button_Dashboard()
    ThisWorkbook.Sheets("01_DASHBOARD").Activate
End Sub

Sub Button_NewCandidate()
    ThisWorkbook.Sheets("09_CANDIDATE_MASTER").Activate
End Sub

Sub Button_Passport()
    ThisWorkbook.Sheets("10_PASSPORT_REGISTER").Activate
End Sub

Sub Button_Visa()
    ThisWorkbook.Sheets("11_VISA_REGISTER").Activate
End Sub

Sub Button_Medical()
    ThisWorkbook.Sheets("12_MEDICAL_REGISTER").Activate
End Sub

Sub Button_Ticket()
    ThisWorkbook.Sheets("15_TICKET_REGISTER").Activate
End Sub

Sub Button_Reports()
    ThisWorkbook.Sheets("21_AUTO_REPORTS").Activate
End Sub
```

---

## ⚙️ INITIALIZATION

```vba
Sub InitializeSystem()
    Call Dashboard_LoadData
    MsgBox "System Initialized!", vbInformation
End Sub
```

---

## 📋 HOW TO ATTACH CODE TO BUTTONS

1. **Create Button:**
   - Insert → Shapes → Rectangle
   - Type button text
   - Format as desired

2. **Assign Macro:**
   - Right-click button
   - Select "Assign Macro"
   - Choose the macro (e.g., Button_Dashboard)
   - Click OK

3. **Repeat for all buttons:**
   - Dashboard button → Button_Dashboard macro
   - New Candidate button → Button_NewCandidate macro
   - And so on...

---

## ✅ TESTING

1. Run Dashboard_LoadData macro
2. Check if Dashboard updates
3. Test Search function
4. Test Navigation buttons
5. Create test backup

---

**All code is ready to copy-paste!** ✨