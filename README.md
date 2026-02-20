# GigTune Support Pages

This repository hosts the public support and legal pages for **GigTune**, an iOS application designed to manage setlists, songs, and live gigs for musicians.

## Purpose

The primary purpose of this repository is to serve static HTML pages required by Apple for the App Store submission process. These pages include:

*   **[Privacy Policy (`privacy-policy.html`)](./privacy-policy.html):** A document explaining our commitment to user privacy, emphasizing that GigTune is a 100% serverless, local-first application that does not collect or transmit personal data to our own servers.
*   *(Future pages, such as Terms & Conditions or Support contact info, may be added here).*

By hosting these pages here, we ensure they are always accessible, transparent, and easy to update.

## How to Get the Public URL for App Store Connect

To use these pages in App Store Connect (e.g., for the "Privacy Policy URL" field), you need a public link. The easiest way to get one is by enabling **GitHub Pages** for this repository.

### Instructions using GitHub Pages:

1.  **Push to GitHub:** Ensure this repository is pushed to your personal or organization's GitHub account and is set to **Public** (so the pages are publicly accessible).
2.  **Go to Repository Settings:** In your GitHub repository, click on the **Settings** tab.
3.  **Navigate to Pages:** In the left sidebar, under "Code and automation," click on **Pages**.
4.  **Enable GitHub Pages:**
    *   Under **Build and deployment**, look for the **Source** section.
    *   Select **Deploy from a branch**.
    *   Under **Branch**, select your main branch (e.g., `main` or `master`) and leave the folder as `/ (root)`.
    *   Click **Save**.
5.  **Wait for Deployment:** GitHub will take a minute or two to build and deploy your site. You can refresh the Pages settings screen to see the progress.
6.  **Get Your URL:** Once deployed, GitHub will display a message at the top of the Pages settings screen like: *"Your site is live at https://[your-username].github.io/GigTune-support/"*
7.  **Use the URL:** Your Privacy Policy URL will be the base URL plus the filename:
    `https://[your-username].github.io/GigTune-support/privacy-policy.html`

Copy this final URL and paste it into the required field in App Store Connect.
