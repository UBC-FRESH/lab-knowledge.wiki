# Downloading restricted UBC OneDrive data from Linux

This page documents the working method for pulling a **restricted UBC SharePoint/OneDrive folder** into a Linux environment and into a private DataLad store. It was written after a painful session where the obvious routes failed.

The short version:

1. Do **not** try anonymous `curl` or a Microsoft Graph CLI token first.
2. Log in through the **OneDrive web UI** with Playwright.
3. Use the UBC account’s Microsoft 365 UPN, not necessarily the short CWL username.
4. Complete the Duo push, then click **“Yes, this is my device”** and **“Yes”** on “Stay signed in?”.
5. Save the Playwright storage state.
6. Reuse that state to click the folder’s **Download** button and save the ZIP.
7. Unzip into a private DataLad dataset and add it as a submodule.

Never commit the credentials file, the Playwright storage state, or the raw data.

---

## What does not work

### Anonymous `curl`

A restricted SharePoint folder returns:

```text
HTTP 403
x-forms_based_auth_required: https://ubcca-my.sharepoint.com/_forms/default.aspx...
Access denied. Before opening files in this location, you must first log in.
```

The `?download=1` variant is also blocked. The folder has to be shared as “Anyone with the link” before anonymous download works.

### Microsoft Graph Command Line Tools device flow

The public client ID for Microsoft Graph Command Line Tools is blocked by the UBC tenant:

```text
AADSTS50105: Your administrator has configured the application Microsoft Graph
Command Line Tools ('14d82eec-204b-4c2f-b7e8-296a70dab67e') to block users
unless they are specifically granted ('assigned') access to the application.
```

This is an app-registration block, not a password or MFA failure. Do not burn time trying different Graph device codes unless the tenant has assigned the app.

### `pkill -f` inside the same shell command

This is a nasty operational trap:

```bash
pkill -f my_login_script.py   # can match the shell command itself
```

If the command line contains the text `my_login_script.py`, `pkill` can kill the shell that is starting the script. Kill by PID or use a pattern that cannot match the current command.

---

## Prerequisites

- Python with Playwright and Chromium installed.
- A UBC account with access to the shared folder.
- The account’s Microsoft 365 UPN, e.g. `first.last@ubc.ca`.
- The password in a private file, not in the repo.
- A phone with Duo Push.

Credential file format:

```text
USERNAME: <short-cwl-id>
PASSWORD: <password>
```

The short CWL ID is **not** always the Microsoft 365 login. Use the full UPN for the Microsoft login page.

---

## Step 1: Log in with Playwright

The login form is a state machine. Forms load late, and Duo adds two extra prompts. Do not use fixed sleeps as the only synchronisation.

```python
from pathlib import Path
import time
from playwright.sync_api import sync_playwright

EMAIL = "first.last@ubc.ca"
PASSWORD = Path("~/.config/ubc-research-forests/credentials").expanduser()
# parse USERNAME/PASSWORD from the private file

URL = (
    "https://ubcca-my.sharepoint.com/:f:/r/personal/<account>/Documents/"
    "<folder>?d=<share-id>&csf=1&web=1&e=<token>"
)

with sync_playwright() as p:
    ctx = p.chromium.launch_persistent_context(
        "/tmp/opencode/ubc_playwright_profile", headless=True
    )
    page = ctx.pages[0] if ctx.pages else ctx.new_page()
    page.goto(URL, wait_until="domcontentloaded", timeout=90000)

    email_done = password_done = False
    deadline = time.time() + 600
    while time.time() < deadline:
        time.sleep(2)
        body = page.locator("body").inner_text().lower()
        url = page.url

        # Duo device-recognition prompt
        if "is this your device" in body:
            page.get_by_role("button", name="Yes, this is my device").click()
            time.sleep(4)

        # Microsoft "Stay signed in?"
        if "stay signed in" in body:
            page.locator("#idSIButton9").click()
            time.sleep(4)

        # Microsoft email form
        if not email_done and page.locator("#i0116").is_visible():
            page.locator("#i0116").fill(EMAIL)
            page.locator("#idSIButton9").click()
            email_done = True
            time.sleep(3)

        # Microsoft password form
        if not password_done and page.locator("#i0118").is_visible():
            page.locator("#i0118").fill(PASSWORD)
            page.locator("#idSIButton9").click()
            password_done = True
            time.sleep(5)

        if "duosecurity.com" not in url and "login.microsoftonline.com" not in url:
            break

    ctx.storage_state(path="/home/gep/.config/ubc-research-forests/storage_state.json")
    ctx.close()
```

At this point the terminal prints the Duo push request. Approve it on the phone. The script must then click:

- **“Yes, this is my device”**
- **“Yes”** on **“Stay signed in?”**

Without those clicks the browser sits forever on the Duo page even though the push was approved.

### Verify success

The final URL should be under `ubcca-my.sharepoint.com`, and the page title should show the folder name, e.g.:

```text
ubc-research-forests-modelling-dropbox - OneDrive
```

---

## Step 2: Download the folder

Use the saved storage state; do not log in again.

```python
from playwright.sync_api import sync_playwright
from pathlib import Path

STATE = Path("/home/gep/.config/ubc-research-forests/storage_state.json")
ZIP = Path("external/ubc-research-forests-data/raw/folder.zip")

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    ctx = browser.new_context(
        storage_state=str(STATE),
        accept_downloads=True,
    )
    page = ctx.new_page()
    page.goto(FOLDER_URL, wait_until="domcontentloaded", timeout=120000)
    time.sleep(5)

    with page.expect_download(timeout=1800000) as info:
        page.get_by_role("button", name="Download").click()

    info.value.save_as(str(ZIP))
    ctx.close()
    browser.close()
```

The folder page has a **Download** button in the toolbar above the file list. The click can take a while to prepare a ZIP if the folder contains LiDAR or many files.

Unzip:

```bash
mkdir -p external/ubc-research-forests-data/raw/folder
unzip external/ubc-research-forests-data/raw/folder.zip \
  -d external/ubc-research-forests-data/raw/folder
```

---

## Step 3: Private DataLad store and submodule

If the lab does not already have a dedicated UBC Research Forests data store, create one:

```bash
datalad create -c text2git /path/to/ubc-research-forests-data
cd /path/to/ubc-research-forests-data
mkdir -p raw interim processed metadata
git add README.md raw/.gitkeep interim/.gitkeep processed/.gitkeep metadata/.gitkeep
git commit -m "Initialize UBC Research Forests DataLad store"
```

Create the private GitHub repository and push:

```bash
gh repo create UBC-FRESH/ubc-research-forests-data \
  --private \
  --description "Private DataLad store for UBC Research Forests modelling data" \
  --source . --remote origin --push
```

Add it to the model repository:

```bash
cd /path/to/model-repo
git submodule add \
  https://github.com/UBC-FRESH/ubc-research-forests-data.git \
  external/ubc-research-forests-data
git commit -m "Add private UBC Research Forests DataLad data submodule"
```

Store the downloaded data under the submodule’s `raw/` directory. Add it to DataLad:

```bash
cd external/ubc-research-forests-data
datalad save -m "Ingest UBC Research Forests OneDrive dropbox"
```

---

## Security rules

- Never commit the CWL credential file.
- Never commit `storage_state.json`; it contains authenticated cookies.
- Never paste passwords, Duo codes, or cookies into a wiki, issue, or chat.
- Keep the credentials file and storage state at mode `0600`.
- Raw Research Forests data stays in the private DataLad store.
- The parent model repository should only contain the submodule pointer, not the payload.

---

## Troubleshooting checklist

| Symptom | Cause | Fix |
| --- | --- | --- |
| `403 Access denied` from `curl` | Folder is not public | Use browser login or ask for an anyone-with-link share |
| `AADSTS50105` | Tenant blocks Graph CLI app | Use the web login, not Graph device code |
| Duo push approved but page stuck | “Is this your device?” prompt | Click **Yes, this is my device** |
| Page stuck after that | “Stay signed in?” prompt | Click **Yes** |
| Login form never fills | Form not loaded yet | Wait for `#i0116` / `#i0118`, don’t rely only on fixed sleeps |
| Download click does nothing | Toolbar not ready or wrong page | Wait for the folder title and use `get_by_role("button", name="Download")` |
| Script kills itself | `pkill -f` matched the launching shell | Kill by PID or use a non-matching pattern |

---

## Related pages

- [Managing research datasets with DataLad](Managing-research-datasets-with-DataLad)
