---
description: How to deploy Ferdaws Agency website to InfinityFree hosting
---

# Deploying Ferdaws Agency to InfinityFree

Follow these step-by-step instructions to get your website live on InfinityFree:

## Step 1: Zip the Website Files
1. Select all the files and folders in your project directory (`c:\Users\Mustaphox\Desktop\web\FERDAWS AGENVY`):
   - **Files:** `index.html`, `about.html`, `careers.html`, `contact.html`, `services.html`, `portfolio.html`, `pricing.html`, `request-project.html`, etc.
   - **Assets & Folders:** `css`, `js`, `images project`, `LOGO REMOVEBG.png`, etc.
2. Compress them into a single ZIP archive. Name it something like `website.zip`.
   *Note: Ensure the files like `index.html` are at the root level of the ZIP file, not inside a subfolder.*

## Step 2: Set up InfinityFree Account
1. Go to [InfinityFree](https://infinityfree.com/) and register or log in.
2. Go to your **Client Area** and click **Create Account**.
3. Choose a domain name (either a free subdomain offer e.g. `yourname.infinityfreeapp.com` or your own custom domain).
4. Wait for the account creation to complete (this takes a few seconds).

## Step 3: Access File Manager
1. In your InfinityFree dashboard, open the newly created account.
2. Click on **File Manager** (Ctrl+F) or access it via the Control Panel.
3. Inside the File Manager, open the **`htdocs`** folder. If there are any default files inside it (like `index2.html` or placeholders), delete them first.

## Step 4: Upload and Extract your ZIP File
1. Use the File Manager upload button (usually an arrow up icon) and click **Upload ZIP file**.
2. Select your `website.zip` file.
3. Once the file uploads, right-click on `website.zip` and select **Extract / Unzip**.
4. Move the extracted files so they are placed directly inside `htdocs` (your root directory layout should show `index.html` directly inside `htdocs/index.html`).

## Step 5: Test the Website
1. Visit your domain name (e.g. `yourname.infinityfreeapp.com`).
2. Test the language toggle ("AR" / "EN") and submit a test request to ensure Formspree sends emails successfully.
