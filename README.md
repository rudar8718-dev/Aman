Scientia Classes - Google Sheets Cloud Sync

This version keeps the existing app and adds optional internet synchronization through Google Apps Script + Google Sheets.

SETUP
1. Create a blank Google Sheet (this becomes the cloud data store).
2. In the Sheet choose Extensions -> Apps Script.
3. Open GoogleAppsScript_Code.gs from this ZIP and copy its entire contents into Code.gs in Apps Script.
4. Save.
5. Click Deploy -> New deployment.
6. Select Web app.
7. Execute as: Me.
8. Who has access: Anyone.
9. Deploy and authorize the script if Google asks.
10. Copy the Web app URL ending in /exec.
11. Open Scientia Classes -> Settings -> Google Sheets Cloud Sync URL and paste that URL.
12. Click Save Settings, then Sync Now.

MULTI-COMPUTER
Use the same deployed Web App URL on every computer. The app polls the cloud about every 5 seconds and pushes changes whenever data is saved.

IMPORTANT
- Do not put a Google password or service-account private key into the app.
- The Web App access setting 'Anyone' is needed for this simple client-side sync. For sensitive production use, add Google authentication/security rules before sharing the app widely.
- This backend is designed for a small school/coaching app. It stores the current app database as JSON in one Google Sheet row.
- Keep a regular backup using the app's Export Backup function.


CONFIGURED WEB APP URL
This copy of the app has the deployed Google Apps Script URL pre-filled in Settings. You can still change it from Settings if you redeploy the script.
