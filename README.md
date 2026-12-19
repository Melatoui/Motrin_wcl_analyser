WARCRAFT LOGS RAID ANALYSER
First-time setup (Windows)
============================================================

What you need
-------------
- A Windows PC and Python 3.10 or newer.
- A Warcraft Logs account and your OWN API client credentials.
- A public Warcraft Logs raid report to analyse.

This tool uses the public API. API usage quotas apply.
No PowerShell commands are needed for ordinary use.

1. Extract and start the analyser
--------------------------------
Right-click the ZIP file, select Extract All, and choose a folder.
Keep all the extracted files together.

If Python is not installed, download it from the official website:
https://www.python.org/downloads/windows/
Use a supported Python version (3.10 or newer) with Tkinter/IDLE
and the Python launcher enabled. The normal installer includes
Tkinter. No third-party Python packages are required.

Double-click Launch_Analyser.pyw to open the application without
an extra Command Prompt window. If the .pyw file association is
not set up, double-click Launch_Analyser.bat instead. The batch
launcher may leave a console window open while the GUI is running.
If you receive a security warning, inspect and trust the source
before running it; do not turn off Windows security protections.

2. Create your personal Warcraft Logs API client
------------------------------------------------
A client ID and client secret are generated for your personal
API client. They are NOT your Warcraft Logs username/password.

a) Sign in to your own Warcraft Logs account at:
   https://www.warcraftlogs.com/

b) Open the official client management page:
   https://www.warcraftlogs.com/api/clients/

c) Choose Create Client.

d) Give the client a recognizable name, such as Raid Analyser.

e) The analyser uses the client credentials flow, which does
   not require a browser redirect. Leave redirect URIs empty
   if the form allows it. If the form requires a URI, use
   http://localhost (the analyser does not use that callback).
   If the site offers a public/PKCE-only client type, choose
   a client that provides a client secret instead.

f) Save/Create the client. Copy its Client ID and Client Secret.
   Keep the secret private; never paste it into Discord, a guild
   chat, screenshots, shared files or someone else's analyser.
   Each friend should create their own client.

Official Warcraft Logs API reference:
https://www.warcraftlogs.com/api/docs
https://www.archon.gg/wow/articles/help/api-documentation

3. Enter credentials in the GUI
-------------------------------
In the left-hand API credentials panel:

  Client ID     -> paste your newly generated Client ID
  Client Secret -> paste your newly generated Client Secret

Optionally check "Remember on this Windows account" and click
"Save settings". The tool encrypts saved credentials using
Windows DPAPI for your Windows user account. You can uncheck
the option and save to remove the stored credentials. You do
not need to edit Python files, generate a token manually or
put your credentials into PowerShell.

If a secret is accidentally disclosed, revoke or replace that
API client/secret through Warcraft Logs and update the GUI.

4. Run your first report
------------------------
a) Open a PUBLIC raid report on Warcraft Logs and copy the
   entire address from your browser.
b) Paste it into "Report URL or code" at the top of the app.
c) Enter your exact full logged character name.
d) Optionally enter another character from the same raid in
   "Comparison character". Use the same class/spec for rotation
   comparisons when possible.
e) Leave Game site on Auto when using a full report address.
   If entering only a report code, pick the correct game site;
   Auto defaults to Forever for bare codes.
f) Choose Auto analysis focus, or Damage, Healing, or Tank.
g) To benchmark top rankings, tick "Compare with top parses".
   In the Top parses settings choose 3 ranked players per boss
   to start. Leave partition blank unless you want a historical
   leaderboard. Detailed top-parse events adds more API usage
   but allows cast-timeline and boss-debuff recommendations.
   Keep Detailed cast & debuff events enabled for your own
   report as well when using this option.
h) Click Analyse report. Large raids can take several minutes.
   The status and activity log show progress; Cancel stops
   between API requests.

5. Read the results
--------------------
Combat report:
   Damage/healing statistics, spells, casts, ticks and aura data.
Recommendations:
   Evidence-based advice compared with the specified raid mate.
Top parses:
   Your result versus the selected top-ranked logs, including
   priority cards, evidence tables and actionable review points.

Select a boss in the dropdown or click a boss in the raid
overview. Use Hide setup to maximize the analysis area.
Use Copy text to share selected results (not your credentials).

Open folder shows the saved report. The default output location
is Documents\WCL Reports. Open saved report can reopen a
report.json directly without using more API points.

6. Troubleshooting
------------------
- Invalid credentials / 401: make sure both values come from
  the SAME API client and have no extra characters or whitespace.
  Do not use your account login in either field.
- Report not found: check the complete link, game site and
  that the report is public. This tool cannot access private
  reports through the public API.
- Character not found: enter the exact full logged name; the
  error may list the available player names.
- No detailed benchmark: some ranked reports are private,
  archived, unavailable or have an incompatible class/spec.
  The tool skips unverified samples rather than inventing data.
- Rate limit: let the quota reset, then try a smaller top sample
  or turn off Detailed top-parse events.
- Launcher does not open: try Launch_Analyser.bat. Its console
  reports Python or Tkinter startup errors. Check Python's
  installation and keep all files from the ZIP together.

Sharing the tool
-----------------
Send the original ZIP to friends. It contains the application
and this guide only, not your saved settings, credentials or
personal report data. Never send the Windows settings file
or a screenshot revealing your Client Secret.
