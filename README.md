🚀 IIS Deployment & Database Access Automation

This project automates IIS website updates and database access management using a combination of Telegram bot, PowerShell scripts, and n8n workflows.

It includes role-based access control (RBAC), approval workflows, and centralized logging, making it suitable for controlled production environments.

    📌 Features
    ✅ IIS website update automation via PowerShell
    ✅ Database access granting with role validation
    ✅ Telegram bot command interface
    ✅ n8n workflow orchestration
    ✅ Role-based access control (RBAC)
    ✅ Approval-based execution flow
    ✅ Logging to:
    JSON files (server-side)
    Google Sheets (central tracking)

🏗️ Architecture Overview

    Telegram Bot → n8n Workflow → Role Validation (DB)
                             ↓
                       Approval Flow
                             ↓
                    PowerShell Execution
                             ↓
               IIS Update / DB Access Grant
                             ↓
            JSON Logs + Google Sheets Logging
                             ↓
                  Response to Telegram User
🔄 Workflow

      User sends a command via Telegram bot
            n8n receives and parses the request
      System checks user role from the database
             If required, approval request is triggered
      Upon approval:
             PowerShell script executes (Update customer.ps1)
      Action is performed:
            IIS site updated and/or database access granted
      Logs are stored:
            Locally in JSON format
            Remotely in Google Sheets
      Status is sent back to the user via Telegram
📁 Project Structure

    ├── scripts/
    │   ├── Update customer.ps1
    ├── workflows/
    │   └── UPDATE AND DATABASE ACCESS.json
    ├── README.md
⚙️ Prerequisites

    Windows Server with IIS
    PowerShell 5.1+
    n8n (self-hosted recommended)
    Telegram Bot Token
    Database server (for user role validation)
    Google account (for Sheets logging)
🔧 Setup Instructions
1. 🤖 Telegram Bot Setup

Open Telegram and search for BotFather
Create a bot:
/start
/newbot
Copy the generated Bot Token

3. 🔄 n8n Workflow Setup

Install n8n:

    npm install -g n8n
    Start n8n:
    n8n
    Open UI:
    http://localhost:5678
    
Import workflow:
      
      Go to Workflows → Import

Upload:
  workflows/UPDATE AND DATABASE ACCESS.json
Configure nodes:

    Telegram Trigger (Bot Token)
    Database node (for role validation)
    Approval logic (IF / Function nodes)
    Execute Command node (PowerShell)
    Google Sheets node (logging)
3. 🧩 PowerShell Script Setup

Script location:

    scripts/Update customer.ps1
  
Responsibilities:

    IIS site update
    Deployment handling

Run command example:

powershell.exe -ExecutionPolicy Bypass -File "scripts/Update customer.ps1"
4. 🔐 Role-Based Access Control (RBAC)
User roles are stored in the database
Each Telegram user is validated before execution
Actions are:
✅ Allowed
❌ Denied
⏳ Sent for approval
5. ✅ Approval Workflow
Certain actions require approval before execution
Approval can be:
Another Telegram user (admin)
Or predefined role-based logic
Execution only proceeds after approval
6. 📊 Logging System
🗂️ JSON Logging (Server)
Stores execution details locally
Includes:
User
Action
Timestamp
Status
📈 Google Sheets Logging
Centralized monitoring
Tracks:
Requests
Approvals
Execution results
💬 Example Commands
/update_customer
/grant_access user1
/status
🚀 Benefits
⚡ Automated and fast deployment
🔐 Secure role-based execution
✅ Approval-controlled operations
🧾 Full audit trail (JSON + Sheets)
🌍 Remote management via Telegram
🔒 Security Considerations
Restrict Telegram bot access to authorized users
Secure database credentials
Validate all user inputs
Run PowerShell scripts with least required privileges
Monitor logs regularly
