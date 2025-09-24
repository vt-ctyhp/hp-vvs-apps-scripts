# HP VVS Sales Automation - Apps Script

This repository contains the Google Apps Script codebase for the HP USA and VVS Jewelry Co. sales automation system.

## Overview

This Apps Script project provides comprehensive sales automation functionality including:

- **Sales Menu & Workflow Management** (`v1_sales_menu.js`, `AssignSO_menu.js`)
- **3D Visualization & CAD Management** (`start3d_server.js`, `dlg_start3d_v1.html`)
- **Payment Processing** (`Payments_v1.js`, `Payment_Summary_v1.js`)
- **Client Status & Reporting** (`ClientStatus_v1.js`, `report_server.js`)
- **Diamond Management** (`Diamonds_v1.js`, `Diamonds_OrderApprove_v1.js`)
- **Appointment & Reminder System** (`Reminders_v1.js`, `followups_menu.js`)
- **Quotation Management** (`UpdateQuotation_v1.js`)
- **Audit & Compliance** (`Auditv1.js`)
- **Data Upload & Processing** (`01_UploadEndpoint.js`, `02_Workers.js`)

## File Structure

### Core Files
- `appsscript.json` - Project manifest
- `ScriptProperties.js` - Configuration and properties
- `00_Canon.js` - Core canonical functions
- `00_Lib.js` - Utility library functions
- `Resolver.js` - Resolution and routing logic

### UI Components
HTML dialog files for various features:
- `dlg_start3d_v1.html` - 3D CAD start dialog
- `dlg_assign_so_v1.html` - Sales order assignment
- `dlg_record_payment_v1.html` - Payment recording
- `dlg_client_status_v1.html` - Client status dashboard
- And many more...

### Specialized Modules
- **Upload System**: `01_UploadEndpoint.js`, `02_Workers.js`
- **Rendering**: `03_SummaryRenderer.js`
- **Ask System**: `04_AskController.js`, `05_AskCore.js`
- **Reminders**: `dv_reminders_constants.js`, `dv_queue_upserts.js`
- **Debug Tools**: `99_debug_utils.js`, `99_KnowledgePack_Exporter.js`

## Development Setup

### Prerequisites
- Node.js and npm installed
- Google Apps Script CLI (clasp) installed globally: `npm install -g @google/clasp`
- Google account with Apps Script API enabled

### Getting Started

1. **Authentication**:
   ```bash
   clasp login
   ```

2. **Pull latest changes**:
   ```bash
   clasp pull
   ```

3. **Push changes**:
   ```bash
   clasp push
   ```

4. **Deploy**:
   ```bash
   clasp deploy
   ```

### Project Configuration
The project is linked to Google Apps Script with ID: `1pN_KPC6M3j-Fj4YfUpDn7YRtLeJgBM_3D3AnyJ8ASwEy8XO6xj3Grm5h`

## Key Features

### Sales Management
- Comprehensive sales workflow automation
- Order assignment and tracking
- Client relationship management

### 3D Visualization
- CAD file management
- 3D model processing and display
- Revision request handling

### Payment Processing
- Payment recording and tracking
- Payment summary reports
- Financial audit trails

### Reporting & Analytics
- Client status reporting
- Sales performance dashboards
- Appointment summaries

### Diamond Management
- Diamond proposal system
- Order approval workflows
- Delivery confirmation
- Stone decision tracking

## Usage Notes

- This codebase integrates with Google Sheets, Google Drive, and other Google Workspace services
- Many functions rely on specific spreadsheet structures and data formats
- The system includes extensive error handling and logging
- UI components are built with HTML Service dialogs

## Deployment

Changes to this repository can be deployed to the live Apps Script project using:

```bash
clasp push
clasp deploy --description "Your deployment description"
```

## Support

This system supports the sales operations for HP USA and VVS Jewelry Co., providing automation for:
- Lead management
- Order processing
- Client communications
- Financial tracking
- Inventory management

## Security Notes

- The `.clasp.json` file contains the project ID and should be kept secure
- Script properties may contain sensitive configuration data
- Always test changes in a development environment before deploying to production

---

**Last Updated**: September 2024  
**Script ID**: 1pN_KPC6M3j-Fj4YfUpDn7YRtLeJgBM_3D3AnyJ8ASwEy8XO6xj3Grm5h  
**Files Count**: 70 files