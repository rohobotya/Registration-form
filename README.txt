# Order Form (Google Sheets + File Upload)

This form collects customer orders and sends them to a Google Sheet and uploads payment proof to Google Drive.

## Setup Instructions

1. Create a Google Sheet with columns:
   Timestamp | Name | Phone | City | Address | Discount | Payment Method | Payment Proof URL | Subtotal | Total

2. In the Sheet, go to **Extensions > Apps Script** and paste this script:

```javascript
function doPost(e) {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  var data = JSON.parse(e.postData.contents);

  // Save payment proof to Google Drive (create a folder first and copy its ID)
  var fileUrl = "";
  if (data.paymentProof) {
    var folder = DriveApp.getFolderById("YOUR_FOLDER_ID"); // Replace with your Drive folder ID
    var blob = Utilities.newBlob(Utilities.base64Decode(data.paymentProof.split(",")[1]), 
                                 data.paymentProof.split(",")[0].match(/:(.*?);/)[1], 
                                 "payment_" + new Date().getTime());
    var file = folder.createFile(blob);
    fileUrl = file.getUrl();
  }

  sheet.appendRow([
    new Date(),
    data.name,
    data.phone,
    data.city,
    data.address,
    data.discount,
    data.paymentMethod,
    fileUrl,
    data.subtotal,
    data.total
  ]);

  return ContentService.createTextOutput(
    JSON.stringify({ "result": "success" })
  ).setMimeType(ContentService.MimeType.JSON);
}
```

3. Save → Deploy → New Deployment → Web App → Access: "Anyone".  
4. Copy the Web App URL and replace `YOUR_GOOGLE_APPS_SCRIPT_WEBAPP_URL` in `index.html`.  
5. In the script, replace `YOUR_FOLDER_ID` with the ID of a Google Drive folder where you want to store uploaded payment proofs.  

## Usage
- Customers select payment method, upload proof, and submit order.  
- Data is stored in Google Sheets.  
- Payment proof file is saved in Google Drive, and its URL is saved in the sheet.  
