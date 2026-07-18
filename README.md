# AI Invoice Automation Agent

An intelligent, autonomous AI agent that monitors your Gmail inbox, extracts invoice data from both plain text emails and PDF attachments, and automatically logs the structured data into a Google Sheet.

## 🚀 Features
- **PDF & Text Extraction**: Automatically pulls data whether the invoice is in the email body or attached as a PDF.
- **AI Spam Filtering**: Uses advanced AI routing to instantly recognize and skip non-invoices (newsletters, spam, casual emails).
- **Automated Data Entry**: Uses AI to accurately extract the **Vendor Name**, **Total Amount**, and **Due Date** into a strict JSON format.
- **Duplicate Prevention**: Searches your Google Sheet before inserting to ensure the exact same invoice isn't logged twice.

## 🛠️ How to Install and Run

This agent is packaged as a ready-to-use JSON file for [Activepieces](https://www.activepieces.com/), a powerful workflow automation platform. 

### Instructions:
1. **Download the Agent**: Download the `agent.json` file from this repository.
2. **Import into Activepieces**: 
   - Log into your Activepieces dashboard.
   - Click the dropdown arrow next to a project name (top left) and click **Import Flow**. Select the `agent.json` file you just downloaded.
3. **Connect Your Accounts**:
   - Once imported, Activepieces will prompt you to connect your personal **Gmail** and **Google Sheets** accounts. 
   - Authenticate them and select the specific spreadsheet you want to use for logging.
4. **Publish**: Click the blue **Publish** button in the top right corner. 

The agent will now run silently in the background 24/7, catching and processing any new invoices that hit your inbox!
