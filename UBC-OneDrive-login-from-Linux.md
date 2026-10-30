# UBC OneDrive login from Linux

This is the login-only recipe for a restricted UBC SharePoint/OneDrive account from a Linux shell. It documents the working Playwright flow, including the Duo prompts that are easy to miss.

The short version:

1. Use a real browser session, not `curl` or a Graph CLI token.
2. Sign in with the Microsoft 365 UPN, e.g. `first.last@ubc.ca`.
3. Approve the Duo push.
4. Click **“Yes, this is my device”**.
5. Click **“Yes”** on **“Stay signed in?”**.
6. Save the Playwright storage state and reuse it.

Never commit the credentials file, the storage state, or any cookie.

---

## Why the obvious routes fail

### Anonymous `curl`

A restricted folder returns:

```text
HTTP 403
x-forms_based_auth_required: https://ubcca-my.sharepoint.com/_forms/default.aspx...
Access denied. Before opening files in this location, you must first log in.
```

The folder must be shared as “Anyone with the link” before anonymous download works.

### Microsoft Graph Command Line Tools device flow

The UBC tenant blocks the Graph CLI app:

```text
AADSTS50105: Your administrator has configured the application Microsoft Graph
Command Line Tools ('14d82eec-204b-4c2f-b7e8-296a70dab67e') to block users
unless they are specifically granted ('assigned') access to the application.
```

That is an app-registration block, not a password or MFA failure. Use the web
login route instead.

---

## Prerequisites

- Python 3 with Playwright and Chromium installed.
- A UBC account with access to the folder.
- The account’s Microsoft 365 UPN. The short CWL ID is not always the UPN.
- The password in a private file with mode `0600`.
- A phone with Duo Push.

Credential file format:

```text
USERNAME: <short-cwl-id>
PASSWORD: <password>
```

The login page wants the UPN, for example `first.last@ubc.ca`, not the short
CWL ID.

---

## Working Playwright login

The page is a state machine. Forms load late, and Duo adds two extra prompts.
Do not rely only on fixed sleeps after `goto`.

```python
from pathlib import Path
import time
from playwright.sync_api import sync_playwright

EMAIL = "first.last@ubc.ca"
CREDENTIALS = Path("~/.config/ubc-research-forests/credentials").expanduser()
STATE = Path("~/.config/ubc-research-forests/storage_state.json")

lines = CREDENTIALS.read_text().strip().splitlines()
values = {}
for line in lines:
    if ":" in line:
        key, value = line.split(":", 1)
        values[key.strip().upper()] = value.strip()
password = values["PASSWORD"]

URL = (
    "https://ubcca-my.sharepoint.com/:f:/r/personal/<account>/Documents/"
    "<folder>?d=<share-id>&csf=1&web=1&e=<token>"
)

with sync_playwright() as p:
    context = p.chromium.launch_persistent_context(
        "/tmp/opencode/ubc_playwright_profile",
        headless=True,
    )
    page = context.pages[0] if context.pages else context.new_page()
    page.goto(URL, wait_until="domcontentloaded", timeout=90000)

    email_done = False
    password_done = False
    deadline = time.time() + 600

    while time.time() < deadline:
        time.sleep(2)
        body = page.locator("body").inner_text().lower()
        url = page.url

        # After the Duo push is approved.
        if "is this your device" in body:
            page.get_by_role("button", name="Yes, this is my device").click()
            time.sleep(4)

        # Microsoft account persistence prompt.
        if "stay signed in" in body:
            page.locator("#idSIButton9").click()
            time.sleep(4)

        # Email form.
        if not email_done and page.locator("#i0116").is_visible():
            page.locator("#i0116").fill(EMAIL)
            page.locator("#idSIButton9").click()
            email_done = True
            time.sleep(3)

        # Password form.
        if not password_done and page.locator("#i0118").is_visible():
            page.locator("#i0118").fill(password)
            page.locator("#idSIButton9").click()
            password_done = True
            time.sleep(5)

        if "duosecurity.com" not in url and "login.microsoftonline.com" not in url:
            break

    STATE.parent.mkdir(parents=True, exist_ok=True)
    context.storage_state(path=str(STATE))
    context.close()
```

At the Duo stage the terminal prints the push request. Approve it on the phone.
The script must then click:

- **“Yes, this is my device”**
- **“Yes”** on **“Stay signed in?”**

If either click is missing, the browser can sit forever on the Duo page even
though the push was approved.

### Success check

The final URL should be under `ubcca-my.sharepoint.com`, and the title should
name the folder:

```text
ubc-research-forests-modelling-dropbox - OneDrive
```

The storage state file is the reusable authenticated session.

---

## Reusing the session

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    context = browser.new_context(
        storage_state="/home/gep/.config/ubc-research-forests/storage_state.json"
    )
    page = context.new_page()
    page.goto(FOLDER_URL, wait_until="domcontentloaded", timeout=120000)
    # The folder page should load without another login.
```

---

## Pitfalls

| Symptom | Cause | Fix |
| --- | --- | --- |
| `403 Access denied` | Folder is not public | Use the browser login |
| `AADSTS50105` | Tenant blocks Graph CLI app | Use the web login, not Graph device code |
| Duo push approved but page stuck | “Is this your device?” prompt | Click **Yes, this is my device** |
| Page stuck after that | “Stay signed in?” prompt | Click **Yes** |
| Form never fills | Inputs not loaded when checked | Wait for `#i0116` / `#i0118` |
| Script kills itself | `pkill -f` matched the launching shell | Kill by PID, not by matching the command text |

---

## Security rules

- Credentials file mode `0600`.
- Storage state mode `0600`.
- Never commit either file.
- Never paste passwords, Duo codes, cookies, or storage state into a wiki,
  issue, or chat.
- Treat the storage state as a bearer token: anyone with it can act as the
  account until it expires.

---

## Related pages

- [Downloading restricted UBC OneDrive data from Linux](Downloading-restricted-UBC-OneDrive-data-from-Linux)
- [Managing research datasets with DataLad](Managing-research-datasets-with-DataLad)
