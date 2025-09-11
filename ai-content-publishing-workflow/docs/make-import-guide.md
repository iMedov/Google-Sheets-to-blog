# Importing the Scenario Blueprint into Make.com

1) In Make.com, go to **Scenarios** → **Import blueprint**
2) Select your exported JSON (replace `make/blueprint.placeholder.json` with your own)
3) On first import, Make will prompt to **Reconnect**:
   - **OpenAI**: supply your API key
   - **Google Sheets/Docs**: authorize access
   - **WordPress**: use Application Password
   - **Slack** (optional): incoming webhook or bot token
4) Open the Google Sheets module and map columns:
   - Title
   - Primary Keyword
   - Google Doc Link
   - Author
   - Publish Date
   - Status
5) Add a filter to only process rows where `Status == "Ready"`
6) Run once manually to test, then schedule (e.g., every 15 minutes)
