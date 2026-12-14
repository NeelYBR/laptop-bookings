# Yeshivah Primary laptop bookings: Microsoft 365 setup

The booking app is a small website. Teachers sign in with their school Microsoft account, and all bookings, devices, device reports and settings are kept in four lists on a SharePoint site you choose. There is no server or database to run.

Doing it for the first time takes about 30–45 minutes. You need:

- Someone who can **register apps in Microsoft Entra** (Microsoft 365 / Azure AD admin).
- An **Azure subscription** for the free Static Web Apps hosting. Many schools already have one through Microsoft 365; the Free plan costs nothing.
- **Owner** access to the SharePoint site that will hold the lists.

What's in this folder:

| File | What it is |
|---|---|
| `app/index.html` | The booking app |
| `app/config.js` | The three settings you fill in (step 4) |
| `app/msal-browser.min.js` | Microsoft's sign-in library (v4.30.0), included so nothing loads from elsewhere |
| `app/staticwebapp.config.json` | Settings for Azure Static Web Apps |

If `config.js` is left empty, the app opens as a preview with sample data and username/password logins (`admin`/`admin`, `teacher`/`teacher2027`, `ybradmin`/`ybraadmin`). Those logins exist only in the preview and are visible in the page's code, so never use them for real accounts. Once `config.js` is filled in, everyone signs in with their school Microsoft account instead.

---

## 1. Choose the SharePoint site

1. Pick an existing site, or create a new one (for example **ICT** or **Laptop bookings**). Copy its address, for example `https://yeshivah.sharepoint.com/sites/ICT`.
2. Give **all teaching staff Edit (Member) access** to the site. Teachers can't save bookings or device reports without it. Adding an all-staff Microsoft 365 group as Members is easiest.

## 2. Create the website in Azure (free)

1. Go to **portal.azure.com** → **Create a resource** → search for **Static Web App** → **Create**.
2. Fill in:
   - **Plan type:** Free
   - **Name:** for example `yeshivah-laptops`
   - **Deployment source:** **Other**
3. Click **Review + create**, then **Create**.
4. Open the new resource and copy its **URL**, for example `https://lively-sea-0a1b2c3d4.azurestaticapps.net`. You need it in step 3.

## 3. Register the app in Microsoft Entra

1. Go to **entra.microsoft.com** → **Identity** → **Applications** → **App registrations** → **New registration**.
2. Fill in:
   - **Name:** Laptop bookings
   - **Supported account types:** Accounts in this organizational directory only
   - **Redirect URI:** platform **Single-page application (SPA)**, and the website URL from step 2 **with a slash on the end**, for example `https://lively-sea-0a1b2c3d4.azurestaticapps.net/`
3. Click **Register**. On the overview page, copy:
   - **Application (client) ID**
   - **Directory (tenant) ID**
4. Go to **API permissions** → **Add a permission** → **Microsoft Graph** → **Delegated permissions**, and add:
   - `User.Read`
   - `Sites.ReadWrite.All`
   - `Sites.Manage.All` (only used once, to create the lists in step 6)
5. Click **Grant admin consent for (your school)** and confirm. Every permission should show a green tick.

These are *delegated* permissions. The app can only do what the signed-in person is already allowed to do in SharePoint. It never gets wider access than that person has.

## 4. Fill in config.js

Open `app/config.js` in Notepad and fill in the three values:

```js
window.LB_CONFIG = {
  clientId: "the Application (client) ID",
  tenantId: "the Directory (tenant) ID",
  siteUrl:  "https://yeshivah.sharepoint.com/sites/ICT"
};
```

## 5. Upload the app to the website

Upload the **contents of the `app` folder**. Choose one of these:

**A. Visual Studio Code (no command line)**
1. Install **VS Code** and the **Azure Static Web Apps** extension, then sign in to Azure in the extension.
2. Right-click your Static Web App → **Deploy to Static Web App**, and choose the `app` folder.

**B. Command line (needs Node.js installed)**
1. In the Azure portal, open your Static Web App → **Overview** → **Manage deployment token** → copy the token.
2. In a terminal, from this folder, run:
   ```
   npx @azure/static-web-apps-cli deploy ./app --deployment-token YOUR_TOKEN --env production
   ```

**C. GitHub**
1. Put the `app` folder in a GitHub repository.
2. Create the Static Web App with **Deployment source: GitHub** instead of "Other".
   - **App location:** `/app`
   - **Build presets:** Custom
   - **Output location:** leave empty

Whenever you change `config.js` or get a new version of the app, upload again the same way.

## 6. First sign-in: create the lists

1. Open the website URL and click **Sign in with Microsoft**. Use an ICT account that is an **Owner** of the SharePoint site.
2. You'll see **First-time setup**. Click **Create the booking lists**. This adds four lists to the site:
   - `LaptopBookings`
   - `LaptopDevices`
   - `LaptopIssues`
   - `LaptopSettings`
3. You are now the first ICT administrator. Choose **ICT admin sign in**.

## 7. Set it up for the school

The app has three sign-ins:

| Sign-in | Who | What they can do |
|---|---|---|
| **Teachers** | Anyone on staff | See availability, **request** laptops (once or repeating), follow their requests, report device problems |
| **Booking staff** | Emails added as Booking staff under **Users** | **Approve or decline** requests (with a reason), book laptops directly for anyone, see today's bookings and who has each trolley, all bookings |
| **ICT administrators** | Emails added as ICT administrator under **Users** | Everything booking staff can do, plus Devices, Device issues, Reports and Booking settings |

A request doesn't hold laptops until it's approved. Teachers and staff see waiting requests as dashed bars on the availability chart. When a request is approved, the app checks again that enough laptops are free.

In the app, as ICT admin:

- **Booking settings**
  - Check the period times.
  - Set the term dates.
- **Classes**
  - Add each year level's classes. Teachers must choose one when they request laptops.
- **Users**
  - Add the booking staff and your other ICT staff by school email, and choose their access. Anyone not listed can only use Teacher sign in.
- **Devices**
  - Rename Trolley A, B and C to match your real trolleys, or remove them.
  - Add your trolleys and devices.

## 8. Give teachers the link

Send teachers the website URL, or add it as a website tab in a staff Microsoft Teams channel. They sign in with their school account, choose **Teacher sign in**, and can see what's free, request laptops and report device problems. Booking staff choose **Booking staff sign in** and find new requests under **Requests**. A number on that tab shows how many are waiting.

---

## Good to know

- **Live availability:** the app refreshes bookings every 30 seconds and whenever someone comes back to the tab. It always rechecks just before saving.
- **Double bookings:** if two people book the last laptops at the same moment, the app checks again after saving. Whoever saved second is told to pick another time, and their booking is removed.
- **Locking down the lists (recommended):** teachers need Edit access to the site to save bookings. That access would also let them change the lists directly in SharePoint, outside the app. To stop that for devices and settings:
  1. Open **LaptopDevices** → **List settings** → **Permissions for this list** → **Stop inheriting permissions**.
  2. Set the staff/Members group to **Read**, and keep ICT on **Edit** or **Full control**.
  3. Do the same for **LaptopSettings**.

  Leave **LaptopBookings** and **LaptopIssues** editable by staff.
- **Hiding the lists:** you can remove the four lists from the site's navigation so staff don't stumble on them.
- **Your own web address:** in the Static Web App, open **Custom domains** to use an address like `laptops.yeshivah.vic.edu.au`. Then add that address, with a slash on the end, as another **SPA redirect URI** in the Entra app registration.
- **Backups:** the data is ordinary SharePoint list items, so it's covered by Microsoft 365 retention and version history. ICT can also export any list to Excel from SharePoint.
- **Sign-in problems:**
  - **AADSTS50011, redirect URI mismatch:** the redirect URI in Entra must exactly match the website address, including `https://` and the slash on the end.
  - **"Need admin approval":** admin consent wasn't granted in step 3.5.
  - **"Your account doesn't have access to the booking site":** the person isn't a member of the SharePoint site from step 1.
