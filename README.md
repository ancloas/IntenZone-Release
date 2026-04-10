# Intenzone

> Intent-based focus and productivity app for Windows.

**By Bubble of Thoughts**

---

## What it does

Intenzone helps you stay focused by blocking distracting websites,
tracking your intentional work time, and rewarding you with coins
you can spend to unlock entertainment time.

---

## How it works

1. Select your focus category (Coding, Writing, Reading, etc.)
2. Start a focus session — distracting sites are blocked
3. Earn intent coins for every 10 minutes of focused work
4. Spend coins to unlock entertainment time
5. Entertainment time ends automatically — sites re-block

---

## Requirements

- Windows 10 or Windows 11
- Run as Administrator (required for DNS blocking)
- Git for Windows installed — provides OpenSSL for certificate generation
  Download: https://git-scm.com/download/win

---

## ⚠️ Important: Network Setup (Required Before First Use)

Intenzone uses a local DNS server to block distracting sites.
For blocking to work you must update your network adapter DNS settings
to point to your local machine. This is a one-time setup.

### Steps:

1. Press Win + R → type `ncpa.cpl` → press Enter

2. Right-click your active adapter (WiFi or Ethernet) → Properties

3. Select Internet Protocol Version 4 (TCP/IPv4) → Properties

4. Select "Use the following DNS server addresses"
   - Preferred DNS server:  127.0.0.1
   - Alternate DNS server:  (leave empty)
   - Click OK

5. Select Internet Protocol Version 6 (TCP/IPv6) → Properties

6. Select "Use the following DNS server addresses"
   - Leave both fields completely empty
   - Click OK

7. Click OK to close adapter properties

That is it — Intenzone will now be able to block sites when running.

> Note: When you uninstall Intenzone, set both IPv4 and IPv6
> back to "Obtain DNS server address automatically".

---

## First Run

On first launch the app will automatically:

1. Show the License Agreement (must accept to continue)
2. Ask for your name
3. Let you select your focus categories
4. Generate SSL certificates (takes ~10 seconds)
5. Import the CA certificate into Windows trust store

---

## Data Storage

All data is stored locally on your machine at:

  C:\Users\{YourName}\AppData\Local\BubbleOfThoughts\Intenzone\

No data is ever sent to any server.

---

## Uninstall

1. Delete Intenzone.exe
2. Delete app data folder:
   C:\Users\{YourName}\AppData\Local\BubbleOfThoughts\Intenzone\
3. Remove the CA certificate:
   - Open certlm.msc
   - Go to Trusted Root Certification Authorities → Certificates
   - Find and delete IntenzoneCA
4. Reset DNS settings:
   - Follow the Network Setup steps above
   - Set both IPv4 and IPv6 back to "Obtain DNS server address automatically"

---

## Troubleshooting

**Sites are not being blocked**
→ Make sure you completed the Network Setup steps above
→ Make sure you are running Intenzone as Administrator
→ Try restarting Intenzone

**Certificate error in browser**
→ Make sure the first run completed successfully
→ Open certlm.msc and verify IntenzoneCA is in Trusted Root Authorities
→ Restart your browser completely

**App will not start**
→ Right-click Intenzone.exe → Run as Administrator
→ Make sure Git for Windows is installed

**Entertainment sites still blocked after entertainment mode**
→ Wait a few seconds for DNS to refresh
→ Try opening a new browser tab

---

© 2026 Bubble Of Thoughts. All Rights Reserved.