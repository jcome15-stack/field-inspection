# Field Inspection – iPad app setup (Windows + free Apple ID)

You do steps 1–3 once. After that, each update is just step 4.

## 1. Put the project on GitHub (once)

1. Make a free account at github.com.
2. Click **New repository** and name it `field-inspection`. Choose **Private**, leave everything else as is, and click **Create repository**.
3. On the new repository page, click **uploading an existing file**.
4. Unzip `field-inspection-ipad-app.zip` on your computer. Open the unzipped folder, select **everything inside it** (including the `.github` folder), drag it all onto the GitHub page, and click **Commit changes**.
   - If the `.github` folder doesn't upload, do this instead: **Add file › Create new file**, type `.github/workflows/build-ipa.yml` as the name, paste in the contents of that file from the zip, and commit.

## 2. Let GitHub build the app

1. Open the **Actions** tab. If GitHub asks, click to enable workflows.
2. A run called **Build iPad app** starts by itself after the upload. If it doesn't, click it and press **Run workflow**.
3. When the run shows a green check (about 10–15 minutes), open it. Under **Artifacts**, download **FieldInspection-ipa** and unzip it. Inside is `FieldInspection.ipa`.

## 3. Install it on the iPad with Sideloadly (once)

1. Install Sideloadly from **sideloadly.io**. Its site says which versions of iTunes and iCloud it needs on Windows; follow that.
2. Plug the iPad into the computer with a cable. Unlock it and tap **Trust**.
3. Open Sideloadly, drag `FieldInspection.ipa` into it, enter your Apple ID, and click **Start**.
4. On the iPad:
   - **Settings › Privacy & Security › Developer Mode**: turn it on. The iPad restarts.
   - **Settings › General › VPN & Device Management**: tap your Apple ID and tap **Trust**.
5. Open **Field Inspection**. Allow the camera and Photos when it asks.

**Weekly refresh:** with a free Apple ID, the app stops opening after 7 days unless it's refreshed. In Sideloadly, turn on **automatic refresh**. It then renews the app over Wi‑Fi whenever the computer is on and the iPad is on the same network. If the app ever does stop opening, plug the iPad in and press Start in Sideloadly again. Your inspections stay on the iPad either way.

## 4. Updates

When I send a new version, upload the new `www/index.html` to the repository the same way, replacing the old one. GitHub builds a new `.ipa`, and you install it with Sideloadly exactly like step 3.3. Your inspections stay.

## Using the app

- **Take photo**: opens the camera, and every shot also saves to your Photos library.
- **Library**: pick existing photos. You can tap several at once.
- **Export MISMO / Export photos**: the share sheet opens. Choose **Save to Files › iCloud Drive › Field Inspections** (make that folder once). Every package is also kept in **Files › On My iPad › Field Inspection**.
- **On your computer**: install **iCloud for Windows**, sign in with the same Apple ID, and turn on iCloud Drive. The Field Inspections folder appears in File Explorer, ready to open in Appraise-It.
- **Your partner**: share that iCloud Drive folder with him, or email him the package from the share sheet.

## Bringing over inspections from the Safari app

The new app has its own storage, so it starts empty. For any inspection you haven't imported into Appraise-It yet:

1. In the Safari app, open the inspection and press **Send this inspection**.
2. On your computer, collect it from the Shared tab with **Photos zip**, and save that zip into iCloud Drive › Field Inspections.
3. In the new app, go to **Jobs › Restore from a package** and pick that zip. The sketch, answers and photos all come back.

The Safari web app keeps working as well, so you can use it in the meantime and its Shared tab is still there.
